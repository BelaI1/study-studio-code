# Study Studio Code in-app updates

This folder is the primary update channel for Study Studio Code. The app
checks `manifest.json` here first (via raw.githubusercontent.com), verifies
its Ed25519 signature (`manifest.json.sig`) with the public key embedded in
the app, then downloads each patch and verifies its SHA-256 against the
signed manifest before applying anything. If GitHub is unreachable, the app
falls back to the owner's server, which mirrors the same signed files.

Patches are stored as base64 text (`patch-<from>-to-<to>.zip.b64`) so they
can be published through the GitHub API; the app decodes them and checks the
hash of the decoded zip. The fallback server keeps plain `.zip` copies.

These files are public by design: they are the same patches every installed
copy of the app downloads. Security comes from the signature and hashes, not
from hiding the files. No private keys, passwords, or admin data are stored
in this repository.

## Publishing a new patch

1. Add the new `patch-<from>-to-<to>.zip.b64` file first.
2. Update `manifest.json` and `manifest.json.sig` together in one commit.
3. Mirror the same manifest, signature, and plain zip to the fallback server.
