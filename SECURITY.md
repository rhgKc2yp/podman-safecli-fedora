# Security

## Isolation

safecli reduces the access CLI tools have to your host. It is not a VM or a guarantee against container escapes.

- Use the `strict` profile unless you need USB or nested namespace support.
- Networking is on by default and can reach your LAN. Create a container with `NETWORK=none` if it does not need network access.
- Keep credentials and sensitive files out of `/work`. Use a separate named container for unrelated tools.
- Keep the host kernel and Podman up to date.

## Image updates

Images are rebuilt on pushes to main and roughly every three days. Builds check for pending Fedora security updates; Trivy scans both architectures and blocks promotion on fixable HIGH or CRITICAL findings or scan errors. Trivy does not cover Fedora OS RPM advisories, and Fedora's advisory check does not cover the OBS fish RPM. Unfixed or undetected vulnerabilities may remain.

If a build fails, the previous published image remains available. Check [Actions](https://github.com/rhgKc2yp/podman-safecli-fedora/actions) for build status. Pull the updated image and recreate your container to use it.

Old registry versions, including version tags and pinned digests, may be deleted after seven days. The cleanup retains the image tagged `latest`.

## Verifying images

Published images are keyless-signed with Cosign and have GitHub build provenance. Use the digest listed in the successful publishing workflow's summary, not a mutable tag.

```sh
IMAGE='ghcr.io/rhgkc2yp/podman-safecli-strict@sha256:<digest>'
cosign verify "$IMAGE" \
  --certificate-identity 'https://github.com/rhgKc2yp/podman-safecli-fedora/.github/workflows/publish-ghcr.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
gh attestation verify "oci://$IMAGE" -R rhgKc2yp/podman-safecli-fedora
```

Replace `<digest>` with the actual SHA-256 digest. For a version-tagged build, use the corresponding `@refs/tags/vX.Y.Z` workflow identity instead.

Per-architecture SPDX SBOMs and Trivy reports are available in the publishing workflow's artifacts for 30 days. The full SBOM files are attested separately; a custom digest attestation ties their SHA-256 hashes to the image digest.

## Reporting vulnerabilities

Use [private vulnerability reporting](https://github.com/rhgKc2yp/podman-safecli-fedora/security/advisories/new) if enabled, or contact the maintainer privately. Include the affected profile, image digest and steps to reproduce.
