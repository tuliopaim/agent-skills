---
name: explainer-page
disable-model-invocation: true
description: Build a single-file HTML explainer (numbers, changes with examples and timelines, prototypes) that reads easily in light and dark.
---

Build one self-contained HTML page that explains a body of work to a reader who was not there. Start from `skeleton.html` and `page.css` in this folder; the finished page has no external files.

## Steps

1. **Gather facts first.** Every number comes from a source you can name, with a date. A claim you cannot back is cut or marked unmeasured. Re-read the numbers against the source once the page is written.
2. **Lead with the answer.** Hero: one or two sentences, then 3–4 stat tiles; one tile is `.win`.
3. **Pick sections by what the reader asks**, in this order: where things stand (numbers), what we changed (each change with examples), what exists (tools and prototypes), what is next. Name a section for its content, never "Overview".
4. **Assemble.** Copy `skeleton.html`, replace `/*PAGE_CSS*/` with the contents of `page.css`, then fill the components below. Keep the nav, the section ids and the script.
5. **Check it renders.** Screenshot at 1100px and 600px wide, light and dark (`--headless=new --screenshot --window-size=W,H`). Check that cards in a row share a height, nothing overflows, and every `href="#..."` has a matching id. Done when all four views read cleanly.

## Components

Reach for the smallest component that carries the point:

| Need | Component |
| --- | --- |
| One case end to end | `.flow` of `.step`s (`.bad`, `.good`, `.new`, `.ext`) |
| A rule, change or fix | `.card.rule` with `.ex` rows (Import, sign, Existing) and an `.impact` line |
| What changed when | `.tl` timeline of chips that link to the cards, plus a `.mini` strip in each group |
| One number | `.stat` tile |
| Compare values | `.bars` (one bar per row, exact value in `data-tip`) |
| Parts of a whole | `.stack` with `.legend` |
| How things connect | `.lane`s of `.flow`, steps numbered with `.no` |
| What a tool reads and writes | `dl.io` inside a `.card` |
| What one record holds | `table.rows` |
| Words a newcomer trips on | `details.words` glossary |

## Rules that make it easy to read

- **Examples carry the explanation.** Show the made-up input next to the result, with `<mark>` on exactly what differs and a sign: `=` same, `≠` different, `0` counts neither way. Explain the sign in one line under the example, only when it is not obvious.
- **Put numbers in a chart, put meaning in a sentence.** A card has a name, tags, examples, one impact line. Cut anything the reader cannot act on or understand.
- **Make cards in a row the same height**: `.grid2{align-items:stretch}`, flex column cards, the impact line pushed down with `margin-top:auto`. Keep row-first order; the reader scans across.
- **Use one colour per group** from `--c1`…`--c7`, the same colour in the timeline chip, the group heading and its mini timeline. Keep status colours (`--same`, `--diff`) for yes/no.
- **Give every number its unit and denominator**: "1,012 of 10,196 creates", never "1,012".
- **Show how tools relate before describing each one.** One lane diagram with numbered steps, then one card per tool with Reads / Writes / Open.
- **Name what is not built yet** with a tag (`.tag.proto`, `.tag.meas`) so the reader sees shipped, prototype and measured apart.
- **Link in both directions.** Timeline chips jump to cards; other docs link to `page.html#section`.

## Content safety

Use made-up data in every example. Personal or sensitive values never appear, not even masked or hashed. Counts only.

## Writing

Plain English, short sentences, one idea per line. The reader dislikes walls of text: when a paragraph runs past three lines, turn it into a diagram, a table or an example.
