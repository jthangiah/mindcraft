# Mindcraft Setup Guide for macOS

A step-by-step guide to playing Minecraft on your Mac with an AI bot that can build things for you.

---

## Step 1: Install Prerequisites

### Minecraft Java Edition
- Purchase and install from [minecraft.net](https://www.minecraft.net/en-us/store/minecraft-java-bedrock-edition-pc)
- Version **1.21.6** is recommended (up to v1.21.11 supported)
- Make sure it's **Java Edition**, not Bedrock

### Node.js
- Install Node.js v18 or v20 LTS
- Option A: Download from [nodejs.org](https://nodejs.org/)
- Option B: Install via Homebrew:
  ```bash
  brew install node
  ```
- Verify installation:
  ```bash
  node --version
  ```

### API Key
You need at least one API key from a supported provider:

| Provider | Key Name | Get a Key |
|----------|----------|-----------|
| OpenAI | `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com/) |
| Anthropic (Claude) | `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com/) |
| Google (Gemini) | `GEMINI_API_KEY` | [ai.google.dev](https://ai.google.dev/) |
| DeepSeek | `DEEPSEEK_API_KEY` | [platform.deepseek.com](https://platform.deepseek.com/) |

You only need **one** of these.

---

## Step 2: Set Up Mindcraft

Open Terminal and navigate to the mindcraft directory:

```bash
cd /Volumes/Developer/repos/games/mindcraft
```

Install dependencies:

```bash
npm install
```

If you get errors during install, check the [FAQ](FAQ.md) for macOS-specific troubleshooting.

---

## Step 3: Configure Your API Key

1. Copy the example keys file:
   ```bash
   cp keys.example.json keys.json
   ```

2. Open `keys.json` in a text editor and add your API key. For example, if using Claude:
   ```json
   {
     "ANTHROPIC_API_KEY": "sk-ant-your-key-here"
   }
   ```
   Or if using OpenAI:
   ```json
   {
     "OPENAI_API_KEY": "sk-your-key-here"
   }
   ```

---

## Step 4: Configure the Bot Profile

1. Open `andy.json` (the default bot profile) in a text editor.

2. Set the `model` field to match the API key you added. Examples:
   - For Anthropic: `"model": "claude-sonnet-4-6"`
   - For OpenAI: `"model": "gpt-4o"`
   - For Google: `"model": "gemini-2.5-pro"`

3. You can also change the bot's `"name"` if you want.

---

## Step 5: Start Minecraft and Open to LAN

1. Launch **Minecraft Java Edition**
2. Click **Singleplayer**
3. Create a new world (or open an existing one)
   - **Creative mode** is recommended for building
   - **Peaceful difficulty** avoids mobs interrupting
4. Once in the world, press **Esc**
5. Click **Open to LAN**
6. Set the port to **55916**
7. Click **Start LAN World**

> Keep Minecraft running — the bot will connect to this world.

---

## Step 6: Launch the Bot

In a **separate Terminal window**, run:

```bash
cd /Volumes/Developer/repos/games/mindcraft
node main.js
```

The bot (named "Andy" by default) should join your Minecraft world within a few seconds.

---

## Step 7: Talk to the Bot In-Game

Open the Minecraft chat (press **T**) and type commands to the bot. Examples:

- `Andy, build me a wooden house`
- `Andy, gather 64 oak logs`
- `Andy, build a castle wall around me`
- `Andy, come to me`
- `Andy, build a fountain`

The bot will respond in chat and start performing the task.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Bot won't connect | Make sure Minecraft LAN is open on port **55916** |
| `npm install` fails | Check the [FAQ](FAQ.md) for macOS native module fixes |
| Bot doesn't respond | Make sure the bot's name in the profile matches what you type in chat |
| API errors | Verify your API key is correct in `keys.json` and you have credits/balance |

For more help:
- [FAQ](https://github.com/mindcraft-bots/mindcraft/blob/main/FAQ.md)
- [Discord](https://discord.gg/mp73p35dzC)
- [Video Tutorial](https://www.youtube.com/watch?v=gRotoL8P8D8)

---

## Optional: Additional Settings

Project-wide settings are in `settings.js`. Notable options:
- `host` / `port` — where the bot connects
- `auth` — set to `"microsoft"` if connecting to an online server
- `allow_insecure_coding` — enables the bot to write and run code (disabled by default for safety)
