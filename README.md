# Renovate

This repository contains the deployment and shared configuration for the homelab Renovate bot. The bot runs hourly using the CronJob in `app/`. External Secrets supplies its platform settings and credentials through the `renovate-config` Secret.

## Haildock website releases

The shared configuration in `haildock-landing.json` lets the bot propose website releases in the [Haildock Landing repository](https://gitea.homelab.irahulgulati.com/homelab/haildock-landing).

```text
Press Publish; CI calculates the next version
              ↓
Renovate opens an image-update PR
              ↓
You review and merge the PR
              ↓
Argo CD deploys the selected image
```

Renovate reads the image from `app/deployment.yaml` in the landing repository. It checks the Gitea registry for newer semantic versions, such as `1.0.1` or `1.1.0`, and opens a PR updating the image version and digest. The digest identifies the exact image contents Kubernetes will run.

These PRs require manual merging. Once an update is merged, Argo CD picks it up from `master/app/`. Publishing an image alone leaves the deployed version unchanged. To publish, open Haildock Landing’s Actions page, select Publish, choose Run workflow on master, and leave bump set to auto. The workflow calculates the next semantic version using the same Git-tag and Conventional Commit rules as Haildock. Merging an image-update PR does not publish another release.

## Enable the shared configuration

Merge `haildock-landing.json` into this repository's `master` branch, then add this reference to the landing repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>homelab/renovate:haildock-landing"]
}
```

The existing bot must be able to read both Git repositories and the private image package at `gitea.homelab.irahulgulati.com/homelab/haildock-landing`. Configure registry access through the existing Vault-backed bot configuration. If a host rule is needed, scope it to host type `docker` and host `gitea.homelab.irahulgulati.com`, using a package-read credential.

For the first deployment, publish an image and merge Renovate's image-update PR before registering the Argo Application. The initial `0.0.0` value in the Deployment is a placeholder and cannot run.

## Check the configuration

Use the Renovate version configured in `app/3-cronjob.yaml`. The current validation command is:

```sh
docker run --rm -v "$PWD:/work:ro" --entrypoint renovate-config-validator \
  renovate/renovate:41.135 /work/haildock-landing.json
```

If an expected image-update PR does not appear, check the scheduled bot's logs for the shared configuration loading, detection of `app/deployment.yaml`, and access to the private registry.
