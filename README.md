# report-problem

A Claude Code skill for people who use one of our apps to report a problem with it, or ask for a change, as a Jira issue a developer can work from without coming back to ask. Say what went wrong, or run `/ianf-report-problem`: Claude asks about what you saw and did, never about code, and files it at the `needs-codebase` stage, for a developer to refine.

With an app's **product map** installed, Claude knows the app's pages, buttons and messages, and offers them as answers, in the words on its screens, such as the pages to choose from or the message it showed. It also knows what changes the app's behaviour, such as being logged in, so it asks about that. And the map says where the app's problems are filed. Without one, Claude asks the same things in your own words and writes the report for you to paste into Jira, since nothing else says where it goes.

## Install

Clone to `~/projects/claude/report-problem`, then link the skill into your skills folder:

```sh
ln -s ~/projects/claude/report-problem/skills/ianf-report-problem ~/.claude/skills/ianf-report-problem
```

The `ianf-` prefix keeps it from colliding with other skills of the same name. Pull the clone to pick up changes.

Then install the maps of the apps you report on, below: the skill has none.

## Filing

Issues go where the app's map says, in its front matter: the site and space in the app's `.config/ianf-tracker.toml`, the same place the team's own issues go. Claude files with the `jira` command from jira-tools, if it's installed, as `jira create --tracker <map>`; otherwise with a Jira connector, such as Atlassian's, if you have one; otherwise it gives you the issue to paste into Jira. Without a map for the app, it isn't filed: it gives you the issue to paste.

On Windows, file with a Jira connector: the `jira` command's sign-in reads its API token from the macOS keychain or Linux's Secret Service, and doesn't yet read Windows Credential Manager, so it stops saying credentials aren't supported there. Developers then refine it with jira-tools' `/jira-refine`, which compares it with the code and, once a developer approves it, makes it `ready-for-agent`.

## Maps

A map is private to the app it describes, so it isn't part of this skill, which is public and has none. Each is a folder, `<app>/`, in the `product-maps` folder in Claude Code's own folder, read each time the skill runs: add, replace or remove one there and the next report uses it, with no change to the skill. Claude reads a map's `index.md` as the skill starts, then only the areas of the app a report is about, as it would read a codebase, so a large app's map doesn't fill its context.

| System | Folder |
|---|---|
| macOS | `~/.claude/product-maps/`, that is `/Users/<you>/.claude/product-maps/` |
| Linux | `~/.claude/product-maps/`, that is `/home/<you>/.claude/product-maps/` |
| Windows | `%USERPROFILE%\.claude\product-maps\`, that is `C:\Users\<you>\.claude\product-maps\` |

With `CLAUDE_CONFIG_DIR` set, it's `product-maps` in that folder instead. The skill reads the folder with a POSIX shell script, which on Windows runs in Git Bash, as Claude Code's commands do there.

With one map installed, Claude takes the report to be about that app unless you say otherwise. With several, it works out which from what you say, and asks when it can't tell.

Don't edit them: each app's CI builds its map with [product-map](https://github.com/ianflanagan1/product-map) into the app's repository, where it's reviewed with the code. `product-map publish ~/.claude/product-maps` in the app's repository installs it on your machine; to install it on someone else's, give them the app's folder, `docs/product-map/map/` in its repository, to put in their own `product-maps` folder, above, named as `publish` names it.

## Development

```sh
devbox run -- task setup   # once after cloning: turn on the git pre-commit hook
devbox run -- task check   # ShellCheck and the shunit2 tests, failing on any problem
```

Before each commit the hook runs `task pre-commit`, which runs the same checks in a few seconds. Stage everything first (`git add -A`): the hook refuses a commit that leaves changes unstaged or files untracked. The skill is live from this checkout through its link in `~/.claude/skills`, so the hook is what keeps a broken script out of every session.

To run parallel Claude Code sessions, each in its own worktree, start each with `task agent:start` from the repository root. That needs the agent-worktrees repository checked out at `~/projects/go/agent-worktrees`; the other tasks work without it.
