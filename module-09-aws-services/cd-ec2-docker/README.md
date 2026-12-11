# CD - Deploy Application from Jenkins Pipeline to EC2 Instance (automatically with docker)

In this demo Jenkins deploys to EC2 itself: after building and pushing the image, the pipeline connects to the instance over SSH and runs `docker run` there. Jenkins is the same server I set up in [module 8](../../module-08-build-automation/README.md), running on a DigitalOcean Droplet.

The code lives in two GitHub repos:

- [devops-bootcamp-09-jenkins-java-maven-app](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app): the Spring Boot app, its `Dockerfile` and the `Jenkinsfile`, started from the course's `starting-code` branch.
- [devops-bootcamp-09-jenkins-jenkins-shared-library](https://github.com/patheems/devops-bootcamp-09-jenkins-jenkins-shared-library): my module 8 shared library, with its full history, extended with an `ec2Deploy` step. It's the same setup as the course, where the module 9 library is a fork of the module 8 one.

## Prepare the EC2 instance for deployment

I reused the instance from [deploy-ec2-manual](../deploy-ec2-manual/README.md). Docker is already installed there, `ec2-user` is in the `docker` group, and Docker Hub login is already in place for the private `justphit/demo-app` repo.

## SSH key credentials in Jenkins

I installed the **SSH Agent** plugin and added the EC2 key as an `SSH Username with private key` credential, with ID `ec2-instance-key` and username `ec2-user`. I created it in the `aws-multibranch-pipeline` folder, not globally, so only this pipeline can use it. The private key is the ed25519 key from Proton Pass that I imported into EC2 earlier.

![Jenkins credential ec2-instance-key with the private key concealed](img/jenkins-add-ssh-key-for-ec2.png)

## Deploy step in the pipeline

Following the video, I first added a `deploy` stage that runs the react-nodejs image from the previous demo over SSH. I didn't want the instance's public IP in a public repo, though. So the host comes from a second Jenkins credential, `ec2-instance-host`, of type *Secret text*, and not from the Jenkinsfile:

```groovy
withCredentials([string(credentialsId: 'ec2-instance-host', variable: 'EC2_HOST')]) {
    sshagent(credentials: ['ec2-instance-key']) {
        sh "ssh -o StrictHostKeyChecking=no ec2-user@\$EC2_HOST ${dockerCmd}"
    }
}
```

The `\$` makes the shell expand the variable, not Groovy, so Jenkins doesn't warn about interpolating a secret. Because the host is a credential, Jenkins masks it in the build log (`ec2-user@****`). When the instance gets a new public IP after a stop/start, I only update the credential.

![Jenkins console output: ssh-agent started, host masked, image pulled on EC2](img/jenkins-console-output-build-deploy-via-ssh.png)

On the instance, `docker ps` shows the container that Jenkins started:

![docker images and docker ps on EC2 with the react-nodejs container started by Jenkins](img/jenkins-deployed-into-docker-on-ec2-running-container.png)

Next I switched to the real pipeline: build the Java app with Maven, build and push the image to Docker Hub, and deploy it. I moved the deploy logic into the shared library as `vars/ec2Deploy.groovy`, next to `buildJar`, `buildImage`, `dockerLogin` and `dockerPush`. It takes the image name as a parameter, so the Jenkinsfile stage is just `ec2Deploy(env.IMAGE_NAME)`. The Spring Boot app listens on Spring's default port 8080, so the step runs `docker run -d -p 8080:8080 <image>`. The starting code had no `Dockerfile`, so I copied the one from module 8.

The pipeline pushed `java-maven-1.0` to my private Docker Hub repo:

![Docker Hub repo justphit/demo-app with the new java-maven-1.0 tag](img/docker-hub-new-java-maven-image.png)

Build #5 of the `main` branch ran through all stages (I restarted from the failed #4 build with stage `build image`), including `deploy`. The stage log shows the `ec2Deploy` step from the shared library:

![Jenkins stage view of build #5 with the deploy stage green and its stage log](img/jenkins-multi-stage-green-deploy-to-ec2.png)

In the console output, the host is masked again, and EC2 pulls `java-maven-1.0` from the private repo and starts it:

![Jenkins console output of the deploy stage: ssh to the masked host, image pulled and container started](img/jenkins-console-output-deploy-stage-to-ec2.png)

On the instance, the Java container runs on port 8080, next to the react-nodejs container from the first run:

![docker images and docker ps on EC2 with the java-maven-1.0 container on port 8080](img/ec2-terminal-docker-java-maven-image.png)

## Security group for the web application

For Jenkins to reach the instance, I added an inbound SSH rule for the Droplet's public IP (`/32`) to the `launch-wizard-2` security group, next to the existing rules for my home IP. The change applies right away, so no restart is needed. To reach the Java app, I also opened port 8080, again only for my home IP.

![Security group inbound rules: SSH and ports 3000 and 8080 from my home IP, SSH from the Jenkins server](img/ec2-security-group-port-8080-opened.png)

After the deploy, the app loaded on the instance's public IP:

![Java Maven Application running on the EC2 public IP, port 8080](img/java-maven-running-port-8080-in-browser.png)
