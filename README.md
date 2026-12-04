# claude-skins

A modern skin for Claude Code. A [mod](https://code.claude.com/docs/en/plugins/mods/overview) that
redraws the transcript: tool calls with icons and timings, edits as diff cards, tables as
cards, shell output in a terminal card, a spinner that shows what Claude is doing, and a band
above the prompt with your context and plan limits and, from 50% of the way to auto-compact, a Compact button. Seven skins, light and dark,
a settings page, and your own agent can design a new skin with you.

<img alt="The same Claude Code turn switching skins with /skin: noir, Tokyo Night, Dracula, Catppuccin" src="docs/demo.gif">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/previews/hero-light.svg">
  <img alt="A Claude Code turn with the noir skin: tool rows with icons, an edit as a diff card, and the writing spinner" src="docs/previews/hero-dark.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/previews/spinners-light.svg">
  <img alt="The four spinner animations: thinking, running a tool, writing, waiting" src="docs/previews/spinners-dark.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/previews/terminal-light.svg">
  <img alt="Shell output in a terminal card" src="docs/previews/terminal-dark.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/previews/usage-light.svg">
  <img alt="Context and plan limit rings with tokens and resets, and the context breakdown bar" src="docs/previews/usage-dark.svg">
</picture>

These previews are drawn by the mod's own card code (`scripts/previews.ts`), not screenshots.

## Install

Needs Claude Code 2.1.287 or later, in a terminal or the desktop app's Code tab.

```
/plugin marketplace add nycom/claude-skins
/plugin install skins@hellosverre-mods
```

Or take it with the rest of the set (savvy-progress, filetree, cache-tax) from one marketplace:

```
/plugin marketplace add nycom/claude-kit
/plugin install skins@claude-kit
```

## What it redraws

| Site | Desktop app | Terminal |
|---|---|---|
| Tool calls | A line icon per kind, a spinning ring while it runs, a cross when it failed and a dotted ring when interrupted, lines changed and time taken | A node on the turn's rail with the same facts |
| Edits | A diff card: file, `+N −M`, the first lines changed, numbered, in green and red, and a copy button for the whole patch; the alt text carries the patch too, capped at 4000 characters, with paths relative to the session (`a/` and `b/`) | Claude Code's own diff |
| Shell commands | A terminal card: status pill, output with stderr apart, long output folded, and a copy button for the output | Claude Code's own output |
| Tables in replies | A rounded card of real text, not an image: a header band in muted capitals, zebra rows, each cell drawn as markdown so links click, text selects and inline code and bold show as in a reply, long cells wrapped in full, a column never narrower than its longest word; a copy button in its top-right corner, which gives the markdown. A table of more than 12 columns, or one that would take a reply's grids past 1500 elements (the app refuses a reply of more than 2000), stays markdown, with a copy button under it | A cell grid with a header band and zebra rows, and the same copy button |
| Code blocks in replies | Claude Code's own, with its copy and run buttons, beside a table too | The same |
| Spinner | An animated icon per phase: thinking, tool use, writing, waiting | The skin's word with a band of light through it |
| Above the prompt | A band as tall as the PR bar and the input: rings for context, measured to where auto-compact fires (with its tokens, `96k/167k`; the model's window when auto-compact is off) and each plan limit (with when it resets: `2:40pm` today, `tmrw 9:00am`, `Mon 9:00am` within the week, `next Fri 9:00am` a week off; none once it has passed); until a session's first reply brings live figures, each plan limit shows the last reading saved, and 0% once its window has reset, a thin bar of what fills the context as /context counts it (each part's name and share in its alt text, `msgs 61%, tools 22%, …`), a Compact button from 50% of the way to auto-compact, and from 70% a "Compact now" nudge. The context ring is a CDJ-style jog ring of 12 segments whose unlit ones light in turn toward 12 o'clock, faster and brighter as it fills: faint in the accent, warn from 70%, and from 90% one segment blinking in the error colour, the arc dimming on the same beat from 97%. The plan limit rings share the 12 segments and hold still until 80%, then chase slowly in warn, and from 95% blink their last segment in the error colour. A narrow band drops the bar first, then the resets and the tokens; the Compact button never moves for them. A reset's label redraws at midnight and when it passes. From Claude Code 2.1.330, another mod's row there is drawn as a part of its own; the skin moves its part last, so the band stays nearest the prompt, and the band's part holds the band alone and stays the same as that row comes and goes. A mod that draws beneath the skin's own hook sits above the band | Block meters with the same tokens and resets, the parts as a row of coloured cells, and the same button, pressed with `c` once ctrl+x tab focuses the band |
| Turn footer | (not raised on desktop) | Time, tool count and lines changed |
| Your prompts | Claude Code's own bubble, with its copy, rewind and fork buttons | A rounded outline sized to what you typed; attached images stay below it |
| The question dialog | A band naming its topics above Claude Code's own dialog | The same |

A card rises in row by row on its first draw only, the last row starting within a quarter second of
the first; desktop, mobile and VS Code each count their own first draw, so a redraw (a setting, a
theme change) never replays it. A diff or terminal card scrolled back into view, or drawn again under
a new request, holds still. A table draws no animation, so there is nothing to replay.
On the desktop a redraw never restarts a running loop: the spinner, a running call's icon and the band's rings each keep their own place.
The band's rings grow from the reading they last showed, and only the rings that moved animate; 1.2s
after a change the band settles still, so nothing replays. The context bar never animates. Its parts
are the local estimate /context makes, which sends no requests, read whenever the band's numbers refresh. Reduced motion holds the icons, the cards,
the band's rings and the jog rings' chase still, whether it is the system's setting or
Claude Code's own Reduce motion, which also turns the terminal shimmer off. Each card's copy button is the
icon ⧉ (`[copy]` with ASCII icons), dim until hovered or focused. A skin only changes what is drawn: the stored
conversation, and what the model reads, are untouched. Agents, plan mode and the permission prompt keep
Claude Code's own drawing. The default skin is **noir**, black and white. Cards have no background of
their own, so they sit in the page. On a light Claude Code theme every skin switches to its light palette,
and a skin you made from a built-in keeps that skin's light palette. Every role in every skin reads at
4.5:1 or better on Claude Code's dark backgrounds, where the muted text was lifted wherever it fell short, and
on its light one, where the palettes derived from the dark ones are checked and deepened until they do.
On a diff, line numbers and `+`/`−` are drawn in the text colour so they stay readable on the tint, and
the band's rings and context bar are a faint track under fills that hold 3:1 against it; on a skin where two or more parts share one exact colour, as noir does, the parts step down in opacity in order (1, .8, .62, .48, .38) and a 1px gap parts the segments. With the `auto` theme it
follows your terminal's background (`COLORFGBG`) or, failing that, the system's light or dark mode, checked again every minute.
Set `SKINS_THEME=light` or `SKINS_THEME=dark` to choose yourself, for example when you launch with
`claude --settings '{"theme":"dark"}'`, which skins cannot see.

## Make it yours

- **`/skin`** opens the settings: pick a skin, see a live preview, switch the rail, tables, shimmer,
  band and icons, and repaint any colour. Repainting a built-in skin saves it as your own `my-<skin>`.
- **`/skin gallery`** shows every element the skin draws, numbered, to point at when you want one changed.
- **Ask your agent.** The mod gives Claude a `design` tool and a short guide, so "make me a skin that
  feels like a sunset" builds one and applies it while you watch.
- **`/skin <name>`**, `/skin list`, `/skin off`, and `/skin rail|tables|shimmer|band|clip on|off` for quick switches.
- **`/skin pin`** gives this folder a look of its own: later changes here stay here. **`/skin unpin`**
  returns it to the default, and **`/skin share`** makes this folder's look the default for the rest.
  Made skins are shared by every folder.

Your choices are remembered across sessions.

## What it can reach

It draws and remembers. It reads the session's directory, your context and plan usage (and, while the band is on, the local estimate of what fills the context), Claude
Code's theme and Reduce motion settings and the `SKINS_THEME` and `COLORFGBG` variables; keeps its settings in the mod store; registers one tool for your agent; and
compacts only when you press Compact, and copies only when you press a card's copy button. With the `auto` theme it asks the system for its appearance once a minute (`defaults read -g AppleInterfaceStyle`
on macOS, `gsettings get org.gnome.desktop.interface color-scheme` on GNOME); it starts no other
process, touches no file and makes no network call. It also publishes the drawn skin's colours as `skins.theme`
(`mode`, `accent`, `foreground`, `dim`, `red`, `selection`, `background`; `null` while the skin is off) for other mods' panels to match.
Check it yourself:

```bash
claude plugin validate .
```

## Add a built-in skin

A skin is one file. Copy `hooks/themes/nord.ts`, change the colours and words, then add one line to
`hooks/themes/index.ts`.

```bash
claude plugin test
```

## Develop

```bash
claude --plugin-dir .
```

Saving a file reloads the mod in the running session. `/plugin-types` writes the type declarations
into `.claude/types` for your editor. `npx tsx scripts/previews.ts` redraws the README previews.

## License

MIT
