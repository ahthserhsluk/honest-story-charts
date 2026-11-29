# honest-story-charts

Charts that lead with the takeaway, stay honest, and look modern.

Most AI-generated charts show the data: every series in a rainbow, a legend, a generic title, and no conclusion. This skill makes them show the point. The reader gets the finding in about three seconds, and the chart can't mislead.

![Default AI chart vs honest-story-charts](assets/hero.png)

## What it does

- **Title = the finding.** "Most attendees never opened the event app: 59% drop after check-in", not "Event funnel". The claim is checked against the data in code before anything is drawn.
- **One highlight, everything else grey.** The eye goes straight to the part that matters.
- **Story moves, not chart types.** A catalog of 47 moves: shortfall vs plan, forecast with confidence band, vs-target bars, funnel drop-offs, slope charts for movers, distributions instead of averages, KPI tiles with a comparison, and more.
- **20 honesty rules.** Bars start at 0, no dual axes, no cherry-picked windows, uncertainty shown, percentages show their base, a "leader" must actually lead, "no difference" needs confidence intervals.
- **Modern finish.** Inter type, card frame, rounded bar ends, ringed end dots, tinted callout chips, hairline grid, and a colour palette checked for colour-blind readers and contrast.
- **Automatic checks.** `auto_check(fig)` for matplotlib and `autoCheck()` for web pages catch overlapping text, legends, rotated labels, missing sources and series that were never named on screen.
- **Review mode.** Give it an existing chart, deck or dashboard and it returns a before → after with one line per fix.

## Before → after

![Four default charts next to their honest-story-charts versions](assets/before-after.png)

## Gallery

![Six charts made with the skill](assets/gallery.png)

## Works with any stack

The rules don't depend on a tool. Every move is built from five primitives (reference line, shaded band, direct label, highlight, text block), and the skill maps them to matplotlib, Plotly, D3 / SVG, Chart.js, ECharts, Recharts, Vega-Lite, Excel / Google Sheets / PowerPoint, SwiftUI Charts, Flutter / Jetpack Compose and Figma. It also covers web and app specifics: small screens, touch, dark mode, accessibility, live and filtered dashboards.

## Install

**Claude Code (plugin)**

```
/plugin marketplace add ahthserhsluk/honest-story-charts
/plugin install honest-story-charts@honest-story-charts
```

**Any agent that reads SKILL.md (Claude Code, Codex, Cursor and others)**

```
npx skills add ahthserhsluk/honest-story-charts
```

**Manual**

Copy `skills/honest-story-charts/` into `~/.claude/skills/` (or your project's `.claude/skills/`). In the Claude apps, zip that folder and upload it as a skill.

## Use

It triggers on any chart work. Just ask for the chart:

- "Chart registrations this year vs last year"
- "Build a sales dashboard from this CSV"
- "Review this slide's chart and fix it"
- "Make a KPI row for the app's home screen"

## Repo layout

```
.claude-plugin/          plugin and marketplace manifests
skills/honest-story-charts/SKILL.md   the skill
assets/                  images for this README
```

## License

MIT
