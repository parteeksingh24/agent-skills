# Credits and third-party notices

## Inspire

[Fabian Stelzer's prompt](https://x.com/fabianstelzer/status/2121876478304415929)
inspired the idea of reading before deciding on a direction. Replies to the
post suggested opening the originals. Jason Liu's essay
[If You Want Taste, You're Gonna Have to Eat](https://jxnl.co/writing/2026/07/05/taste/)
informed the advice to follow your curiosity and look for specific decisions.

The [reading list](skills/inspire/references/reading-list.md) links to the
creators' work. Each linked work retains its own terms.

## OSS rules

The [`oss-rules` skill](skills/oss-rules/SKILL.md) uses Modem's
[OSS Rules library](https://ossrules.md/) to find examples. Its
[library guide](https://ossrules.md/llms.txt) explains how to check which
files a scan covered and link to the exact revision.

Matt Pocock's *Writing for Agents* informed the advice to
[make success observable](https://github.com/mattpocock/skills/blob/d81f3a183412e71a5b1e84ca21bc1a35eea03a60/skills/productivity/writing-for-agents/SKILL.md#L45-L53)
and [keep each rule in one place](https://github.com/mattpocock/skills/blob/d81f3a183412e71a5b1e84ca21bc1a35eea03a60/skills/productivity/writing-for-agents/SKILL.md#L78).
Aiden Bai's
[`tla` skill](https://github.com/aidenybai/tla-ts/blob/bd9c03647770d4e2f1def7fba4980c79d311dcba/skills/tla/SKILL.md#L54-L60)
inspired the request for a concrete example that demonstrates the failure.

## Design router

`design-router` uses a task-to-owner index and checks the resulting change in
the running app. Chloe Barreau's
[Playful Design router](https://github.com/Playful-Design/router/blob/51acd8d581c1a64f7b6d91aeb3a800c4671883ac/skills/playful-design-router/SKILL.md)
informed the intent table and installation hints. The
router itself had no license at the reviewed commit. This repo uses those ideas
in original wording.
[Remotion's router](https://github.com/remotion-dev/skills/blob/473352613039e718e46655a26df224851e84c4aa/skills/remotion-best-practices/SKILL.md)
informed the on-demand references and verification on the working surface.
[Ask Emil](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/ask-emil/SKILL.md)
informed the motion routes by task and the short recommendation.
[Better Interface](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-interface/SKILL.md)
sets the distinction between screen reviews and diff reviews.
[Vercel's skill injection](https://github.com/vercel/vercel-plugin/blob/6db9a2690f204ecc53f355895fcc19851dac0cf6/hooks/src/user-prompt-submit-skill-inject.mts)
informed early selection and avoiding repeated loads.

Adapted wording, under the [MIT license](skills/design-router/LICENSE):

- [`jakubkrehel/skills`](https://github.com/jakubkrehel/skills/blob/60bf140e43c98b248e6594487384ec967e89d98a/skills/better-interface/SKILL.md),
  Copyright (c) 2026 Jakub Krehel: "When two skills appear to cover one
  issue, assign it to the owner of the underlying rule."
- [`raphaelsalaja/skills`](https://github.com/raphaelsalaja/skills/blob/31031e9246a56cadb18e017521ff7e0c16c68050/skills/audit/SKILL.md),
  Copyright (c) 2026 Raphael Salaja: "This skill owns no interface rule,"
  sending each concern to the skill that owns it, and "A written project rule
  outranks a default here."

The load-on-demand step also draws on the ossrules.md router-files examples in
the [nuqs](https://github.com/47ng/nuqs/blob/fb0835c7ba0033d85a08f0c88822cda346ab546d/AGENTS.md#L62-L69)
and [pierre](https://github.com/pierrecomputer/pierre/blob/43c4783f330efe068f7248cc4f4417c4920da01c/AGENTS.md#L60-L67)
`AGENTS.md` files and Vercel's
[`build-agents`](https://github.com/vercel/vercel-plugin/blob/a7c53a284c9d2062ac5669199156c2ab07101f1f/skills/build-agents/SKILL.md)
skill. No sentence from them is reused.

## X bookmarks

The [bookmark skill](skills/x-bookmarks/SKILL.md) is a fork of
[Dividend Solo's x-bookmarks](https://github.com/dividendsolo/skillz/tree/a30525f5770503ad5fdc80b783644005c7bdaecf/skills/x-bookmarks).
It adapts the OAuth sign-in and bookmark removal flow under the
[MIT license](skills/x-bookmarks/LICENSE).

This version keeps a searchable local archive of bookmarks and likes.
It requests read access by default. Removing bookmarks requires separate
write access, a preview, and confirmation of the exact plan.

These ossrules.md examples informed the skill's section order, its script
table, its credential rules, its untrusted-source boundary, and its answer
shape. No sentence from them is reused.

- Hermes Agent's
  [`reddit-reading`](https://github.com/NousResearch/hermes-agent/blob/24fd22b94df040d843eb280ff197a4bcd99a6fc3/optional-skills/social-media/reddit-reading/SKILL.md)
  and
  [`grounded-citations`](https://github.com/NousResearch/hermes-agent/blob/24fd22b94df040d843eb280ff197a4bcd99a6fc3/skills/research/grounded-citations/SKILL.md)
- OpenClaw's
  [`xurl`](https://github.com/openclaw/openclaw/blob/0aad1e339ed4ffa627fa65455e74785373c556d3/skills/xurl/SKILL.md)
- LangChain Talon's
  [`configuration-hardening`](https://github.com/langchain-ai/deepagents/blob/229ffef3d41bbe6dcfff3852bbd2058331aabe01/libs/talon/deepagents_talon/defaults/skills/configuration-hardening/references/hardening-model.md)
- Paperclip's
  [`wiki-query`](https://github.com/paperclipai/paperclip/blob/5b913e794315530b95f2bc95dd80e3ebc266b257/packages/plugins/plugin-llm-wiki/skills/wiki-query/SKILL.md)

## I have ADHD

[`i-have-adhd`](skills/i-have-adhd/SKILL.md) is a fork of
[Ayoub Ghriss's i-have-adhd](https://github.com/ayghri/i-have-adhd/blob/839872f9d1cd634fed642b4589ce7226199cc15f/skills/i-have-adhd/SKILL.md).
It adapts [Pydantic's version](https://github.com/pydantic/pydantic-ai/blob/9e9fdc4ba18da5b277822dadbf2ab6e2af4ee070/.agents/skills/i-have-adhd/SKILL.md)
for readers who review an agent's work. It leads with results, describes
effort in steps, and separates decisions from work the agent can finish.
The [MIT license](skills/i-have-adhd/LICENSE) includes both notices.

## GitHub PR

[`github-pr`](skills/github-pr/SKILL.md) adapts
[Matt Pocock's PR skill](https://github.com/mattpocock/skills/blob/984a2c023c9fb42bb6ea40c70a652284a109dc05/skills/engineering/pr/SKILL.md)
and the visual examples it credits to
[HumanLayer's Show Me](https://github.com/humanlayer/skills/blob/ca7c8088db69e315a8b2deea43820270457f8f3c/plugins/show-me/skills/show-me/SKILL.md).
This version rates risk by what a revert can undo and pairs checks with
observed results. The [MIT license](skills/github-pr/LICENSE) includes both notices.
