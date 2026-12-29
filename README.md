# DSH Incremental Session Search

> **Discontinued and archived. Please uninstall this plugin.** DSH now ships its own session full-text search,
> first released in **DSH 0.4.0-alpha.2** and included in **0.4.0-rc.1**. No further releases are planned.

## Why it was discontinued

This plugin was an experimental workaround for slow, whole-corpus reindexing in earlier DSH versions
([discussion 8783](https://github.com/deepseek-ai/deepseek-harness/discussions/8783)).

DSH 0.4 replaces that with a standalone search service (`@deepseek-ai/dsh-session-search-sqlite`):

- the sidebar searches titles, prompts, responses, thinking and tool calls, not only titles;
- it matches substrings, and indexes in the background with incremental updates;
- tool **results** are not indexed by default (`indexToolResults: false`).

Agent search tools use the same index, but are opt-in: enable
`@deepseek-ai/dsh-experimental-session-search` under **Plugins → Add plugin** if you need them.

## Uninstall

1. Remove the plugin from the profile where you installed it:

   ```sh
   dsh plugin --profile web remove dsh-session-search-incremental
   ```

2. Delete any `- id: session-search-incremental` entry from that profile's `cordis.patch.yml`. If you added the
   bundle by hand (`link:` install), also remove it from `dependencies` and `dsh.profile.bundles` in the
   profile's `package.json`.
3. Restart DSH.
4. Optionally delete the old derived index (`session-search-incremental.sqlite`, or the path you configured).
   Never delete DSH's own session storage.

The last release was `0.2.3-alpha.3`, which supports only DSH 0.2.3-alpha.3. Its full documentation remains in
the Git history.

## License

MIT. Official dependency licenses remain applicable; see NOTICE.
