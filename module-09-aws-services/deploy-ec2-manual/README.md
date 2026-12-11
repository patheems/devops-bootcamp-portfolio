# Deploy Web Application on EC2 Instance (manually)

For this demo I used the course's [react-nodejs-example](https://github.com/techworld-with-nana/react-nodejs-example): a React frontend served by a small Node.js API from one container, listening on port 3080. I cloned it into `course-code/` unchanged. Its Dockerfile is already a multi-stage build on `node:24-alpine`.

## Create and configure the EC2 instance

Instead of letting AWS generate a key pair and downloading a `.pem` file, I generated an ed25519 SSH key in Proton Pass, where I keep all my secrets:

```bash
pass-cli item create ssh-key generate \
  --title "SSH - AWS EC2" \
  --comment "TechWorld With Nana - AWS EC2" \
  --key-type ed25519 \
  --vault-name "TWN"
```

I imported the public key into EC2 under *Key pairs → Import key pair*, so the private key never leaves my vault.

I launched a `t3.micro` instance with Amazon Linux 2023 in `eu-central-1` (Frankfurt), named it `twn-ec2-docker-instance`, and selected the imported key pair. The launch wizard created the security group `launch-wizard-2`.

By default the wizard opens SSH to `0.0.0.0/0`. I restricted it to my home IP (`/32`) and added a second inbound rule for port 3000, also limited to my own IP, since this is only a demo and nobody else needs to reach it.

![EC2 instance running, with the inbound rules for ports 22 and 3000](img/ec2-instances-security-rules.png)

## Install Docker on the instance

I connected with `ssh ec2-user@<public-ip>` using the key from Proton Pass, then installed and started Docker with `yum`:

```bash
sudo yum update -y
sudo yum install -y docker
sudo usermod -aG docker ec2-user
```

After logging out and back in, `groups` shows that `ec2-user` is in the `docker` group, so I can run `docker` commands without `sudo`. The screenshot below also shows `dockerd` running and the `docker ps` output from the next step.

![SSH session on the instance: ec2-user in the docker group and docker ps without sudo](img/ec2-console-running-docker-as-user.png)

## Deploy the image from a private Docker repository

I built the image locally and pushed it to my private Docker Hub repository `justphit/demo-app`, the same private repo I used in module 8, with its own tag `react-nodejs-1.0` next to the Java app versions.

![Private Docker Hub repository with the react-nodejs-1.0 tag](img/docker-hub-react-nodejs-app.png)

On the instance I logged in to Docker Hub (the repo is private, so the pull fails without it), then pulled and started the container, mapping host port 3000 to the app's port 3080:

```bash
docker login
docker run -d -p 3000:3080 justphit/demo-app:react-nodejs-1.0
```

`docker ps` in the screenshot above shows the container running with `0.0.0.0:3000->3080/tcp`. The app then opened in the browser on the instance's public IP and port 3000:

![React with NodeJS app running on the EC2 public IP, port 3000](img/ec2-react-nodejs-running-from-docker.png)
