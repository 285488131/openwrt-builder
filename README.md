# OpenWrt Builder

This repository contains a manually triggered GitHub Actions workflow that uses the upstream OpenWrt ImageBuilder to assemble OpenWrt images for generic x86-64 systems. The current workflow targets OpenWrt 24.10.5 and includes OpenClash from its upstream releases. This is an independent build workflow, not an official OpenWrt release.

## Run a build

1. Open the [Actions tab](https://github.com/285488131/openwrt-builder/actions) and select **build-openwrt-x86_64**.
2. Select **Run workflow** on the default branch. GitHub Actions must be enabled for the repository.
3. After a successful run, download `openwrt-x86-64-24.10.5` from the run’s **Artifacts** section. Review the target and image type before using an artifact.

## Troubleshooting

- Open the failed step in the Actions run first. If the `build-log` artifact is present, inspect it for ImageBuilder errors.
- A failed manifest check means the assembled image did not pass the workflow’s package check. Do not treat that run as a release.
- When updating OpenWrt or OpenClash, check package compatibility and run the workflow before treating the new combination as verified.

## Upstream projects

- [OpenWrt ImageBuilder](https://openwrt.org/docs/guide-user/additional-software/imagebuilder)
- [OpenClash](https://github.com/vernesong/OpenClash)

Downloaded components and packages keep their respective upstream licenses.
