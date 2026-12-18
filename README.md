# Narotan community configs

This public repository contains JSON presets and their catalog only.
Narotan application source code and binaries are maintained separately.

Open Configs → Community in the application, refresh the list, then Download
or Apply a preset. Download saves a local copy. Apply changes your settings.
The supplied starter presets are official examples by narotan2, not submissions
or popularity statistics from other users.

## Submit a preset

1. In Configs → Local save your settings and choose Copy JSON.
2. Fork this repository and add a file under configs/ with a lowercase ID
   (letters, digits and hyphens, at most48 characters).
3. Set its name, your GitHub author name and a short description.
4. Add its metadata and SHA256 to index.json, then open a pull request.
   Maintainers review changes before they appear in the application.

Format: narotan-config, version1. schema.json lists permitted settings.
Files are limited to128KiB. Code, DLLs, offsets, tokens, private data and scripts
are not accepted. The catalog has at most128 entries; IDs are unique.

Existing defaults fill missing settings. Use configs produced by the application
for a complete snapshot. A future unsupported format version is rejected.
Preset names and descriptions are data; configs do not execute code.
