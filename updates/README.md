# Study Studio Code in-app updates

This folder is the primary update channel for Study Studio Code. The app
checks `manifest.json` here first (via raw.githubusercontent.com), verifies
its Ed25519 signature (`manifest.json.sig`) with the public key embedded in
the app, then downloads each patch and verifies its SHA-256 against the
signed manifest before applying anything.

Patches are stored as base64 text (`patch-<from>-to-<to>.zip.b64`) so they
can be published through the GitHub API; the app decodes them and checks the
hash of the decoded zip. The owner's server keeps plain `.zip` copies as a
fallback source.

To publish a new patch: add the new `.zip.b64` file first, then update
`manifest.json` and `manifest.json.sig` together in one commit, and mirror
the same manifest, signature and plain zip to the fallback server.
