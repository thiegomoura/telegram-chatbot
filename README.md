# Telegram Chatbot Workflow

This repository contains a Telegram chatbot that uses the OpenWeather API to provide weather information.

## Chatbot Description

The chatbot allows users to check current weather conditions for a given location. Users can interact with the bot by sending messages and receiving real-time replies.

## Import Instructions

1. **Clone the repository**:

   ```bash
   git clone <REPOSITORY_URL>
   cd n8n-telegram-bot
   ```

2. **Import the workflow**:
   - Open the n8n UI.
   - Go to the workflows section and click "Import".
   - Select the exported file `workflow-telegram-chatbot.json`.

## Credentials Setup

To run the chatbot, you must provide your Telegram and OpenWeather credentials. Follow these steps:

1. **Telegram**:
   - Create a bot with BotFather.
   - Copy the bot token and set it in `TELEGRAM_BOT_TOKEN`.

2. **OpenWeather**:
   - Create an OpenWeather account and get your API key.
   - Set the key in `OPENWEATHER_API_KEY`.

3. **ngrok**:
   - Create an ngrok account and generate your authtoken.
   - Set the token in `NGROK_AUTHTOKEN`.
   - Also set the public ngrok URL in `WEBHOOK_URL`.

## Expected Variables

- `OPENWEATHER_API_KEY`: OpenWeather API key.
- `TELEGRAM_BOT_TOKEN`: Telegram bot token.
- `NGROK_AUTHTOKEN`: ngrok authentication token.
- `WEBHOOK_URL`: Public ngrok URL used by n8n.

## Environment File

1. Copy the example:

   ```bash
   cp .env.example .env
   ```

2. Fill in the `.env` file with your keys.

## Start the Containers

1. Start the services in the background:

   ```bash
   docker compose up -d
   ```

2. Follow logs:

   ```bash
   docker compose logs -f
   ```

3. Stop the services:

   ```bash
   docker compose down
   ```

## n8n Address

After the containers are running, n8n is available at:

- http://localhost:5678

## ngrok Address

The ngrok public URL is defined in `.env` via `WEBHOOK_URL`. Update it whenever the domain changes.
