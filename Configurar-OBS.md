# 🎬 Configure OBS Studio / Configurar OBS Studio

<p align="center">
  <a href="Configure-OBS"><b>🇬🇧 English</b></a> | <b>🇪🇸 Español</b> · 📑 <a href="INDEX"><b>Índice</b></a><br>
  <i>(Haz clic abajo para cambiar de idioma / Click below to toggle your language)</i>
</p>

<details open>
<summary><b>🇬🇧 English — Scene & Source Setup in OBS Studio</b></summary>

### 1. Base Canvas
1. In **OBS Studio**, navigate to **Settings** ➜ **Video**.
2. Set both **Base (Canvas) Resolution** and **Output Resolution** to **`1920x1080`**.

### 2. Adding Scenes and Browser Sources
1. In your desired scene (e.g., `GAME`, `CHILL`, `MAKER`), add a new **Browser Source**.
2. Use the local URL served by your backend:
   `http://localhost:8080/streamthemes/Gamer_Pro_Pack/overlays/gameplay_hud/index.html` (or select from catalog).
3. Set **Width: 1920** and **Height: 1080**.
4. Order the overlay source **above** your game capture or webcam sources.

### 3. True Transparency
All broadcast overlays feature genuine alpha channel transparency. Webcams, terminals, and games sit underneath without muddy dark tint filters.

### 4. Programmed Overlays & Floating Draggable HUDs
- If an overlay includes interactive HUDs (such as the speedrun splits stopwatch `#oss-speedrun-control` or Pomodoro timer), right-click the source in OBS and select **Interact**.
- You can trigger splits, start/stop timers, and drag the HUD handle `⋮⋮` anywhere on screen so it never obstructs critical gameplay or cameras.

👉 Exact pixel dimensions guide in repo: [`app/docs/OBS_SETUP.en.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/OBS_SETUP.en.md)

</details>

<details>
<summary><b>🇪🇸 Español — Configuración de Escenas y Fuentes en OBS</b></summary>

### 1. Lienzo Base
1. En **OBS Studio**, abre **Ajustes** ➜ **Vídeo**.
2. Configura tanto la **Resolución de la base (Lienzo)** como la **Resolución de salida** en **`1920x1080`**.

### 2. Añadir Escenas y Fuentes de Navegador (*Browser Sources*)
1. En la escena que desees (ej: `GAME`, `CHILL`, `MAKER`), añade una nueva **Fuente de Navegador**.
2. Marca la casilla **Archivo local** o utiliza la URL local servida por el servidor:
   `http://localhost:8080/streamthemes/Gamer_Pro_Pack/overlays/gameplay_hud/index.html` (o la ruta que elijas en el catálogo).
3. Establece **Ancho: 1920** y **Alto: 1080**.
4. Coloca la fuente de la overlay **por encima** de tu captura de juego o cámaras.

### 3. Fondos Transparentes Reales
Todas las overlays de directo tienen fondo verdaderamente transparente para que tus cámaras, terminales o gameplay se vean debajo sin ningún filtro oscuro artificial.

### 4. Overlays Programadas y Menús Flotantes (*Draggables*)
- Si una overlay incluye controles flotantes (como el cronómetro de splits `#oss-speedrun-control` o el temporizador Pomodoro), haz clic derecho sobre la fuente en OBS y pulsa **Interactuar** (*Interact*).
- Podrás hacer clic en los botones, pausar o pulsar tramos (*splits*), y arrastrar el menú con el asa `⋮⋮` para que no tape tu juego ni tu cámara.

👉 Guía de medidas exactas en el repo: [`app/docs/OBS_SETUP.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/OBS_SETUP.md)

</details>
