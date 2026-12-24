# Vegan ingredient check

A plugin for Claude, ChatGPT and Gemini that checks whether a product is vegan from a photo, text or product link of its ingredient list, label or material tag, or just its name. Works for food, drinks (including alcohol), cosmetics, supplements, shoes and clothing.

Free accounts work in all three apps, and you don't need a GitHub account. Do the setup in a web browser on a computer.

| App | How to install | How to start a check |
|---|---|---|
| [Claude](#claude) | Add this repository | Send a photo, link or name |
| [ChatGPT](#chatgpt) | Upload a ZIP file | Mention the plugin once in each new chat |
| [Gemini](#gemini) | Upload one file | Send a photo, link or name |

## Claude

1. Open [your plugins in Claude](https://claude.ai/customize/plugins/yours), or select **Plugins** in Claude. In some versions it's under **Customize** or **Settings**.
2. Click **Add**, then **Add marketplace**.
3. Choose **Add from a repository** and enter `prateeksinghal/vegan-checker-plugin`.
4. Open **vegan-ingredient-check**. If you see **Try in Chat**, it's installed and ready to use.

**To update:** in your plugins, select **Check for updates** for the **vegan-checker** marketplace, or turn on **Sync automatically**. Then start a new chat.

## ChatGPT

1. Download [vegan-ingredient-check.zip](https://github.com/prateeksinghal/vegan-checker-plugin/raw/main/downloads/vegan-ingredient-check.zip). Don't unzip it.
2. Open [Plugins in ChatGPT](https://chatgpt.com/plugins).
3. Click **Add**, then **Upload plugin archive**, and choose the ZIP file.
4. Click **Add plugin**, then **Connect**.
5. Click **Try in chat**. This starts a message with **@vegan-ingredient-check**. Add your photo, link or product name and send it.

After the first check, keep sending products in the same chat without the mention. In a new chat, start with **Try in chat** or **@vegan-ingredient-check** again. Without it, ChatGPT may not use the plugin.

**To update:** download the ZIP file again, remove the old plugin and add the new one.

## Gemini

You need to be 18 or over.

1. Open the [SKILL.md file](https://github.com/prateeksinghal/vegan-checker-plugin/blob/main/plugins/vegan-ingredient-check/skills/vegan-ingredient-check/SKILL.md) and click the **Download raw file** button (the down arrow above the text).
2. Open [Skills in Gemini](https://gemini.google.com/customize/skills), or select **Customize**, then **Skills**.
3. Click **Create**, then **Upload**, and choose the SKILL.md file.
4. Skip the additional files and click **Upload**.
5. Click **Create** at the top of the page.

**To update:** download the file again. In **Skills**, open the menu beside the skill and select **Replace skill**.

## Tips

- You don't need to ask "is this vegan?". Send a photo of a label, an ingredient list, a product link or just a product name, and keep going in the same chat to check more.
- Keep web search on if your app has a setting for it, so it can check manufacturer statements and certifications.
- Each check counts towards your app's usage limits, which are lower on free accounts.
- The apps can make mistakes and may give different answers. Check the label or ask the manufacturer when it matters.

## For developers

To install in Claude Code 2.1.275 or later:

```
/plugin install vegan-ingredient-check --marketplace prateeksinghal/vegan-checker-plugin
```

After changing the plugin, rebuild the ChatGPT ZIP file from the repository root:

```
rm -f downloads/vegan-ingredient-check.zip
(cd plugins/vegan-ingredient-check && zip -X -r ../../downloads/vegan-ingredient-check.zip . -x '*.DS_Store')
```

## License

[MIT](LICENSE)
