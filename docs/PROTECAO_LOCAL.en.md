# Local protection of virtual machines

🌐 [Português](PROTECAO_LOCAL.md) · **English** · [Español](PROTECAO_LOCAL.es.md)

VMForge uses a local configuration to identify protected virtual machines and reserved ports.

Each lab's personal information is not part of the public source code.

## Location

Windows:

C:\Users\YOUR_USER\.vmforge\config.json

Linux:

~/.vmforge/config.json

You can also set the path with the VMFORGE_PROTECTION_CONFIG environment variable.

## Configuration example

~~~json
{
  "protected_vms": [
    {
      "name": "Laboratorio-Principal",
      "uuid": "11111111-2222-4333-8444-555555555555"
    }
  ],
  "reserved_ports": [2222]
}
~~~

The identifiers shown are fictitious.

## Protection rules

VMForge must prevent changes to protected machines, even when the machine has been renamed.

Identification by UUID protects against changes based only on the machine name.

Reserved ports must not be assigned to new virtual machines.

If the configuration file is missing or invalid, operations that depend on the protection are blocked.

## Precautions

Do not publish your personal config.json file.

Do not run commands directly in VBoxManage assuming that VMForge's protections will apply.

Do not use files or folders of existing machines as the destination of a new installation.

This protection is a preventive layer of VMForge, not an access restriction enforced by VirtualBox.
