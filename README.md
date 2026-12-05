# Schedy

Schedy parses event descriptions and can add events to Google Calendar. The Telegram bot and the local calendar demo have separate setup steps.

## Local credentials

- **Telegram bot:** copy `server/.env.example` to `server/.env`. Set `BOT_TOKEN` to a new token from BotFather and fill in the web app and HTTPS webhook URLs for your deployment. Keep `.env` local; the template must not contain a valid token.
- **Google Calendar demo:** in your own Google Cloud project, enable the Google Calendar API and create an OAuth client of type **Desktop app**. Put the downloaded JSON in `server/ML/config/credentials.json`. If the OAuth app is in testing, add your own account as a test user. Run the calendar demo from `server/ML` so its relative `config/` paths resolve. The first authorization creates `config/token.json` locally. Never commit either JSON file. Only authorize an account whose calendar you intend to use.

Removing credentials from the latest Git revision does not revoke them. If a valid token or client secret was exposed, revoke the associated access and replace the old credential in the provider's settings before using the app again.
