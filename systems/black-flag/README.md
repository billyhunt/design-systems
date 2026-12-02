# Black Flag style guide

> No quarter for bad user interfaces.

Live at [billyhunt.com/design-systems/black-flag](https://www.billyhunt.com/design-systems/black-flag/).

<img src="screenshots/specimen-night.png" alt="Black Flag specimen in Night: tall Oswald wordmark in bone on black, square mono section links" width="49%"> <img src="screenshots/specimen-day.png" alt="Black Flag specimen in Day: the same page in near-black ink on warm paper" width="49%">

Black Flag is a dark, pirate-flavored design system with two modes: **Night**
(black hull, bone ink, one blood red) and **Day** (warm paper, near-black ink,
the same red). It looks like a punk zine, not a theme park. The theme lives in
the colour, the type, three status flags and a few words. It never gets in the
way of the task.

It started from five explorations: Chart Room, Brass and Teak, Black Flag,
Port Royal and Letter of Marque. It keeps Black Flag's palette and type and
borrows the shapes of maritime signal flags for status.

| File | Role |
|---|---|
| `index.html` | Start here. Every token and component, live, in both modes. |
| `README.md` | The rules and why they exist. Read this before you design anything new. |
| `black-flag.css` | Drop-in stylesheet: tokens for Night and Day, `.bf-*` components, print. Inert until an element opts in. The source of truth for every value. |
| `tokens.json` | The same tokens in the Design Tokens Community Group (DTCG) format, for design tools. `$value` is Night; Day is under `$extensions["com.blackflag.mode"].day`. |
| `assets/flags/` | The three status flags as standalone Scalable Vector Graphics (SVG) files in Night colours. For decks and documents; in code, use the `<symbol>` sprite in `index.html` so fills follow the tokens. |
| `screenshots/` | The top of `index.html` in Night and Day, as Portable Network Graphics (PNG) files. |

When a value changes, change `black-flag.css` and `tokens.json` together.

---

## 1. Principles

1. **Controls stay literal.** Buttons, menus, labels and navigation say exactly
   what they do: Save, Delete, Run checks. Never "Walk the plank".
2. **Flavor goes in feedback.** Toasts, empty states, 404 pages and loading
   text may carry one nautical word or phrase. One per screen.
3. **One red problem per screen.** `blood` marks danger and the brand. Several
   red elements are fine when they all point at the same problem.
4. **Flags mark status, never alone.** Three flags, one shape per state, always
   beside a text label.
5. **Square and flat.** No radius, no shadows. Layers come from the surface
   steps (`hull`, `deck`, `rigging`) and 1px lines.
6. **Calm is grey.** Normal values in charts are `chart-calm`. Only problems
   get colour.

## 2. Using it

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Oswald:wght@500&family=IBM+Plex+Sans:wght@400;500&family=IBM+Plex+Mono:wght@400;500&display=swap">
<link rel="stylesheet" href="black-flag.css">

<body class="bf">
```

- **Mode.** Night by default. Day when the operating system (OS) is in light mode, unless the
  root element has `data-theme="night"`. Force Day with `data-theme="day"`.
- **Components** opt in by class: `.bf-btn`, `.bf-input`, `.bf-card`,
  `.bf-tag`, `.bf-banner`, `.bf-toast`, `.bf-bars`, `.bf-table`, `.bf-pre`.
  See `index.html` for markup.
- **Fonts** load from Google Fonts in v0.1. Self-hosting them (as Alethia
  does) is a to-do.

## 3. Colour

Seventeen tokens, same names in both modes. Build with token names, never hex
values.

| Token | Job | Night | Day |
|---|---|---|---|
| `--hull` | Page ground | `#121212` | `#F2ECE0` |
| `--deck` | Cards, panels, rows | `#1C1C1C` | `#FAF7F0` |
| `--rigging` | Raised: toasts, menus, banners | `#2A2A2A` | `#FFFDF8` |
| `--line` | Decorative dividers | `#3A3A3A` | `#DDD4C3` |
| `--line-strong` | Control borders | `#6B6B6B` | `#8A8174` |
| `--ink` | Text, icons, focus, primary fill | `#EDE6D6` | `#1A1714` |
| `--driftwood` | Secondary text, planned state | `#A39B8B` | `#6B6359` |
| `--blood` | The accent: danger, banner edge, brand | `#B52A24` | `#B52A24` |
| `--on-blood` | Text on blood | `#EDE6D6` | `#FFFDF8` |
| `--blood-text` | Down and error text | `#E8564E` | `#B52A24` |
| `--seaglass` | Healthy text, healthy pennant | `#6FAE8F` | `#2F6E52` |
| `--brass` | Degraded and warning text | `#C9A24A` | `#82600F` |
| `--flag-down` | Down flag, down bars | `#C8322B` | `#B52A24` |
| `--flag-degraded` | Degraded flag field, degraded bars | `#C9A24A` | `#C9A24A` |
| `--flag-check` | Degraded flag's black quarters | `#121212` | `#121212` |
| `--flag-edge` | Degraded flag's edge | `--line-strong` | `--line-strong` |
| `--chart-calm` | Normal chart values | `#454545` | `#DDD4C3` |

Every text pair passes Web Content Accessibility Guidelines (WCAG) AA (4.5:1)
in both modes. The full table is in `index.html`. Four known limits, by design:

- By Night, `--blood-text` is 4.0:1 on `--rigging`. Keep red text on `--hull`
  or `--deck`.
- By Night, the down flag (`--flag-down`) is 2.7:1 on `--rigging`, the banner
  surface, below the 3:1 for graphics. A flag is never alone: its label carries
  the state.
- By Day, `--flag-degraded` bars are 2.2:1 on `--deck`. A bar never carries
  state alone: its row always has a flag and a label.
- `--chart-calm` is quiet on purpose (1.4 to 1.8:1). It means "nothing to see."

The primary button is `--ink` with `--hull` text. It is not red. Red means
danger.

## 4. Type, space, shape

- **Oswald** 500 for display (56), heading (32) and title (20). Display and
  heading are always capitals. **IBM Plex Sans** 400/500 for body (15 on 1.6)
  and interface text. **IBM Plex Mono** for labels, buttons and tags (12px capitals at
  +0.08em) and for toasts, identifiers and data (13).
- **Space:** 4, 8, 16, 24, 48. Nothing in between.
- **Shape:** square everywhere. `--radius-sm` (2px) is for checkboxes;
  `--radius-full` is for avatars. Rules are 1px. The state edge on banners and
  toasts is 3px.
- **Depth:** none. No shadows, no glow.

## 5. Status flags

Three flags show status. They borrow the look of maritime signal flags, not
their meanings. Each state has its own shape, so you can tell them apart
without colour.

| State | Flag | Shape | Label colour |
|---|---|---|---|
| Healthy | Seaglass pennant | Triangle | `--seaglass` |
| Degraded | Yellow and black checks | Rectangle | `--brass` |
| Down | Red swallowtail | Swallowtail | `--blood-text` |
| Planned, unknown | None | — | `--driftwood` |

Rules:

- **Always with a text label.** The label carries the meaning.
- **Three flags only.** Do not add flags for other states.
- **Size:** 24 × 16 in tags and rows; 36 × 24 or larger in banners. Never
  smaller than 24 wide.
- **Status only.** Not in navigation, buttons, section headers, avatars or
  running text.
- **No skulls.** They read as danger, even as a joke.

The flags ship as an SVG `<symbol>` sprite at the top of `index.html`. Copy
the sprite into a page and draw a flag with
`<svg class="bf-flag"><use href="#bf-flag-down"/></svg>`. Fills come from the
flag tokens.

## 6. Voice

Pirate flavor has a budget. It goes only where it cannot get in the way.

| Place | Plain | Black Flag |
|---|---|---|
| Button | Delete | Delete |
| Delete toast | 4 files deleted. | Scuttled. 4 files deleted. Undo? |
| Save toast | Changes saved. | Logged. Changes saved. |
| Empty state | No projects yet. | Open water. Start your first project. |
| Loading | Loading… | Raising sails… |
| 404 | Page not found. | Off the map. This page does not exist. |

- **Never in errors that block work.** An error says what happened and what to
  do.
- **No pirate speak.** No "arr", "matey" or "ye". Nautical nouns and verbs only.

## 7. Mark and print

There is no logo yet. The wordmark is "Black Flag" in Oswald capitals, in
`--ink`.

Black Flag always prints in Day, on white. Flags keep their shapes, so status
survives greyscale.

## 8. Not done yet

- A logo and favicon.
- Self-hosted fonts.
- Checkbox, radio, switch, select, menu, dialog and tooltip.
- A Windows high-contrast pass.
