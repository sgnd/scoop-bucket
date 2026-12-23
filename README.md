# sgnd/scoop-bucket

Scoop manifests for the open command-line tools of sgnd, for Windows.

## How a manifest is made

Each manifest installs the signed release archive of its tool, for 64-bit Intel and ARM. The release workflow of the tool writes the manifest on every tag that is its highest version: it reads the SHA-256 of each archive from the `checksums.txt` it has just signed for that release, checks the manifest, and pushes it here with a deploy key that can write to this repository only. Nobody edits a manifest by hand.

## License

The manifests in this repository are under the BSD 2-Clause license ([LICENSE](LICENSE)). Each tool has its own license, named in its manifest.
