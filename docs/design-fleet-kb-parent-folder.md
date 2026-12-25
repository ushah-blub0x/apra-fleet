# fleet-kb: parent-folder note (design)

User-facing behaviour is in [install.md](install.md#the-fleet-kb-plugin-claude-code) and the
plugin README. This page records the design decisions and invariants behind it.

## Problem

A session opened in a folder that holds several repositories has no single KB scope: the folder
is in no repository, or in one without `origin`. Before this feature the hook printed a
"kb_* calls will fail" line and the rules were dropped. The kb_* and code_* tools that accept
`repo_folder` can serve each repository, but the model has to know which repositories exist.

## Design

- The SessionStart hook (and a SubagentStart hook running the same script) lists the
  repositories directly below the opened folder and tells the model to pass `repo_folder`,
  the checkout's folder relative to the opened folder.
- Only the not-a-repo and no-remote scopes are rewritten. Inside a repository with an
  `origin`, the output is unchanged apart from version headers.
- SubagentStart prints only the parent-folder note. It stays silent for the interim notice
  and the version gate, and prints no usage rules.
- The list is built from files only, never by running git, so the hook stays fast and cannot
  be blocked by a hung git process.
- Checkouts are grouped by normalised origin; a main checkout wins over a worktree. A checkout
  whose origin yields no name (local path, possible git alias) is grouped by its common git
  folder, so a repository and its worktrees are one line. No alias names are invented.

## Server capability gate

The note's wording depends on the `kb_repo_folder` field in the running server's `server.json`:

| `server.json` | Result |
|---|---|
| field present | full parent-folder note |
| running server, field absent, at least one repository listed | one line: skip kb_*/code_* calls, update and restart apra-fleet; for a folder in a repository without an origin: the no-remote text plus the update sentence, and code tools still work |
| running server, field absent, nothing listed | the pre-existing text |
| unreadable, or left by a stopped server | full note plus a line to check `kb_query`'s schema for `repo_folder` |

Rows 1 and 4 apply when a repository is listed or the scan was cut; otherwise a folder in no repository gets one line naming `repo_folder`, and a repository without an origin keeps the no-remote text.

**Ordering constraint.** Servers without the field get the update line, so the server change
that writes `kb_repo_folder` must ship before or together with this plugin version. Shipping
the plugin alone tells users of every released server to update to a version that does not yet
exist. The server-side change in this work is limited to the generated usage-instructions file
(rules v3, which mention `repo_folder` and say to skip when it is not in `kb_query`'s schema).

## Safety invariants

The hook reads files in directories it does not control and injects text into model context.

- Scan limits: 500 entries and 1 s; only folders count towards the entry limit. A cut scan
  never reports "none"; it says repositories are not listed.
- Links, junctions, unsafe names (control characters, over 100 characters) and unreadable
  entries are skipped.
- Child git files are read only after a stat shows a regular file of at most 1 MB, so a FIFO,
  device or huge file cannot hang the hook. `commondir` is read only when `HEAD` exists.
  Network paths in `gitdir:` and `commondir` are refused.
- The origin URL is parsed the way git reads config values (quotes, escapes, comments, line
  continuations). Included config files are not followed.
- Remote names pass through the normaliser, which percent-encodes anything outside printable
  ASCII and is checked against `/^[!-~]+$/`, so an escaped newline in a URL cannot inject a
  line into the context. A raw origin URL is never printed. Folder paths in the parent-folder
  note are shown with control characters replaced; the scope line of a repository with an
  origin, and the no-remote text without the update sentence, keep the raw path.
- `insteadOf` rewrites are not applied: the list shows the pre-rewrite name; calls are
  unaffected because they use the folder.
- The parent-folder note has a larger character cap (5,000) than the standard note (2,200).
