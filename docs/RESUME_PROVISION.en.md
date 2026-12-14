# Resuming provisioning

🌐 [Português](RESUME_PROVISION.md) · **English** · [Español](RESUME_PROVISION.es.md)

The `python -B -m vmforge resume-provision` command resumes only the SSH step
on a test VM that is already registered, without extracting or registering a second VM.

Requirements: VM running, name prefixed with `VMForge-`, machine and VDI UUIDs
matching the arguments, `.vbox` file identical to the one configured in
VirtualBox, folder without links, and a local NAT rule set for the expected port.

Run it with `--dry-run` first. The real run depends on the default credentials
of a Kali image that has **not yet been provisioned**. If the initial password has
already been changed, the operation fails conservatively. Do not repeat it after
a step fails without checking the state. The new password is requested through `getpass`
in the native Windows console; never pass it as an argument.

The command creates the `VMForge-Inicial` snapshot only after authenticating with
the new password over SSH and shutting the VM down normally. It does not force the shutdown.

## Diagnostic privacy

Do not save the full `VBoxManage showvminfo` output in public reports: description
fields may include default credentials. Prefer strictly necessary fields
(`UUID`, `VMState`, `CfgFile`, `nic1`, `Forwarding`, etc.).
Do not write passwords or private keys to logs, commits, issues or PRs.
Before sharing reports, review them and hide personal data.
