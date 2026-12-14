# Continuación del aprovisionamiento

🌐 [Português](RESUME_PROVISION.md) · [English](RESUME_PROVISION.en.md) · **Español**

El comando `python -B -m vmforge resume-provision` retoma exclusivamente la etapa SSH
en una VM de prueba ya registrada, sin extraer ni registrar una segunda VM.

Requisitos: VM encendida, nombre con el prefijo `VMForge-`, UUIDs de la máquina y del VDI
que coincidan con los argumentos, archivo `.vbox` igual al configurado en
VirtualBox, carpeta sin enlaces y regla NAT local configurada para el puerto esperado.

Ejecútalo primero con `--dry-run`. La ejecución real depende de las credenciales
predeterminadas de una imagen de Kali **todavía no aprovisionada**. Si la contraseña inicial ya
se cambió, la operación falla de forma conservadora. No la repitas después de que
falle una etapa sin verificar el estado. La nueva contraseña se pide mediante `getpass`
en la consola nativa de Windows; nunca la pases como argumento.

El comando crea el snapshot `VMForge-Inicial` solo después de autenticarse con
la nueva contraseña por SSH y apagar la VM normalmente. No fuerza el apagado.

## Privacidad de los diagnósticos

No guardes la salida completa de `VBoxManage showvminfo` en informes públicos: los campos de
descripción pueden incluir credenciales predeterminadas. Prefiere los campos estrictamente
necesarios (`UUID`, `VMState`, `CfgFile`, `nic1`, `Forwarding`, etc.).
No guardes contraseñas ni claves privadas en logs, commits, issues o PRs.
Antes de compartir informes, revísalos y oculta los datos personales.
