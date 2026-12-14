# Cómo contribuir a VMForge Community

🌐 [Português](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md) · **Español**

Se aceptan contribuciones de código, pruebas, documentación, correcciones de seguridad y mejoras de accesibilidad.

Antes de desarrollar un cambio grande, abre un issue para discutir la propuesta. Para una corrección pequeña, puedes abrir directamente un Pull Request.

## Entorno y pruebas

Usa Python 3.12 o 3.14. Ejecuta, en la raíz del proyecto:

```bash
python -B -m unittest discover -s tests -q
```

Mantén la compatibilidad con Windows y Ubuntu cuando corresponda. Incluye pruebas para los comportamientos nuevos y las correcciones. No ejecutes pruebas en máquinas virtuales o sistemas sin autorización.

## Seguridad y privacidad

Nunca incluyas credenciales, tokens, datos personales, UUIDs reales de laboratorios, imágenes VDI ni archivos de configuración privados. Revisa el diff antes de enviarlo.

Los cambios que afecten la validación de archivos, la ejecución de VBoxManage o la protección de VMs deben mantener el comportamiento seguro y añadir las pruebas adecuadas.

## Accesibilidad

Prioriza interfaces que funcionen con el teclado, textos claros para lectores de pantalla y mensajes que no dependan solo de los colores.

## Licencia de las contribuciones

El proyecto usa la Apache License, Version 2.0. Las contribuciones enviadas intencionalmente para su inclusión en el proyecto se ofrecen en los términos de la sección 5 de esa licencia, salvo declaración explícita en contrario aceptada por la mantenedora.

Contribuye solo con material que tengas derecho a compartir. Los derechos de autor de las contribuciones no se transfieren automáticamente a la mantenedora. Enviar un PR no constituye, por sí solo, una autorización para relicenciar contribuciones bajo términos diferentes.

## Conducta

Sé respetuoso y mantén las discusiones técnicas constructivas. No se aceptan el acoso, la discriminación ni la exposición de datos privados.
