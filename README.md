# DARKWAVE — descargas

Reproductor de música local y en red para Windows y Linux, con motor de audio nativo, ecualizador DSP real y Spotify integrado.

Este repositorio solo publica los **instaladores** y los archivos que usa el **actualizador automático** de la app. El código fuente es privado.

## Descargar
Entra en [Releases](../../releases/latest) y baja el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| Windows 10/11 | `DARKWAVE_<versión>_x64-setup.exe` (recomendado) o `.msi` |
| Fedora / Nobara | `DARKWAVE-<versión>-1.x86_64.rpm` → `sudo dnf install ./DARKWAVE-*.rpm` |
| Arch / Garuda | `darkwave-bin-<versión>-1-x86_64.pkg.tar.zst` → `sudo pacman -U ./darkwave-bin-*.pkg.tar.zst` |
| Debian / Ubuntu | `DARKWAVE_<versión>_amd64.deb` → `sudo apt install ./DARKWAVE_*.deb` |
| Cualquier Linux | `DARKWAVE_<versión>_amd64.AppImage` → `chmod +x` y ejecutar (se actualiza sola) |

## Actualizaciones
DARKWAVE avisa solo cuando hay una versión nueva (Ajustes → Datos y acerca de → Actualizaciones). Los instaladores están firmados: la app rechaza cualquier archivo que no tenga la firma del autor.
