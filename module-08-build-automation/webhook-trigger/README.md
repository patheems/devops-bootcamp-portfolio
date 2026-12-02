# Configure Webhook to trigger CI Pipeline automatically on every change

In the video, Nana uses GitLab. She installs the GitLab plugin in Jenkins, creates a personal access token in GitLab and adds it to the plugin's connection, so Jenkins and GitLab can talk to each other. My code lives on GitHub, so I looked for the GitHub equivalent. It turned out to be simpler: Jenkins doesn't need an API connection to receive webhooks. The GitHub Branch Source plugin, which my multibranch pipeline already uses as its branch source, listens on `/github-webhook/`. I only had to add the webhook on the GitHub side.

- [Jenkins plugin](#jenkins-plugin)
- [Webhook in GitHub](#webhook-in-github)
- [Build triggered by a push](#build-triggered-by-a-push)
- [No Multibranch Scan Webhook Trigger plugin](#no-multibranch-scan-webhook-trigger-plugin)

---
## Jenkins plugin

The GitHub Branch Source plugin came with the suggested plugins, but I wanted the latest version. I installed it from the CLI inside the Jenkins container:

```bash
docker exec -it 73246f701a2c jenkins-plugin-cli --plugins github-branch-source:1988.v87ea_66346560
```

After a restart, Jenkins still showed the old version `1986.v801e40614d00`. `jenkins-plugin-cli` downloads to `/usr/share/jenkins/ref/plugins` by default. That folder is only copied to `/var/jenkins_home/plugins` when a plugin isn't there yet, and my `jenkins_home` volume already had it from the initial setup. In the end I updated the plugin through *Manage Jenkins → Plugins → Updates*, which installs it into `jenkins_home` directly.

![GitHub Branch Source plugin 1988 installed](img/github-plugin-installed.png)

---
## Webhook in GitHub

In the `devops-bootcamp-08-jenkins-java-maven-app` repository, under *Settings → Webhooks*, I added a webhook pointing at Jenkins on the Droplet: `http://<droplet-ip>:8080/github-webhook/`, with content type `application/json`. The trailing slash matters, because without it Jenkins answers with a redirect and nothing gets triggered. Instead of only push events, I selected the events a multibranch pipeline cares about: pushes, branch or tag creation and pull requests.

Port 8080 was already open in the Droplet firewall, so GitHub could reach Jenkins directly.

![Webhook configuration in GitHub](img/github-webhook-configuration.png)

The webhook URL is public, so anyone who knows it could trigger repository scans. To prevent that, I gave the webhook a secret, stored it in Proton Pass, and added it to Jenkins as a `Secret text` credential, `github-webhook-secret`. Under *Manage Jenkins → System → GitHub → Advanced → Shared secrets* I selected that credential with the SHA-256 signature algorithm. GitHub signs each delivery with the secret (the `X-Hub-Signature-256` header), and Jenkins rejects any request whose signature doesn't match.

![Shared secret configured in Jenkins](img/jenkins-system-added-shared-secret.png)

After I saved the webhook, GitHub sent a `ping` event, which Jenkins answered with `200`.

![Ping delivery answered with 200](img/github-webhook-recent-delivery.png)

---
## Build triggered by a push

To test it, I pushed a commit to the `feature/payment` branch. GitHub delivered the `push` event for `refs/heads/feature/payment` to Jenkins, which answered with `200` again.

![Push event delivered to Jenkins](img/github-webhook-delivered-on-push.png)

The job's *Multibranch Pipeline Events* log shows the other side. Jenkins received the push event on `/github-webhook/`, checked the branch, found the `Jenkinsfile`, detected the new commit `82f8624` and scheduled a build for `feature/payment`, without a manual scan.

![Multibranch Pipeline Events log with the received push event](img/jenkins-webhook-pushed-received.png)

Build #2 of `feature/payment` gives `Push event to branch feature/payment` as its cause and built revision `82f8624`, the commit I had just pushed.

![Build started by the push event](img/jenkins-webhook-on-push-build-log-commit.png)

---
## No Multibranch Scan Webhook Trigger plugin

At the end of the video, Nana installs the *Multibranch Scan Webhook Trigger* plugin and enables *Scan by webhook* in the multibranch pipeline. Her job uses a plain Git branch source, which ignores webhook events, so she needs this plugin's generic endpoint to start a full repository scan on every push.

I skipped it. My job uses the GitHub branch source, which handles GitHub's events itself, as the events log above shows. It only checks the branch that changed, also picks up new branches and pull requests, and verifies the shared secret. Adding the plugin would have meant a second webhook and a full scan on every push, on top of the event that already triggers the build.
