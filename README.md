# Agent skills

[Browse the 110 works in Inspire](skills/inspire/references/reading-list.md) · [Install a skill](#install-a-skill) · [Credits](NOTICE.md)

[![Inspire. Help your agents dream bigger. A wave of 110 lines groups examples by design, writing, software, agents, and product.](assets/inspire.png)](skills/inspire/references/reading-list.md)

What could a video editor learn from a game that teaches you how to play as you go?

Give `inspire` a decision you're stuck on. It studies how other people solved a similar problem, then brings a specific idea back to your work.

> /inspire It seems people usually skip our video editor's tour. Study how video games teach users without stopping play. Redesign the user setup so beginners learn by trimming a clip of their own.

A useful answer might replace the tour with a clip on the timeline. Let the first drag trim it, play the result, and show how to undo it. Ask which game inspired that choice.

## Install a skill

Run this in your project with [Node.js](https://nodejs.org/) installed.

```sh
npx skills add parteeksingh24/agent-skills --skill inspire
```

Choose your agent when the [installer](https://github.com/vercel-labs/skills) asks. In [Claude Code](https://code.claude.com/docs/en/skills), type `/inspire`. In [Codex](https://developers.openai.com/codex/skills/), type `$inspire`. Include the task you want help with.

Replace `inspire` in the command to install another skill. Each works on its own.

| Skill | Try asking |
| --- | --- |
| [`inspire`](skills/inspire/SKILL.md) | Find three essays with memorable openings. Try each approach on my draft. |
| [`source-researcher`](skills/source-researcher/SKILL.md) | Does the SDK version in our lockfile retry timeouts? Show me the code that decides. |
| [`design-router`](skills/design-router/SKILL.md) | Our table jumps when new rows load. Which design skill would you use, and how would you check the fix? |
| [`x-bookmarks`](skills/x-bookmarks/SKILL.md) | Find the launch posts I saved about getting the first ten customers. |

The design router recommends [optional tools](skills/design-router/references/install.md). It asks before installing them.

For X, [set up API access](skills/x-bookmarks/references/setup.md) on macOS or Linux. Syncing can cost money. Searches of your local archive work offline. Sign-in is read-only by default. Removing a bookmark on X leaves the local copy intact.

## Check a change

Run `python3 -B tests/x-bookmarks.py` to exercise the bookmark script against a local mock API. The tests use temporary accounts and data.

Run `npx skills add . --list` from this checkout to see which skills the CLI discovers.

## License

Parteek Singh's original work is available under the [MIT License](LICENSE). Each skill includes a copy of the license and any applicable third-party copyright notices.

See [credits and sources](NOTICE.md) for the work behind these skills. The works linked in the Inspire reading list retain their own terms.
