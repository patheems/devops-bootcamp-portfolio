# Create a CI Pipeline with Jenkinsfile (Freestyle, Pipeline, Multibranch Pipeline)

Repository: https://github.com/patheems/devops-bootcamp-08-jenkins-java-maven-app

After the Jenkins container was running, I accessed the Jenkins web interface by navigating to `http://<droplet-ip>:8080` in my browser.

- [Freestyle job](#freestyle-job)
- [Docker in Jenkins](#docker-in-jenkins)
- [Pipeline job](#pipeline-job)
- [Multibranch Pipeline](#multibranch-pipeline)

## Freestyle job

### Create and run the job

For the Freestyle job, I created a new job of type 'Freestyle project', named `my-job` and configured it to show the npm and maven versions.

![Build steps of my-job printing the npm and Maven versions](img/my-job-freestyle-configuration.png)

On the first manual run, the job failed because npm was not installed. Then I realized I had recreated the Docker container again instead of just starting the stopped one.
So I had to re-install via the `curl -sL https://deb.nodesource.com/setup_20.x -o nodesource_setup.sh` command, followed by `apt install -y nodejs`.

![my-job with failed build #1 and successful build #2](img/my-job-freestyle-pipeline.png)

After that the job ran and showed both versions.

![Freestyle job running version checks](img/freestyle-job-version-checks-build.png)

### Check out code from Git

Before being able to check out from Git by Jenkins, I had to create a fine-grained access token in GitHub and configure it in Jenkins.

![Creating a fine-grained personal access token in GitHub](img/created-fine-grained-access-token.png)

I then added the GitHub repository to the Jenkins job.

![GitHub repository and credential configured in my-job](img/add-github-repository-to-jenkins-job.png)

With the GitHub repository configured, I ran `my-job` to verify that it can check out the code, even though the job doesn't do anything with the code yet.

![Console output of my-job checking out the repository](img/run-jenkins-job-with-github-repository.png)

Instead of running a shell command from the build step, I added the `freestyle-build.sh` script to the repository and updated the build in Jenkins to run the script instead of executing the shell command.

![Console output of my-job running freestyle-build.sh](img/run-freestyle-build-script-npm-version.png)

### Run tests and build the Java application

To prepare for a production like build pipeline, I created a new freestyle job `java-maven-build` which is configured to use the Maven plugin.
Two build steps were configured each using the Maven plugin. First step to run the tests and second step to build/package the Java application.

![java-maven-build job with Maven test and package build steps](img/pipeline-test-and-package-maven-within-jenkins.png)

---
## Docker in Jenkins

### Make Docker available inside the Jenkins container

I re-created the Jenkins container with the command 
```
docker run -p 8080:8080 -p 50000:50000 -d \
-v jenkins_home:/var/jenkins_home \
-v /var/run/docker.sock:/var/run/docker.sock \
jenkins/jenkins:lts
```

With the new Docker container running, I then installed the Docker CLI (via `curl https://get.docker.com/ > dockerinstall && chmod 777 dockerinstall && ./dockerinstall`) inside it and fixed the permission of the Docker socket with `chmod 666 /var/run/docker.sock`.

![Docker CLI installed and docker.sock permissions changed inside the Jenkins container](img/add-permissions-to-docker-sock.png)


### Build an image and push it to Docker Hub

My Docker Hub account has MFA enabled, so a password can't be used for `docker login`. Instead I created a personal access token with `Repo Read & Write` permissions (enough to push, no delete) and an expiry date. I added it to Jenkins as a `Username with password` credential with my Docker Hub username and the token as password. All credentials Jenkins uses in this module are listed in the [module README](../README.md#credentials-in-jenkins).

![Creating a Docker Hub personal access token with Read & Write access](img/created-docker-hub-access-token.png)

I added a `Dockerfile` to the app repository (based on `amazoncorretto:25-alpine-jdk`, copying the jar from `target/`) and extended the `java-maven-build` job with a shell step that runs `docker build`. The first run built the image as `java-maven-app:1.0`.

![Console output of the docker build step creating java-maven-app:1.0](img/create-docker-image-in-jenkins-pipeline-step.png)

Because Jenkins uses the Docker daemon of the Droplet through the mounted socket, the image shows up on the host as well.

![java-maven-app:1.0 image listed on the Droplet](img/java-maven-app-docker-image.png)

To push it to Docker Hub, the image has to be tagged with my repository name. I changed the build step to tag the image as `justphit/demo-app:jma-1.0`, log in with the credentials (bound to variables via `Use secret text(s) or file(s)` in the job) and push. Jenkins masks the token in the output, but Docker warns that `-p` on the command line is insecure.

![Console output pushing justphit/demo-app:jma-1.0 to Docker Hub](img/pushed-image-to-docker-hub-jenkins-output.png)

![Docker Hub repository with the jma-1.0 tag](img/docker-hub-repo-with-build-image.png)

To get rid of that warning I changed the login to `echo $PASSWORD | docker login -u $USERNAME --password-stdin`, so the token is no longer passed as an argument. The console output shows the new login, with the token masked in the `echo` line.

![Console output of docker login with --password-stdin](img/docker-command-with-echo-console-output.png)

After that I bumped the tag and pushed the next version as `jma-1.1`.

![Docker Hub repository with the jma-1.0 and jma-1.1 tags](img/docker-hub-repo-with-jma-1-1.png)

Both tags are now in the `justphit/demo-app` repository on Docker Hub. I noticed afterwards (Docker Hub showed "Using 0 of 1 private repositories") that I had created the repository as public by mistake, so I switched it to private.

![Docker Hub repository switched to private](img/docker-hub-repo-private.png)

### Push the image to Nexus

Next to Docker Hub, I pushed the image to the `docker-hosted` repository in Nexus, running on port `8083` of the Droplet. Docker on the Droplet already had this registry in `insecure-registries` in `/etc/docker/daemon.json`, which I set up in [Module 7](../../module-07-containers-docker/local-dev-docker/README.md#deploy-docker-application-on-a-server-with-docker-compose). Restarting Docker resets the permissions of the mounted `docker.sock`, so after starting the Jenkins container again I ran `chmod 666 /var/run/docker.sock` inside it once more. I added the Nexus user as a second `Username with password` credential in Jenkins and changed the build step to tag the image as `<droplet-ip>:8083/java-maven-app:1.1`, log in to Nexus with `--password-stdin` and push.

![Console output pushing java-maven-app:1.1 to Nexus](img/docker-image-via-jenkins-to-nexus.png)

The image with tag `1.1` shows up in the `docker-hosted` repository in Nexus.

![java-maven-app:1.1 in the docker-hosted repository in Nexus](img/docker-repo-within-nexus-showing-image.png)

Listing the images in Docker shows both the Docker Hub images (`justphit/demo-app`) and the Nexus images (`<droplet-ip>:8083/...`), next to the earlier `my-app` images from Module 7.

![Docker images for Docker Hub and Nexus listed in Docker](img/docker-images-within-jenkins-container.png)

---
## Pipeline job

### Basic Pipeline job

I created a Pipeline job `my-pipeline` that takes its Jenkinsfile from SCM, pointing at the `devops-bootcamp-08-jenkins-java-maven-app` repository on the `feature/jenkins-jobs` branch. To start with, I added a minimal Jenkinsfile with three stages (`build`, `test` and `deploy`) that only echo a message.

![Minimal Jenkinsfile with build, test and deploy stages](img/minimal-jenkinsfile-for-pipeline-job.png)

The Stage View shows Jenkins checking out the repository first (`Declarative: Checkout SCM`) and then running the three stages. Build #2 ran all stages successfully.

![Stage view of my-pipeline running the minimal Jenkinsfile](img/pipeline-job-with-initial-jenkins-file.png)

### Jenkinsfile syntax

Next I extended the Jenkinsfile step by step to try out the main syntax elements: `post`, a `when` condition, environment variables, `tools`, parameters, an external Groovy script and the `input` step.

With parameters in the Jenkinsfile, the job gets a **Build with Parameters** page. I added a `VERSION` choice parameter and an `executeTests` boolean that the `test` stage checks in its `when` condition.

![Build with Parameters page with VERSION and executeTests](img/jenkins-file-build-with-parameters.png)

I moved the logic of the stages into an external Groovy script, which the `init` stage loads, and each stage calls its own function. The stage logs of the `test` stage show Maven being set up through `tools` (`maven-3.10`) and the messages from the script. While checking this I noticed that the `test` stage printed `deploying version 1.1.0`: I had put the echo for the version in the test function instead of the deploy function, so I moved it.

![Test stage logs printing the deploy message from the Groovy script](img/jenkins-file-using-groovy-script-with-echo-in-wrong-function.png)

The console output shows `mvn -version` running with the Maven installation that Jenkins manages, followed by the `deploy` stage asking for input.

![Console output with mvn -version and the deploy stage waiting for input](img/pipeline-console-output-maven-version-input-requested.png)

The `input` step pauses the `deploy` stage until someone picks an environment and clicks **Done**. In the first version there was one `ENV` choice.

![Pipeline paused on the input step with one ENV choice](img/pipeline-paused-due-to-input-in-jenkins-file.png)

After that I changed the input to two choice parameters, `ONE` and `TWO`.

![Pipeline paused on the input step with ONE and TWO choices](img/pipeline-multi-stage-paused-input-requested.png)

After approving, the `deploy` stage prints the version and both selected environments, and the build finishes successfully.

![Console output of the deploy stage after approving the input](img/pipeline-multi-stage-input-requested-console-output.png)

### Full pipeline

For the full pipeline I replaced the experiments with three real stages: `build jar` runs `mvn package`, `build image` builds the image, logs in to Docker Hub and pushes it, and `deploy` is still a placeholder. The Docker Hub token comes from the `docker-hub-repo` credential through `withCredentials`, and is passed to `docker login` with `--password-stdin`. The changes are in [this commit](https://github.com/patheems/devops-bootcamp-08-jenkins-java-maven-app/commit/7bb14947709f3dc33b893de7c5f158e457b84f49). I used a new tag, `jma-2.0`, so the image from the pipeline is easy to tell apart from the ones pushed by the freestyle job.

All stages ran successfully in build #12.

![Stage view of build #12 with build jar, build image and deploy](img/docker-image-created-pipeline-stages.png)

The console output shows the image being built and tagged as `justphit/demo-app:jma-2.0`, the login with the masked token, and the push.

![Console output building and pushing justphit/demo-app:jma-2.0](img/console-output-pipeline-stages-docker-hub.png)

The `jma-2.0` tag shows up next to `jma-1.0` and `jma-1.1` in the private `justphit/demo-app` repository on Docker Hub.

![Docker Hub repository with the jma-2.0 tag](img/docker-hub-with-new-image-via-jenkins-file.png)

---
## Multibranch Pipeline

I created a Multibranch Pipeline job `my-multi-branch-pipeline` pointing at the `devops-bootcamp-08-jenkins-java-maven-app` repository, using the GitHub credential. On a scan, Jenkins checks every branch for a `Jenkinsfile` and creates a job for each branch that has one. At first it found `main` and `feature/jenkins-jobs`.

![Multibranch scan log finding main and feature/jenkins-jobs](img/scan-repo-log-of-my-multi-branch-configuration.png)

To try out branch-based logic, I simplified the Jenkinsfile to three echo stages and added a `when` condition on `BRANCH_NAME == "main"` to the `build` and `deploy` stages, so only `main` builds and deploys while every branch runs the tests ([commit](https://github.com/patheems/devops-bootcamp-08-jenkins-java-maven-app/commit/db4deef998e3400cc83847cb949c6c16121a288e)). After merging that, I created a `feature/payment` branch, and Jenkins picked it up as a third branch job.

![Multibranch pipeline with main, feature/jenkins-jobs and feature/payment](img/my-multi-branch-overview.png)

On `feature/payment` the `build` stage is skipped due to the `when` condition, and only the `test` stage runs.

![Console output of feature/payment skipping the build stage](img/new-branch-multi-branch-pipeline-console-output.png)

On `main` the same commit runs all three stages: build, test and deploy.

![Console output of main running build, test and deploy](img/my-multi-stage-main-console-output.png)
