# Jarvis Remote Desktop — signed updates

This repository contains only the signed update manifest
(`update.json`) and the release file
(`START-HERE-remote-desktop.bat`) for Jarvis Remote Desktop.

The host verifies an Ed25519 signature over the version, file
SHA-256, and release notes before offering any update, and the
owner must click to install. Public repo: anyone can view/download;
only the owner can push.
