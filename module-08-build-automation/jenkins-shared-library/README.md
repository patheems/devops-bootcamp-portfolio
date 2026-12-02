# Create a Jenkins Shared Library

Repository: https://github.com/patheems/devops-bootcamp-08-jenkins-jenkins-shared-library

- [Make the library globally available](#make-the-library-globally-available)
- [Use the library in a Jenkinsfile](#use-the-library-in-a-jenkinsfile)
- [Use parameters in the library](#use-parameters-in-the-library)
- [Extract logic into Groovy classes](#extract-logic-into-groovy-classes)
- [Project-scoped library](#project-scoped-library)

## Make the library globally available

I registered the library in Jenkins under Manage Jenkins → System → Global Trusted Pipeline Libraries.

The library is named `jenkins-shared-library`, which is the name a Jenkinsfile uses in `@Library`. The default version is `main`, and I allowed jobs to override it so a Jenkinsfile can pin a branch or tag. Jenkins retrieves it with Modern SCM from GitHub, using the same fine-grained access token credential as the app repo. After saving, Jenkins resolved `main` to revision `89b8ced`, the first commit with the starting code, which confirms the credential and URL work.

![Shared library configured as a global trusted pipeline library](img/configured-global-pipeline-in-jenkins.png)

## Use the library in a Jenkinsfile

The library starts with two global functions in `vars/`: `buildJar` runs `mvn package`, and `buildImage` builds the Docker image, logs in to Docker Hub with the `docker-hub-repo` credential and pushes `justphit/demo-app:jma-2.0`. Each file has a single `call()` method, so a Jenkinsfile can call it by file name like a built-in step.

In the app repo I refactored the Jenkinsfile on the `feature/jenkins-shared-lib` branch. It imports the library with `@Library('jenkins-shared-library')`, and the `build jar` and `build image` stages now just call `buildJar()` and `buildImage()`. The `deploy` stage still uses `script.groovy`, which is app specific and has no place in a shared library. I also added `tools { maven 'maven-3.10' }`, because `buildJar` calls `mvn` and the library itself can't declare tools.

![Jenkinsfile importing the shared library and calling buildJar and buildImage](img/jenkins-file-with-build-image-jar.png)

After merging the branch into `main` (PR #3), the multibranch pipeline built `main` (build #5) with all stages green.

![Stage view of the main branch build using the shared library](img/main-pipeline-build-using-shared-library-steps.png)

The console output shows the steps from the library running inside the pipeline stages: the `build jar` stage echoes `Building the application...` and runs `mvn package`, and the `build image` stage echoes `Building the docker image...`, masks `$PASS` from the credential and runs `docker build -t justphit/demo-app:jma-2.0 .`.

![Console output of the build jar stage running buildJar from the library](img/main-pipeline-build-using-shared-library-buildJar.png)

![Console output of the build image stage running buildImage from the library](img/main-pipeline-build-using-shared-library-buildImage.png)

Docker Hub shows the `jma-2.0` tag pushed at 8:12 pm, the same minute the build ran.

![Docker Hub showing the image pushed by the library function](img/main-pipeline-build-using-shared-library-dockerhub.png)

## Use parameters in the library

A hardcoded image name makes `buildImage` useless for any other app, so I changed its signature to `call(String imageName)` and use the parameter in `docker build` and `docker push`. Those `sh` steps now need double quotes so Groovy interpolates `$imageName`. The login step keeps single quotes, so `$PASS` and `$USER` are resolved by the shell and never end up in the Groovy string. In the same [commit](https://github.com/patheems/devops-bootcamp-08-jenkins-jenkins-shared-library/commit/13f1d01) I changed the echo in `buildJar` to `Building the application for branch $GIT_BRANCH`, to show that library functions can read the pipeline's environment variables too.

![buildImage.groovy taking the image name as a parameter](img/buildImage-groovy-with-parameter.png)

In the app's Jenkinsfile on `main`, the `build image` stage now passes the tag: `buildImage 'justphit/demo-app:jma-3.0'`.

![Jenkinsfile passing the image name to buildImage](img/jenkins-file-with-image-parameterized.png)

Build #6 of `main` picked up both changes (2 commits). The stage logs for `build jar` show `Building the application for branch main`, and the stage logs for `build image` show `docker build` and `docker push` running with `justphit/demo-app:jma-3.0`.

![Stage logs of build jar showing the branch name from GIT_BRANCH](img/main-pipeline-build-using-parameters-buildJar.png)

![Stage logs of build image showing docker build and push with the passed tag](img/main-pipeline-build-using-parameters-buildImage.png)

Docker Hub shows the new `jma-3.0` tag, pushed at 8:37 pm, next to the `jma-2.0` tag from the previous build.

![Docker Hub showing the jma-3.0 tag next to jma-2.0](img/main-pipeline-build-using-parameters-dockerhub.png)

## Extract logic into Groovy classes

The class [`src/com/example/Docker.groovy`](https://github.com/patheems/devops-bootcamp-08-jenkins-jenkins-shared-library/blob/main/src/com/example/Docker.groovy) came with the course starting code. It has three methods: `buildDockerImage`, `dockerLogin` and `dockerPush`. Classes in `src/` don't have access to pipeline steps like `sh` or `withCredentials`, so the class gets the pipeline script through its constructor and calls every step on it (`script.sh ...`). My part was connecting the class to the `vars/` scripts.

I rewrote `buildImage` and added `dockerLogin` and `dockerPush`. Each one now imports the class and passes the pipeline to it with `this`:

```groovy
import com.example.Docker
def call(String imageName) {
    return new Docker(this).buildDockerImage(imageName)
}
```

![vars folder with buildImage, dockerLogin and dockerPush using the Docker class](img/docker-class-scripts-added.png)

My first commit kept a closing brace from the old function body in all three files, which broke the scripts. I removed those braces in two follow-up commits.

I also fixed a problem in the course code. `dockerLogin` ran `script.sh "echo '${script.PASS}' | docker login ..."`, and the double quotes make Groovy put the actual password into the command string before the shell runs it. Jenkins warns about this because the secret can leak into the build log or the process list. I changed it to `script.sh 'echo $PASS | docker login -u $USER --password-stdin'`, so the shell reads the variables from `withCredentials` instead.

In the app's Jenkinsfile I renamed the stage to `build and push image` and call the three steps separately, with a new tag:

```groovy
buildImage 'justphit/demo-app:jma-4.0'
dockerLogin()
dockerPush 'justphit/demo-app:jma-4.0'
```

Build #10 of `main` ran the build, login and push steps through the class. The stage logs show the login command with the literal `$PASS` and `$USER`, which confirms the password is no longer part of the command.

![Stage logs of build and push image running the steps through the Docker class](img/build-and-push-via-docker-class-scripts.png)

Docker Hub shows the new `jma-4.0` tag, pushed at 9:11 pm, above `jma-3.0` and `jma-2.0`.

![Docker Hub showing the jma-4.0 tag pushed through the Docker class](img/new-docker-image-pushed-via-class-scripts.png)

## Project-scoped library

A global library is available to every job on the Jenkins server. When only one project needs a library, it can be defined in the Jenkinsfile itself. I replaced the `@Library('jenkins-shared-library')` annotation with the `library` step and removed the Global library definition in the Jenkins configuration. Its `modernSCM` retriever points to the library repo on GitHub and uses the same `github-credentials` token as the global configuration. The version is part of the identifier (`jenkins-shared-library@main`).

![Jenkinsfile defining the library with library identifier and modernSCM](img/jenkins-file-project-scoped-library.png)

Build #11 of `main` ran the Jenkinsfile from commit `13bec43`. The console output shows the library being loaded by the `[Pipeline] library` step, then `Loading library jenkins-shared-library@main` and Jenkins resolving `main` from the remote repo.

![Console output loading the library from the Jenkinsfile definition](img/console-output-project-scoped-library.png)
