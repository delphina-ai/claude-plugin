# Changelog

## 0.11.0

- **The plugin can use your organization's own Delphina endpoint.** Some
  organizations have one, at `https://<org>.data.delphina.ai/mcp`, where tool
  results include the text of Delphina's answers instead of a link to fetch for
  each one. `/delphina:setup` asks Delphina which endpoint you should use and
  offers to switch; you restart Claude Code and sign in once more.
- **The MCP URL is now the plugin's `mcp_url` option**, defaulting to
  `https://app.delphina.ai/api/mcp`, so nothing changes until it is set. Set it
  with `/plugin configure delphina@delphina`. This replaces adding your own
  server and disabling the plugin's copy in `/mcp`.

## 0.10.0

- **Knowledge sync is now limited to the accounts Delphina turns it on for.**
  The server no longer offers `sync_knowledge` to everyone, so the skill uses it
  only when it is there. Otherwise Claude answers from search, falls back to
  asking Delphina when search cannot, and says so if you ask it to sync. Older
  plugin versions still try to sync and find no tool.
- **A copy synced earlier is not used once it cannot be refreshed.** It would
  go stale without saying so. You can delete `.delphina/knowledge/`.
- **`/delphina:setup` offers a local copy only where sync is available.**

## 0.9.1

**Restores everything 0.9.0 removed.** 0.9.0 dropped trace capture and the
snapshot install script so Anthropic's plugin directory would accept the
plugin. We withdrew the directory submission instead, so this release is 0.8.0
again with a higher version number, which lets installs that took 0.9.0 update
back.

If you were on 0.9.0:

- **Trace capture uploads again** if it was on before you updated, as long as
  `~/.delphina/traces.json` and `~/.delphina/credentials` are still there.
- **If 0.9.0's `/delphina:setup` removed those files**, run `/delphina:setup`
  again to turn capture back on. If you revoked the old credential as it
  suggested, setup issues a new one.
- **Knowledge sync** goes back to `scripts/apply-snapshot.sh`. The cache path
  and layout did not change, so an existing cache stays current.

## 0.9.0

Removed trace capture and moved the snapshot install into the sync-knowledge
skill, for Anthropic's plugin directory. Superseded by 0.9.1, which restores
both.

## 0.8.0

- **One-off definition questions are answered by search, not a download.**
  The sync-knowledge skill now sends a single lookup, such as how a metric is
  defined or which table holds a column, to `search_knowledge` and
  `read_knowledge_document`, which Delphina's MCP server serves from its
  knowledge search index. A full sync is still the choice for a session that
  leans on the data model throughout, and whenever the user asks for one.
- **The sync stays the fallback.** When search is missing, says it is not
  available for the workspace, or finds nothing in a workspace that has not
  been indexed yet, the skill syncs instead, so a deployment or workspace
  without search loses nothing.

## 0.7.1

No change to what the plugin does. Two files changed so the plugin directory's
secret scan stops blocking submission:

- The uploader tests build their fake credentials at run time instead of
  spelling them out. The tests ship inside the plugin, and the scan blocks any
  file holding a literal shaped like a live credential, fake or not.
- The README's API-key section links to the Delphina docs instead of showing a
  `claude mcp add` command with an `Authorization: Bearer` placeholder.

## 0.7.0

- **The MCP server URL is written out, and `DELPHINA_MCP_URL` no longer
  changes it.** Anthropic's plugin directory accepts only a literal `https://`
  URL in `.mcp.json`, and an install from claude.ai never sees your shell
  environment anyway. Every customer already uses `app.delphina.ai`, so this
  only affects someone who set the variable to reach another deployment. They
  now add that server with `claude mcp add` and disable the plugin's copy in
  `/mcp`. The README shows how.
- **The README says what the plugin sends and fetches, and what works outside
  Claude Code.** The directory's security review checks that a plugin discloses
  every destination, and a directory install also reaches Cowork and claude.ai
  chat, where knowledge sync and trace capture do less.
- **A listing icon and a privacy policy URL**, which the directory asks for
  from any plugin that connects to a remote server. The icon is the Delphina
  mark from the docs site's logo.

## 0.6.0

- **A rejected credential now stops the session asking again.** A 401 fell
  through to the retry branch, so a revoked or replaced token made the uploader
  re-read and re-gzip the whole transcript every turn, for the life of the
  session, to send a request that could not succeed. Silently, unless
  `DELPHINA_TRACE_DEBUG=1` was set — which is how a machine can upload nothing
  for days while looking healthy. The log line now names the remedy: re-run
  `/delphina:setup`.

  **This behaviour is already present in 0.5.3.** The change merged alongside
  that release and its version bump was lost, so 0.5.3 shipped it with no note.
  Recorded here rather than backdated into 0.5.3's entry, because someone
  reading these notes to explain what an installed 0.5.3 is doing needs to find
  it under a heading, not discover it missing from one.

## 0.5.3

- **Fixes the load error every 0.5.2 install shows on its `/plugin` screen.**
  The manifest ended with `"hooks": "./hooks/hooks.json"`, but Claude Code
  already loads `hooks/hooks.json` by convention; the `hooks` field is for
  *additional* files. So the file was asked for twice and the second request was
  refused — "Duplicate hooks file detected" — which reads like the hooks failed
  to install.

  They did not: the conventional load happens first and succeeds, so Stop and
  SessionEnd have been registered and uploads have run normally the whole time.
  The bug was cosmetic, but it was cosmetic in the one place someone looks to
  confirm the plugin is healthy.

  `claude plugin validate --strict` passes either way, since a redundant field
  is still a well-formed one. A contract test now covers it instead.

## 0.5.2

- Says plainly that **any admin of your organization can read an uploaded
  transcript**, in both the README and what `/delphina:setup` tells you before
  you enable capture. That has become true in the Delphina web app, and it is
  the part someone is most likely to assume works the other way — an uploaded
  session cannot be taken back, so it belongs in front of the decision rather
  than after it.

## 0.5.1

- **Fixes uploads, which have never worked.** The uploader sent its credential
  as `Authorization: Bearer`, but the server's API-key path reads only
  `x-api-key` — `Authorization` belongs to the data-plane service-token path and
  is never evaluated for a user token. Every upload since trace capture shipped
  was answered "No authentication!", indistinguishable from sending no
  credential at all, and retried silently forever.

  The test meant to catch this asserted the wrong header against a stub that
  echoed back whatever it was handed, so it passed for the entire life of the
  bug. It now pins `x-api-key` and asserts no `Authorization` header is sent.

  This fix was written for 0.5.0 and missed the merge, so 0.5.0 shipped the
  broken header. A matching control-plane fix is also required before an upload
  can land: the scope check read a request path Express had already stripped, so
  the `traces:write` carve-out never applied either.

## 0.5.0

- **Widens what counts as a Delphina session.** Reading a knowledge base that
  `sync_knowledge` cached to `.delphina/knowledge/` now makes a session
  eligible, not just calling a Delphina tool. Caching the base so later turns
  can grep it directly is the whole point of the sync skill, and those turns
  carry no MCP attribution — so the sessions most about someone's knowledge
  base were exactly the ones never collected.

  This means **more** sessions upload than before. If you enabled capture under
  the old rule, re-read the scope in the README: a session that greps a base you
  synced last week is now eligible in full, including everything else in it,
  even though it never contacts Delphina.

  Only tools actually pointed at the cache count. The path appears in ordinary
  prose too — our own spec documents it — and reading a document about the cache
  is not reading a knowledge base.

  Deliberately not keyed on `attributionPlugin: "delphina"`, which would have
  been the easy way to catch more. That field names any plugin or skill
  namespace called "delphina", and in a repository with its own
  `.claude/skills/delphina/` it fires constantly for internal work that never
  touches the product — 94% of its occurrences in one real sample.

## 0.4.0

- `DELPHINA_TRACE_DEBUG=1` writes upload outcomes to `~/.delphina/upload.log`,
  one line per turn. The uploader has to stay silent on a normal turn — hook
  output interrupts you, and a non-zero Stop exit traps you in a loop — which
  left no way for anyone, including us, to answer "did that upload?". Statuses,
  byte counts, and skip reasons only: never the transcript, never the token.
- Fixed the uploader reporting `clientVersion: "0.1.0"` on every request. It is
  a separate constant from the manifest and had gone stale since 0.1.0, so the
  one field that identifies a bad client in the field named every client
  identically — including throughout 0.3.0, whose changelog claimed this was
  already fixed. The release check now fails when the two disagree.

## 0.3.0

- **Breaking:** `/delphina:setup` replaces `/delphina:setup-traces`, which is
  gone rather than aliased. One command checks the connection, offers the
  knowledge base, and offers trace capture, rather than a command per feature
  that a new user has no reason to look for.
- The transcript uploader redacts Delphina credentials (`dpk_`, `dsa_`, and
  `Bearer` values) before upload. Setting up trace capture can itself put a
  token in a transcript, and that transcript is what gets uploaded next.
- `/delphina:setup` mints the trace-upload credential itself via the
  `create_trace_upload_token` tool, instead of sending you to the dashboard to
  create one by hand. The minted token carries the `traces:write` scope only,
  which is narrower than what is easy to create by hand — the dashboard's
  default is a full-surface token, and that is the one that would have ended up
  in a file on a laptop.
- Re-running setup on a machine retires that machine's previous token, so
  credentials stop accumulating. It only ever revokes the id recorded locally
  by a previous run, so setting up a second machine leaves the first working.

## 0.2.0

- **Trace capture** (`/delphina:setup-traces`): uploads transcripts of sessions
  that called a Delphina tool, so they can improve the knowledge base your
  team's agent reasons over. Off by default and gated twice — an organization
  setting and a local switch — with `cwd` stripped from every entry before
  upload. Sessions that never call a Delphina tool are never uploaded, and are
  not read at all while capture is off.

  Note the scope before enabling it: a Claude Code transcript is the whole
  session, including your source and the output of your *other* MCP servers, and
  the filter is per session rather than per turn.

- The sync skill picks a workspace via `list_workspaces` when you have not named
  one, rather than requiring you to know its name.

## 0.1.0

- Initial release: bundles the Delphina MCP server so setup is
  `claude plugin install delphina@delphina`.
- `sync-knowledge` skill pulls a commit-pinned snapshot of a workspace's
  knowledge base to `.delphina/knowledge/<workspace-id>/` for local grep/read.
  Snapshots carry a layout version; the plugin refuses an unrecognized one and
  points at `claude plugin update` instead of silently reading the wrong paths.
- `DELPHINA_MCP_URL` overrides the server URL for deployments that do not use
  `https://app.delphina.ai/api/mcp`.
