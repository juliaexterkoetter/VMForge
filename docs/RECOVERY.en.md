# Recovery and controlled cleanup

🌐 [Português](RECOVERY.md) · **English** · [Español](RECOVERY.es.md)

`vmforge recover` accepts a previously extracted image and requires the expected UUIDs
for the VM and the disk. Recovery does not extract again and does not change the
original 7z image. It confirms identities, paths, and name, port and disk conflicts
before registration. The command cannot be repeated after registration.

`vmforge purge-test` deletes only a registered, powered-off, unprotected VM,
requiring the UUID to match the registered .vbox path and the phrase
`EXCLUIR <UUID>` to be typed. It uses `VBoxManage unregistervm <UUID> --delete`.
Leftover files require manual review. Never run it on original images or
protected VMs. The commands must run on Windows Python,
even when started from WSL.
