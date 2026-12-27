# Central Renovate configuration

This repository runs the existing hourly Renovate bot through `app/`. Its platform settings and credentials remain in the `renovate-config` Secret, supplied by External Secrets. Changes to this repository do not need a new bot or scheduler.

## Haildock website image updates

`haildock-landing.json` is a shared preset for the landing repository. Its `renovate.json` enables it with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>homelab/renovate:haildock-landing"]
}
```

The preset tells the existing bot to read the image in `app/deployment.yaml`. It monitors only `gitea.homelab.irahulgulati.com/homelab/haildock-landing`, accepts published versions named `0.0.<Actions-run-ID>`, and pins the selected image digest. The run ID gives each CI publication an increasing version that Renovate can compare without custom scripts or tag-parsing rules. `0.0.0` is a bootstrap placeholder, not an image to deploy.

When website code passes CI on `master`, CI publishes a versioned image. On its next scheduled run, Renovate proposes a PR to update the image tag and digest. Automatic merging is disabled for this image: a person reviews and merges the PR. Argo CD watches `master/app/` and deploys that reviewed version. The CI workflow excludes image-only changes from publication, so merging the update does not create another image and an endless PR loop.

The preset does not change update settings for other repositories or for the landing site's npm dependencies. No deployment branch or CI Git-write token is needed.

## Before enabling updates

1. Merge the central preset before the landing repository starts extending it, so the bot can resolve the reference.
2. Keep the existing Renovate bot's access to both private Git repositories. The preset lives in `homelab/renovate`; the update target is `homelab/haildock-landing`.
3. Ensure the bot can read packages in the private Gitea registry. Git repository access and registry package access are separate. If a registry host rule is not already configured, add one through the existing Vault-backed bot configuration, scoped to host type `docker` and host `gitea.homelab.irahulgulati.com`, with a read-only package credential. Keep credential values out of Git.
4. Publish the first image and let Renovate open its initial image update PR. Merge it before registering Argo, because the bootstrap `0.0.0` tag intentionally does not exist.

The live legacy cluster and its secret configuration are not required to validate this preset locally. Registry credentials must be verified in the bot's deployment environment before its first authenticated lookup.

## Validation and troubleshooting

Use the config validator from the Renovate version deployed by `app/3-cronjob.yaml`:

```sh
docker run --rm -v "$PWD:/work:ro" --entrypoint renovate-config-validator \
  renovate/renovate:41.135 /work/haildock-landing.json
```

If no update PR appears, check the scheduled Renovate job's logs for preset resolution, the `kubernetes` manager reading `app/deployment.yaml`, and Docker registry authentication. The image rule explicitly disables automatic merging even if the bot normally merges other dependencies.
