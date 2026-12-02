# Install Jenkins on DigitalOcean

## Droplet

For this module, I re-used the Droplet created in the previous module. Its firewall already allowed SSH on port 22 and port 8080, so no extra firewall rules were needed for Jenkins.

## Run Jenkins in Docker

To run Jenkins inside a Docker container, I executed the following command from the terminal once I ssh'ed into the Droplet:

`docker run -p 8080:8080 -p 50000:50000 -d -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts`

![Jenkins container running on the Droplet](img/jenkins-docker-container-running-on-droplet.png)

## Initialize Jenkins

After the Jenkins container was running, I accessed the Jenkins web interface by navigating to `http://<droplet-ip>:8080` in my browser. I then followed the prompts to install the suggested plugins and create the admin user.

To get the initial admin password from the `jenkins_home` volume, I ran the following command from the terminal in the Droplet:

```bash
docker exec -it 8c3d60aa3449 cat /var/jenkins_home/secrets/initialAdminPassword
```

![Jenkins running inside Docker on the Droplet](img/jenkins-running-inside-docker-on-droplet.png)

## Install build tools

### Maven plugin

To enable the Maven plugin, I clicked on the "Manage Jenkins" link in the left-hand menu, then clicked "Tools" and scrolled down to the "Maven installations" section. I then configured Maven 3.10.

![Maven installation configured in Jenkins Tools](img/configured-maven-in-jenkins.png)

### npm and Node in the Jenkins container

For the installation of Node and npm, I first ssh'ed into the Droplet, then ran the following command to get inside the Jenkins container:

```bash
docker exec -u 0 -it 8c3d60aa3449 bash
```
There I installed curl, downloaded the NodeSource setup script for Node 20, ran it to add the NodeSource package repository, and installed Node.js, which includes npm:

```bash
apt install curl
curl -sL https://deb.nodesource.com/setup_20.x -o nodesource_setup.sh
bash nodesource_setup.sh
apt install -y nodejs
```

![npm and Node installed on Jenkins](img/installed-nmp-node-on-jenkins.png)

### NodeJS plugin

I also added a NodeJS installation, `my-nodejs`, in the Jenkins Tools section.

![NodeJS installation configured in Jenkins Tools](img/configure-my-nodejs-jenkins.png)

Back in `my-job`, the new NodeJS installation shows up as an option for an *Execute NodeJS script* build step. I didn't add that step, because the job calls `npm` from the shell, which uses the Node installed in the container.

![NodeJS installation available in the build steps of my-job](img/add-nodejs-build-step.png)