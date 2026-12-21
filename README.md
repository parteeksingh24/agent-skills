<a id="agent-skills"></a>

# Agent skills I use every day

## Install a skill

```sh
npx skills add parteeksingh24/agent-skills --skill inspire
```

Replace `inspire` with any [skill below](#choose-a-skill). Choose your agent when prompted.

To try Inspire, start a prompt with `/inspire` in Claude Code or `$inspire` in Codex.

<details>
<summary>How to keep two skills with the same name</summary>

Installing a skill in the same folder replaces the existing copy. Use `--rename` to keep both.

```sh
npx skills add parteeksingh24/agent-skills --skill i-have-adhd --rename i-have-adhd-parteek
```

Call the fork with `i-have-adhd-parteek`. The original keeps `i-have-adhd`.

</details>

## Choose a skill

| Skill | Use it to |
| --- | --- |
| [`inspire`](skills/inspire/SKILL.md) | Find ideas for your project in [work from other fields](skills/inspire/references/reading-list.md). |
| [`source-researcher`](skills/source-researcher/SKILL.md) | Check a technical claim against docs, source code, and tests. |
| [`design-router`](skills/design-router/SKILL.md) | Pick a design skill for UI/UX work. |
| [`x-bookmarks`](skills/x-bookmarks/SKILL.md) ([fork](NOTICE.md#x-bookmarks)) | Search saved X posts (bookmarks and likes) offline. [Syncing with X](skills/x-bookmarks/references/setup.md) can cost money. |
| [`i-have-adhd`](skills/i-have-adhd/SKILL.md) ([fork](NOTICE.md#i-have-adhd)) | Get the answer first and see which decisions need your input. |
| [`github-pr`](skills/github-pr/SKILL.md) ([fork](NOTICE.md#github-pr)) | Draft a pull request with test results and rollback risks. |

[MIT License](LICENSE) · [Credits and sources](NOTICE.md)
