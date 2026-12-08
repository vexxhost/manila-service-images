# manila-service-images

This repository builds and publishes Manila generic-driver service images.

The build is intentionally small: it consumes the upstream
[`openstack/manila-image-elements`](https://github.com/openstack/manila-image-elements)
Diskimage Builder elements and preserves the Manila build command that
previously lived in Atmosphere:

```shell
disk-image-create -o manila-service-image.qcow2 \
  vm manila-ubuntu-minimal dhcp-all-interfaces manila-ssh manila-sshd ubuntu-nfs ubuntu-cifs
```

The upstream elements ref and commit are pinned in [`versions.env`](versions.env)
so Renovate can open a normal pull request when upstream `master` moves. A small
local [`manila-sshd`](elements/manila-sshd) element configures `sshd` for
keypair-only authentication, matching the Nova metadata key injection provided
by `manila-ssh`.

## Releases

Every push to `main` builds `manila-service-image.qcow2`, deploys a DevStack
cloud with Manila's generic driver, uploads the image as the Manila service
image, and runs one Manila Tempest scenario test that boots client VMs, mounts
the NFS share, writes data, and reads it back:

```text
manila_tempest_tests.tests.scenario.test_share_basic_ops.TestShareBasicOpsNFS.test_read_write_two_vms
```

If the smoke test passes, the workflow publishes the image as a GitHub release
asset. Release assets include both `.qcow2` and gzip-compressed raw images
(`.raw.gz`). To use the raw image, decompress it first:

```shell
gunzip -c manila-service-image.raw.gz > manila-service-image.raw
```

Atmosphere can later consume the image without coupling it to the Atmosphere
version by using:

```text
https://github.com/vexxhost/manila-service-images/releases/latest/download/manila-service-image.qcow2
```

The raw asset is available at:

```text
https://github.com/vexxhost/manila-service-images/releases/latest/download/manila-service-image.raw.gz
```

## Building Locally

This project uses `uv` to install Python dependencies. On NixOS, enter a shell
with the required host tools first:

```shell
nix-shell -p uv git qemu-utils debootstrap
uv sync
uv run ./hack/build-image.sh
```

The output is `manila-service-image.qcow2` by default. You can override the
output path, image formats, or upstream source metadata with environment
variables:

```shell
MANILA_IMAGE_OUTPUT=out/manila-service-image.qcow2 \
MANILA_IMAGE_FORMATS=qcow2,raw \
MANILA_IMAGE_ELEMENTS_REF=master \
MANILA_IMAGE_ELEMENTS_COMMIT=4d63d866664ab9e45b8f08a4ff4040f9aa064c00 \
uv run ./hack/build-image.sh
```
