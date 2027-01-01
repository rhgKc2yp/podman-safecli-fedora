# Building locally

You can build the images yourself instead of pulling them from GHCR. Use a Linux host with the requirements listed in the [README](../README.md#getting-started). Build as your normal user, with rootless Podman. The build downloads Fedora packages and the fish RPM, so internet access is required.

## Build and run

Clone the repository if you have not done so already:

```sh
git clone https://github.com/rhgKc2yp/podman-safecli-fedora.git
cd podman-safecli-fedora
```

Build and launch the `strict` profile:

```sh
podman build --pull=always --no-cache -f Containerfile.strict -t localhost/safecli-strict:latest .
IMAGE_PREFIX=localhost/safecli ./safecli.sh strict local-trial
```

The launcher opens fish. Type `exit` to leave the shell.

If you need another profile, build only the one you need:

```sh
podman build --pull=always --no-cache -f Containerfile.usb -t localhost/safecli-usb:latest .
podman build --pull=always --no-cache -f Containerfile.nested -t localhost/safecli-nested:latest .
```

```sh
USB_DEVICE=/dev/ttyUSB0 IMAGE_PREFIX=localhost/safecli ./safecli.sh usb local-serial
IMAGE_PREFIX=localhost/safecli ./safecli.sh nested local-sandbox
```

Use a device path that exists on your host. See the [profile requirements](../README.md#profiles).

`IMAGE_PREFIX=localhost/safecli` selects your local build even if the published image is also installed. The launcher otherwise prefers the downloaded GHCR image. Use a new container name if you already have a container using a different image.

## Rebuild and update

Re-run the build command to fetch updated packages. Remove the old container and recreate it with the rebuilt image:

```sh
podman stop safecli-strict-local-trial
podman rm safecli-strict-local-trial
IMAGE_PREFIX=localhost/safecli ./safecli.sh strict local-trial
```

The named `/work` volume is preserved.

Locally built images are not the signed GHCR releases. See [SECURITY.md](../SECURITY.md) for the published image checks.
