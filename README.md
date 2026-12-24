# Vegan ingredient check

A Claude plugin that checks whether a product is vegan from a photo, text or product link of its ingredient list, label or material tag. Works for food, drinks (including alcohol), cosmetics, supplements, shoes and clothing.

## Install

### Claude on the web, Claude Desktop and Cowork

1. Open **Customize** and go to the **Plugins** tab.
2. Click **Add**, then **Add marketplace**.
3. Choose **Add from a repository** and enter `prateeksinghal/vegan-checker-plugin`.
4. Turn on **vegan-ingredient-check**.

### Claude Code (2.1.275 or later)

```
/plugin install vegan-ingredient-check --marketplace prateeksinghal/vegan-checker-plugin
```

## Use

Send Claude a photo of a label, an ingredient list, a product link or just a product name. You don't need to ask "is this vegan?". Keep sending products in the same chat to check more. Keep web search on so Claude can check manufacturer statements and certifications.

## License

[MIT](LICENSE)
