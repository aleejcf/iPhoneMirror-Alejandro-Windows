# iPhoneMirror Alejandro Windows customization proposal

This repository hosts Alejandro's proposed Windows application changes for upstream review. It is a source patch against the official iPhoneMirror `v1.8.5-pre7` base. It is not an official release or a fork intended to replace the upstream project.

## Review files

- `iPhoneMirror-Alejandro-pre7.patch` — source-only patch, without generated binaries or personal installer scripts.
- `PULL_REQUEST_DRAFT.md` — proposed title, summary, and validation limits.
- `SHA256SUMS.txt` — integrity hash for the patch.

The complete Git bundle is available separately in the local delivery folder because it exceeds GitHub's normal per-file repository upload limit. Ask Alejandro for `iPhoneMirror-Alejandro-pre7.bundle` if full commit history is needed.

## Main proposed changes

Spanish localization for the main app and driver manager, device/capture recovery improvements, automatic mirroring and camera behaviors, a return frame for virtual camera, and optional JPEG screenshot export while retaining PNG as the default. The patch contains the full source diff for upstream review.

## Build and validation status

The managed WPF application and Driver Manager compile checks succeeded. The installer delivered to Alejandro packages the customized managed interface with the official pre7 native Core. Alejandro's additional native audio-clock fix remains source-only until rebuilt with MSVC; neither this patch nor the installer claims that fix is present in the distributed native DLL. Hardware validation remains needed.

Upstream project: https://github.com/RayrenSX/iPhoneMirror
License: GPL-3.0-only, subject to upstream and third-party notices.
