# Dinero snapshot store

This repository holds the chain snapshot files that Dinero package builds
bundle. It contains no code. The files are attached to the single release
named [`store`](https://github.com/DineroLabs/dinero-snapshots/releases/tag/store).

Builds of [dinero-v8](https://github.com/DineroLabs/dinero-v8) download every
snapshot from here and nowhere else. The list of snapshots, with the exact
length and SHA-256 of each one, is in dinero-v8:
`packaging/snapshot/desktop-inputs-candidate.json`. A build refuses any file
that differs from that list, and a full-v6 snapshot must also carry a valid
publisher signature. This repository is therefore only a place to download
from; it is not what makes a snapshot trusted.

## Rules

- Files are added, never replaced and never removed. A published Dinero
  release must stay rebuildable from its own list.
- A snapshot is uploaded here before the build that uses it starts.
- File names are the names a Dinero release uses:
  - full v6: `<name>.dat`, `<name>.dat.manifest.json`,
    `<name>.dat.publisher.manifest.json`, `<name>.dat.publisher.manifest.sig`
  - older bases: `<name>.dat` and its manifest

## If you are looking for the wallet

Download Dinero from the
[latest dinero-v8 release](https://github.com/DineroLabs/dinero-v8/releases/latest).
The packages there already contain these snapshots.
