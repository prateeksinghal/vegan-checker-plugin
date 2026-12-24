# Vegan ingredient check

A Claude plugin that checks whether a product is vegan from a photo, text or product link of its ingredient list, label or material tag, or just its name. Works for food, drinks (including alcohol), cosmetics, supplements, shoes and clothing.

## What you need

Any Claude account, including Free, in a web browser or the Claude Desktop app. You don't need a GitHub account.

## Install

1. Open [your plugins in Claude](https://claude.ai/customize/plugins/yours), or select **Plugins** in Claude. In some versions it's under **Customize** or **Settings**.
2. Click **Add**, then **Add marketplace**.
3. Choose **Add from a repository** and enter `prateeksinghal/vegan-checker-plugin`.
4. Open **vegan-ingredient-check**. If you see **Try in Chat**, it's installed and ready to use.

## Use

Start a new chat and send a photo of a label, an ingredient list, a product link or just a product name. You don't need to ask "is this vegan?". Keep sending products in the same chat to check more.

- Keep web search on so Claude can check manufacturer statements and certifications.
- Each check counts towards your Claude usage limits, which are lower on Free accounts.

## Get updates

In your plugins, select **Check for updates** for the **vegan-checker** marketplace, or turn on **Sync automatically**. Then start a new chat.

## For developers: Claude Code

Requires Claude Code 2.1.275 or later.

```
/plugin install vegan-ingredient-check --marketplace prateeksinghal/vegan-checker-plugin
```

## License

[MIT](LICENSE)
