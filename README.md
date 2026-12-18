# Mesh companion downloads

Official Windows companion downloads for Mesh by trycopilot.ai. Apple build 581
has been submitted to App Store review; public availability is pending. A Windows
download is not an Apple App Store installer.

## Windows 581 CUDA R8

Download `Mesh-581-cuda-r8-32b-portable.zip` from this repository's Releases.
The archive is 753,084,153 bytes. Verify SHA-256 before extracting:

```text
a305eb0c818f1f0a1d271a691ed306f7cbfe61a42144b1ca26a451085355c6a1
```

Extract the complete folder. In PowerShell, run `Launch-Mesh-32B.ps1` from that
folder. It starts Mesh with its separate `581-cuda-r8-32b` data profile and uses
NVIDIA GPU0. Existing profiles are not automatically migrated. This package
requires a compatible NVIDIA driver; driver DLLs and model weights are not
included. CUDA and Microsoft runtime dependencies and their notices are bundled.
Choose a supported GGUF model and settings that pass the app's current resource
checks. No app or model starts merely by downloading or extracting the archive.

Ordinary nearby sharing uses one answering device with the complete model.
Advanced distributed rings require a compatible operator-prepared session,
verified assigned worker artifacts, a trusted private network and explicit
consent. The tested dense Qwen2.5-32B deployment uses a fixed Windows/Mac/iPad
assignment; this download does not automatically pool arbitrary devices or
qualify 100B/500B models. No private plan, invitation, user profile, conversation
or model weight is included.

The binary build's source-closure identity is
`898b1f4d10cbe5c1f472770e90fe8f2c4ef0350661196ba54a44709ed128b519`.
The package's `RUNTIME-MANIFEST.json` pins all runtime files. This releases-only
repository contains delivery metadata, not the application's source tree; its
Git tag identifies the delivery documentation commit.

Licenses are in the package's `licenses` directory. See `LICENSE` here for the
repository's license notice. Support and privacy information:
https://mesh-app-support.wellcone16.chatgpt.site/support/

