# Bine for macOS

Downloads and update feed for **Bine**, a native macOS app that combines a traffic-inspecting
proxy with an API client.

## Download

Get the latest DMG from **[Releases › Latest](https://github.com/nntam1407/bine-releases/releases/latest)**.
Open it and drag Bine to Applications. Every build is signed with a Developer ID certificate and
notarized by Apple. Bine needs macOS 15.6 or later.

Installed copies update themselves (Bine › Check for Updates…).

## About this repository

This repository only hosts release files; the source code lives elsewhere. Each version is a
GitHub Release tagged `v<version>` with:

- `Bine-<version>.dmg`, the installer
- `*.delta` files, smaller Sparkle updates from earlier versions
- `appcast.xml`, the Sparkle update feed. The app reads it from
  `https://github.com/nntam1407/bine-releases/releases/latest/download/appcast.xml`

Releases are published by the release script in the Bine source repository. Do not rename this
repository or remove `appcast.xml` from the latest release: installed copies check that URL for
updates.
