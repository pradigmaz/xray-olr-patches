<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> <strong>Español</strong> <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Sistema de actualizaciones</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%C3%9Altimo%20parche&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-Comunidad-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-Hilo%20del%20mod-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Repositorio oficial para la entrega de parches, hotfixes y componentes de la modificación <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Instalación de actualizaciones

### A través del lanzador (recomendado)
1. Si aún no tienes el lanzador, descarga la versión actual y colócala directamente en la **carpeta raíz del juego** (junto a `fsgame.ltx` y la carpeta `binaries/`):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, solo RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Todos los lanzamientos: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Ejecute `OLR_Launcher.exe` (o `OLR_Launcher.AppImage` en Linux) desde la carpeta raíz del juego.
3. Haga clic en Buscar actualizaciones y confirme la instalación.

> [!NOTE]
> **Compatibilidad con Linux**: probado en **Fedora** y **Linux Mint** (familia Ubuntu). **SteamOS / Steam Deck** tiene soporte experimental (detecta automáticamente Steam Proton + Steam Linux Runtime Sniper), aún no probado en hardware real.
> **Nota de ejecución**: marque como ejecutable (`chmod +x OLR_Launcher.AppImage`); si falta FUSE2 en versiones recientes de Ubuntu/Mint, instale `libfuse2t64` o ejecute con `--appimage-extract-and-run`.

### Manualmente
1. Descargue el archivo OLR_3.x.x.x_Hotfix.7z más reciente desde la página de [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
2. Extraiga el contenido en la carpeta raíz del juego, reemplazando los archivos existentes.

> [!NOTE]
> Al descomprimir manualmente, la reversión automática del parche mediante el lanzador no está disponible.

---

## Características de OLR_Launcher.exe

* **Instalación transaccional** — verificación de integridad de archivos mediante SHA-256 antes de aplicar el parche.
* **Reversión de parches** — regreso al estado funcional anterior del juego con un solo clic.
* **Recuperación de emergencia** — restauración de archivos tras un corte de red, fallo o bloqueo del antivirus.
* **Actualización automática** — actualización independiente del propio lanzador sin volver a descargar el juego.
* **Configuración de inicio** — selección de renderizador, parámetros de lanzamiento y recopilación rápida de diagnósticos.

---

## Informes de errores

Si encuentra un fallo o error, escríbanos en cualquiera de los canales oficiales:
* **Discord**: [Unirse al servidor](https://discord.gg/HsgncjhMwU)
* **Foro AP-PRO**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Qué adjuntar al informe

| Material | Dónde encontrarlo | Cuándo es necesario |
| :--- | :--- | :--- |
| **Registro del juego** | _appdata_\logs\xray_*.log (o ...\x64\xray_*.log) | Siempre |
| **Volcado de fallo** | _appdata_\logs\*.mdmp | Al cerrarse hacia el escritorio |
| **Partida guardada** | Par .sav + .dds de _appdata_\savedgames\ | En errores de misiones, lógica o bloqueos |
| **Descripción** | Qué hacía antes del fallo y en qué ubicación | Siempre |

> [!IMPORTANT]
> Los informes sin registros, volcados o descripción de las condiciones de reproducción no serán revisados.
