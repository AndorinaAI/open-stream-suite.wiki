# 🔑 Connect to Twitch / Conectar con Twitch

<p align="center">
  <a href="Connect-to-Twitch"><b>🇬🇧 English</b></a> | <b>🇪🇸 Español</b> · 📑 <a href="INDEX"><b>Índice</b></a><br>
  <i>(Haz clic abajo para cambiar de idioma / Click below to toggle your language)</i>
</p>

<details open>
<summary><b>🇬🇧 English — Twitch API & EventSub Configuration</b></summary>

### 1. Register App in Twitch Developer Console
1. Log into [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps).
2. Click **Register Your Application**.
3. Enter a name (e.g. `Open Stream Suite`).
4. **OAuth Redirect URL**: Enter exactly:
   `http://localhost:8080/callback`
5. Category: *Broadcasting Tool* or *Chat Integration*.
6. Click **Create**. Copy your **Client ID** and generate a **Client Secret**.

### 2. Storing Credentials
- Open the desktop launcher (or create `app/.env` from `app/.env.example`).
- Paste your `TWITCH_CLIENT_ID` and `TWITCH_CLIENT_SECRET`.
- Click **Connect with Twitch** to authenticate Twitch IRC chat and EventSub (follower alerts, subscriptions, raids, channel point rewards).

> [!CAUTION]
> **Security Warning:** Never share your `.env` or `.local_token` files, or expose secrets on live streams.

👉 Advanced webhook & tunnel guide: [`app/docs/DOMINIO_PROPIO_Y_WEBHOOKS.en.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/DOMINIO_PROPIO_Y_WEBHOOKS.en.md)

</details>

<details>
<summary><b>🇪🇸 Español — Configuración de API y EventSub de Twitch</b></summary>

### 1. Crear tu aplicación en Twitch Developer Console
1. Entra en [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) con tu cuenta de Twitch.
2. Pulsa en **Registrar tu aplicación**.
3. Pon un nombre (ej: `Open Stream Suite`).
4. **URL de redireccionamiento de OAuth**: pon exactamente:
   `http://localhost:8080/callback`
5. Categoría: *Herramienta de retransmisión* o *Integración de chat*.
6. Pulsa **Crear**. Obtendrás tu **Client ID** y genera un **Client Secret**.

### 2. Guardar credenciales
- Abre la app de escritorio (o edita `app/.env` copiando desde `app/.env.example`).
- Pega tu `TWITCH_CLIENT_ID` y `TWITCH_CLIENT_SECRET`.
- Pulsa en **Conectar con Twitch** para autorizar los permisos de chat IRC, EventSub (follows, subs, raids, recompensas de puntos del canal).

> [!CAUTION]
> **Seguridad:** Nunca compartas tu archivo `.env`, `.local_token` ni hagas capturas de pantalla de tus credenciales secretas.

👉 Guía avanzada para túneles y webhooks: [`app/docs/DOMINIO_PROPIO_Y_WEBHOOKS.md`](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/DOMINIO_PROPIO_Y_WEBHOOKS.md)

</details>
