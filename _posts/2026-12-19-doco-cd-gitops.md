---
layout: post
title: "GitOps for Docker Compose with Doco-CD"
description: "How I deploy Docker Compose changes across multiple hosts with a Git push."
date: 2026-12-19 08:00:00 -0600
categories: docker homelab
tags: docker docker-compose doco-cd gitops homelab git continuous-delivery reconciliation dependabot renovate
image:
  path: /assets/img/headers/doco-cd-gitops.webp
  alt: GitOps for Docker in white and yellow above the red Git logo, orange circular arrows, and a white Docker whale
  hide_caption: true
  lqip: data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAf/AABEIAAYACgMBEQACEQEDEQH/xAGiAAABBQEBAQEBAQAAAAAAAAAAAQIDBAUGBwgJCgsQAAIBAwMCBAMFBQQEAAABfQECAwAEEQUSITFBBhNRYQcicRQygZGhCCNCscEVUtHwJDNicoIJChYXGBkaJSYnKCkqNDU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6g4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2drh4uPk5ebn6Onq8fLz9PX29/j5+gEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoLEQACAQIEBAMEBwUEBAABAncAAQIDEQQFITEGEkFRB2FxEyIygQgUQpGhscEJIzNS8BVictEKFiQ04SXxFxgZGiYnKCkqNTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqCg4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2dri4+Tl5ufo6ery8/T19vf4+fr/2gAMAwEAAhEDEQA/APxY/ZS/aY+GXjv41/DLSP2k/H37Vl98HpPC9zpPim1+Gt78OLnxtb6ja+APFMnh8+HU8StpmhPo9n4v1DTpb2xnm0zzNCn1sWIsp5Lazb83zTgbDcY4jCy44yjhzPMPl1fNI4CpyZhTxeFw2Kr4aapUeWrShCVSrgMHOu5TqO2GpRTqTvVP0XiTM+DsFPCLgKHFeWe0yPInmdLOsRluJhVzxYVyzKvRqYaLlLByjX/2dSp0JSqzrVPq+Eo+zwseN+J/7ZPwQ074l/EPT/BvgP8AaB1nwhYeOfFtn4V1jxb8atF0bxXqvhu11/UIND1LxPo+jeBda0fSvEN9piWt1rWm6TrGrabY6lLc2tjqd/axRXUudLwb8MKNOnRpcG5TCnShCnTglibRhCKjCKviG7RiktW3pqz5J5/nMm5PMK7cm237mrbu9o9z/9k=
---

When I want to update a Docker container in my homelab, I have to remember which machine it's running on, find the Compose file, and deploy the change. I've wanted to do this the way I do with Kubernetes for a few years now. I make the change in Git, push it, and the app updates on the right machine.

I started looking into how I'd build this myself and came across [Doco-CD](https://doco.cd/). It watches Git and runs the Docker Compose files I already use. I tried it with two Docker hosts. After I removed a container, Doco-CD brought it back within seconds. I also changed a test password in 1Password and watched the container on my second host pick it up without another push.

{% include embed/youtube.html id='OlCokh76j4U' %}
[Watch Video](https://www.youtube.com/watch?v=OlCokh76j4U)

## What changes when we manage Docker through Git?

Git is where I look up which image, ports, and environment variables a stack should use. Doco-CD reads that same Compose file when it deploys the stack.

![Git repository and GitOps controller managing Compose stacks on several Docker hosts](/assets/img/posts/doco-cd-gitops/gitops-controller-flow.webp){: lqip="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAII/8QAHBAAAQUBAQEAAAAAAAAAAAAAAgABAxESIVHB/8QAFQEBAQAAAAAAAAAAAAAAAAAAAAL/xAAXEQEAAwAAAAAAAAAAAAAAAAAAAQIx/9oADAMBAAIRAxEAPwDYJQyR6MXBmw95se9rn1SBHgbN7r1ESUW1/9k=" }
_One Doco-CD instance can deploy to its own host and to other Docker hosts._

This is the same idea as [Flux](https://fluxcd.io/) watching my Kubernetes manifests. I covered that workflow in my [GitOps with Flux guide](/posts/flux-devops-gitops/).

I still use Ansible to provision machines, and it can run Compose too. Once Docker is installed, Doco-CD keeps checking Git and applies changes as they come in. I can push a change and skip launching a playbook for each deploy.

## Running Doco-CD

Doco-CD itself runs as a Docker container. I used version `0.139.0` on a Linux Docker host. The app and the configuration I used in the video are in my [demo project on GitHub](https://github.com/timothystewart6/doco-cd).

For the first part, you'll need:

- A Linux machine running Docker Engine and the Docker Compose plugin. See my [Docker and Docker Compose installation guide](/posts/docker-compose-install/) if you need it.
- A Git repository you can push to.
- Network access from that machine to your Git provider and GitHub Container Registry.

I'll start with one host and add the second host and the 1Password integration once the first app is running.

### Configure the controller

On the Docker host, create a directory like `/opt/stacks/doco-cd` and save this as `compose.yaml`. It mounts the local Docker socket and a `poll.yaml` file and keeps the controller's state in a named volume.

```yaml
services:
  doco-cd:
    image: ghcr.io/kimdre/doco-cd:0.139.0
    restart: unless-stopped
    environment:
      TZ: America/Chicago
      POLL_CONFIG_FILE: /etc/doco-cd/poll.yaml
      GIT_ACCESS_TOKEN: ${GIT_ACCESS_TOKEN:-}
      GIT_AUTH_DOMAINS: "${GIT_AUTH_DOMAINS:-- domains: [github.com]}"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./poll.yaml:/etc/doco-cd/poll.yaml:ro
      - controller-data:/data

volumes:
  controller-data:
```

> Mounting the Docker socket gives the controller privileged access to the Docker host. Only deploy it from a trusted image, and restrict who can modify the repositories it watches.
{: .prompt-warning }

Save the next file as `poll.yaml` alongside `compose.yaml`. Set the URL and branch to the ones you want Doco-CD to watch.

```yaml
- source: git
  url: https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
  reference: main
  interval: 15
```

I set the interval to 15 seconds for the demo so I could see each change on camera without much of a wait. Polling only needs an outbound connection to GitHub. If you want a push to trigger the deployment directly, Doco-CD also supports [webhooks](https://doco.cd/latest/Setup-Webhook/).

### Accessing a private Git repository

If your repository is public, you can leave the access token empty. For a private GitHub repository, create a fine-grained personal access token scoped to the repository with read access to Contents. GitHub adds Metadata read access automatically.

Put the token in a local `.env` file alongside the controller's Compose file, not in the deployment repository.

```text
GIT_ACCESS_TOKEN=replace-with-your-token
```

Restrict access to that file and don't commit it. Doco-CD doesn't need permission to write to Git for these demos. The `GIT_AUTH_DOMAINS` setting restricts where it sends the token. Adjust that domain if you're using your own Git server.

See the [Doco-CD Git settings](https://doco.cd/latest/Git-Settings/) for other authentication options.

## Deploy a Docker Compose stack from Git

In the root of your deployment repository, save this as `.doco-cd.yml`. It gives the Compose project a name and points Doco-CD to the directory with the app's Compose file.

```yaml
name: gitops-demo
working_dir: deployments/docker-01
remove_orphans: false
prune_images: false
```

I left orphan removal and image pruning off while I was getting familiar with what Doco-CD changes on the host.

In the deployment repository, create the following file at `deployments/docker-01/compose.yaml`.

```yaml
services:
  app:
    image: ghcr.io/timothystewart6/doco-cd-demo:v1.0.0
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      DOCKER_HOST_NAME: docker-01
      WELCOME_MESSAGE: Hello World
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"]
      interval: 10s
      timeout: 3s
      start_period: 5s
      retries: 3
```

The repository's deployment files now look like this.

```text
.
├── .doco-cd.yml
└── deployments/
    └── docker-01/
        └── compose.yaml
```

From your local copy of the deployment repository, commit and push the files.

```bash
git add .doco-cd.yml deployments/docker-01/compose.yaml
git commit -m "feat(app): deploy demo application"
git push
```

Then on the Docker host, from the directory containing the controller's Compose file, start Doco-CD and follow its logs.

```bash
docker compose up -d
docker compose logs -f doco-cd
```

I started the controller first in the video and got a deployment error because there was no Compose file at the path I'd configured. Once I pushed the file, the next poll picked it up. If you see the same error, check that the file is on the branch in `poll.yaml` and under the `working_dir` in `.doco-cd.yml`.

Open `http://YOUR_DOCKER_HOST:8080` on your local network. You should see a blue application running version 1.0.0. If the page doesn't load, check the controller logs for a failed image pull and make sure port 8080 is free on the Docker host. You can change the host port on the left side of `"8080:8080"` if another app already uses it.

![Blue demo application on docker-01 displaying version 1.0.0 and Hello World](/assets/img/posts/doco-cd-gitops/demo-v1-0-0.webp){: lqip="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAQH/8QAHRAAAgICAwEAAAAAAAAAAAAAAREAAgMSBAUhYf/EABUBAQEAAAAAAAAAAAAAAAAAAAYH/8QAGxEAAgEFAAAAAAAAAAAAAAAAAAMEAQIRIVH/2gAMAwEAAhEDEQA/AML4/Wi2utMNQAvGz9Mvr1mPUNNeqIlfhx1YroJNZd0//9k=" }
_The blue app is v1.0.0. The Docker host label comes from `DOCKER_HOST_NAME`. The container hostname and start time help me tell when Compose has recreated it._

## Updating the image and changing configuration

To update the application, change the image tag in `deployments/docker-01/compose.yaml` from `v1.0.0` to `v1.1.0`.

```yaml
image: ghcr.io/timothystewart6/doco-cd-demo:v1.1.0
```

Commit the change, push it, and watch the controller logs.

```bash
git add deployments/docker-01/compose.yaml
git commit -m "chore(app): update demo app to v1.1.0"
git push
```

When I refreshed the page in the video, the application was green, the version was 1.1.0, and the hostname and start time had changed.

![Green demo application on docker-01 displaying version 1.1.0 and Hello World](/assets/img/posts/doco-cd-gitops/demo-v1-1-0.webp){: lqip="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAUH/8QAHhAAAQQCAwEAAAAAAAAAAAAAEQABAhIDBQQhQWH/xAAVAQEBAAAAAAAAAAAAAAAAAAAFBv/EABkRAAIDAQAAAAAAAAAAAAAAAAABAgMRMf/aAAwDAQACEQMRAD8AxTi6q1awwxZmHpf66pR1OOrEEdhERk2yDvtnvT//2Q==" }
_The app turns green when it picks up the v1.1.0 image._

I wanted to see what would happen if I changed the app's configuration on its own. Keep the image at `v1.1.0`, change `WELCOME_MESSAGE` in `deployments/docker-01/compose.yaml`, and commit and push the change.

```yaml
environment:
  DOCKER_HOST_NAME: docker-01
  WELCOME_MESSAGE: Hello Universe
```

After I pushed the change, the green app still showed version 1.1.0, and the message changed to Hello Universe. Doco-CD picked up the new configuration, and Compose recreated the container.

{% comment %}
TODO (image): Add demo-config-change.webp from the recording, showing the green application with Hello Universe, version 1.1.0, and its new start time. Caption: Same image version, different configuration.
{% endcomment %}

To put the old configuration back, use `git revert` on the commit that changed it and push the revert. If the app changed any data in volumes or bind mounts, or ran a database migration, those changes stay in place.

## What if we delete the container?

I wanted to see what would happen if I removed the container directly on the host. Doco-CD can respond to Docker events such as a container being removed. To try it, add these [reconciliation settings](https://doco.cd/latest/Deploy-Settings/#reconciliation-settings) to the existing `.doco-cd.yml` deployment.

```yaml
reconciliation:
  enabled: true
  events:
    - destroy
    - kill
    - unhealthy
  restart_timeout: 10s
```

Commit and push the change, then let Doco-CD pick up the updated deployment configuration.

On my test machine, I removed the demo container entirely. To reproduce this, inspect the containers in the demo project and copy the ID of the demo application.

> Only use the removal command on this disposable demo container. It immediately stops and removes the container whose ID you supply.
{: .prompt-danger }

```bash
docker ps --filter label=com.docker.compose.project=gitops-demo
docker rm -f YOUR_DEMO_APP_CONTAINER_ID
```

Follow the controller logs and refresh the app. In my test, Doco-CD brought the stack back within seconds of the removal. The version and message stayed the same, and the container hostname and start time confirmed I was looking at a new container.

![Doco-CD reads desired state from Git, observes Docker Engine, and applies changes](/assets/img/posts/doco-cd-gitops/reconciliation-loop.webp){: lqip="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAMI/8QAGxAAAgMAAwAAAAAAAAAAAAAAAQIAAxEhQXH/xAAVAQEBAAAAAAAAAAAAAAAAAAABAv/EABgRAAIDAAAAAAAAAAAAAAAAAAABAhEx/9oADAMBAAIRAxEAPwDYNddg1wqK40AKSFPsqHtwaE3vkxEZaQ3R/9k=" }
_Docker reports that the container was removed, and Doco-CD redeploys it from the Compose configuration already in Git._

## Managing multiple Docker hosts

I kept Doco-CD on `docker-01`, where it talks to Docker through the local socket. For `docker-02`, I used a [Docker context](https://docs.docker.com/engine/manage-resources/contexts/) that points to the remote Docker daemon over SSH. The second machine only needs Docker and SSH.

### Create an SSH Docker context

On the machine running Doco-CD, use a dedicated controller account and create an SSH key just for its Docker connections. For this non-interactive connection, the key needs to work without a passphrase prompt. Keep the private key readable only by the controller account.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_doco_cd -N ""
```

Authorize the new public key for a dedicated account on the second host. That account needs permission to use the remote Docker daemon. Verify the remote server's SSH host key and record it in the controller account's known_hosts file before automating connections.

In the controller account's `~/.ssh/config`, add an entry to select the key. Replace the example hostname and user with your own values.

```text
Host docker-02.example.lan
    User deploy
    IdentityFile ~/.ssh/id_ed25519_doco_cd
    IdentitiesOnly yes
    StrictHostKeyChecking yes
```

Check that you can connect and run a Docker command remotely, then create a named Docker context.

```bash
ssh deploy@docker-02.example.lan docker ps
docker context create docker-02 --docker host=ssh://deploy@docker-02.example.lan
docker --context docker-02 ps
```

That last command should list the containers on your second host. If the host is empty, you'll just see the column headings.

### Give Doco-CD access to the context

Add these two mounts under the existing volumes for the Doco-CD service in the controller's Compose file.

```yaml
      - ~/.docker:/root/.docker:ro
      - ~/.ssh:/root/.ssh:ro
```

Leave `DOCKER_HOST` unset in the Doco-CD service so that each deployment can select its own context. Recreate the controller with the updated Compose file, then verify that it can reach the remote Docker host over SSH.

```bash
docker compose up -d
docker compose exec -T doco-cd ssh -o BatchMode=yes deploy@docker-02.example.lan docker ps
```

Use a dedicated controller account and directories that contain only the keys and contexts that Doco-CD needs. The tilde paths above assume you're running Compose as that account. If the container can't authenticate, check the key permissions, SSH configuration, and verified host key.

Treat write access to the deployment branch like access to the Docker hosts. A change on that branch can start containers through the [Docker daemon](https://docs.docker.com/engine/security/). Restrict who can push to it, protect the controller, and authorize its SSH key only on the hosts it manages.

### Deploy to the second machine

Add a second YAML document to `.doco-cd.yml`. The three dashes separate the deployments.

```yaml
name: gitops-demo
working_dir: deployments/docker-01
remove_orphans: false
prune_images: false
reconciliation:
  enabled: true
  events: [destroy, kill, unhealthy]
  restart_timeout: 10s
---
name: gitops-demo
context: docker-02
working_dir: deployments/docker-02
remove_orphans: false
prune_images: false
reconciliation:
  enabled: true
  events: [destroy, kill, unhealthy]
  restart_timeout: 10s
```

Create `deployments/docker-02/compose.yaml` using the first application's original Compose file, with the hostname changed to `docker-02` and the image pinned to `v1.0.0`.

Commit both changes and push.

```bash
git add .doco-cd.yml deployments/docker-02/compose.yaml
git commit -m "feat(app): deploy application to docker-02"
git push
```

Visit both hosts on port 8080 from your local network. In the video, I could see the green v1.1.0 app on `docker-01` next to the blue v1.0.0 app on `docker-02`.

{% comment %}
TODO (image): Add demo-two-hosts.webp from the recording, showing both apps side by side with host names, messages, and image versions visible. Caption: Two independent Compose deployments managed by one instance of Doco-CD.
{% endcomment %}

One thing to remember when deploying remotely is that bind-mounted paths refer to the remote Docker host. A file on the controller's filesystem isn't necessarily available there. The [Docker contexts documentation](https://doco.cd/latest/Advanced/Docker-Contexts/) covers the limitations, including remote file-based secrets and configs.

### What happens if Doco-CD goes offline?

Docker keeps running the containers it already has and handles their restart policies. Deployments, reconciliation, and secret refreshes pause until the controller comes back. If the entire controller host goes down, the apps running on that host go down with it.

## Keeping secrets out of Git

I already run [1Password Connect](https://doco.cd/latest/External-Secrets/1Password-Connect/) in my homelab, so I used it for the demo. I put a reference to the 1Password item in Git, and Doco-CD looks up the value when it deploys the app. It also supports [other providers](https://doco.cd/latest/External-Secrets/), including Bitwarden, Vaultwarden, and OpenBao.

### Configure 1Password Connect

This example assumes you already have a running 1Password Connect server. Give its token read access to the vault that contains a disposable test secret.

In the existing Doco-CD container's `environment:` section, add the following settings.

```yaml
      SECRET_PROVIDER: 1password
      SECRET_PROVIDER_CONNECT_HOST: ${SECRET_PROVIDER_CONNECT_HOST}
      SECRET_PROVIDER_CONNECT_TOKEN: ${SECRET_PROVIDER_CONNECT_TOKEN}
```

Set the corresponding values in the local controller `.env` file.

```text
SECRET_PROVIDER_CONNECT_HOST=https://your-connect-server.example.lan
SECRET_PROVIDER_CONNECT_TOKEN=replace-with-your-connect-token
```

Use the actual connection URL for your Connect service. Keep the token out of Git, and recreate the controller with `docker compose up -d` after changing these settings.

### Reference a secret in the deployment

Add an external secret mapping to the existing `docker-02` deployment document in `.doco-cd.yml`. Replace `YourVault`, `YourItem`, and `password` with the vault, item, and field for your test secret.

```yaml
external_secrets:
  DEMO_SECRET: "op://YourVault/YourItem/password"
```

Then add the corresponding environment variable to the remote application's existing `environment:` section.

```yaml
      DEMO_SECRET: "${DEMO_SECRET}"
```

Commit the two deployment files and push. The `op://` reference is in Git, but the secret value stays in 1Password until Doco-CD resolves it for the deployment.

The demo application shows a short SHA-256 fingerprint of the disposable secret. That's how I could see that the value had changed without displaying the value itself.

![Demo application example showing a short SHA-256 fingerprint in its secret fingerprint card](/assets/img/posts/doco-cd-gitops/demo-secret-fingerprint.webp){: lqip="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAQH/8QAHRAAAgEEAwAAAAAAAAAAAAAAAREAAgMFEgQhYf/EABUBAQEAAAAAAAAAAAAAAAAAAAYH/8QAGxEAAgEFAAAAAAAAAAAAAAAAAAMEAQIRIVH/2gAMAwEAAhEDEQA/AML4+OFWutFmkALps+mXjGW0GnESvw46sV0Emsu6f//Z" }
_The demo application can display a short fingerprint when a test secret is configured. This screenshot is from the demo project._

The controller connects to 1Password, so my second Docker host doesn't need its own 1Password client or Connect token.

Environment variables aren't a secure storage mechanism against someone with access to Docker itself, since privileged Docker users can inspect the container configuration. The demo uses a disposable random secret, and I wouldn't expose password fingerprints in an actual application. If your application supports reading a secret from a file, look at the [native Compose secrets examples](https://github.com/timothystewart6/doco-cd/tree/main/examples/secrets/native-compose-secret) and the upstream documentation for the limitations on remote deployments.

### Rotating a secret without changing Git

I changed the test password in 1Password and left Git alone. When I refreshed the app on `docker-02`, it was still on the same version, and it showed a new container hostname, start time, and fingerprint.

{% comment %}
TODO (image): Add demo-secret-rotation.webp with before and after screenshots from the recording, highlighting the changed Started At and Secret Fingerprint fields. Do not include the original secret or credentials.
{% endcomment %}

Compose recreated the container to give it the new environment variable. How soon that happens depends on polling and how often your provider refreshes the value. If you try this with an app you rely on, plan for the container to restart when the secret changes.

## Finding new container versions with Dependabot

I use [Renovate in my homelab](/posts/renovate-bot-kubernetes/) to find new image tags. For this demo I used Dependabot because it's built into GitHub and can read the version tags right out of the Compose file.

Here's a minimal [Dependabot configuration](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference) for the first host's Compose file. Save it as `.github/dependabot.yml` on the default branch. This example also targets that branch for updates.

```yaml
version: 2
updates:
  - package-ecosystem: docker-compose
    directory: /deployments/docker-01
    schedule:
      interval: daily
```

Add the second deployment directory as another updates entry if you want Dependabot to monitor it as well. If Doco-CD watches a different branch, set `target-branch` to that branch. I used a dedicated recording branch for this in the demo.

Dependabot opened two pull requests in the video. I opened one and could see the proposed change to the image tag. Once I merge a PR into the branch Doco-CD watches, it'll deploy on the next poll, just like the tag change I pushed by hand.

{% comment %}
TODO (image): Add dependabot-pull-request.webp from the recording, showing just the image tag change in the pull request. Caption: Dependabot proposes an update, and Doco-CD applies it after it reaches the branch.
{% endcomment %}

## My thoughts on Doco-CD

I love Kubernetes and run three clusters between home and my colo. I run most of my "home prod" apps as Compose stacks on my TrueNAS server. The apps and their ZFS data are on the same box, so there's no network hop to get to the data and only one machine to keep running. ZFS can also serve repeat reads from RAM through its [ARC](https://www.truenas.com/docs/references/zfs-primer/). For what I run at home, this is pretty hard to argue with.

I've considered running Kubernetes on a single node for those apps, but that's RAM I'd rather use for models and agents. I already have a few separate Docker hosts, including the ones I use to serve models with vLLM. That's where I'm going to use Doco-CD first.

TrueNAS deploys apps differently from the Docker hosts I used in the video, so I still need to test Doco-CD with my Compose apps there. Once I get that working, I'll write a follow-up post.

What I like about deploying Compose files from Git is that six months from now, when I forget which port a service uses, I can look at the file and see what I deployed. The file I edit is also the file that documents the app. Git is my UI, and I'd keep Doco-CD headless. I already have a place to make changes, review them, and see when they went in.

I can use CI to build and test images and let Doco-CD handle the deployments. That saves me from writing another deploy script or keeping a runner around just to apply a Compose file. I can also keep using my own Git server, pick a different secret provider, or stick with Renovate.

## Migrating existing Docker Compose stacks

If you've already got a bunch of applications running in Docker, I'd start with one stack. Run `docker compose ls` on its host to find its project name, then put the Compose file into your deployment repository. Use the same project and service names when you move it over, and check the bind mounts, named volumes, environment files, and networks before the first deployment. Relative file paths may resolve differently after you move the file into Git.

Back up any application data, and plan for the containers in that stack to be recreated during the cutover. Doco-CD doesn't need to take over unrelated Compose projects on the host. With explicit deployment configuration, you decide which stacks it manages.

The [Doco-CD migration guide](https://doco.cd/latest/Migrating-from-Docker-Compose/) walks through preserving existing volumes and bringing a stack under Doco-CD. If you want to see it working before moving an app you rely on, the [single-host quickstart](https://github.com/timothystewart6/doco-cd/blob/main/docs/quickstart.md) uses the disposable app from the video.

## References

- [My Doco-CD demo project](https://github.com/timothystewart6/doco-cd)
- [Single-host quickstart](https://github.com/timothystewart6/doco-cd/blob/main/docs/quickstart.md)
- [Multi-host guide](https://github.com/timothystewart6/doco-cd/blob/main/docs/multi-host.md)
- [External secrets examples](https://github.com/timothystewart6/doco-cd/blob/main/docs/external-secrets.md)
- [Doco-CD on GitHub](https://github.com/kimdre/doco-cd)
- [Official Doco-CD documentation](https://doco.cd/)
