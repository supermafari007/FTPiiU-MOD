# FTPiiU MOD (Wii U Menu Only Mode)

**FTPiiU MOD** es una variante modificada de [wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin) para el entorno **Aroma** de Wii U, pensada para coexistir sin conflictos con **3Dii U** (ports de 3DS) y con otros juegos o programas exigentes o sensibles a recursos del sistema (hilos en CPU2, sockets de red, `nn::ac` y montajes de Mocha/FSA).

> **English summary:** **FTPiiU MOD** is a modified variant of [wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin) for Wii U **Aroma**, designed to avoid conflicts with **3Dii U** and other resource-heavy or system-sensitive games/homebrew by automatically running the FTP server **only while in the Wii U Menu** and pausing/releasing it whenever another title is launched.

---

## ¿Qué cambia en esta variante? / What's different?

* **Activo solo en el Menú de Wii U por defecto (`Only active in Wii U Menu = true`):**
  * **En el Menú de Wii U:** el servidor FTP funciona con normalidad en el puerto `21`.
  * **Al iniciar cualquier juego, homebrew o port 3DS (como 3Dii U):** al salir del Menú de Wii U, el servidor FTP se detiene limpiamente, libera su hilo en CPU2, desmonta las rutas de Mocha y ejecuta `Mocha_DeInitLibrary()`. Mientras estés fuera del Menú de Wii U, el plugin no inicializa `nn::ac`, Mocha ni sockets.
  * **Al regresar al Menú de Wii U:** el servidor FTP vuelve a estar disponible automáticamente.
* **Configurable en cualquier momento** desde el menú de plugins de Aroma (`L` + `Cruceta Abajo` + `SELECT` → `ftpiiu`):
  * **Enable ftpd** *(default: `true`)* — Activa o desactiva el servidor FTP.
  * **Allow access to system files** *(default: `false`)* — Permite acceso a archivos del sistema además de la SD (`/fs/vol/external01/`), `content` y `save`.
  * **Only active in Wii U Menu** *(default: `true`)* — Mantiene FTPiiU activo únicamente en el Menú de Wii U (puedes desactivarlo si alguna vez necesitas FTP dentro de un juego o app).
* Si abres el menú de configuración estando dentro de un juego con el modo activado, se mostrará el estado: `FTP paused (only active in Wii U Menu)`.

---

## Instalación / Installation

1. Descarga `ftpiiu.wps` desde la sección **Releases**.
2. Cópialo en tu tarjeta SD en:
   ```text
   sd:/wiiu/environments/aroma/plugins/ftpiiu.wps
   ```
   *(Reemplaza el `ftpiiu.wps` original si ya lo tenías instalado.)*
3. Requiere [WiiUPluginLoaderBackend](https://github.com/wiiu-env/WiiUPluginLoaderBackend) (`v0.4.0+` / WUPS `0.9.1`) en `sd:/wiiu/environments/aroma/modules/`.
4. Reinicia la Wii U en Aroma. Puedes conectarte por FTP al puerto `21` sin usuario ni contraseña (credenciales vacías) mientras estés en el Menú de Wii U.

---

## Compilación / Building

Requiere `devkitPPC`, `wut`, `wups` y `libmocha` (o el `Dockerfile` incluido):

```bash
git clone --recursive https://github.com/supermafari007/FTPiiU-MOD.git
cd FTPiiU-MOD
make
```

O con Docker:

```bash
docker build . -t ftpiiuplugin-builder
docker run -it --rm -v "${PWD}:/project" ftpiiuplugin-builder make
```

---

## Créditos / Credits

Este proyecto es una modificación basada en el trabajo original de:

* **[mtheall (Michael Theall)](https://github.com/mtheall/ftpd)** — Autor original de **ftpd**, el servidor FTP sobre el cual se construye este plugin.
* **[Maschell](https://github.com/Maschell)** y los colaboradores de **[wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin)** — Autores del port y plugin **ftpiiu** para Wii U / Aroma, así como de **WUPS**, **WUT** y **libmocha**.

---

## Licencia / License

Este proyecto se distribuye bajo la **GNU General Public License v3.0 (GPLv3)**, respetando y manteniendo la misma licencia del proyecto original (`ftpd` / `wiiu-env/ftpiiu_plugin`). Consulta el archivo [LICENSE](LICENSE) para más detalles.
