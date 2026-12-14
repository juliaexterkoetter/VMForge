# Verificaciones de seguridad automatizadas

🌐 [Português](DEVSECOPS.md) · [English](DEVSECOPS.en.md) · **Español**

VMForge usa las pruebas automatizadas existentes en GitHub Actions y añade dos capas complementarias:

- Dependabot: revisa semanalmente las actualizaciones del ecosistema Python y de las actions de GitHub. Las nuevas versiones pueden generar Pull Requests, que deben revisarse antes del merge.
- CodeQL: analiza el código Python en Pull Requests, pushes a main, ejecuciones semanales y activación manual. Los hallazgos pueden aparecer en Security > Code scanning de GitHub.

CodeQL y Dependabot no sustituyen las pruebas de integración con un VirtualBox real, la revisión humana ni la validación de los permisos y la configuración del repositorio.

El workflow de CodeQL necesita permiso para escribir eventos de seguridad. Si el repositorio tiene habilitado CodeQL Default Setup, revisa la configuración para evitar análisis duplicados antes de integrar este workflow avanzado.

Las actualizaciones de versión de Dependabot se configuran en `.github/dependabot.yml`. Las alertas y actualizaciones de seguridad de Dependabot también dependen de la configuración del repositorio.

Los resultados y posibles fallos de los nuevos jobs deben revisarse en el Pull Request antes del merge. Este script no activa ningún merge automático.
