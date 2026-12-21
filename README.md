# Agent skills

Personal [Agent Skills](https://agentskills.io/specification) for engineering
and DevRel work, including investigating bugs, reviewing code, and writing docs.

| Skill | Try asking |
| --- | --- |
| [`inspire`](skills/inspire/SKILL.md) | Find three essays with memorable openings. Try each approach on my draft. |
| [`source-researcher`](skills/source-researcher/SKILL.md) | Does the SDK version in our lockfile retry timeouts? Show me the code that decides. |
| [`design-router`](skills/design-router/SKILL.md) | Our table jumps when new rows load. Which design skill would you use to fix it? |
| [`x-bookmarks`](skills/x-bookmarks/SKILL.md) | Which posts did I save about finding the first ten customers? |

[Browse the Inspire reading list](skills/inspire/references/reading-list.md) without installing anything.

## Install a skill

With [Node.js](https://nodejs.org/) installed, run this in your project to get Inspire.

```sh
npx skills add parteeksingh24/agent-skills --skill inspire
```

Choose your agent in the [installer](https://github.com/vercel-labs/skills).
Select the project to [try Inspire](#try-inspire) here, or install globally to use it across projects.

<details>
<summary>Install another skill</summary>

Each skill works on its own. Copy the command for the one you want.

**Source Researcher** checks technical claims against docs, source code, and tests.

```sh
npx skills add parteeksingh24/agent-skills --skill source-researcher
```

**Design Router** uses the skills you have. It asks before installing [optional design skills](skills/design-router/references/install.md).

```sh
npx skills add parteeksingh24/agent-skills --skill design-router
```

**X Bookmarks** searches a local archive on macOS or Linux. After installation,
[set up X API access](skills/x-bookmarks/references/setup.md). Syncing can cost money. Local searches work offline.

```sh
npx skills add parteeksingh24/agent-skills --skill x-bookmarks
```

</details>

<details>
<summary>Install several skills, choose a scope, or check what you installed</summary>

List the names after `--skill` to install Inspire and Source Researcher together.

```sh
npx skills add parteeksingh24/agent-skills --skill inspire source-researcher --project
```

- To use the skills across projects, replace `--project` with `--global`.
- To check the current project, run `npx skills list`.
- To check your global installs, run `npx skills list --global`.

</details>

## Try Inspire

Call Inspire by name. Use the same prefix for any skill in the table.

- In [Claude Code](https://code.claude.com/docs/en/skills), start with `/inspire`.
- In [Codex](https://learn.chatgpt.com/docs/build-skills), start with `$inspire`.

> /inspire It seems people skip our video editor's tour, then get stuck on their first cut. How could we teach them to trim a clip as they work? Show me the example that inspired your design.

One idea comes from a [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial-transactions.html).
It teaches savepoints by sending money to the wrong person, then undoing just that step.

Let a beginner trim a pause and hear what happens if they cut off the first word.
They can drag the edge back to restore it. Now they know a cut is reversible.

[![Inspire. Help your agent dream bigger. A wave of colored lines represents design, writing, software, agents, and product.](assets/inspire.png)](skills/inspire/references/reading-list.md)

## Check a change

Run these checks from the repository root.

| Command | Expected result |
| --- | --- |
| `npx skills add . --list` | The installer lists every skill in the table above without installing any. |
| `python3 -B tests/x-bookmarks.py` | The bookmark tests pass against a local mock API. They use temporary accounts and data. |

## License

Parteek Singh's original work is available under the [MIT License](LICENSE). Each skill includes a copy of the license and any applicable third-party copyright notices.

See [credits and sources](NOTICE.md) for the work behind these skills. The works linked in the Inspire reading list retain their own terms.
