# Connect to Twitch

**English** · [Español](Conectar-con-Twitch)
1. Create an app at https://dev.twitch.tv/console/apps
2. Set the Redirect URI to `http://localhost:8080/callback`
3. Copy `app/.env.example` to `app/.env` and fill in `TWITCH_CLIENT_ID` and `TWITCH_CLIENT_SECRET`
4. ⚠️ **Never commit or share `.env`**

Custom domain and webhooks: [guide](https://github.com/AndorinaAI/open-stream-suite/blob/main/app/docs/CUSTOM_DOMAIN_AND_WEBHOOKS.md)
