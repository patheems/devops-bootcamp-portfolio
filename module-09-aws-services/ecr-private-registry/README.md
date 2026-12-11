# Create repository on AWS and push to private Docker registry

So far my images lived in Docker Hub and in Nexus on my Droplet. In this demo I pushed one to Amazon ECR, AWS's private Docker registry. I used the `my-app:1.0` image of the course's js-app, the same image I built and pushed to Nexus in [module 7](../../module-07-containers-docker/nexus-docker-repo/README.md).

## Create a private ECR repository

ECR works with one repository per image, unlike Docker Hub where I keep several apps as tags in one `demo-app` repository. So I created a private repository named `my-app` in `eu-central-1` (Frankfurt), the same region as my EC2 instance. Its URI follows the pattern `<account-id>.dkr.ecr.eu-central-1.amazonaws.com/my-app`.

## Tag and push the image

Docker logs in to ECR with a temporary token, not a password. The AWS CLI gets the token, and `docker login` reads it from stdin, so it never shows up in my shell history. Then I tagged the local image with the ECR repository URI and pushed it:

```bash
aws ecr get-login-password --region eu-central-1 \
  | docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-central-1.amazonaws.com
docker tag my-app:1.0 <account-id>.dkr.ecr.eu-central-1.amazonaws.com/my-app:1.0
docker push <account-id>.dkr.ecr.eu-central-1.amazonaws.com/my-app:1.0
```

`docker images` shows the same image tagged for both registries, Nexus and ECR:

![Terminal: ECR login succeeded, docker tag, docker images with the Nexus and ECR tags, docker push of my-app:1.0 to ECR](img/ecr-docker-login-and-push-myapp.png)

In the ECR console, `my-app` is listed under *Private registry* with the `1.0` tag. The digest matches the one from `docker push`. The artifact type is *Image Index* because I built the image for both `linux/amd64` and `linux/arm64` in module 7. The 65.83 MB size is the compressed size in the registry, which is why it's smaller than the size `docker images` shows locally.

![ECR console: private repository my-app, image tag 1.0 with the same digest, pushed December 3, 2026](img/ecr-pushed-my-app.png)

## Push a new version

To see how a registry handles a second version, I tagged and pushed my-app `1.1` to the same repository. Docker only uploads layers the registry doesn't have yet. The base image layers and the unchanged app layers show *Layer already exists*. Only the layers that changed between `1.0` and `1.1` were *Pushed*:

![docker push of my-app:1.1 to ECR: most layers already exist, only the changed layers are pushed](img/ecr-terminal-myapp-version-1-1.png)
