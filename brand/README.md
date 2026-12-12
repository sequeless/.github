# Sequeless brand kit

Use this kit for anything that carries the Sequeless name: sites, READMEs, slides and profiles. The kit holds the logo files, the colors, the fonts, and the approved words.

## Logo

| File | Use it for |
| :-- | :-- |
| [`mark.svg`](mark.svg) | The S mark alone: favicons, small icons and app tiles. |
| [`logo.svg`](logo.svg) | The mark with the wordmark, on light backgrounds. |
| [`logo-on-dark.svg`](logo-on-dark.svg) | The mark with the wordmark, on dark backgrounds. |
| [`avatar.png`](avatar.png) | The organization avatar, 1024x1024, with a full-bleed amber square. |
| [`../profile/images/banner.png`](../profile/images/banner.png) | The header of the organization profile. |

The wordmark in the SVG files is outlined, so it needs no font. The wordmark is `sequeless` in lowercase, in Space Grotesk Bold, with letter spacing of -0.03em.

Rules:

- Keep the amber tile and the dark S. Do not recolor the mark.
- Keep clear space around the logo of at least half the tile width.
- Do not stretch, rotate or add effects to the logo.
- On GitHub, use PNG or outlined SVG. GitHub does not load web fonts.
- The S sits slightly low in its tile. This is the approved drawing. Do not re-center it.

## Colors

The brand uses the amber theme. [`tokens.css`](tokens.css) holds every value as a CSS variable.

| Token | Value | Use |
| :-- | :-- | :-- |
| `--mark` | `#f2a93b` | The amber of the mark tile and the diagram strokes. |
| `--ink-900` | `#14162b` | Text, the S glyph and dark backgrounds. |
| `--brand-600` | `#9a5a00` | Primary buttons and brand text on light backgrounds. |
| `--brand-700` | `#7a4700` | Links. |
| `--brand-100` and `--brand-50` | `#fdeccb`, `#fef7e8` | Soft brand backgrounds. |
| `--accent-700` and `--accent-100` | `#0b7d68`, `#d3f3ec` | Secondary accent, such as the Write badge. |
| `--paper-50` | `#fcfaf5` | The page background. |
| `--line` | `#e2d9c6` | Borders and rules. |
| `--ink-700`, `--ink-500`, `--ink-300` | `#3a3d57`, `#6b6e85`, `#b9b7b0` | Body, muted and subtle text. |

## Type

- **Space Grotesk** (500, 600, 700) for the wordmark and headings, with letter spacing of -0.01em.
- **Inter** (400, 500, 600) for body text.
- **JetBrains Mono** (400, 500) for code and the subject, predicate and object labels.

## Words

| Item | Text |
| :-- | :-- |
| Name | Sequeless. Write it with a capital S in prose, and in lowercase only in the wordmark. |
| Tagline | Knowledge that does the work |
| Description | Define your business objects once, in an ontology. Sequeless keeps their state, answers queries over it, and reacts to what changes. |
| Name note | Sequeless is a nod to SQL-less. You describe your business once, in an ontology, and then work with it, so you do not write SQL to get at your knowledge. |
| Website | https://sequeless.org |

Claim carefully:

- Say that people and agents do not have to write SQL. Do not say that Sequeless has no database. The store has a Postgres adapter.
- The project is pre-1.0. Do not suggest that it is ready for production.
- `sequeless-knowledge` only reads. Do not use it to suggest that deduced answers trigger actions.

## Groups

Modules appear in this order and under these names: Foundation, Read, Write, Tooling, Application. The [profile README](../profile/README.md) lists the repositories in each group.

## Source

The approved design is the `prototype/home-variants` branch of [`sequeless.github.io`](https://github.com/sequeless/sequeless.github.io). The live site's `assets/css/sequeless.css` holds the current tokens. If the two differ, the site wins, and this kit should be updated.
