# Complete the CI/CD Pipeline (Docker-Compose, Dynamic versioning)

This demo combines the version increment from [module 8](../../module-08-build-automation/version-increment/README.md) with the Compose deploy from [cd-ec2-docker-compose](../cd-ec2-docker-compose/README.md). Every run of the `main` branch now bumps the app version, builds the jar, builds and pushes an image tagged with that version, deploys it to EC2 and commits the new version back to GitHub.

Everything is in the [`Jenkinsfile`](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app/blob/main/Jenkinsfile) of the app repo, using the steps from my [shared library](https://github.com/patheems/devops-bootcamp-09-jenkins-jenkins-shared-library). The screenshots below all come from build #15.

## Increment the version

The first stage bumps the patch version in `pom.xml` with the Maven `build-helper` and `versions` plugins, reads the new version back from the file and builds the image tag from it plus the Jenkins build number:

```groovy
def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
def version = matcher[0][1]
env.IMAGE_NAME = "java-maven-$version-$BUILD_NUMBER"
env.IMAGE = "${env.DOCKER_REPO}:${env.IMAGE_NAME}"
```

`DOCKER_REPO` (`justphit/demo-app`) is set once in the pipeline's `environment` block. The full image reference is built here, because the version is only known after the bump, and every later stage uses `env.IMAGE`. That removed the repo name from three places in the Jenkinsfile. In build #15 the version went to `1.1.1`, so the tag became `java-maven-1.1.1-15`.

## Build the Java Maven artifact

The `build app` stage calls `buildJar()` from the shared library, which runs `mvn clean package`. Because the version bump changed `pom.xml` in the workspace first, Maven builds the jar with the new version. The `Dockerfile` copies the jar from `target/`, so the image always contains the freshly built version.

The Stage View shows build #15 green across all stages, from the version increment through `build app` to the version commit:

![Jenkins Stage View of build #15 with all stages green, including increment version, build app, build image, deploy and commit version update](img/jenkins-build-steps-maven-jar.png)

## Build and push the Docker image to Docker Hub

The `build image` stage builds the image, logs in to Docker Hub and pushes it, all with `env.IMAGE`. The console output shows the push of `java-maven-1.1.1-15`:

![Jenkins console output of build #15: docker login and docker push of justphit/demo-app:java-maven-1.1.1-15](img/jenkins-console-output-incremented-version.png)

On Docker Hub, the new tag sits on top of the tag from the previous build:

![Docker Hub repo justphit/demo-app with tags java-maven-1.1.1-15 and java-maven-1.1.1-14](img/docker-hub-with-the-incremented-version.png)

## Deploy the new version with Docker Compose

The `deploy` stage calls `ec2Deploy(env.IMAGE)`. As in the previous demo, the step copies `server-cmds.sh` and `docker-compose.yaml` to the instance and runs the script with the image as its argument. The script exports it as `IMAGE`, and the Compose file uses `image: ${IMAGE}`. Compose sees that the app's image changed and recreates only that container. Postgres keeps running:

![docker ps on EC2: java-maven-app running java-maven-1.1.1-15 for 5 minutes, postgres up for 59 minutes](img/ec2-terminal-docker-running-incremented-version.png)

## Commit the version update

Without this stage, every build would start from the same version in Git and bump to the same number again. So the last stage commits the changed `pom.xml` and pushes it to `main`, with the same `gitUsernamePassword` binding as in module 8:

```groovy
withCredentials([gitUsernamePassword(credentialsId: 'github-credentials', gitToolName: 'Default')]) {
    sh 'git config user.email "jenkins@example.com"'
    sh 'git config user.name "jenkins"'

    sh 'git add .'
    sh 'git commit -m "ci: version bump"'
    sh 'git push origin HEAD:main'
}
```

Jenkins checks out a commit, not a branch (detached HEAD), so the push names the target branch explicitly with `HEAD:main`. The token behind `github-credentials` needed read and write access to the module 9 repos for this push, and for the commit statuses Jenkins reports back to GitHub.

On GitHub, `pom.xml` now has version `1.1.1`, and its last commit is the `ci: version bump` by `jenkins`:

![pom.xml on GitHub at version 1.1.1, last commit "ci: version bump" by jenkins](img/github-pom-xml-version-bump.png)

The push from Jenkins would trigger the webhook again and start an endless loop of version bumps, the same problem I ran into in [module 8](../../module-08-build-automation/version-increment/README.md). I solved it the same way: the multibranch pipeline has the *Ignore Committer Strategy* build strategy with `jenkins@example.com` as the ignored author. The Stage View above confirms it: build #15 is the last build, even though its version bump commit was pushed to `main`.
