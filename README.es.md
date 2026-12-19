[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Sistema de actualizaciones</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Repositorio oficial para la entrega de parches y componentes de la modificación <strong>Oblivion Lost Remake</strong>.
</p>

---

## Instalación de actualizaciones

### A través del lanzador (recomendado)
1. Ejecute OLR_Launcher.exe desde la carpeta raíz del juego.
2. Haga clic en Buscar actualizaciones y confirme la instalación.

### Manualmente
1. Descargue el archivo olr_hotfix_cumulative.7z más reciente desde la página de [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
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
* **Discord**: [Unirse al servidor](https://discord.gg/4k4xDZcte)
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
