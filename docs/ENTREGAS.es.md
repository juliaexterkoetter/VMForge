# Registro de entregas — 13/11/2026

🌐 [Português](ENTREGAS.md) · [English](ENTREGAS.en.md) · **Español**

El desarrollo conservó el código existente, los cambios locales y la imagen original. No se ejecutaron operaciones que modifiquen VMs reales ni aprovisionamiento SSH real.

| Entrega | Branch y commits | Archivos principales | Validación local | PR |
|---|---|---|---|---|
| A/B — preservación y extracción | `suporte-multiplos-extratores`: `e36675f`, `8c740f5` | `config.py`, nuevo `extraction.py`, `test_extraction.py`, README; normalización en los cuatro archivos ya preparados por la usuaria | 20 pruebas iniciales; después 38, incluidas 7-Zip y tar reales en archivos pequeños | [#3](https://github.com/juliaexterkoetter/VMForge/pull/3) |
| C/E — protección y validación | `protecao-maquinas-existentes`: `b3ccdb1` | nuevo `appliance.py`, `config.py`, `providers/virtualbox.py`, `test_protection.py` | 53 pruebas, protección por UUID, XML/VDI y conflictos | [#4](https://github.com/juliaexterkoetter/VMForge/pull/4) |
| D — asistente y simulación | `melhorias-assistente-criacao`: `9d48e98` | `wizard.py`, `cli.py`, `config.py`, proveedor y `test_wizard.py` | 66 pruebas; simulación con la imagen original/VirtualBox 7.2.22 sin cambios | [#5](https://github.com/juliaexterkoetter/VMForge/pull/5) |
| E/F — aislamiento y regresiones | `isolamento-imagens-importadas`: `b6b5d00`, `9658e34`, `bedf52b` | `appliance.py`, asistente/configuración, pruebas de aislamiento y detección | 71 pruebas en Windows; WSL: 68 pasaron, tres omitidas | [#6](https://github.com/juliaexterkoetter/VMForge/pull/6) |
| E — robustez SSH | `robustez-provisionamento-ssh`: `9ec8f7f` | `provisioners/kali.py`, `test_ssh.py` | 76 pruebas en Windows; cinco casos nuevos de canales simulados | [#7](https://github.com/juliaexterkoetter/VMForge/pull/7) |

Los PRs #3 a #7 se integraron con merge tras la aprobación de los cuatro jobs Windows/Ubuntu, Python 3.12/3.14. Los detalles de la entrega de documentación/empaquetado se actualizan en GitHub; consulta las verificaciones y el informe final de la ejecución. Ningún resultado de creación real se dedujo a partir de pruebas con mocks.

## Preservación

El archivo no rastreado `ubprocess` contenía solo la ayuda del paginador `less`. Se conservó una copia fuera del repositorio y se comparó por hash antes de eliminarlo. También se conservaron el estado local inicial de `config.py` y su diff.

Durante la primera sincronización, los atributos LF revelaron CRLF en commits antiguos. Se comprobó que la diferencia eran solo saltos de línea, se guardó en un stash y el fast-forward se hizo sin descartar contenido. Ese stash de preservación se mantuvo; no representa una función pendiente.

## Problemas encontrados en las pruebas y resueltos

- El manifiesto de 7-Zip en Windows usa separadores invertidos. La primera integración los rechazaba; la normalización ahora ocurre antes de validar las rutas, manteniendo el bloqueo de traversal/UNC/unidades.
- Una prueba de detección dependía del PATH real en WSL. La búsqueda ahora se simula explícitamente.
- El XML real usa el namespace predeterminado de VirtualBox; la escritura ahora lo conserva y los fixtures usan el namespace.

## Límites de la evidencia

Las pruebas de extracción usan archivos pequeños; las pruebas de VDI usan cabeceras sintéticas y verifican invariantes, no un sistema operativo arrancable. La imagen original solo se inspeccionó en modo lectura: manifiesto y XML de 3011 bytes en memoria. El VDI de 16828924928 bytes no se extrajo en esta validación.

El origen se mantiene en modo lectura y la copia recibe identidades nuevas. El código que cambia los UUID depende del formato VDI 1.1 y se comprobó con el [código oficial](https://github.com/VirtualBox/virtualbox/blob/main/src/VBox/Storage/VDICore.h). No hay soporte para discos diferenciales, cadenas de snapshots ni importación directa de `.vbox`.

La creación real, el arranque, Guest Additions, SSH, las actualizaciones, el snapshot y la evaluación práctica con NVDA siguen siendo validaciones aparte. La versión sigue siendo candidata hasta completar estas verificaciones con la autorización de la usuaria.
