# Module 8 - Build Automation & CI/CD with Jenkins

## Demo projects

| Demo project | Technologies | Folder |
|---|---|---|
| Install Jenkins on DigitalOcean | Jenkins, Docker, DigitalOcean, Linux | [install-jenkins](install-jenkins/README.md) |
| Create a CI Pipeline with Jenkinsfile (Freestyle, Pipeline, Multibranch Pipeline) | Jenkins, Docker, Linux, Git, Java, Maven | [ci-pipeline](ci-pipeline/README.md) |
| Create a Jenkins Shared Library | Jenkins, Groovy, Docker, Git, Java, Maven | [jenkins-shared-library](jenkins-shared-library/README.md) |
| Configure Webhook to trigger CI Pipeline automatically on every change | Jenkins, GitHub, Git, Docker, Java, Maven | [webhook-trigger](webhook-trigger/README.md) |
| Dynamically Increment Application version in Jenkins Pipeline | Jenkins, Docker, GitHub, Git, Java, Maven | [version-increment](version-increment/README.md) |

## Code repositories

Jenkins clones, scans and pushes to the app and library repos itself (multibranch pipelines, webhooks, version bump commits), so they live in their own GitHub repos instead of in this portfolio:

- [devops-bootcamp-08-jenkins-java-maven-app](https://github.com/patheems/devops-bootcamp-08-jenkins-java-maven-app): the Java Maven app with its `Dockerfile` and `Jenkinsfile`
- [devops-bootcamp-08-jenkins-jenkins-shared-library](https://github.com/patheems/devops-bootcamp-08-jenkins-jenkins-shared-library): the Jenkins Shared Library

## Credentials in Jenkins

Both GitHub and Docker Hub have MFA enabled on my account, so Jenkins uses access tokens instead of passwords. Each secret is added in Jenkins as a global credential.

| Credential | Kind | Secret | Used for |
|---|---|---|---|
| GitHub | Username with password | Fine-grained personal access token, limited to the two module 8 repos | Checking out code, loading the shared library, pushing version bump commits |
| Docker Hub | Username with password | Personal access token with `Repo Read & Write` | Pushing images to `justphit/demo-app` |
| Nexus | Username with password | Nexus user password | Pushing images to the `docker-hosted` repository |
| `github-webhook-secret` | Secret text | Shared secret of the GitHub webhook | Verifying the signature of webhook deliveries |
