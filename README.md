# FTPiiU MOD (Wii U Menu Only Mode)

**Language:** **English** | [Español](#español)

**FTPiiU MOD** is a modified variant of [wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin) for the Wii U **Aroma** environment, designed to coexist cleanly with **3Dii U** (3DS ports) and other resource-intensive or system-sensitive games and homebrew (CPU2 threads, network sockets, `nn::ac`, and Mocha/FSA mounts).

---

## What's Different?

* **Active only in the Wii U Menu by default (`Only active in Wii U Menu = true`):**
  * **In the Wii U Menu:** the FTP server runs normally on port `21`.
  * **When launching any game, homebrew, or 3DS port (such as 3Dii U):** upon leaving the Wii U Menu, the FTP server cleanly stops, releases its CPU2 thread, unmounts Mocha paths, and calls `Mocha_DeInitLibrary()`. While outside the Wii U Menu, the plugin does not initialize `nn::ac`, Mocha, or network sockets.
  * **When returning to the Wii U Menu:** the FTP server automatically starts back up and becomes available again.
* **Configurable at any time** from the Aroma plugin menu (`L` + `D-Pad Down` + `SELECT` → `ftpiiu`):
  * **Enable ftpd** *(default: `true`)* — Enables or disables the FTP server.
  * **Allow access to system files** *(default: `false`)* — Grants access to system storage in addition to the SD card (`/fs/vol/external01/`), `content`, and `save`.
  * **Only active in Wii U Menu** *(default: `true`)* — Keeps FTPiiU active exclusively while in the Wii U Menu (disable this if you ever need FTP inside a game or app).
* Opening the config menu inside a game while Menu-Only mode is enabled displays: `FTP paused (only active in Wii U Menu)`.

## Installation

1. Download `ftpiiu.wps` (or the SD-ready `.zip`) from the [Releases](https://github.com/supermafari007/FTPiiU-MOD/releases) page.
2. Copy `ftpiiu.wps` to your SD card at:
   ```text
   sd:/wiiu/environments/aroma/plugins/ftpiiu.wps
   ```
   *(Replace the original `ftpiiu.wps` if you already had it installed.)*
3. Requires [WiiUPluginLoaderBackend](https://github.com/wiiu-env/WiiUPluginLoaderBackend) (`v0.4.0+` / WUPS `0.9.1`) in `sd:/wiiu/environments/aroma/modules/`.
4. Reboot your Wii U into Aroma. Connect via FTP on port `21` with empty credentials while in the Wii U Menu.

## Building

Requires `devkitPPC`, `wut`, `wups`, and `libmocha` (or the included `Dockerfile`):

```bash
git clone --recursive https://github.com/supermafari007/FTPiiU-MOD.git
cd FTPiiU-MOD
make
```

Or with Docker:

```bash
docker build . -t ftpiiuplugin-builder
docker run -it --rm -v "${PWD}:/project" ftpiiuplugin-builder make
```

## Credits

This project is a derivative modification based on the original work of:

* **[mtheall (Michael Theall)](https://github.com/mtheall/ftpd)** — Original author of **ftpd**, the FTP server powering this plugin.
* **[Maschell](https://github.com/Maschell)** and the **[wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin)** contributors — Authors of the Wii U / Aroma **ftpiiu** plugin, as well as **WUPS**, **WUT**, and **libmocha**.

## License

Licensed under the **GNU General Public License v3.0 (GPLv3)**, preserving the license of the original upstream projects (`ftpd` / `wiiu-env/ftpiiu_plugin`). See [LICENSE](LICENSE) for details.

---

# Español

**FTPiiU MOD** es una variante modificada de [wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin) para el entorno **Aroma** de Wii U, pensada para coexistir sin conflictos con **3Dii U** (ports de 3DS) y con otros juegos o programas exigentes o sensibles a recursos del sistema (hilos en CPU2, sockets de red, `nn::ac` y montajes de Mocha/FSA).

## ¿Qué cambia en esta variante?

* **Activo solo en el Menú de Wii U por defecto (`Only active in Wii U Menu = true`):**
  * **En el Menú de Wii U:** el servidor FTP funciona con normalidad en el puerto `21`.
  * **Al iniciar cualquier juego, homebrew o port 3DS (como 3Dii U):** al salir del Menú de Wii U, el servidor FTP se detiene limpiamente, libera su hilo en CPU2, desmonta las rutas de Mocha y ejecuta `Mocha_DeInitLibrary()`. Mientras estés fuera del Menú de Wii U, el plugin no inicializa `nn::ac`, Mocha ni sockets.
  * **Al regresar al Menú de Wii U:** el servidor FTP vuelve a estar disponible automáticamente.
* **Configurable en cualquier momento** desde el menú de plugins de Aroma (`L` + `Cruceta Abajo` + `SELECT` → `ftpiiu`):
  * **Enable ftpd** *(por defecto: `true`)* — Activa o desactiva el servidor FTP.
  * **Allow access to system files** *(por defecto: `false`)* — Permite acceso a archivos del sistema además de la SD (`/fs/vol/external01/`), `content` y `save`.
  * **Only active in Wii U Menu** *(por defecto: `true`)* — Mantiene FTPiiU activo únicamente en el Menú de Wii U (puedes desactivarlo si alguna vez necesitas FTP dentro de un juego o app).
* Si abres el menú de configuración estando dentro de un juego con este modo activado, se mostrará: `FTP paused (only active in Wii U Menu)`.

## Instalación

1. Descarga `ftpiiu.wps` (o el `.zip` listo para la SD) desde la sección [Releases](https://github.com/supermafari007/FTPiiU-MOD/releases).
2. Cópialo en tu tarjeta SD en:
   ```text
   sd:/wiiu/environments/aroma/plugins/ftpiiu.wps
   ```
   *(Reemplaza el `ftpiiu.wps` original si ya lo tenías instalado.)*
3. Requiere [WiiUPluginLoaderBackend](https://github.com/wiiu-env/WiiUPluginLoaderBackend) (`v0.4.0+` / WUPS `0.9.1`) en `sd:/wiiu/environments/aroma/modules/`.
4. Reinicia la Wii U en Aroma. Puedes conectarte por FTP al puerto `21` sin usuario ni contraseña (credenciales vacías) mientras estés en el Menú de Wii U.

## Créditos y Licencia

* Basado en **[ftpd](https://github.com/mtheall/ftpd)** por **mtheall (Michael Theall)** y **[wiiu-env/ftpiiu_plugin](https://github.com/wiiu-env/ftpiiu_plugin)** por **Maschell** y colaboradores de **wiiu-env**.
* Distribuido bajo la licencia **GNU General Public License v3.0 (GPLv3)** (consulta [LICENSE](LICENSE)).
