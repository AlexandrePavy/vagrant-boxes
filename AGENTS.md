# AGENTS.md

Packer templates for building Vagrant boxes (QEMU/KVM, Ubuntu desktop, autoinstall via `http/user-data` nocloud seed).

## Building

- Requires Packer >= 1.16 and local KVM (`/dev/kvm`); a build takes ~1 hour.
- Per box: `packer init boxes/<name> && packer validate boxes/<name> && packer build boxes/<name>`
- `packer fmt -check -diff boxes/<name>` must pass (enforced in CI).
- Override build VM resources without editing files:
  `PACKER_VAR_cpus=8 PACKER_VAR_memory=8192 packer build boxes/<name>` (defaults 4/4096; CI builds with 4/8192).
- `clean.sh` (the only provisioner) runs inside the build VM only — needs cloud-init and root.

## Updating an ISO

- `iso_url` and `iso_checksum` are hardcoded per box in `main.pkr.hcl`. Verify the checksum against
  `https://releases.ubuntu.com/<release>/SHA256SUMS` (e.g.
  `curl -fsSL https://releases.ubuntu.com/26.04/SHA256SUMS | grep desktop-amd64`).
- A wrong checksum fails only at ISO download time, well into the ~1h build — check it before launching.

## Layout

- `boxes/ubuntu-26.04-desktop/` and `boxes/ubuntu-26.10-desktop/` are near-identical copies (ISO URL/checksum, hostname,
  names differ). Changes to `main.pkr.hcl`, `scripts/`, or `http/` almost always need to be mirrored to both.
- Box output: `boxes/<name>/builds/<name>-amd64-libvirt.box` (gitignored, matches what CI uploads).
- `boxes/<name>/Vagrantfile` exists only to smoke-test the built box locally: `vagrant up` from that directory (needs
  the vagrant-libvirt plugin).

## CI / publishing

- `.github/workflows/packer.yml` runs on push to `main` (or manual dispatch), builds both boxes, and uploads the box +
  metadata JSON to Scaleway S3 (`vagrant-boxes` bucket, fr-par) using secrets. Local builds never publish; publishing
  only happens from CI.
- The box list is duplicated in the workflow `matrix` and the README table — a new box must be added to both or it never
  gets built/published.
- Box name is `AlexandrePavy/<name>`; metadata JSON version is `YYYYMMDD.<run_number>`.
