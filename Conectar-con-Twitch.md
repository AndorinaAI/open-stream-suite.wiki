# Conectar con Twitch
[English](Connect-to-Twitch)

1. Crea una app en https://dev.twitch.tv/console/apps
2. Redirect URI: `http://localhost:8080/callback`
3. Copia `app/.env.example` a `app/.env` y rellena `TWITCH_CLIENT_ID` y `TWITCH_CLIENT_SECRET`
4. ⚠️ **Nunca subas ni compartas `.env`**

Dominio propio y webhooks: [guía](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/DOMINIO_PROPIO_Y_WEBHOOKS.md)
