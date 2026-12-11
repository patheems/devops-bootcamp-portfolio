# CD - Deploy Application from Jenkins Pipeline on EC2 Instance (automatically with docker-compose)

This demo builds on [cd-ec2-docker](../cd-ec2-docker/README.md). The pipeline, the Jenkins credentials and the EC2 instance are the same. The difference is that the `ec2Deploy` step no longer runs a single `docker run`. It copies a Compose file to the instance and starts the app together with a Postgres container.

The changes are in the same two repos:

- [devops-bootcamp-09-jenkins-java-maven-app](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app): [`docker-compose.yaml`](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app/blob/main/docker-compose.yaml) and [`server-cmds.sh`](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app/blob/main/server-cmds.sh).
- [devops-bootcamp-09-jenkins-jenkins-shared-library](https://github.com/patheems/devops-bootcamp-09-jenkins-jenkins-shared-library): the updated [`vars/ec2Deploy.groovy`](https://github.com/patheems/devops-bootcamp-09-jenkins-jenkins-shared-library/blob/main/vars/ec2Deploy.groovy).

The `Jenkinsfile` itself didn't change: the deploy stage is still `ec2Deploy(env.IMAGE_NAME)`, and all deploy logic lives in the shared library.

## Install Docker Compose on the instance

The `docker` package on Amazon Linux 2023 doesn't include Compose. I installed the standalone `docker-compose` binary into `/usr/local/bin`, like in the video:

![docker-compose binary downloaded with curl, made executable, docker-compose version shows v5.8.1](img/ec2-terminal-installed-docker-compose.png)

## Compose file for the application

The [`docker-compose.yaml`](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app/blob/main/docker-compose.yaml) runs the Java app on port 8080 and a `postgres:15` container next to it. The app doesn't use the database yet; it's there to show a multi-container deploy. The app image isn't hardcoded. It comes from an `IMAGE` variable, so the pipeline decides which tag gets deployed:

```yaml
services:
    java-maven-app:
        image: ${IMAGE}
        ports:
            - "8080:8080"
    postgres:
        image: postgres:15
        ports:
            - "5432:5432"
        environment:
            POSTGRES_PASSWORD: mysecretpass
```

I left out the `version:` key, which current Compose ignores and warns about. The Postgres password is a demo value for a throwaway container; port 5432 isn't open in the security group.

## Deploy with Docker Compose from Jenkins

Before the first Compose deploy I cleaned up the instance. The containers from the previous demo still held ports 8080 and 3000, so I stopped and removed them, and removed the old images too:

![docker stop, docker rm and docker rmi of the old java-maven and react-nodejs containers and images](img/ec2-terminal-cleaned-up-docker-images.png)

A shared library step runs in the workspace of the calling pipeline, so `ec2Deploy` can reach `docker-compose.yaml` from the app repo with a relative path. The step copies the file with `scp` and then runs Compose over SSH, passing the image name in front of the command:

```groovy
sh "scp -o StrictHostKeyChecking=no docker-compose.yaml ec2-user@\$EC2_HOST:/home/ec2-user"
sh "ssh -o StrictHostKeyChecking=no ec2-user@\$EC2_HOST IMAGE=${imageName} docker-compose -f docker-compose.yaml up --detach"
```

Build #7 copied the file and EC2 pulled both images.

![Jenkins console output of build #7: scp of docker-compose.yaml and docker-compose up pulling both images](img/jenkins-console-output-scp-docker-compose.png)

On the instance, both containers run under the Compose project `ec2-user` (named after the home folder), and `docker-compose.yaml` sits in the home folder:

![docker ps with ec2-user-postgres-1 and ec2-user-java-maven-app-1, ls shows docker-compose.yaml](img/ec2-terminal-docker-containers-and-compose-file.png)

## Extract the remote commands into a shell script

I moved the commands into [`server-cmds.sh`](https://github.com/patheems/devops-bootcamp-09-jenkins-java-maven-app/blob/main/server-cmds.sh) in the app repo. The pipeline passes the image name as the first argument, and the script exports it as `IMAGE` for Compose:

```bash
#!/usr/bin/env bash
set -euo pipefail

export IMAGE=$1
docker-compose -f docker-compose.yaml up --detach
echo "success"
```

Compared to the video I added `set -euo pipefail`, so a missing argument or a failing `docker-compose` fails the deploy stage instead of still printing `success`. `ec2Deploy` now copies both files and calls the script:

```groovy
def shellCmd = "bash ./server-cmds.sh ${imageName}"
...
sh "scp -o StrictHostKeyChecking=no server-cmds.sh docker-compose.yaml ec2-user@\$EC2_HOST:/home/ec2-user"
sh "ssh -o StrictHostKeyChecking=no ec2-user@\$EC2_HOST ${shellCmd}"
```

To prove the script really starts the containers, I first took the stack down by hand. `down` also reads the Compose file, so it needs `IMAGE` set to something:

![docker-compose down removes both containers and the network, docker ps is empty](img/ec2-terminal-docker-compose-down-before-shell-cmd.png)

Build #8 copied both files, ran the script, and Compose created the network and both containers, ending with `success`:

![Jenkins console output of build #8: scp of server-cmds.sh and docker-compose.yaml, script output ending in success](img/jenkins-console-scp-shell-script-success.png)

On the instance, both containers are running again:

![docker ps with ec2-user-postgres-1 and ec2-user-java-maven-app-1 started by the script](img/ec2-terminal-docker-containers-running-via-shell-script.png)
