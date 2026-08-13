# Secure Snow Live Media

`secure_snosi=1` is an explicit, fail-closed Snow-only build mode. It preserves
the generic Dakota variants and replaces only Snow's live ESP chain with
Debian-trusted `shim -> signed GRUB -> Debian-signed kernel`; MokManager is
included and `fbx64.efi` is intentionally absent.

Generic live media retains its existing `enforcing=0` kernel command line and
systemd-boot layout. Secure Snow writes only the GRUB command line, which does
not carry that generic relaxation. Its secure-only GRUB menu selects entry zero
and uses a bounded five-second timeout. Both local `iso-sd-boot` and the Snow CI
publisher use the same secure-only boot-tar member selector: shim, signed GRUB,
and MokManager are exported only when `SECURE_SNOSI=1`.

The mode accepts either reviewed local files placed in the ignored
`live/src/secure-input/` directory or immutable HTTPS release URLs. Both the
Flatpak and Fisherman require independent lowercase SHA-256 values. Local names
must be simple filenames; URLs must be HTTPS and cannot contain a rolling
`latest`, `latest-dev`, or GitHub `/releases/latest/` alias. A missing artifact,
hash, or public runtime tool stops the build.

```bash
just secure_snosi=1 \
  secure_installer_flatpak=bootc-installer-2.7.0.flatpak \
  secure_installer_sha256=<64-hex> \
  secure_fisherman=fisherman-0.2.0 \
  secure_fisherman_sha256=<64-hex> \
  iso-sd-boot snow
```

For production replace the two local-name pairs with exact versioned HTTPS URLs
and their SHA-256 values. The catalog has `secure_install: true`; Fisherman
therefore resolves the selected GHCR tag, Cosign-verifies the immutable digest,
and installs only the digest-pinned reference under the restrictive policy.
Secure media deliberately embeds no offline OCI payload. Installation requires
network access so Fisherman can resolve the selected remote image and pull it
through that policy after Cosign verification; its empty writable container
storage is reserved for this accepted pull.
The secure path does not inject `root-mount-spec=LABEL=root`, `--karg`, or
root/LUKS kernel arguments.

The Snow publisher is intentionally fail-closed until these four repository
secrets name released, immutable artifacts: `SNOW_SECURE_INSTALLER_URL`,
`SNOW_SECURE_INSTALLER_URL_SHA256`, `SNOW_SECURE_FISHERMAN_URL`, and
`SNOW_SECURE_FISHERMAN_URL_SHA256`. URLs must name exact versioned release
objects, not a GitHub `latest` redirect. Empty, mutable, or hash-mismatched
values abort before the ISO is assembled; do not restore the old channel or
gitignored local-Fisherman override to make a release pass.

The GitHub publisher configures and verifies the runner-bundled `runc` before
using Podman. This is a hosted-runner compatibility choice for Podman 5.8.4 on
runner image `20260726`; it does not alter the live environment's runtime or
container-signature policy.

Run `test/snow-secure-boot-smoke.sh output/snow-live.iso` after a fresh secure
build where `OVMF_CODE_4M.secboot.fd` and `OVMF_VARS_4M.ms.fd` are installed.
It validates the ESP signatures, boots under Microsoft-enrolled firmware, and
modifies one byte in GRUB's signed `.text` PE section in place. The harness
requires the modified PE's signature table to remain parseable, then requires
shim to report `Security Violation` or `Security Policy Violation`. The positive
firmware boot and this negative rejection are the enforcement proof; `sbverify
--list` is structural only. Missing ISO, firmware, or host tools is reported as
`BLOCKED` (exit 2); a malformed image or a failed positive/negative proof is a
failure.

Secure bootc installation and installed-system install-and-boot coverage now
belong to [firn](https://github.com/frostyard/firn), including its
[enforced-Secure-Boot E2E](https://github.com/frostyard/firn/blob/main/test/e2e-bootc-secure.sh)
and the lab
[`run-firn-install-tests` matrix](https://github.com/frostyard/lab/blob/main/argo/firn-install-test.yaml).
Dakota's former external installer adapters were retired by
[frostyard/core ADR-0031](https://github.com/frostyard/core/blob/main/docs/adr/0031-retire-dakota-secure-bootc-installer.md);
the live-media enforcement proof above remains Dakota's responsibility.
