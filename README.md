# AlsManagerBot · Telegram group management

This project pairs an aiogram bot with a FastAPI dashboard and a Vue frontend. The bot routes incoming Telegram events to handlers, while the dashboard provides a separate interface for group administration.

## Explore the code

| Task | Start here |
| --- | --- |
| Follow bot startup and handler registration | [bot.py](bot.py) |
| Inspect the plugin loader | [core/plugin_manager.py](core/plugin_manager.py) |
| Understand group moderation | [Group handler](handlers/group_moderator.py) and [security module](modules/security) |
| Trace the dashboard | [FastAPI entry point](dashboard.py) and [Vue application](frontend) |
| Review storage behavior | [Database module](database.py) |

## Local development

Use a disposable checkout with an empty local database, a dedicated test bot and a group you administer. Review the configuration, storage paths and logging destinations before startup. Keep tokens outside version control and never reuse a live chat database or a production session for testing.

Install the Python dependencies inside a virtual environment. The frontend uses Node.js and npm.

```bash
python -m venv .venv
# Activate .venv in the current shell before continuing.
python -m pip install -r requirements.txt
cd frontend
npm install
npm run dev
```

Once the test configuration is in place, run `python dashboard.py` and `python bot.py` in separate terminals from the repository root. Each terminal needs the virtual environment activated.

## First check

Use synthetic messages in the test group to check how a normal message and a message subject to a moderation rule reach the appropriate handler. Review [test_bot.py](test_bot.py) for external dependencies before running it. Keep personal messages and credentials out of issue reports.
