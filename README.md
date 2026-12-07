# Modular Discord Bot

A Discord bot built from small modules (cogs) on discord.py. Modules can be loaded, unloaded and reloaded while the bot is running, and their on/off state survives a restart.

It was written for a Space Station 13 (BYOND) game server: the bot polls the server over the BYOND Topic protocol and posts the round status to a channel.

## Modules

| Module | What it does |
| :-- | :-- |
| `roundstatus` | Polls the game server every 35 seconds, keeps a round status embed up to date (players, round time) and pings a role when a new round starts |
| `whitelist` | Adds and removes players in the server whitelist. Only for listed roles |
| `status` | `!modstatus` shows which modules are loaded |
| `dropdownmenu` | Example of a dropdown menu |
| `embedded` | Sends a prepared embed |
| `hello` | Smoke test module |

Owner-only commands in the core: `!load <module>`, `!unload <module>`, `!reload <module>`.

## Run

```bash
pip install -r requirements.txt
cp settings/config.yaml.example settings/config.yaml
# put the bot token into settings/config.yaml
python main.py
```

Optional environment variables:

- `DISORD_CONFIG_PATH` is the path to the config, `./settings/config.yaml` by default.
- `TENOR_API_KEY` adds a random GIF to the round status embed. Without it the embed is sent without a GIF.

Channel and role IDs are set in the module files (`modules/roundstatus.py`, `modules/whitelist.py`).

## Adding a module

Drop a file into `modules/` with a cog class and an `async def setup(bot)` function. On the next start the bot loads it and saves its state to `settings/module_state.yaml`.

## Authors

Written together with [ROKBAS](https://github.com/ROKBAS).
