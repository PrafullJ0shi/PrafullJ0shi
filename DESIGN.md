# GitHub profile: design notes

Written before the README or the banner. Everything in this folder follows it.

## Idea

The profile page is a one-page technical report about the work, not an ad for
the person. Banner, intro, project list, links. It reads like a NASA technical
report cover or a Tufte page: quiet, printed on paper, every line a fact.
Nothing on it needs a tagline.

Left out on purpose: kicker lines, long report-style headings, emoji, card
grids, stat widgets, streak images, gradients, glows, shadows.
No schooling, no place, no personal details. Projects and links only.

## Colour

One accent. It is the same burnt orange the profile already uses.

| Token | Light | Dark | Use |
|---|---|---|---|
| `paper` | `#F3EEE4` | `#14120F` | banner background (explicit, so the SVG never depends on the page) |
| `ink` | `#1A1712` | `#F3EEE4` | name |
| `rule` | `#1A1712` at 18% | `#F3EEE4` at 22% | hairline |
| `accent` | `#C45C26` | `#E0845A` | one short rule under the name, badge fill |

The dark accent is the same hue, lifted so it keeps a 4.5:1 contrast on `#14120F`.
Ink on paper is about 15:1 in both modes. No other colours. No gradients.

## Type

Two families, no more.

- **Source Serif Pro Semibold** for the name in the banner.
- **IBM Plex Mono** for anything set as code in the README (repo names are links, so mono is only used in code spans).

GitHub renders an SVG inside an `<img>`, which blocks web fonts. So the name is
converted to outlines (paths) from the font file with fontTools, and the banner
needs no font at all. The README body uses GitHub's own type, which is fine:
the banner and the structure carry the style.

Fixed scale for the banner, in px: `96` (name). That is the only text in it.
Fixed scale for the README: GitHub's `h2` for section heads, body text, bold
repo names. No `h1`, no centred headings, no font tags.

## Spacing

Fixed scale in px: `8 / 16 / 24 / 32 / 64`.
Banner is 1280 x 240. Left margin 64. Name baseline 144. Accent rule is
64 wide and 4 tall, 24 below the baseline. Hairline sits 32 above the bottom edge
and spans the full width between the two 64px margins.

## Banner

- Heading is the name, `Prafull Joshi`, plain. No kicker, no subtitle, no role.
- Two files: `banner-light.svg` and `banner-dark.svg`, chosen with `<picture>` and
  `prefers-color-scheme`. Each has its own explicit background rectangle.
- Alt text is the name only.
- PNG renders are for checking only and are not uploaded.

## README

Order is fixed:

1. Banner.
2. Badges: at most five, flat, accent fill, label colour `#4A453C` (readable on white and on GitHub dark).
3. Intro: two or three plain sentences about what he builds.
4. Projects, grouped: trading research on Hyperliquid, tools, hackathon builds.
   One honest line per project, links to repo and live site only where the site
   resolves (checked 2026-12-08).
5. Links.

Trading projects say "paper, untested, not financial advice" once in the group
note and again on the lines where a repo itself reports no edge.
Wording is plain and short. No em dashes, no "passionate", no "leveraging".

## Diagram

None. No diagram or chart in the README, because none would carry a fact the
list does not already carry. If one is added later it follows the diagram
rules: editorial, at most nine nodes, right-angle connectors, accent on one or two
elements.

## Accessibility

Every image has alt text. Every link text names its target. Badges are links
with an `alt`. Light and dark both checked at 1x and in the preview.
