# safecli

Try unfamiliar CLI tools without installing them on your host. safecli is a launcher for rootless Podman with Fedora-based images that include Node.js, Python, Rust and Go. Your host home directory is not mounted.

Available for Linux on x86_64 and ARM64.

## Getting started

You need Git, rootless Podman with cgroup v2 and user namespaces, and `pasta` (provided by the `passt` package). On Fedora, install the host dependencies with:

```sh
sudo dnf install git podman passt
```

Run the following as your normal user, without `sudo`:

```sh
git clone https://github.com/rhgKc2yp/podman-safecli-fedora.git
cd podman-safecli-fedora
podman pull ghcr.io/rhgkc2yp/podman-safecli-strict:latest
./safecli.sh strict trial
```

This opens a fish shell inside the container. Type `exit` to leave it.
Use the same name (`trial`) to return to the same environment, or supply a different name for a separate one.

Prefer to build the images yourself? See [Building locally](docs/build.md).

You can also run a command directly:

```sh
./safecli.sh strict trial node --version
```

To run an existing local script, copy it into the container first:

```sh
podman cp ./my-script.py safecli-strict-trial:/work/my-script.py
./safecli.sh strict trial python /work/my-script.py
```

## Profiles

| Profile | Use it for | Limits (RAM / PIDs) |
| --- | --- | --- |
| `strict` | Everyday CLI tools; read-only root filesystem | 1.5 GiB / 192 |
| `usb` | Tools requiring one USB, serial or HID device; read-only root filesystem | 1.5 GiB / 192 |
| `nested` | Tools requiring nested user namespaces or Bubblewrap; seccomp disabled | 3 GiB / 384 |

Start with `strict`. All profiles are limited to two CPUs.

For USB access, you need `crun` and permission to access the device on the host.

```sh
podman pull ghcr.io/rhgkc2yp/podman-safecli-usb:latest
USB_DEVICE=/dev/ttyUSB0 ./safecli.sh usb serial
```

For tools that need Bubblewrap:

```sh
podman pull ghcr.io/rhgkc2yp/podman-safecli-nested:latest
./safecli.sh nested sandbox
```

Nested namespaces may be restricted by your host kernel or security policy.

## Installed tools

- Shell and editor: fish **4.10.0** (default shell), Bash, nano
- Node.js 26, npm 11, npx, Corepack (pnpm and Yarn shims)
- Python 3, pip, pipx, uv, virtualenv
- Rust, Cargo, Go
- Git, SSH client, curl, wget, jq, ripgrep, archive utilities
- GCC, G++, make, CMake and common native build dependencies

Packages come from Fedora, except for the signed fish 4.10.0 RPM from the openSUSE Build Service. Node.js 26 packages also use Fedora's updates-testing repository. See the [package list](scripts/install-cli-toolchain.sh).

## Installing tools

Your home directory inside the container is `/work`. It is writable and backed by a dedicated Podman volume. Files, installed tools and shell history are kept between sessions.

Run the following inside a safecli shell, depending on the tool you need:

| Ecosystem | Installation |
| --- | --- |
| npm | `npm install -g <package>` |
| Python CLI | `pipx install <package>` or `uv tool install <package>` |
| Cargo | `cargo install <crate>` |
| Go | `go install example.com/tool@latest` |

For Python projects, use a virtual environment:

```sh
python -m venv /work/venv
source /work/venv/bin/activate.fish
pip install <package>
```

No extra PATH configuration is needed for npm, pipx, uv, Cargo or Go. System directories are read-only in `strict` and `usb`. If a tool needs to execute temporary files, use a directory under `/work` instead of `/tmp`.

## Networking and isolation

Networking uses `pasta` by default, including access to reachable LAN hosts. To create an offline container:

```sh
NETWORK=none ./safecli.sh strict offline
```

Keep using `NETWORK=none` when reopening that container. `NETWORK=slirp4netns` is also supported if installed. Network and device settings are fixed at creation; use a different name to change them.

The launcher drops all Linux capabilities, disables privilege escalation and does not share the host home directory, SSH agent, display or Podman socket. Tools can still access everything in their own `/work`, and USB and nested profiles relax isolation. Do not keep secrets there or treat a container as a substitute for a VM when running high-risk code. These restrictions are applied by the launcher, not by a plain `podman run`.

## Updating and removing containers

Pulling a new image does not update an existing container. Recreate it to use the new image:

```sh
podman stop safecli-strict-trial
podman rm safecli-strict-trial
podman pull ghcr.io/rhgkc2yp/podman-safecli-strict:latest
./safecli.sh strict trial
```

Removing the container leaves its `/work` volume intact. Recreate Python virtual environments if the interpreter's major or minor version changes.

To permanently delete its files as well:

```sh
podman volume rm safecli-vol-strict-trial
```

Containers stay running after you exit the shell. Use `podman stop` when you no longer need one.

## Troubleshooting

- **Image not available:** Pull the image for the selected profile first, or [build it locally](docs/build.md). The launcher does not pull automatically.
- **Permission denied in `/work`:** Remove the container (not the volume) and recreate it. If that fails, check volume permissions and host SELinux denials.
- **USB device not accessible:** Check the device path, host permissions and SELinux policy. Only USB, serial and HID character devices are supported.
- **Build or install killed:** Large builds may exceed the profile's memory or process limits.

Run `./safecli.sh` without arguments for the command syntax and image selection options.

## License

[MIT](LICENSE) for project code and documentation. Bundled software retains its upstream licenses; see [third-party notices](THIRD_PARTY_NOTICES.md).

See [SECURITY.md](SECURITY.md) for image updates, verification and vulnerability reporting.
