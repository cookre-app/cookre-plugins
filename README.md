# cookre-plugins

Public tools for [Cook:RE](https://www.cookre.app). Today that is the assistant plugin; other
utilities may join it.

## Privacy

The plugin sends requests to Cook:RE's servers. See the
[Cook:RE privacy policy](https://www.cookre.app/privacy).

## The Cook:RE plugin

`plugins/cookre/` connects ChatGPT, Codex and Claude to a cook's Cook:RE library through the
remote MCP server at `https://api.cookre.app/mcp` (OAuth). It carries:

- `openai/plugin.json`, `openai/mcp.json` (at the repository root): the portable [Agent Plugins](https://developers.openai.com/plugins/build/plugins)
  manifest and MCP reference, with OpenAI's listing metadata under `extensions["com.openai"]`.
- `skills/cookre-recipes/`: the workflow the assistant needs (search before asking, read before
  editing, pass `baseRev` and `snapshot`, use L and S handles, what Cook:RE cannot do).
- `openai/assets/` (at the repository root): OpenAI's logo and composer icons, made from the app icon.
- `.claude-plugin/plugin.json`, `.mcp.json`: Claude's manifest and server reference, so the same
  folder serves Claude's plugin directory.
- `.claude-plugin/icon.png`: the listing's icon, a copy of `openai/assets/logo.png`.
- `README.md`: written for cooks. Claude's plugin directory shows it as the listing's description.

The repository root's `.claude-plugin/marketplace.json` makes this repository a Claude plugin
marketplace that lists the plugin.

The plugin needs nothing from the Cook:RE app's repository. The two meet at the MCP tools' names
and meaning: renaming a tool breaks every connected assistant, so update the skill in the same
release.

### Install it in Claude

Add `cookre-app/cookre-plugins` as a marketplace (Claude Code, or Add marketplace in the Claude app),
then install the plugin. In Claude Code:

```
/plugin install cookre --marketplace cookre-app/cookre-plugins
```

or, in two steps:

```
/plugin marketplace add cookre-app/cookre-plugins
/plugin install cookre@cookre
```

### Build the OpenAI upload

Keep OpenAI's files in `openai/`, not in `plugins/cookre/`: Anthropic's directory refuses a plugin
folder that holds OpenAI's `mcp.json`, or any image besides the icon. The build puts them at the ZIP's root.

```bash
node scripts/build-openai-plugin.mjs                   # dist/cookre-openai-<version>.zip
node scripts/build-openai-plugin.mjs --without-claude  # leave out the Claude files
```

The build refuses to write if a file looks like it holds a secret, or if `plugin.json` names a
file that isn't in the package. Use `--without-claude` only if the OpenAI portal's checks flag the
Claude files.

### Check it as a Claude plugin

```bash
claude plugin validate --strict .               # the marketplace
claude plugin validate --strict --profile directory plugins/cookre  # the plugin, by the directory's rules
node scripts/check-versions.mjs                 # the three manifests agree on the version
```

Bump the version in `openai/plugin.json`, `plugins/cookre/.claude-plugin/plugin.json` and
the plugin's entry in `.claude-plugin/marketplace.json` together.

### Status of the review cases

`review.test_cases` in `openai/plugin.json` are drafted, **not yet run**. Run each in
ChatGPT on the web and in Codex against a demo library (connect with the reviewer passphrase on
the Link Cook:RE page), and fix the skill, not the expectation, where one fails. Still to add:
screenshots (`interface.screenshots`) and `review.demo_recording_url`.

## Licence

MIT
