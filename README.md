# awx-builder

Build and publish a custom AWX execution environment containing the
`f5networks.f5_modules` collection.

Docker Hub image: `docker.io/poyaskov/awx-f5`

## Build

From this directory, build the image with Podman:

```bash
ansible-builder build --tag docker.io/poyaskov/awx-f5:1.0
```

Check that the F5 collection is included:

```bash
podman run --rm docker.io/poyaskov/awx-f5:1.0 \
  ansible-galaxy collection list f5networks.f5_modules
```

## Publish

Log in to Docker Hub and push the image:

```bash
podman login docker.io
podman push docker.io/poyaskov/awx-f5:1.0
```

## Use in AWX

Add `docker.io/poyaskov/awx-f5:1.0` as an Execution Environment in AWX, then
select it in the job template. Since the repository is public, AWX can pull the
image without Docker Hub credentials.

The build uses CentOS Stream 9 with Python 3.12, then installs Ansible Core,
Runner, and the F5 collection. The Ansible Core range is constrained to versions
supported by the F5 collection. For reproducible builds, pin the base image to
a version or digest instead of `stream9`.
