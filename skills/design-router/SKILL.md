---
name: design-router
description: Use first when researching, building, changing, or reviewing an interface or design system. Also use for DESIGN.md, HTML page metadata, taste canvases, interaction demos, launch visuals, social previews (Open Graph / OG share images), brand assets such as logos, typefaces, banners, or illustrations, and choosing a design skill. General code review, backend work, and prose editing use their own workflows.
license: MIT
---

# Design router

## When to use

- The user wants to research a UI decision, revise a taste canvas, record an interaction, or stage a product shot.
- The task builds, changes, or reviews a screen, component, interaction, or interface copy.
- The task makes a logo, typeface, social preview image, banner, generated image, or design system.
- The user asks which design skill fits.

## When not to use

- A general diff review stays with the code review workflow, even when the diff touches frontend files.
- Backend work and prose such as READMEs, guides, or posts keep their own workflows.
- A request that names a skill goes straight to that skill.

## 1. Pick the owner

The owner is the skill that handles the task. Use the skill the
user names. Otherwise, choose the first row that matches the main outcome. Use the remaining rows for
distinct subtasks as they start. All named skills are optional.
Check which ones are available before routing. If the user only wants a
recommendation, explain the match and stop there.

| Task | Owner |
| --- | --- |
| Converting an app that does not use Graphical yet to a supplied Graphical theme | `graphical-convert` |
| Graphical token or component drift | `graphical-audit` |
| Interface regressions introduced by a branch, pull request, or diff | `interface-review` |
| Building or changing a screen in an app that already uses Graphical, with a `GUI.md` | `graphical-ui` |
| A review across several design domains of an existing screen or flow | `better-interface` |
| Seeding a design world or refreshing an Impeccable-managed `DESIGN.md` with a `world` field or `.impeccable/design.json` | `impeccable` |
| Writing a standalone `DESIGN.md` from an existing product or a rendered public site | `create-design-md` |
| A vague whole-app ask, such as inconsistent UI or needing a design system | `design-system-boss` |
| Building a design system from the interface an app already ships, or replacing hardcoded values with tokens | `build-design-system` |
| A read-only report of how hardcoded style values map onto existing tokens | `token-mapping` |
| Moving an app's screens onto a design system that already exists | `migrate-design-system` |
| One component's documentation entry, from its code and real call sites | `component-docs` |
| Creating per-page social preview images and wiring them into the site | `link-previews` |
| Fixing page titles, canonical URLs, robots meta tags, favicons, JSON-LD, or social tags that point to the wrong text or image | `fixing-metadata` |
| Staging a real product screen in 3D for a launch image or clip | `product-shot` |
| Recording one interaction in a running app as a short demo | `package-my-work` |
| A faux product UI, feature-card illustration, or staged cursor demo | `stageshow` |
| A banner, cover, ad, or brand card that sets the real logo and exact copy over generated art | `branded-graphics` |
| A generated image, illustration, or photo, or an edit to one, delivered as an asset | `fal-media` |
| A short visual or motion idea that needs expanding into a detailed brief | `blank-page` |
| Revising an existing taste canvas and saving a new version | `refine-taste` |
| A visual moodboard or a collection of references that share a trait with an image, site, object, or idea across fields | `find-references` |
| Extracting a reference's design language into a new taste canvas | `extract-taste` |
| Building a screen from a Figma file, screenshot, or other design image | `build-design` |
| Rebuilding a live reference from its source and computed values, then comparing side by side | `match` |
| Comparing how real products solve a UI problem to recommend one approach before building | `ui-research` |
| Comparing working alternatives for one design decision | `prototype` |
| Showing all states and variants of existing components on a development page | `lab` |
| Redesigning an existing screen from real product references | `redesign-screen` |
| Finding product screens, flows, or marketing sections on Mobbin | `search` |
| Building or reviewing a data table or grid, including sorting, column resizing, row selection, keyboard navigation, and refresh behavior | `table-behaviors` |
| Building a form's input, validation, and submission behavior | `forms` |
| Building a dialog, popover, menu, or sheet with dismissal and focus handling | `overlays` |
| Drawing a missing icon in the project's existing icon style | `icons` |
| Building or redrawing a whole icon library | `iconset` |
| A logo, mark, or wordmark for a product | `make-logo` |
| A custom typeface fitted to reference fonts | `make-font` |
| Checking a rendered page for overflow at breakpoint edges, zoom, or enlarged text | `viewports` |
| Fixing layouts at every width, with before and after screenshots | `viewport-audit` |
| Layout that shifts as fonts, images, or data arrive, or when a click inserts content | `fix-layout-shift` |
| Diagnosing a slow page load from a recorded trace | `vitals` |
| A recorded keyboard-only walk of a running page | `keyboard` |
| Accessibility: keyboard access, focus order, ARIA, or WCAG failures | `better-accessibility` |
| Removing unnecessary motion | `remove-animations` |
| An interface that feels static | `find-animation-opportunities` |
| A plan to improve motion across a whole app | `improve-animations` |
| An animation that jumps, restarts, or ignores clicks when interrupted | `interrupt-ui` |
| A recorded performance trace of one interaction | `frames` |
| Dropped frames or animation performance choices | `animation-performance` |
| Motion driven by a drag, swipe, or other gesture | `gestures` |
| Coordinating several elements in one transition | `choreograph` |
| Exact values or a recipe for one transition: duration, easing, spring, press scale, enter, exit, icon swap, or shared layout | `better-motion` |
| Deciding on or building a single web animation | `animate` |
| Detailed critique of an existing animation implementation | `review-animations` |
| A scrubbable breakdown of an animation in this project | `deconstruct` |
| How a site, effect, or animation was built, from a URL or screenshot | `explain-interface` |
| The name for a motion effect the user can only describe | `animation-vocabulary` |
| How a component feels on hover, press, or focus, when no narrower row fits | `emil-design-eng` |
| A palette, color tokens, or contrast ratios | `better-colors` |
| A type scale, font features, wrapping, or truncation | `better-typography` |
| Interface copy: labels, errors, empty states, confirmations | `better-writing` |
| Grouping, reading order, or room for translated and mirrored text | `better-layout` |
| A measured report of edges, gaps, or radii that miss by a pixel or two | `alignment` |
| Radius, shadows, optical alignment, or icon states, with exact values | `better-ui` |
| Phone browser, touch, safe-area, or on-screen keyboard behavior | `mobile-native` |
| Worst-case data, empty fields, or missing states | `break-ui` |
| Refining one working screen that feels cluttered, weakly grouped, or inconsistent, within its existing design language | `better-interface` |
| Adding or fixing shadcn components | `shadcn` |
| Choosing a library for toasts, drawers, command menus, charts, or drag and drop | `pick-ui-library` |
| A CSS layout, selector, or styling problem | `good-css` |
| Any other design, critique, audit, or polish | `impeccable` |

In a Graphical project, the Graphical skill stays the owner when the task also
needs animation, CSS, or components.

When two skills appear to cover one issue, assign it to the owner of the
underlying rule. For example, a missing focus indicator is accessibility.
Tuning how a visible focus state animates is interaction polish. Use
`better-layout` to choose the layout and `good-css` when implementing it.

`copy`, `color`, `motion`, and `defaults` are a second set of standards that
overlaps the `better-*` rows, and `stress` covers the same ground as
`break-ui`. Use those alternatives when the user names them.

When a motion request does not say whether the motion is wrong, missing, or
too much, ask which before picking a row.

## 2. Load the owner

When reconstructing a public site with `create-design-md`, keep the draft
separate from the current product's `DESIGN.md`.

For `find-references`, work from the material the user shared. Ask before
reading the clipboard or searching personal folders for a missing image.
Keep the board private unless the user asks to publish it.

If the owner is available, read its `SKILL.md` and follow its prerequisites.
Respect the host's invocation policy. If a skill needs an explicit request,
let the user know how to invoke it.

If the owner is missing, check [the install guide](references/install.md).
Suggest only the relevant package.

For every route, get approval before installing packages, creating a
branch or commit, or starting another agent.

Use an available equivalent if it covers the task. Otherwise apply the
project's conventions directly. For a screen review, identify the main task,
check the rendered layout at the affected widths, and describe the change
that would help most. Say which evidence you could not obtain.

## 3. Work and verify

Scale these steps to the change. A copy tweak needs the project's rules and
the copy owner, not every step below.

- Check the project's design tokens and written rules first. A written project rule outranks a default here.
- Use `good-css` before editing styles if available.
- When `impeccable` owns broad work, it picks its own command and reference files, and its checklist is the only one to apply.
- If using Mobbin, consult its `best-practices` skill when available.
- Start with the references the user shared and any the owner already
  found. Use `extract-taste` when one reference's design language should
  carry into the work.
- When the visual direction is open, look for exceptional work before
  building. With the user's permission, explore saved references on [Recent Design](https://recent.design/my/saved),
  [Detail](https://detail.design/bookmarks), or [Marked](https://marked.dev/collections/unsorted).
  Use Marked's `search_refs` when its MCP server is connected. Skip
  collections you can't access. Follow promising ideas into other products
  and disciplines.
- Study the actual images and watch the interactions. When a reference
  shapes a decision, credit the creator, link to the original, and explain
  which detail fits the project.
- Check existing components before adding one. List the screen's states.
  Use `reuse` and `states` if available.
- Check affected widths, states, and interactions in the running app when
  browser access is available and permitted. `verify` has the steps. Use
  `break-ui` when extreme data is part of the risk. State which checks you
  ran and any you could not run.
- If installed, suggest `learn-taste` after a design correction. It can turn
  the correction into a project rule.

## Output

Name the owner and why it fits. For completed work, add the verification
result to the owner's own output.
