# VMForge

🌐 **Português** · [English](#english) · [Español](#espanol)

CLI em português para preparar uma **nova VM Kali Linux no Oracle VirtualBox**, com interface textual, menus numerados e operação pelo teclado.

**Estado: candidato 0.2.0rc1.** Testes automatizados, extração de arquivos pequenos e simulação foram validados. A criação real ponta a ponta e a avaliação manual com NVDA ainda estão pendentes. Não trate esta versão como certificada para produção.

## Requisitos e instalação

- Windows 11 é o ambiente principal para criação; testes também rodam no Ubuntu.
- Python 3.12 ou 3.14, Oracle VirtualBox 7.2 e 7-Zip com interface de linha de comando.
- Imagem original `.7z` do Kali para VirtualBox, com Guest Additions e conta inicial `kali`.
- Espaço para o conteúdo descompactado mais 512 MiB de margem. O assistente informa os valores antes de criar arquivos.
- Internet dentro da VM apenas se o provisionamento SSH ou atualizações forem selecionados.

Verifique a procedência e o checksum da imagem pelo [site oficial do Kali](https://www.kali.org/get-kali/). A extensão e o nome do arquivo não provam autenticidade. O VMForge ainda não consulta checksums oficiais automaticamente.

Instale em ambiente virtual, dentro da pasta do projeto:

PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -B -m vmforge create --dry-run
```

Git Bash no Windows:

```bash
python -m venv .venv
./.venv/Scripts/python.exe -m pip install -e .
./.venv/Scripts/python.exe -B -m vmforge create --dry-run
```

Não é necessário ativar o ambiente nem alterar a política do PowerShell. Use o mesmo Python do ambiente virtual nos comandos abaixo. Para Ubuntu, o executável correspondente é `.venv/bin/python`.

## Assistente e simulação

```text
python -B -m vmforge create --dry-run
python -m vmforge create
```

O assistente solicita a imagem, uma pasta de destino inexistente ou já existente e vazia, o nome da VM e o modo básico ou avançado. O básico usa 4096 MB, 2 CPUs, NAT e uma porta local disponível a partir de 2223. O avançado permite escolher recursos, porta e NAT ou rede desconectada.

Antes da confirmação são escolhidos: início da VM, configuração SSH, pastas de laboratório, atualização de pacotes, snapshot e estado final ligado/desligado. Pastas, atualização e snapshot são opcionais. O plano completo aparece antes da autorização. Uma resposta negativa cancela sem criar arquivos ou VMs. Senhas só são solicitadas na execução autorizada, antes da preparação da imagem.

`--dry-run` verifica a assinatura e o manifesto, o espaço disponível, destino, nome e portas; consulta VMs registradas se o VirtualBox estiver disponível. Não extrai, registra, configura, inicia ou provisiona. Sem VirtualBox, avisa que os conflitos de registro não foram verificados. XML e VDI são validados após a extração autorizada. Use `-B` para impedir também arquivos de cache do próprio interpretador Python.

Na execução, a cópia recebe UUIDs de máquina/disco e MACs independentes antes do registro. O fluxo usa o UUID validado, e não uma comparação de listas para escolher a máquina. Se solicitado, configura SSH, verifica a chave de host lida por Guest Additions e troca a senha. O snapshot `VMForge-Inicial` é criado somente depois de confirmar o desligamento. Não há desligamento forçado.

Se SSH não for configurado, a senha original da imagem não será alterada. O resumo informa essa condição. Acesso após provisionamento, com a VM ligada:

```text
ssh -p 2223 kali@127.0.0.1
```

## Comandos

| Comando após `python -m vmforge` | Função |
|---|---|
| sem argumentos | Menu textual |
| `check` | Consulta Python e VirtualBox |
| `list` | Lista nome e UUID das VMs |
| `status NOME_OU_UUID` | Consulta estado |
| `create --dry-run` | Mostra o plano sem executar |
| `create` | Assistente com confirmação explícita |
| `start NOME_OU_UUID` | Inicia em modo headless |
| `stop NOME_OU_UUID` | Solicita desligamento ACPI após confirmação |
| `snapshot NOME_OU_UUID TITULO` | Cria snapshot com VM desligada, após confirmação |

## Extração e segurança

Durante a extração, o terminal informa o arquivo atual, o total de dados, o avanço aproximado em porcentagem e mensagens periódicas de atividade. As atualizações são impressas em linhas separadas, facilitando a leitura com leitores de tela. O percentual corresponde aos bytes gravados no destino, não ao tempo restante, e não inclui as etapas posteriores de configuração.

O **7-Zip é obrigatório para validar o manifesto**, mesmo quando o tar faz a extração. No Windows, o `tar.exe` nativo de `System32` tem preferência para ler o conteúdo. O tar do Git Bash não é selecionado. O 7-Zip instalado em Program Files é preferido ao PATH e sua interface é verificada.

O manifesto deve conter somente diretórios, `.vbox` e `.vdi`: até 128 entradas e 128 GiB descompactados. A preparação exige exatamente um `.vbox` e um VDI independente. Caminhos absolutos, traversal, UNC, unidades Windows, nomes reservados, colisões e links identificados no manifesto são recusados antes da extração. Entradas criptografadas não são aceitas.

Cada arquivo é recebido por stdout, com limite de tamanho e tempo, e gravado pelo Python com criação exclusiva. O extrator não escolhe os caminhos de saída. A origem é aberta somente para leitura. O destino pode não existir ou ser uma pasta já existente e vazia. Pastas que contenham arquivos, inclusive ocultos, são recusadas; links simbólicos e junctions no caminho também são recusados. Falhas na extração removem o destino somente quando ele foi criado pelo VMForge; quando a pasta já existia vazia, preservam a pasta e removem apenas arquivos e subpastas criados pela extração. Falhas posteriores preservam os arquivos para diagnóstico e não são anunciadas como conclusão.

O XML não aceita entidades/DTD, referências externas, snapshots existentes, discos diferenciais, pastas compartilhadas ou mídias externas. O cabeçalho VDI e sua identidade são verificados; isso não verifica o sistema de arquivos do convidado. A geração de nova identidade altera apenas a cópia recém-extraída. O layout VDI 1.1 foi conferido no [código oficial do VirtualBox](https://github.com/VirtualBox/virtualbox/blob/main/src/VBox/Storage/VDICore.h).

**WinRAR não tem adaptador validado neste projeto.** WinRAR, Rar.exe e UnRAR.exe não são utilizados automaticamente para `.7z`; código de retorno de uma interface gráfica não comprova extração. Importação direta de `.vbox` permanece bloqueada. Use o arquivo `.7z` original.

A pasta de destino deve ser privada, sem outros processos alterando-a durante a execução. O suporte a pasta vazia não garante isolamento contra alterações concorrentes no sistema de arquivos. O programa não é uma sandbox para executáveis comprometidos e não impõe cotas de memória ao extrator. Os limites de tamanho não substituem a confiança na ferramenta e na origem.

## Preservação de máquinas existentes

As máquinas e portas protegidas são definidas em [configuração local de proteção](docs/PROTECAO_LOCAL.md). Antes de utilizar comandos de alteração, crie o arquivo de configuração particular. A ausência de uma configuração válida bloqueia operações que dependem dessa proteção.


O VMForge possui proteções para evitar alterações acidentais em máquinas virtuais preexistentes. Operações mutáveis consultam o UUID, inclusive se a VM foi renomeada. O assistente evita portas reservadas para máquinas protegidas. Nunca selecione os arquivos ou diretórios dessa VM como destino.

Conflitos de nome, UUID de máquina, UUID de disco e regras NAT são recusados. Portas de VMs desligadas também são consideradas. Não há exclusão automática de VMs nem rollback destrutivo. Se uma etapa falhar depois do registro, consulte `list` e `status`, preserve o diagnóstico e não repita a criação no mesmo destino.

Senhas novas não são argumentos de processos. O bootstrap usa a senha pública inicial da imagem apenas no convidado. A autenticação por Guest Additions usa arquivo temporário de credencial, removido ao terminar. O SSH é vinculado a `127.0.0.1` e verifica a chave do convidado. Não publique imagens, chaves, senhas ou arquivos pessoais no repositório.

## Testes e empacotamento

```text
python -B -m unittest discover -s tests -v
python -m compileall -q vmforge
python -m pip wheel --no-deps --wheel-dir dist .
```

Os testes de integração criam arquivos 7z pequenos em pastas temporárias. Não criam nem usam VMs. Testes específicos do tar são executados no Windows; integração com 7-Zip é sinalizada como pulada se a ferramenta não existir. A CI exige que o 7-Zip esteja disponível e executa a matriz Windows/Ubuntu com Python 3.12/3.14, empacotamento e instalação do wheel em ambiente isolado.

Para testar o pacote instalado fora do checkout:

```text
python -m venv work/test-package
```

Instale o wheel nesse ambiente e execute `python -I -m vmforge --version`, usando o Python do ambiente. A CI faz essa verificação automaticamente.

## Acessibilidade e solução de problemas

- Interface textual, sem animações, cores obrigatórias ou dependência gráfica. Menus e confirmações funcionam pelo teclado. A avaliação prática com NVDA ainda precisa ser feita pelo usuário.
- Se `vmforge` não estiver no PATH, use `python -m vmforge` com o Python correto.
- Se acentos saírem incorretos em redirecionamentos, use `$env:PYTHONIOENCODING='utf-8'` no PowerShell ou `export PYTHONIOENCODING=utf-8` no Git Bash. `getpass` precisa de terminal interativo para ocultar a senha.
- Se aparecer “7-Zip compatível não encontrado”, instale o 7-Zip oficial e confirme `7z i`; WinRAR sozinho não satisfaz o requisito.
- Se uma imagem for recusada por referência externa ou formato, não contorne a validação editando a VM existente. Use uma imagem original compatível.
- Se houver timeout de Guest Additions/SSH, a VM fica preservada para diagnóstico. Não há garantia de retomada automática.
- Atualizações podem demorar e exigir um boot posterior para ativar um novo kernel. Aplicativos gráficos do Kali precisam de avaliação de acessibilidade separada.

Consulte [o roadmap](docs/ROADMAP.md) e [o registro de entregas](docs/ENTREGAS.md). Não há afiliação com Oracle ou Kali Linux.

## VMForge Community

O VMForge Community é um projeto de código aberto sob a Apache License, Version 2.0. Melhorias, correções, testes e documentação podem ser propostas pela comunidade. Consulte [CONTRIBUTING.md](CONTRIBUTING.md).

## VMForge Enterprise — planejado

Uma futura linha comercial poderá conter funcionalidades adicionais privadas, personalizações e suporte empresarial. Essas funcionalidades não estão incluídas no repositório público. Consulte [Community e Enterprise](docs/COMMUNITY_ENTERPRISE.md).

## Segurança

Para relatar vulnerabilidades, consulte [SECURITY.md](SECURITY.md).

## Licença

Copyright © 2026 Júlia Schaden Exterkoetter. Licenciado sob Apache License, Version 2.0. Consulte [LICENSE](LICENSE), [NOTICE](NOTICE) e [COPYRIGHT.md](COPYRIGHT.md).

---

<a id="english"></a>

# VMForge — English

Portuguese-language CLI for setting up a **new Kali Linux VM in Oracle VirtualBox**, with a text interface, numbered menus and keyboard-only operation.

**Status: release candidate 0.2.0rc1.** Automated tests, extraction of small archives and the dry run have been validated. Real end-to-end creation and a manual evaluation with NVDA are still pending. Do not treat this version as certified for production.

## Requirements and installation

- Windows 11 is the main environment for creating VMs; tests also run on Ubuntu.
- Python 3.12 or 3.14, Oracle VirtualBox 7.2 and 7-Zip with its command-line interface.
- The original Kali `.7z` image for VirtualBox, with Guest Additions and the initial `kali` account.
- Disk space for the uncompressed content plus a 512 MiB margin. The wizard shows these values before creating any files.
- Internet access inside the VM only if SSH provisioning or updates are selected.

Check the origin and checksum of the image on the [official Kali website](https://www.kali.org/get-kali/). The file name and extension do not prove authenticity. VMForge does not yet check official checksums automatically.

Install it in a virtual environment, inside the project folder:

PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -B -m vmforge create --dry-run
```

Git Bash on Windows:

```bash
python -m venv .venv
./.venv/Scripts/python.exe -m pip install -e .
./.venv/Scripts/python.exe -B -m vmforge create --dry-run
```

You do not need to activate the environment or change the PowerShell execution policy. Use the virtual environment's Python for the commands below. On Ubuntu, the matching executable is `.venv/bin/python`.

## Wizard and dry run

```text
python -B -m vmforge create --dry-run
python -m vmforge create
```

The wizard asks for the image, a destination folder that either does not exist or exists and is empty, the VM name, and basic or advanced mode. Basic mode uses 4096 MB, 2 CPUs, NAT and a free local port starting at 2223. Advanced mode lets you choose resources, port, and NAT or a disconnected network.

Before confirmation you choose: whether to start the VM, SSH setup, lab folders, package updates, snapshot, and whether the VM ends powered on or off. Folders, updates and snapshot are optional. The full plan is shown before authorization. Answering no cancels without creating files or VMs. Passwords are only requested in an authorized run, before the image is prepared.

`--dry-run` checks the archive signature and manifest, available space, destination, name and ports, and queries registered VMs if VirtualBox is available. It does not extract, register, configure, start or provision anything. Without VirtualBox, it warns that registration conflicts were not checked. The XML and VDI are validated after the authorized extraction. Use `-B` to also prevent the Python interpreter's own cache files.

During a real run, the copy gets new, independent machine/disk UUIDs and MAC addresses before registration. The flow uses the validated UUID, not a comparison of lists, to pick the machine. If requested, it configures SSH, verifies the host key read through Guest Additions and changes the password. The `VMForge-Inicial` snapshot is only created after the shutdown is confirmed. There is no forced shutdown.

If SSH is not configured, the image's original password is not changed. The summary reports this. Access after provisioning, with the VM running:

```text
ssh -p 2223 kali@127.0.0.1
```

## Commands

| Command after `python -m vmforge` | Purpose |
|---|---|
| no arguments | Text menu |
| `check` | Checks Python and VirtualBox |
| `list` | Lists VM names and UUIDs |
| `status NAME_OR_UUID` | Shows the VM state |
| `create --dry-run` | Shows the plan without running it |
| `create` | Wizard with explicit confirmation |
| `start NAME_OR_UUID` | Starts the VM in headless mode |
| `stop NAME_OR_UUID` | Requests an ACPI shutdown after confirmation |
| `snapshot NAME_OR_UUID TITLE` | Creates a snapshot with the VM powered off, after confirmation |

## Extraction and security

During extraction, the terminal shows the current file, the total amount of data, the approximate progress percentage and periodic activity messages. Updates are printed on separate lines, which makes them easier to follow with screen readers. The percentage reflects bytes written to the destination, not time remaining, and does not include the later configuration steps.

**7-Zip is required to validate the manifest**, even when tar does the extraction. On Windows, the native `tar.exe` from `System32` is preferred for reading the content. Git Bash's tar is not selected. 7-Zip installed in Program Files is preferred over the one on PATH, and its interface is verified.

The manifest may contain only directories, `.vbox` and `.vdi` files: up to 128 entries and 128 GiB uncompressed. Preparation requires exactly one `.vbox` and one standalone VDI. Absolute paths, path traversal, UNC paths, Windows drive letters, reserved names, collisions and links found in the manifest are rejected before extraction. Encrypted entries are not accepted.

Each file is received through stdout, with size and time limits, and written by Python with exclusive creation. The extractor does not choose the output paths. The source is opened read-only. The destination may be missing or an existing empty folder. Folders that contain files, including hidden ones, are rejected; symbolic links and junctions in the path are rejected too. If extraction fails, the destination is removed only when VMForge created it; when the folder already existed and was empty, the folder is kept and only the files and subfolders created by the extraction are removed. Later failures keep the files for diagnosis and are never reported as a successful finish.

The XML does not accept entities/DTDs, external references, existing snapshots, differencing disks, shared folders or external media. The VDI header and its identity are verified; this does not check the guest file system. Generating a new identity only changes the freshly extracted copy. The VDI 1.1 layout was checked against the [official VirtualBox source code](https://github.com/VirtualBox/virtualbox/blob/main/src/VBox/Storage/VDICore.h).

**WinRAR has no validated adapter in this project.** WinRAR, Rar.exe and UnRAR.exe are not used automatically for `.7z`; the return code of a graphical interface does not prove extraction. Direct import of `.vbox` files remains blocked. Use the original `.7z` file.

The destination folder must be private, with no other processes changing it during the run. Support for empty folders does not guarantee isolation from concurrent file system changes. The program is not a sandbox for compromised executables and does not enforce memory quotas on the extractor. The size limits do not replace trust in the tool and in the source.

## Protecting existing machines

Protected machines and ports are defined in the [local protection configuration](docs/PROTECAO_LOCAL.md) (in Portuguese). Before using commands that make changes, create the private configuration file. Without a valid configuration, operations that depend on this protection are blocked.

VMForge has safeguards against accidental changes to pre-existing virtual machines. Operations that make changes look up the UUID, even if the VM has been renamed. The wizard avoids ports reserved for protected machines. Never select that VM's files or folders as the destination.

Conflicts in name, machine UUID, disk UUID and NAT rules are rejected. Ports of powered-off VMs are also taken into account. There is no automatic VM deletion and no destructive rollback. If a step fails after registration, check `list` and `status`, keep the diagnostic information and do not repeat the creation in the same destination.

New passwords are never passed as process arguments. The bootstrap uses the image's public initial password only inside the guest. Guest Additions authentication uses a temporary credential file that is removed at the end. SSH is bound to `127.0.0.1` and verifies the guest's key. Do not publish images, keys, passwords or personal files in the repository.

## Tests and packaging

```text
python -B -m unittest discover -s tests -v
python -m compileall -q vmforge
python -m pip wheel --no-deps --wheel-dir dist .
```

The integration tests create small 7z archives in temporary folders. They do not create or use VMs. Tar-specific tests run on Windows; 7-Zip integration is marked as skipped if the tool is not installed. CI requires 7-Zip and runs the Windows/Ubuntu matrix with Python 3.12/3.14, packaging, and installing the wheel in an isolated environment.

To test the installed package outside the checkout:

```text
python -m venv work/test-package
```

Install the wheel in that environment and run `python -I -m vmforge --version` with that environment's Python. CI does this check automatically.

## Accessibility and troubleshooting

- Text interface with no animations, no reliance on color and no graphical dependencies. Menus and confirmations work from the keyboard. A hands-on evaluation with NVDA still needs to be done by the user.
- If `vmforge` is not on PATH, use `python -m vmforge` with the correct Python.
- If accented characters come out wrong when output is redirected, use `$env:PYTHONIOENCODING='utf-8'` in PowerShell or `export PYTHONIOENCODING=utf-8` in Git Bash. `getpass` needs an interactive terminal to hide the password.
- If you see "7-Zip compatível não encontrado" (compatible 7-Zip not found), install the official 7-Zip and check `7z i`; WinRAR alone does not meet the requirement.
- If an image is rejected because of an external reference or its format, do not work around the validation by editing the existing VM. Use a compatible original image.
- If Guest Additions/SSH times out, the VM is kept for diagnosis. Automatic resumption is not guaranteed.
- Updates can take a while and may need another boot to activate a new kernel. Kali's graphical applications need a separate accessibility evaluation.

See [the roadmap](docs/ROADMAP.md) and [the delivery log](docs/ENTREGAS.md) (in Portuguese). Not affiliated with Oracle or Kali Linux.

## VMForge Community

VMForge Community is an open-source project under the Apache License, Version 2.0. Improvements, fixes, tests and documentation can be proposed by the community. See [CONTRIBUTING.md](CONTRIBUTING.md).

## VMForge Enterprise — planned

A future commercial edition may include additional private features, customization and enterprise support. These features are not included in the public repository. See [Community and Enterprise](docs/COMMUNITY_ENTERPRISE.md).

## Security

To report vulnerabilities, see [SECURITY.md](SECURITY.md).

## License

Copyright © 2026 Júlia Schaden Exterkoetter. Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE), [NOTICE](NOTICE) and [COPYRIGHT.md](COPYRIGHT.md).

---

<a id="espanol"></a>

# VMForge — Español

CLI en portugués para preparar una **nueva VM de Kali Linux en Oracle VirtualBox**, con interfaz de texto, menús numerados y uso completo con el teclado.

**Estado: versión candidata 0.2.0rc1.** Se validaron las pruebas automatizadas, la extracción de archivos pequeños y la simulación. Todavía están pendientes la creación real de principio a fin y la evaluación manual con NVDA. No consideres esta versión certificada para producción.

## Requisitos e instalación

- Windows 11 es el entorno principal para crear las VMs; las pruebas también se ejecutan en Ubuntu.
- Python 3.12 o 3.14, Oracle VirtualBox 7.2 y 7-Zip con su interfaz de línea de comandos.
- La imagen original `.7z` de Kali para VirtualBox, con Guest Additions y la cuenta inicial `kali`.
- Espacio para el contenido descomprimido más un margen de 512 MiB. El asistente muestra estos valores antes de crear archivos.
- Internet dentro de la VM solo si se eligen el aprovisionamiento por SSH o las actualizaciones.

Verifica el origen y el checksum de la imagen en el [sitio oficial de Kali](https://www.kali.org/get-kali/). La extensión y el nombre del archivo no prueban su autenticidad. VMForge todavía no consulta los checksums oficiales automáticamente.

Instálalo en un entorno virtual, dentro de la carpeta del proyecto:

PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -B -m vmforge create --dry-run
```

Git Bash en Windows:

```bash
python -m venv .venv
./.venv/Scripts/python.exe -m pip install -e .
./.venv/Scripts/python.exe -B -m vmforge create --dry-run
```

No es necesario activar el entorno ni cambiar la política de ejecución de PowerShell. Usa el Python del entorno virtual en los comandos siguientes. En Ubuntu, el ejecutable equivalente es `.venv/bin/python`.

## Asistente y simulación

```text
python -B -m vmforge create --dry-run
python -m vmforge create
```

El asistente pide la imagen, una carpeta de destino que no exista o que exista y esté vacía, el nombre de la VM y el modo básico o avanzado. El modo básico usa 4096 MB, 2 CPUs, NAT y un puerto local libre a partir del 2223. El avanzado permite elegir recursos, puerto y NAT o red desconectada.

Antes de la confirmación se eligen: inicio de la VM, configuración de SSH, carpetas de laboratorio, actualización de paquetes, snapshot y estado final encendido/apagado. Las carpetas, la actualización y el snapshot son opcionales. El plan completo se muestra antes de la autorización. Una respuesta negativa cancela sin crear archivos ni VMs. Las contraseñas solo se piden en una ejecución autorizada, antes de preparar la imagen.

`--dry-run` verifica la firma y el manifiesto, el espacio disponible, el destino, el nombre y los puertos, y consulta las VMs registradas si VirtualBox está disponible. No extrae, registra, configura, inicia ni aprovisiona nada. Sin VirtualBox, avisa que no se verificaron los conflictos de registro. El XML y el VDI se validan después de la extracción autorizada. Usa `-B` para evitar también los archivos de caché del propio intérprete de Python.

En la ejecución, la copia recibe UUIDs de máquina/disco y direcciones MAC nuevos e independientes antes del registro. El flujo usa el UUID validado, y no una comparación de listas, para elegir la máquina. Si se solicita, configura SSH, verifica la clave del host leída mediante Guest Additions y cambia la contraseña. El snapshot `VMForge-Inicial` solo se crea después de confirmar el apagado. No hay apagado forzado.

Si no se configura SSH, la contraseña original de la imagen no se cambia. El resumen informa esta situación. Acceso después del aprovisionamiento, con la VM encendida:

```text
ssh -p 2223 kali@127.0.0.1
```

## Comandos

| Comando después de `python -m vmforge` | Función |
|---|---|
| sin argumentos | Menú de texto |
| `check` | Consulta Python y VirtualBox |
| `list` | Lista nombre y UUID de las VMs |
| `status NOMBRE_O_UUID` | Consulta el estado |
| `create --dry-run` | Muestra el plan sin ejecutarlo |
| `create` | Asistente con confirmación explícita |
| `start NOMBRE_O_UUID` | Inicia en modo headless |
| `stop NOMBRE_O_UUID` | Solicita el apagado ACPI tras la confirmación |
| `snapshot NOMBRE_O_UUID TITULO` | Crea un snapshot con la VM apagada, tras la confirmación |

## Extracción y seguridad

Durante la extracción, la terminal muestra el archivo actual, el total de datos, el avance aproximado en porcentaje y mensajes periódicos de actividad. Las actualizaciones se imprimen en líneas separadas, lo que facilita la lectura con lectores de pantalla. El porcentaje corresponde a los bytes escritos en el destino, no al tiempo restante, y no incluye las etapas posteriores de configuración.

**7-Zip es obligatorio para validar el manifiesto**, incluso cuando tar hace la extracción. En Windows, se prefiere el `tar.exe` nativo de `System32` para leer el contenido. El tar de Git Bash no se selecciona. Se prefiere el 7-Zip instalado en Program Files al del PATH, y se verifica su interfaz.

El manifiesto solo puede contener directorios, archivos `.vbox` y `.vdi`: hasta 128 entradas y 128 GiB descomprimidos. La preparación exige exactamente un `.vbox` y un VDI independiente. Las rutas absolutas, el path traversal, las rutas UNC, las unidades de Windows, los nombres reservados, las colisiones y los enlaces detectados en el manifiesto se rechazan antes de la extracción. No se aceptan entradas cifradas.

Cada archivo se recibe por stdout, con límite de tamaño y de tiempo, y Python lo escribe con creación exclusiva. El extractor no elige las rutas de salida. El origen se abre solo para lectura. El destino puede no existir o ser una carpeta existente y vacía. Se rechazan las carpetas que contengan archivos, incluso ocultos, y también los enlaces simbólicos y junctions en la ruta. Si la extracción falla, el destino se elimina solo cuando lo creó VMForge; si la carpeta ya existía vacía, se conserva y solo se eliminan los archivos y subcarpetas creados por la extracción. Los fallos posteriores conservan los archivos para el diagnóstico y nunca se presentan como una finalización correcta.

El XML no acepta entidades/DTD, referencias externas, snapshots existentes, discos diferenciales, carpetas compartidas ni medios externos. Se verifican la cabecera del VDI y su identidad; esto no verifica el sistema de archivos del invitado. La generación de una nueva identidad solo modifica la copia recién extraída. El formato VDI 1.1 se comprobó con el [código oficial de VirtualBox](https://github.com/VirtualBox/virtualbox/blob/main/src/VBox/Storage/VDICore.h).

**WinRAR no tiene un adaptador validado en este proyecto.** WinRAR, Rar.exe y UnRAR.exe no se usan automáticamente para `.7z`; el código de retorno de una interfaz gráfica no demuestra la extracción. La importación directa de `.vbox` sigue bloqueada. Usa el archivo `.7z` original.

La carpeta de destino debe ser privada, sin otros procesos modificándola durante la ejecución. El soporte para carpetas vacías no garantiza aislamiento frente a cambios simultáneos en el sistema de archivos. El programa no es un sandbox para ejecutables comprometidos y no impone cuotas de memoria al extractor. Los límites de tamaño no sustituyen la confianza en la herramienta y en el origen.

## Protección de las máquinas existentes

Las máquinas y los puertos protegidos se definen en la [configuración local de protección](docs/PROTECAO_LOCAL.md) (en portugués). Antes de usar comandos que hacen cambios, crea el archivo de configuración privado. Sin una configuración válida, se bloquean las operaciones que dependen de esta protección.

VMForge tiene protecciones para evitar cambios accidentales en máquinas virtuales preexistentes. Las operaciones que hacen cambios consultan el UUID, incluso si la VM fue renombrada. El asistente evita los puertos reservados para las máquinas protegidas. Nunca elijas los archivos o directorios de esa VM como destino.

Se rechazan los conflictos de nombre, UUID de máquina, UUID de disco y reglas NAT. También se tienen en cuenta los puertos de las VMs apagadas. No hay eliminación automática de VMs ni rollback destructivo. Si una etapa falla después del registro, consulta `list` y `status`, conserva el diagnóstico y no repitas la creación en el mismo destino.

Las contraseñas nuevas nunca se pasan como argumentos de procesos. El bootstrap usa la contraseña pública inicial de la imagen solo dentro del invitado. La autenticación por Guest Additions usa un archivo temporal de credenciales que se elimina al terminar. SSH se vincula a `127.0.0.1` y verifica la clave del invitado. No publiques imágenes, claves, contraseñas ni archivos personales en el repositorio.

## Pruebas y empaquetado

```text
python -B -m unittest discover -s tests -v
python -m compileall -q vmforge
python -m pip wheel --no-deps --wheel-dir dist .
```

Las pruebas de integración crean archivos 7z pequeños en carpetas temporales. No crean ni usan VMs. Las pruebas específicas de tar se ejecutan en Windows; la integración con 7-Zip se marca como omitida si la herramienta no está instalada. La CI exige que 7-Zip esté disponible y ejecuta la matriz Windows/Ubuntu con Python 3.12/3.14, el empaquetado y la instalación del wheel en un entorno aislado.

Para probar el paquete instalado fuera del checkout:

```text
python -m venv work/test-package
```

Instala el wheel en ese entorno y ejecuta `python -I -m vmforge --version` con el Python de ese entorno. La CI hace esta verificación automáticamente.

## Accesibilidad y solución de problemas

- Interfaz de texto, sin animaciones, sin depender de colores ni de elementos gráficos. Los menús y las confirmaciones funcionan con el teclado. La evaluación práctica con NVDA todavía debe hacerla el usuario.
- Si `vmforge` no está en el PATH, usa `python -m vmforge` con el Python correcto.
- Si los acentos salen mal al redirigir la salida, usa `$env:PYTHONIOENCODING='utf-8'` en PowerShell o `export PYTHONIOENCODING=utf-8` en Git Bash. `getpass` necesita una terminal interactiva para ocultar la contraseña.
- Si aparece "7-Zip compatível não encontrado" (no se encontró un 7-Zip compatible), instala el 7-Zip oficial y comprueba `7z i`; WinRAR por sí solo no cumple el requisito.
- Si una imagen se rechaza por una referencia externa o por su formato, no evites la validación editando la VM existente. Usa una imagen original compatible.
- Si hay un timeout de Guest Additions/SSH, la VM se conserva para el diagnóstico. No hay garantía de reanudación automática.
- Las actualizaciones pueden tardar y requerir un reinicio posterior para activar un kernel nuevo. Las aplicaciones gráficas de Kali necesitan una evaluación de accesibilidad aparte.

Consulta [el roadmap](docs/ROADMAP.md) y [el registro de entregas](docs/ENTREGAS.md) (en portugués). No hay afiliación con Oracle ni con Kali Linux.

## VMForge Community

VMForge Community es un proyecto de código abierto bajo la Apache License, Version 2.0. La comunidad puede proponer mejoras, correcciones, pruebas y documentación. Consulta [CONTRIBUTING.md](CONTRIBUTING.md).

## VMForge Enterprise — planeado

Una futura línea comercial podrá incluir funciones adicionales privadas, personalizaciones y soporte empresarial. Estas funciones no están incluidas en el repositorio público. Consulta [Community y Enterprise](docs/COMMUNITY_ENTERPRISE.md).

## Seguridad

Para reportar vulnerabilidades, consulta [SECURITY.md](SECURITY.md).

## Licencia

Copyright © 2026 Júlia Schaden Exterkoetter. Licenciado bajo la Apache License, Version 2.0. Consulta [LICENSE](LICENSE), [NOTICE](NOTICE) y [COPYRIGHT.md](COPYRIGHT.md).
