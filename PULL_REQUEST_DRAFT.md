# Pull request draft

## Title
Add Spanish localization and capture reliability improvements

## Description
This source proposal carries Alejandro's Windows application customizations onto the official iPhoneMirror `v1.8.5-pre7` source base for maintainer review.

It includes:
- Spanish localization for the main app and Driver Manager.
- Automatic mirroring and camera automation, device health notices, and a virtual-camera “Be right back” frame.
- Capture source ownership and reconnect handling, including audio-stream recovery changes.
- Optional JPEG screenshot export while preserving PNG as the default.
- Related application and native-core source updates.

The patch omits generated DLLs and personal packaging scripts. It is a proposal for review and requires a native build plus device validation in the upstream Windows build environment.

## Validation and limitations
- The WPF application and Driver Manager managed-code builds succeeded.
- The WPF compile check used a temporary placeholder bridge payload; it does not verify package runtime behavior.
- Native MSVC build and iPhone/iPad hardware validation remain outstanding.
- The downloadable installer uses the official pre7 native Core. The local native audio-clock correction remains source-only until successfully rebuilt with MSVC.
