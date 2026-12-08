# Timeline Studios Discord Bot Script

## About This Project

This Discord bot script was created by **Timeline Studios**.

The Python (`.py`) file, bot commands, and source code were all developed by Timeline Studios.

We are making this script available for other people to use for their own Discord bots. You do not need to own or be part of Timeline Studios to use it.

You can configure the script with your own Discord bot token, invite your bot to your own servers, and use the included commands.

**Credits and Ownership**

- **Script creator:** Timeline Studios
- **Code:** Created by Timeline Studios
- **Commands:** Created by Timeline Studios
- **Language:** Python
- **Library:** discord.py

Please give credit to Timeline Studios when sharing or redistributing the original script.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or newer
- A Discord account
- Your own Discord application and bot token

## Installation

1. Install Python from https://www.python.org/downloads/
2. Make sure Python is added to PATH.
3. Open Command Prompt in the bot folder.
4. Install the required packages:

```bash
python -m pip install discord.py python-dotenv
```

5. Create a `.env` file next to `cool.py`.
6. Add your own bot token:

```env
DISCORD_TOKEN=YOUR_BOT_TOKEN
```

7. Start the bot:

```bash
python cool.py
```

## Discord Slash Commands

| Command | Description |
|---|---|
| `/help` | Shows available commands |
| `/ping` | Checks bot response time |
| `/send` | Sends a message to a channel |
| `/dm` | Sends a direct message to a member |
| `/remove` | Removes a role after confirmation |
| `/serverinfo` | Shows server information |
| `/userinfo` | Shows member information |

## Terminal Commands

| Command | Description |
|---|---|
| `help` | Shows terminal commands |
| `servers` | Lists connected servers |
| `channels` | Lists server channels |
| `send` | Sends a channel message |
| `dm` | Sends a direct message |
| `status` | Shows bot status |
| `exit` | Closes the bot |

## Using It for Your Own Bot

This script is not locked to Timeline Studios.

You can use it with your own Discord application and bot token. You can also invite your bot to multiple servers.

Remember that your bot must be invited to each server where you want to use it.

**Important:** Never share your bot token or upload your `.env` file publicly.

---

**Created and developed by Timeline Studios.**
