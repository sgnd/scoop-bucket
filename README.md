# sgnd/scoop-bucket

Scoop manifests for the open command-line tools of sgnd, for Windows.

```powershell
scoop bucket add sgnd https://github.com/sgnd/scoop-bucket
scoop install sgnd/kongkow
```

| Manifest | Tool |
|---|---|
| `kongkow` | Command-line tool that posts to Telegram, Mastodon, Bluesky and a folder ([sgnd/kongkow](https://github.com/sgnd/kongkow)) |
| `toolips` | Command-line tool for PDF, image, QR code and TLS work on your own computer ([sgnd/toolips](https://github.com/sgnd/toolips)) |
| `trady` | Turn long recordings into short captioned clips on your own machine ([sgnd/trady](https://github.com/sgnd/trady)) |

## How a manifest is made

Each manifest installs the release archive of its tool, for 64-bit Intel and ARM. The release workflow of the tool writes the manifest on every tag that is its highest version: it reads the SHA-256 of each archive from the `checksums.txt` of that release (the `##` line of a manifest says whether that file was signed), checks the manifest, and pushes it here with a deploy key that can write to this repository only. Nobody edits a manifest by hand.

The check of this repository runs on every pull request and every push to `main`: each manifest is valid JSON with only the keys the check allows, so it runs no install script and pulls in no other manifest, names only release archives of its own tool at its own version with a SHA-256 for each, and installs with Scoop on Windows and runs. It also checks that the table above names every manifest in `bucket/` and no other.

Updates come with `scoop update` (which fetches this bucket), then `scoop update <tool>`, for example `scoop update kongkow`. A tool installed through Scoop is updated through Scoop.

## License

The manifests in this repository are under the BSD 2-Clause license ([LICENSE](LICENSE)). Each tool has its own license, named in its manifest.
