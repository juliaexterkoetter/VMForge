# VMForge roadmap

🌐 [Português](ROADMAP.md) · **English** · [Español](ROADMAP.es.md)

## Release candidate 0.2.0rc1

Implemented and covered by tests:

- Portuguese-language text CLI and explicit confirmations.
- Full plan and `create --dry-run` mode.
- 7z extraction with a validated manifest, controlled paths and limits.
- 7-Zip and native tar on Windows, including paths with spaces and Unicode.
- Identity isolation in the new copy and blocking by protected UUID.
- Conservative validation of the XML and the VDI header.
- Optional start, NAT/disconnected network, SSH options, folders, updates and snapshot.
- SSH with a verified host key and limited reading of both output streams.
- Windows/Ubuntu CI, Python 3.12/3.14, wheel and isolated installation.

Still needed before declaring the first stable version:

- Real creation of a new VM on Windows, only with explicit authorization.
- Real check of boot, Guest Additions, SSH, password, folders, updates and snapshot.
- Manual accessibility evaluation with NVDA in PowerShell and Git Bash.

## Later evolution

- Resuming interrupted installations with a persistent log of steps.
- Authenticated official checksum of the original image.
- Safe direct import of `.vbox`, currently blocked.
- Memory/CPU limits enforced on the extractor by the operating system.
- More disk formats, guests and providers.
- Real creation on Linux/macOS, not yet validated.
- Lab presets and checks for specific tools.

There is no automatic VM deletion and no destructive recovery.
