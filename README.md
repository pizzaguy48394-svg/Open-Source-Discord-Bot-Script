# Timeline Studios Bot

Welcome to **Timeline Studios Bot**, a Discord bot created for the Timeline Studios community.

The bot includes moderation tools, server information commands, member information commands, and a terminal interface. It can be used in multiple Discord servers.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or newer
- A Discord account
- A Discord application and bot created in the [Discord Developer Portal](https://discord.com/developers/applications)
- Permission to invite the bot to the servers where you want to use it

## Installation

### 1. Install Python

Download Python from:

https://www.python.org/downloads/

During installation, enable **Add Python to PATH**.

Check that Python is installed by opening Command Prompt and running:

```bash
python --version
```

### 2. Install the required packages

Open Command Prompt in the folder containing the bot files and run:

```bash
python -m pip install discord.py python-dotenv
```

### 3. Configure the bot

Create a file named `.env` in the same folder as `cool.py`.

Put this inside:

```env
DISCORD_TOKEN=YOUR_BOT_TOKEN
```

Replace `YOUR_BOT_TOKEN` with your bot's token from the Discord Developer Portal.

**IMPORTANT:** Never share your bot token or upload your `.env` file to GitHub.

### 4. Invite the bot

In the Discord Developer Portal:

1. Open your application.
2. Go to OAuth2 → URL Generator.
3. Select the `bot` and `applications.commands` scopes.
4. Select the permissions the bot needs.
5. Open the generated invite link.
6. Invite the bot to your Discord server.

The bot must be invited to every server where you want to use it. It can operate in multiple servers simultaneously.

### 5. Start the bot

Run:

```bash
python cool.py
```

The bot should log in and display its connection information.

## Slash Commands

| Command | Description |
|---|---|
| `/help` | Shows the bot's help information |
| `/ping` | Checks the bot's response time |
| `/send` | Sends a message to a selected channel |
| `/dm` | Sends a direct message to a selected member |
| `/remove` | Removes a selected role from a member after confirmation |
| `/serverinfo` | Displays server information |
| `/userinfo` | Displays information about a member |

Some commands require specific Discord permissions.

## Terminal Commands

The bot also includes a terminal interface.

| Command | Description |
|---|---|
| `help` | Shows available terminal commands |
| `servers` | Lists servers the bot is connected to |
| `channels` | Lists channels in a selected server |
| `send` | Sends a message to a selected channel |
| `dm` | Sends a direct message to a selected user |
| `status` | Displays the bot's connection status |
| `exit` | Closes the bot |

## Permissions

The bot may require the following permissions:

- View Channels
- Send Messages
- Read Message History
- Manage Messages
- Manage Roles
- Use Application Commands

For role removal to work, the bot's highest role must be above the role it is trying to remove.

The person using the moderation command must also have the required permissions and role hierarchy.

## Multiple Server Support

Timeline Studios Bot is designed to work across multiple Discord servers.

- It is not locked to one server.
- It can be invited to multiple servers.
- Slash commands are registered globally.
- Commands are available in servers where the bot has been installed and has the required permissions.

Global slash commands may take some time to appear after the bot is first started.

## Project Files

Your folder should look like this:

```text
Timeline-Studios-Bot/
│
├── cool.py
├── .env
└── requirements.txt
```

The `requirements.txt` file should contain:

```text
discord.py
python-dotenv
```

Install everything listed in that file with:

```bash
python -m pip install -r requirements.txt
```

## Troubleshooting

**Bot says no token found**

- Make sure `.env` is in the same folder as `cool.py`.
- Make sure the file is named `.env`, not `.env.txt`.
- Check that `DISCORD_TOKEN` is spelled correctly.

**Bot says Improper token or Unauthorized**

- Check that you copied the bot token correctly.
- If the token was exposed, reset it in the Developer Portal.

**Slash commands are not appearing**

- Make sure the bot was invited with the `applications.commands` scope.
- Restart the bot.
- Allow time for global commands to update.

**Bot cannot remove a role**

- Make sure it has Manage Roles permission.
- Make sure its highest role is above the role being removed.

## About Timeline Studios

Timeline Studios is a development community focused on Roblox projects, development resources, and learning.

**Project:** Timeline Studios Bot  
**Platform:** Discord  
**Language:** Python  
**Library:** discord.py
