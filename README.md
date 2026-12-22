# HAL

A pixel-art HAL 9000 pet for ChatGPT and Codex. It shows how your chats are doing:

| <img src="previews/running.gif" width="96" alt="HAL squinting while it works"> | <img src="previews/needs-input.gif" width="96" alt="HAL pulsing to get your attention"> |
| :---: | :---: |
| **Running**<br>Working on it | **Needs input**<br>Waiting for your reply |
| <img src="previews/ready.gif" width="96" alt="HAL narrowing its eye to a slit, then opening it"> | <img src="previews/blocked.gif" width="96" alt="HAL dimming, with a crack across the lens"> |
| **Ready**<br>Done, ready to read | **Blocked**<br>Something went wrong |

## Install

### ChatGPT desktop app

1. Run this in Terminal, or in PowerShell on Windows:

   ```bash
   git clone https://github.com/Wans-ai-bot/hal-codex-pet.git "$HOME/.codex/pets/hal"
   ```

2. In the app, open **Settings > Pets**, select **Refresh**, and choose **HAL**.
3. If HAL isn't on your screen yet, enter `/pet` in a chat.

### Codex CLI

Run the same command, then enter `/pets hal` inside Codex CLI. Your terminal has to be able to show images (iTerm2 3.6 or later works), and pets don't show up inside tmux or Zellij.

### ChatGPT on the web

1. Open [spritesheet.webp](spritesheet.webp) and click the download icon, **Download raw file**.
2. In ChatGPT, open **Settings > Personalization > Pet > Select pet**, select **Upload pet**, and choose the file.

## Update or remove

To update, run this, then select **Refresh** in **Settings > Pets**:

```bash
git -C "$HOME/.codex/pets/hal" pull
```

To remove HAL, choose another pet, then delete the `.codex/pets/hal` folder in your home folder. On the web, delete it in the same Pet setting.

## About

Unofficial fan art inspired by HAL 9000 from *2001: A Space Odyssey*. Not affiliated with OpenAI or the film's rights holders. Check copyright and trademark rules before you redistribute it or use it commercially.
