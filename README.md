<p align="center">
  <img src="https://study-studiocode.rf.gd/logo.png" alt="Study Studio Code logo" width="160">
</p>

<h1 align="center">Study Studio Code</h1>

<p align="center"><strong>by Belal</strong></p>

<p align="center">
  The full Code-OSS editor, running locally on your Android phone or tablet.
</p>

<p align="center">
  <a href="https://study-studiocode.rf.gd/"><strong>Website</strong></a> ·
  <a href="https://github.com/BelaI1/study-studio-code/releases/latest"><strong>Latest release</strong></a> ·
  <a href="https://github.com/BelaI1/study-studio-code/releases/download/v1.4.1/StudyStudioCode-v1.4.1.apk"><strong>Download the APK (v1.4.1, about 283 MB)</strong></a>
</p>

Study Studio Code turns an Android phone or school tablet into a real coding
environment. The editor runs entirely on the device, offline, with no cloud
session and no computer required. It is made for students who do not have a
laptop yet and want to start programming from the device they already own.

## Screenshots

<p align="center">
  <img src="https://study-studiocode.rf.gd/shot-welcome.jpg" alt="Welcome screen" width="240">
  <img src="https://study-studiocode.rf.gd/shot-editor-v2.jpg" alt="Editing and running Python" width="240">
  <img src="https://study-studiocode.rf.gd/shot-extensions-v2.jpg" alt="Extensions from Open VSX" width="240">
</p>

## Features

- **Real Code-OSS, locally** — the open-source editor core runs on the phone
  itself. Your files stay on your device and everything works offline.
- **Java 25 built in** — the JDK 25 and the Java extension ship inside the app
  and set themselves up automatically on first launch. Download, open, and run
  `.java` files with no extra download and no install steps.
- **Python, Node, Git, and a real terminal** — run the current file with one
  tap, use the integrated terminal with an extra key row for coding keys, and
  clone, commit, pull, and push.
- **Extensions from Open VSX** — install language support, themes, and tools
  from the open registry.
- **Mobile or Original layout** — Mobile mode is tuned for touch and small
  screens, portrait or landscape. Prefer the classic desktop layout? Switch
  it back in Settings.
- **Tiny signed in-app updates** — most updates arrive inside the app as small
  signed patches from this repository (see [`updates/`](updates/)), with
  signature and hash verification, backup, and rollback.
- **Optional Android notifications** — announcements can arrive as real
  Android notifications if you allow them. They are checked periodically, not
  instant push.
- **Your code stays yours** — export a workspace ZIP, back up settings and
  extensions, and connect over SSH when you need a bigger machine.

## Requirements

- Android 10 or newer
- arm64 device (most modern phones and tablets)
- About 283 MB download; roughly 0.9–1 GB total after first launch, plus your
  projects. Having about 1.5 GB free before installing is recommended.

## Install

1. Download the APK from the
   [latest release](https://github.com/BelaI1/study-studio-code/releases/latest)
   or from the [website](https://study-studiocode.rf.gd/).
2. If Android asks, allow installs from your browser once, then open the
   downloaded file.
3. Tap **Install**, then open Study Studio Code. First launch sets everything
   up automatically — including Java 25 — with a progress bar.
4. Open a file and press **Run**. That is it.

Updating an existing install: install the new APK over the old one without
uninstalling, and your projects, settings, extensions, and downloaded
toolchains are preserved.

## Updates

Small fixes and improvements ship as signed in-app patches, verified before
they are applied. The update channel lives in the [`updates/`](updates/)
folder of this repository: the app checks the signed manifest there first,
verifies its Ed25519 signature, then verifies each patch's SHA-256 before
installing anything. A full APK is only needed for changes that cannot arrive
as a patch, such as a brand-new Android permission.

## Verify your download

- APK SHA-256 (`StudyStudioCode-v1.4.1.apk`):
  `ca8cadebdcfd52866cc3a06fafab37b1c14f8bbe75bcc5113e8cdd5eb6bcc523`
- Signing certificate SHA-256:
  `e2aaee06ee0ce9d0298c10fc4459f0834c5879047ae5c07116459034fa2e9e96`

## Honest notes

Study Studio Code is built on **Code-OSS**, the open-source core that Visual
Studio Code is based on. It is **not** Microsoft's official Visual Studio
Code, and it is not affiliated with Microsoft. Extensions come from
[Open VSX](https://open-vsx.org/), the open registry, because Microsoft's
Marketplace is reserved for its official builds — so some proprietary
Microsoft extensions are not available, and open alternatives usually are.

## Acknowledgements

Study Studio Code is built on the open-source Code-OSS editor and an
open-source Android host project released under the MIT license. The original
license texts and notices are preserved inside the app. All product names and
trademarks belong to their respective owners.

---

Made by **Belal** for students learning to code on the device they have.
