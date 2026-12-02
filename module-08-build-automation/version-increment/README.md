# Dynamically Increment Application version in Jenkins Pipeline

Until now the image tag was hardcoded in the Jenkinsfile (`jma-4.0`). In this demo the pipeline bumps the patch version in `pom.xml` on every build, uses it for the image tag and commits the new version back to GitHub. The code is in [devops-bootcamp-08-jenkins-java-maven-app](https://github.com/patheems/devops-bootcamp-08-jenkins-java-maven-app) on the `feature/jenkins-jobs` branch.

- [Increment the version locally with Maven](#increment-the-version-locally-with-maven)
- [Increment the version in the Jenkins pipeline](#increment-the-version-in-the-jenkins-pipeline)
- [Adjust the Dockerfile](#adjust-the-dockerfile)
- [Commit the version bump from Jenkins to Git](#commit-the-version-bump-from-jenkins-to-git)
- [Ignore the Jenkins commit as a trigger](#ignore-the-jenkins-commit-as-a-trigger)

---
## Increment the version locally with Maven

I first ran the Maven commands locally to see what they do. `build-helper:parse-version` splits the current version into parts and exposes them as properties, `versions:set` sets the new version and `versions:commit` removes the `pom.xml.versionsBackup` file that `versions:set` leaves behind:

```bash
mvn build-helper:parse-version versions:set \
    -DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.minorVersion}.\${parsedVersion.nextIncrementalVersion} \
    versions:commit
```

The version went from `1.1.0-SNAPSHOT` to `1.1.1`:

![Maven version update in the terminal](img/terminal-output-mnv-version-update.png)

IntelliJ shows the single change in `pom.xml`:

![pom.xml diff in IntelliJ](img/intellij-changes-mvn-version-update.png)

---
## Increment the version in the Jenkins pipeline

I added an `increment version` stage as the first real stage of the Jenkinsfile. It runs the same Maven command, with the `$` escaped once more because the command sits inside a Groovy string. It then reads the new version from `pom.xml` with a regex and combines it with the Jenkins build number into `IMAGE_NAME`:

```groovy
stage("increment version") {
    steps {
        script {
            echo 'Incrementing app version'
            sh 'mvn build-helper:parse-version versions:set \
                -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                versions:commit'
            def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
            def version = matcher[0][1]
            env.IMAGE_NAME = "$version-$BUILD_NUMBER"
        }
    }
}
```

![Increment version stage log in Jenkins](img/jenkins-increment-version-build-step-log.png)

The `build and push image` stage passes `justphit/demo-app:$IMAGE_NAME` to the shared library functions, so the image gets the new version plus the build number, here `1.1.1-12`:

![Docker build with the version and build number as tag](img/jenkins-increment-version-docker-build-step-with-buildnumber.png)

![Image 1.1.1-12 on Docker Hub](img/docker-hub-auto-incremented-version.png)

---
## Adjust the Dockerfile

The jar name contains the version, so a hardcoded name in the Dockerfile breaks on the first bump. I replaced it with a wildcard in both the `COPY` and the start command:

```dockerfile
FROM amazoncorretto:25-alpine-jdk

EXPOSE 8080

COPY ./target/java-maven-app-*.jar /usr/app/
WORKDIR /usr/app

CMD java -jar java-maven-app-*.jar
```

This only works if `target/` contains a single jar. If an older jar is still there, the wildcard matches both. That happened here: `target/` was accidentally tracked in Git because of a missing newline in `.gitignore`, so every checkout brought back the previous jar and Jenkins committed the new one with each version bump. I fixed the `.gitignore`, removed `target/` from the repo, and changed the shared library's `buildJar` from `mvn package` to `mvn clean package`.

---
## Commit the version bump from Jenkins to Git

Without a commit back to Git, every build starts from the same version in the repository, and the next build would produce `1.1.1` again. So I added a `commit version update` stage that commits `pom.xml` and pushes it.

My first attempt followed the video: wrap the commands in `withCredentials` with `usernamePassword`, and put the credentials into the remote URL with `git remote set-url origin https://...@github.com/...`. The push failed with `Invalid username or token`. Looking back at the log, the URL contained `{PASS}` instead of `${PASS}`, so GitHub received the literal text `{PASS}` as the token:

![git push from Jenkins fails with an authentication error](img/git-push-from-jenkinsfile-authentication-failed.png)

Instead of fixing the URL, I switched to the Git plugin's `gitUsernamePassword` binding. It supplies the credential to Git directly, so the token never ends up in the remote URL or the workspace's `.git/config`. The credential `github-credentials` holds my GitHub username and a fine-grained access token with read and write access to the repository's contents.

```groovy
stage("commit version update") {
    steps {
        script {
            withCredentials([gitUsernamePassword(credentialsId: 'github-credentials', gitToolName: 'Default')]) {
                sh 'git config user.email "jenkins@example.com"'
                sh 'git config user.name "jenkins"'

                sh 'git add .'
                sh 'git commit -m "ci: version bump"'
                sh 'git push origin HEAD:feature/jenkins-jobs'
            }
        }
    }
}
```

Jenkins checks out a detached HEAD, so the push names the target branch explicitly with `HEAD:feature/jenkins-jobs`. Build #6 pushed version `1.1.2`:

![git push from Jenkins succeeds](img/jenkins-git-push-version-bump.png)

The commit on GitHub, authored by `jenkins`, with the version change in `pom.xml`:

![Version bump commit by Jenkins on GitHub](img/github-commit-version-bump-by-jenkins.png)

The image from the same build, tagged `1.1.2-6`, on Docker Hub:

![Image 1.1.2-6 on Docker Hub](img/jenkins-docker-hub-version-bump.png)

---
## Ignore the Jenkins commit as a trigger

The [webhook](../webhook-trigger/README.md) starts a build on every push, including the push from Jenkins itself. That build bumps the version, commits and pushes again, which starts the next build: an endless loop. Build #6 was itself started by an earlier Jenkins commit, and I aborted build #7.

I installed the *Ignore Committer Strategy* plugin and added it under *Build strategies* in the multibranch pipeline's configuration, with `jenkins@example.com` (the email the pipeline commits with) as the author to ignore. I left *Allow builds when a changeset contains non-ignored author(s)* checked, so a push that also contains my own commits still builds.

![Ignore Committer Strategy configuration](img/jenkins-ignore-commiter-strategy-configuration.png)

After that, I pushed a change of my own. Build #8 ran, bumped the version to `1.1.3` and pushed its commit, and no build #9 followed:

![Build history stops after build #8](img/jenkins-build-history-after-ignore-commiter-added.png)
