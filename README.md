# Luke's marketplace

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) with plugins for building and shaping products.

| Plugin | What it adds |
| --- | --- |
| **develop** | `ship-a-change`: take a request, bug or list of findings to a verified, reviewable pull request |
| **product** | `user-journey-simulation`: simulate believable users walking your app screen by screen (what they think, fear and feel), then turn the friction into ranked, located fixes |

## Install

In a terminal:

```bash
claude plugin marketplace add lukeaupiais/lukes-marketplace
claude plugin install develop@lukes-marketplace
claude plugin install product@lukes-marketplace
```

Or inside a Claude Code session (CLI or the Claude desktop app):

```
/plugin marketplace add lukeaupiais/lukes-marketplace
/plugin install product@lukes-marketplace
```

In the desktop app you can also click **+** next to the prompt box, then **Plugins > Browse plugins**, after the marketplace is added.

## Use

Skills are namespaced by plugin:

- `/product:user-journey-simulation` – "Walk a first-time client and a first-time pro through the app and tell me where they'd quit."
- `/develop:ship-a-change` – "Implement the top three fixes from the journey doc."

Claude also picks the skills up automatically when a request matches their description.

## Layout

```
.claude-plugin/marketplace.json   # the catalog
plugins/
  develop/
    .claude-plugin/plugin.json
    skills/ship-a-change/SKILL.md
  product/
    .claude-plugin/plugin.json
    skills/user-journey-simulation/
      SKILL.md
      references/template.md
```

## Contributing

Add a skill under `plugins/<plugin>/skills/<skill-name>/SKILL.md`, bump the plugin's `version` in `plugin.json`, and run `claude plugin validate .` before you push.

## License

MIT
