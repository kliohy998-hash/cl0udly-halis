# Halis — fork of cl0udly-mobile (GPL-3.0)

This fork turns the real mistqkw/cl0udly-mobile project into **Halis** for Play.
Everything visible is Halis: app name, launcher/icon set, share labels
("Ask Halis"), the halis://connect deep link, in-app texts, persona name,
update/bug-report links (kliohy998-hash/cl0udly-halis) and the mascot tab.

- Upstream pin built: cc09ff9b12696bc359d64afa24755118ec13aa5c ("v0.0.4 beta-6", 2026-12-24)
- License: GNU GPL-3.0 preserved byte-for-byte (LICENSE, NOTICE.md untouched).
  Upstream credits kept. "OpenCode" stays named as its own project (MIT);
  Halis remains an unofficial client for it, exactly as upstream declares.
- applicationId: app.halis.cl0udly (debug adds .debug) — installs as its own app.
- Icon: orbital Halis art (A2177813) as adaptive foreground + legacy mipmaps +
  mono/stat ring icons; in-app cloud previews point at the same art.
- Kept internal on purpose (not visible; renaming would break code/contracts):
  Kotlin namespace/package app.ocmobile, Theme.OpenCode, identifiers such as
  IconLookCloud aliases, and the repository name kliohy998-hash/cl0udly-halis.
- minSdk 26, targetSdk 28 kept on purpose: proot must exec binaries from app
  data, which Android 29+ forbids (same reason as Termux/upstream).
- No provider key, account or credit is embedded. Provider/model/key are only
  configured on the device by an adult. First launch downloads Ubuntu Base
  and OpenCode, so internet and free space are needed.
- Updates check this fork's releases; no release is published yet, so the
  checker will simply report up to date until an adult publishes one.

Build (JDK 21): ./gradlew :app:assembleDebug
