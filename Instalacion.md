# 📦 Installation & Startup / Instalación e Inicio

<p align="center">
  <a href="Installation"><b>🇬🇧 English</b></a> | <b>🇪🇸 Español</b> · 📑 <a href="INDEX"><b>Índice</b></a><br>
  <i>(Haz clic abajo para cambiar de idioma / Click below to toggle your language)</i>
</p>

<details open>
<summary><b>🇬🇧 English — Installation and Getting Started</b></summary>

### 1. Automated Installation
Dedicated platform installers are available in the repository root:

- 🐧 **Linux**: Run `./Linux/install.sh` in your terminal
- 🪟 **Windows**: Double-click `Windows\install.bat`
- 🍎 **macOS**: Double-click `Mac/install.command`

The installer prepares the Python virtual environment under `app/venv/`, installs requirements (`aiohttp`, `websockets`, `requests`, `Pillow`), and creates desktop shortcuts.

### 2. Launching Open Stream Suite
Execute your operating system launcher:
- 🐧 **Linux**: `Linux/Iniciar Open Stream Suite.sh`
- 🪟 **Windows**: `Windows/Iniciar Open Stream Suite.bat`
- 🍎 **macOS**: `Mac/Iniciar Open Stream Suite.command`

The launcher provides a system tray icon, live server log monitor, and 1-click access to the **Web Control Panel** (`http://localhost:8080/alerts/panel.html`).

> [!NOTE]
> Open Stream Suite is developed primarily on **GNU/Linux**. Community testing and feedback are essential for Windows and macOS. If you spot any issue, please [open an issue](https://github.com/AndorinaAI/open-stream-suite/issues)!

👉 Full repository guide: [`app/docs/INSTALLATION_AND_STARTUP.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/INSTALLATION_AND_STARTUP.md)

</details>

<details>
<summary><b>🇪🇸 Español — Guía de Instalación y Puesta en Marcha</b></summary>

### 1. Instalación Automática
El proyecto incluye instaladores dedicados por sistema operativo en la raíz:

- 🐧 **Linux**: Abre la terminal y ejecuta `./Linux/install.sh`
- 🪟 **Windows**: Haz doble clic en `Windows\install.bat`
- 🍎 **macOS**: Haz doble clic en `Mac/install.command`

El instalador creará el entorno virtual Python en `app/venv/`, instalará las dependencias necesarias (`aiohttp`, `websockets`, `requests`, `Pillow`) y configurará los accesos directos.

### 2. Iniciar la Suite
Ejecuta el lanzador de tu plataforma:
- 🐧 **Linux**: `Linux/Iniciar Open Stream Suite.sh`
- 🪟 **Windows**: `Windows/Iniciar Open Stream Suite.bat`
- 🍎 **macOS**: `Mac/Iniciar Open Stream Suite.command`

Se abrirá la aplicación de escritorio con la consola del servidor, bandeja del sistema (*tray*) y botón directo para abrir el **Panel de Control** en tu navegador (`http://localhost:8080/alerts/panel.html`).

> [!NOTE]
> Desarrollamos activamente en **GNU/Linux**. El soporte y refinamiento en Windows y macOS se nutre del feedback de la comunidad. ¡Si detectas cualquier detalle en esos sistemas, [abre una issue](https://github.com/AndorinaAI/open-stream-suite/issues)!

👉 Documentación completa en el repo: [`app/docs/INSTALACION_E_INICIO.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/INSTALACION_E_INICIO.md)

</details>
