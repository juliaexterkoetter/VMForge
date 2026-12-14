# Recuperación y limpieza controlada

🌐 [Português](RECOVERY.md) · [English](RECOVERY.en.md) · **Español**

`vmforge recover` acepta una imagen extraída previamente y exige los UUIDs esperados
de la VM y del disco. La recuperación no vuelve a extraer y no modifica la
imagen 7z original. Confirma las identidades, las rutas y los conflictos de nombre,
puerto y disco antes del registro. El comando no se puede repetir después del registro.

`vmforge purge-test` elimina solo una VM registrada, apagada y no protegida,
exigiendo que el UUID coincida con la ruta .vbox registrada y que se escriba la
frase `EXCLUIR <UUID>`. Usa `VBoxManage unregistervm <UUID> --delete`.
Los archivos restantes requieren revisión manual. Nunca lo ejecutes sobre imágenes
originales ni VMs protegidas. Los comandos deben ejecutarse con el Python de Windows,
incluso cuando se inicien desde WSL.
