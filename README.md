# Mesh for Linux

Run a language model on your CPU or chat with a private Mesh host.
The `mesh-app` package includes `mesh-cli`, `mesh-host` and `mesh-ring-worker`.
Installation starts no services and downloads no models.

## Install with APT

Use this signed repository on **Debian 12 or 13** or **Ubuntu 22.04, 24.04 or 26.04**
on x86-64 (`amd64`) or ARM64 (`arm64`). Minimal systems need
`ca-certificates` for HTTPS. Run these commands once from a regular account
with `sudo` access.

```sh
(
  set -e
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/mesh-app.sources"; rmdir "$tmp"' EXIT
  /usr/lib/apt/apt-helper download-file \
    https://raw.githubusercontent.com/trycopilotai/mesh-releases/apt/mesh-app.sources \
    "$tmp/mesh-app.sources" \
    SHA256:5d7e09aa7f716a4f45655f53463dbbdb0ddd2615456f95e531663c442f1d56e2
  sudo install -m 0644 "$tmp/mesh-app.sources" /etc/apt/sources.list.d/mesh-app.sources
  sudo apt-get update
  sudo apt-get install mesh-app
  mesh-cli --version
)
```

The download helper checks the SHA-256 of [mesh-app.sources](https://raw.githubusercontent.com/trycopilotai/mesh-releases/apt/mesh-app.sources)
before installation. The file scopes the [archive key](mesh-archive-keyring.asc)
to this repository. Its fingerprint is
`1310 9E32 D284 44A5 4DE6 34D7 2E02 4FB9 B09A AAA2`.

## Try a chat

Run `mesh-cli --list-models` to see the catalog. For a first local reply,
download the smaller model (about 1.1 GB) and wait for Mesh to verify it.
Run both commands as your regular user.

```sh
mesh-cli --get-model --model-id qwen2.5-1.5b-instruct-q4_k_m
mesh-cli --model-id qwen2.5-1.5b-instruct-q4_k_m --backend cpu --prompt 'Hello'
```

Omit `--prompt 'Hello'` to chat interactively. Type `/quit` to exit.
If you already have a compatible model, run `mesh-cli --model /path/to/model.gguf`.

To join a host without downloading a model, save its private invitation
to a file, run `chmod 600 invitation.txt` and then run
`mesh-cli --join-file invitation.txt`. Keep invitations private and use
trusted networks. See `man mesh-cli`, `man mesh-host` and `man mesh-ring-worker`
for more options.

## Update or uninstall

Once subscribed, update Mesh with

```sh
sudo apt-get update && sudo apt-get install --only-upgrade mesh-app
```

To uninstall Mesh and remove this channel, run

```sh
sudo apt-get remove mesh-app
sudo rm /etc/apt/sources.list.d/mesh-app.sources
```

Your conversations and downloaded models remain in your account. The
default data directory is `$XDG_DATA_HOME/mesh` or `~/.local/share/mesh`.

## Release files

APT verifies the [signed index](dists/stable/InRelease) and the package
hashes. For a manual download, check the SHA-256 before installing the
file with `sudo apt-get install "./mesh-app_1.0.0.582-2_$(dpkg --print-architecture).deb"`.

| Package | SHA-256 |
| --- | --- |
| [1.0.0.582-2 · amd64](https://raw.githubusercontent.com/trycopilotai/mesh-releases/apt/pool/main/m/mesh-app/mesh-app_1.0.0.582-2_amd64.deb) | `50a27bc7e8ddba2749bc0f88f8a94524966d547c98caec41559fe7b8f29ad8d2` |
| [1.0.0.582-2 · arm64](https://raw.githubusercontent.com/trycopilotai/mesh-releases/apt/pool/main/m/mesh-app/mesh-app_1.0.0.582-2_arm64.deb) | `2852559721c06e22a7b250b3f5347375eef7fc638e6ff7fd10659f3d3ad7cac0` |

See the [component notices](LICENSE) for bundled software. Model downloads
are subject to the terms of their publishers. Testing covered native
amd64 and emulated ARM64.
