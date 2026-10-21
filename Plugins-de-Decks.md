# 🎛️ Deck Plugins / Plugins para Decks

<p align="center">
  <a href="Deck-Plugins"><b>🇬🇧 English</b></a> | <b>🇪🇸 Español</b> · 📑 <a href="INDEX"><b>Índice</b></a><br>
  <i>(Haz clic abajo para cambiar de idioma / Click below to toggle your language)</i>
</p>

<details open>
<summary><b>🇬🇧 English — Hardware Controllers (Stream Deck, Ajazz, Companion)</b></summary>

### 1. Supported Devices
Native hardware integrations reside in [`plugins/`](https://github.com/AndorinaAI/open-stream-suite/tree/main/plugins):
- **Elgato Stream Deck**: Native `.sdPlugin` in `plugins/stream_deck/`.
- **Ajazz AKP05**: Comprehensive integration with 10 LCD keys, panoramic touch strip, and 4 analog knobs in `plugins/ajazz/`.
- **Ajazz AKP153 / AKP03 / AKP846**: Key profiles and CLI bridge.
- **OpenDeck & Bitfocus Companion**: Pre-mapped controller page connected via local HTTP/WebSocket API.

### 2. Local Network Security (`DECK_TOKEN`)
- By default, the server binds to `127.0.0.1` (localhost only).
- To control the suite from an external deck or tablet on your LAN:
  1. Open `app/.env` (or configure via the desktop launcher).
  2. Set `SERVER_HOST=0.0.0.0`.
  3. Define a secret key in `DECK_TOKEN=your_secure_token`.
  4. Endpoints `/api/deck/*` will reject any unauthenticated LAN requests.

👉 Integration and API guide: [`app/docs/GUIA_INTEGRACION_DECKS.en.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/GUIA_INTEGRACION_DECKS.en.md)

</details>

<details>
<summary><b>🇪🇸 Español — Control por Hardware (Stream Deck, Ajazz, Companion)</b></summary>

### 1. Controladores Soportados
La suite cuenta con integración nativa en [`plugins/`](https://github.com/AndorinaAI/open-stream-suite/tree/main/plugins):
- **Elgato Stream Deck**: Plugin nativo `.sdPlugin` en `plugins/stream_deck/`.
- **Ajazz AKP05**: Soporte completo para 10 teclas LCD, barra táctil panorámica y 4 diales rotatorios analógicos en `plugins/ajazz/`.
- **Ajazz AKP153 / AKP03 / AKP846**: Perfiles de teclas y puente CLI.
- **OpenDeck & Bitfocus Companion**: Página de botones preconfigurada con conexión HTTP/WebSocket.

### 2. Seguridad en Red Local (`DECK_TOKEN`)
- Por defecto, el servidor solo escucha en `127.0.0.1` (tu propio equipo).
- Para conectar un deck o tableta desde otro ordenador en tu red local:
  1. Abre `app/.env` (o configúralo desde el lanzador de escritorio).
  2. Define `SERVER_HOST=0.0.0.0`.
  3. Establece una clave secreta en `DECK_TOKEN=tu_clave_secreta`.
  4. Los endpoints `/api/deck/*` rechazarán peticiones de red que no incluyan este token.

👉 Guía de integración paso a paso: [`app/docs/GUIA_INTEGRACION_DECKS.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/GUIA_INTEGRACION_DECKS.md)

</details>
