# Protección local de máquinas virtuales

🌐 [Português](PROTECAO_LOCAL.md) · [English](PROTECAO_LOCAL.en.md) · **Español**

VMForge usa una configuración local para identificar las máquinas virtuales protegidas y los puertos reservados.

La información personal de cada laboratorio no forma parte del código fuente público.

## Ubicación

Windows:

C:\Users\TU_USUARIO\.vmforge\config.json

Linux:

~/.vmforge/config.json

También es posible definir la ruta mediante la variable de entorno VMFORGE_PROTECTION_CONFIG.

## Ejemplo de configuración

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

Los identificadores mostrados son ficticios.

## Reglas de protección

VMForge debe impedir cambios en las máquinas protegidas, incluso cuando la máquina haya sido renombrada.

La identificación por UUID protege contra cambios basados solo en el nombre de la máquina.

Los puertos reservados no deben asignarse a nuevas máquinas virtuales.

Si el archivo de configuración falta o no es válido, las operaciones que dependen de la protección se bloquean.

## Precauciones

No publiques tu archivo personal config.json.

No ejecutes comandos directamente en VBoxManage dando por hecho que se aplicarán las protecciones de VMForge.

No uses archivos ni directorios de máquinas existentes como destino de una nueva instalación.

Esta protección es una capa preventiva de VMForge, no una restricción de acceso impuesta por VirtualBox.
