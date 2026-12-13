# My First Slack Bot

A Slack bot I made while learning Node.js, and my first Hack Club project. 

## What it does

The bot listens for a few slash commands in #bot-spam, where it's been added:

- `/slk-catfact` – replies with a random cat fact
- `/slk-joke` – replies with a joke
- `/slk-ping` or `/slk` – tells you the bot is alive and how fast it answered in ms
- `/slk-help` – lists all of the above 

## Demo

The bot is running 24/7 in the Hack Club workspace. Open the demo channel [#bot-spam](https://hackclub.slack.com/archives/C0P5NE354) and type any of the commands above, for example `/slk-catfact`.

## How to run it yourself

1. Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps) and turn on **Socket Mode**.
2. Add the slash commands listed above (`/slk`, `/slk-ping`, `/slk-catfact`, `/slk-joke`, `/slk-help`).
3. Install the app to your workspace and copy the **Bot token** (`xoxb-...`) and an **App-level token** (`xapp-...`).
4. Set up and start the bot:

```bash
git clone https://github.com/suisbetter/Slack-Bot.git
cd Slack-Bot
cp .env.example .env      # then paste your two tokens into .env
npm install
npm start
```

When it's running you'll see `bot is running!` in the terminal. Never commit your `.env` file; it's already in `.gitignore`.

## Using it

Type `/slk` followed by `-catfact`, `-joke`, `-ping`, or `-help`, for example `/slk-catfact`, and the bot replies in the channel.
