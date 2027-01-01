# Public-repo history check (2027-01-01)

Values are never shown here. Each finding gives a location and a kind only.

**Result:** no secrets and no patient, family, financial or legal details. One personal detail: an email address in commit metadata.

## M1. What was scanned

| Item | Count | Result |
|---|---|---|
| Branches before this check | 1 (`main`) | scanned |
| Commits before this check | 3 | scanned: content, messages, author and committer fields |
| File versions in all history | 10, all text | read in full and pattern-scanned |
| Deleted or changed files in history | 0 | each file was added once and never edited |
| Tags, releases, forks, issues, earlier PRs, Actions runs, commit comments | 0 | nothing to scan |
| Force-pushes or deleted branches (repo activity log) | 0 | no hidden commits found |
| Wiki | not checked | enabled in settings; this environment could not open it |

Method: detect-secrets (27 detectors), 20 custom patterns, and a full read. detect-secrets caught two planted fake keys in a control test.

## M2. Findings

| # | Location | Kind | Severity |
|---|---|---|---|
| 1 | Commit metadata, author field: `723993b`, `2974ae4`, `552e955` | Personal email address | Low |
| 2 | Commit metadata, committer field: `2974ae4`, `552e955` | Same personal email address | Low |

No file contains a finding. Pattern hits inside files were generic words, such as "routing" and a compliance checklist.

**Future risk, not a leak today:**

| File | Kind of detail it asks for |
|---|---|
| `.claude/rules/MEMORY.md` | User preferences, stakeholder name and role, budget and compliance limits (all still blank) |
| `.claude/rules/SESSION.md` | Free-form session notes (all still blank) |
| `.claude/hooks/session-end.md` | Script that runs `git add -A`, commits and pushes everything |

There is no `.gitignore`. If these are filled in and the hook is switched on, private notes would be published automatically.

## M3. Verdict: make private. Do not rewrite history.

- **Why private:** the repo is built to hold personal working notes and push them automatically. It has no stars or forks to lose. This is not an emergency.
- **Why not rewrite:** the only finding is an email address. A rewrite cannot recall copies already made, and GitHub Support removes only data it judges sensitive.
- **Keeping it public is acceptable** only if it stays a blank template.

Steps for the owner:

1. Open the repo's **Settings**, then **General**, and scroll to **Danger Zone**.
2. Choose **Change visibility**, then private, and confirm.
3. Open the repo in a private browser window while signed out. A 404 page means it worked.
4. In GitHub account **Settings**, then **Emails**, turn on **Keep my email addresses private** and **Block command line pushes that expose my email**.
5. On each computer, run `git config --global user.email "NOREPLY_ADDRESS"`, using the noreply address shown on that Emails page.
6. Before ever making it public again, recheck `MEMORY.md`, `SESSION.md` and `quality_reports/`.

Steps 4 and 5 protect future commits only. To remove the email from this history as well, the simplest route is to delete the repo and recreate it privately from a fresh copy of the files.

Sources: [visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility), [email blocking](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address), [removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

## M4. Stale instructions (proposals only, nothing edited)

Checked against the Claude Code docs on 2027-01-01.

| # | Where | Says | Now | Proposal |
|---|---|---|---|---|
| 1 | `CLAUDE.md:34,36,44`; `SESSION.md:66,80`; `SKILLS.md:120` | Hooks run automatically | Only `.md` descriptions exist. There are no `.sh` scripts and no `.claude/settings.json`, so nothing runs | Remove the claims, or build the hooks after fixing 2 to 5 |
| 2 | All four `.claude/hooks/*.md`, registration JSON | Command sits directly under the event | Each event needs a matcher group with an inner `hooks` list | Correct the JSON |
| 3 | `session-end.md` | `Stop` fires when a session ends, including crashes and `/clear` | `Stop` fires each time Claude finishes a reply. It would commit and push every turn | Use `SessionEnd` with an explicit `timeout` (default 1.5 s), and drop the automatic push |
| 4 | `post-tool-use.md`, `session-end.md` | Reads `CLAUDE_TOOL_NAME` and `CLAUDE_MODEL` | Neither is in the hooks or environment-variable docs. Hook data arrives as JSON on stdin | Read `tool_name` from stdin |
| 5 | `post-tool-use.md` | Runs after every tool | A matcher can limit it to edits | Add `"matcher": "Edit\|Write"`, or drop it, since `/rewind` already restores Claude's file edits |
| 6 | `CLAUDE.md:26`; `SESSION.md:19` | Default model is Sonnet 3.7 | Retired 2026-02-19 | Use the aliases `opus`, `sonnet`, `haiku` |
| 7 | `CLAUDE.md:27,29`; `SKILLS.md` section 5 | Retry Sonnet, then escalate to Opus | Docs recommend Opus as the starting point for most coding. Text in CLAUDE.md does not switch the model. The two files also disagree on going straight to Opus | Delete the ladder. Use `/model`, or `opusplan` |
| 8 | `SKILLS.md:135` | Add extended thinking when stuck | Current models think adaptively; effort level controls how much | Use `/effort` |
| 9 | `CLAUDE.md:46`; `MEMORY.md` ADR-001 | Load rules files one at a time | Rules without `paths` frontmatter all load at launch (about 15 KB here) | Add `paths`, or move the templates into skills |
| 10 | `CLAUDE.md:44`; `pre-compact.md` trigger table | Compacts at 60k tokens | The window is tuned per model; the smallest `/autocompact` setting is 100k | Remove the number |
| 11 | `CLAUDE.md:13,37,38,63-66` | Custom `/continue`, `/checkpoint`, `/rollback`, `/status` | No command files exist. `/continue` is now an alias of `/resume`, `/checkpoint` of `/rewind`, and `/status` is built in | Use the built-ins. Rename any custom versions |
| 12 | `SKILLS.md` as a skills file | One file of patterns | Skills live in `.claude/skills/<name>/SKILL.md` and load when needed | Split the templates worth keeping |
| 13 | `MEMORY.md`, `SESSION.md` | Personal context is kept in git | Auto memory is stored on your machine, outside the repo. `CLAUDE.local.md` can be gitignored | Move personal context there |
| 14 | `CLAUDE.md:17-19,70-72` | Points to `docs/ARCHITECTURE.md`, `docs/WORKLOG.md`, session logs and `config/*` tags | None existed before this check | Remove, or create them |
| 15 | `SKILLS.md:109` | `gh pr create` | Works locally, but is refused in this cloud environment | Add the `gh api` form for cloud sessions |

Fix first: 3 (it would publish after every reply), then 1, 6 and 9.

Sources: [hooks](https://code.claude.com/docs/en/hooks), [memory and rules](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), [commands](https://code.claude.com/docs/en/commands), [model config](https://code.claude.com/docs/en/model-config), [checkpointing](https://code.claude.com/docs/en/checkpointing), [model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations).
