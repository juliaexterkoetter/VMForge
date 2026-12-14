# Roadmap de VMForge

🌐 [Português](ROADMAP.md) · [English](ROADMAP.en.md) · **Español**

## Versión candidata 0.2.0rc1

Implementado y cubierto por pruebas:

- CLI de texto en portugués y confirmaciones explícitas.
- Plan completo y modo `create --dry-run`.
- Extracción 7z con manifiesto validado, rutas controladas y límites.
- 7-Zip y tar nativo en Windows, incluidas rutas con espacios y Unicode.
- Aislamiento de identidad en la copia nueva y bloqueo por UUID protegido.
- Validación conservadora del XML y de la cabecera VDI.
- Inicio opcional, red NAT/desconectada, opciones de SSH, carpetas, actualización y snapshot.
- SSH con clave de host verificada y lectura limitada de las dos salidas.
- CI Windows/Ubuntu, Python 3.12/3.14, wheel e instalación aislada.

Todavía necesario antes de declarar la primera versión estable:

- Creación real de una VM nueva en Windows, solo con autorización explícita.
- Verificación real de arranque, Guest Additions, SSH, contraseña, carpetas, actualización y snapshot.
- Evaluación manual de accesibilidad con NVDA en PowerShell y Git Bash.

## Evolución posterior

- Reanudación de instalaciones interrumpidas con registro persistente de etapas.
- Checksum oficial autenticado de la imagen original.
- Importación segura directa de `.vbox`, actualmente bloqueada.
- Límites de memoria/CPU impuestos al extractor por el sistema operativo.
- Más formatos de disco, invitados y proveedores.
- Creación real en Linux/macOS, todavía no validada.
- Presets de laboratorios y verificación de herramientas específicas.

No hay eliminación automática de VMs ni recuperación destructiva.
