---
name: context-map
description: "Draw and keep a hand-drawn map of a project's bounded contexts, the systems outside them and what each depends on, from a JSON file, and print the relationships as a Markdown table. Use for 'draw a context map', 'update the context map', 'add X to the context map' or 'how does X relate to Y', when a context is added, renamed or removed, or when code changes how two contexts depend on each other. Needs the sketch skill installed beside it."
---

# Context map

A context map shows how a project's bounded contexts meet in the code today: what each depends on, and what crosses
each boundary. The source is a JSON file kept in the project, drawn with [sketch](../sketch/SKILL.md) into an SVG
beside it. Change the JSON and draw again; never edit the SVG by hand.

```
node <skill-dir>/bin/context-map.mts draw <map.json> [--lexicon <lexicon.md>]
node <skill-dir>/bin/context-map.mts check <map.json> [--lexicon <lexicon.md>]
node <skill-dir>/bin/context-map.mts table <map.json> [--lexicon <lexicon.md>] [--doc <doc.md>]
```

`<skill-dir>` is the directory this file is in. The script uses the sketch skill's code, so install `sketch` in a
directory beside this one, as the skills repo has them. It needs Node 22.18 or later and nothing else.

- `draw` writes the SVG next to the map file, or to `--svg <path>`.
- `check` also fails when the SVG is out of date.
- `table` prints the relationships as a Markdown table, to paste into a doc. Give `--doc` the doc it goes in, so the
  links to the lexicon work from there.
- With `--lexicon`, every command refuses a map whose contexts differ from the lexicon's, which has one `# Context`
  heading per bounded context, as the `ubiquitous-language` skill writes it. All of them refuse an unknown pattern or
  kind, and a sketch that collides.

Keep the map in its own files, such as `docs/context-map.json` and `docs/context-map.svg`, and link to it from the
lexicon's opening paragraph rather than putting it in the lexicon.

## What goes in the file

```json
{
    "title": "How the shop's contexts depend on each other",
    "system": "the shop",
    "width": 760,
    "height": 360,
    "seed": 1,
    "contexts": [
        { "name": "Ordering", "kind": "core", "x": 160, "y": 110, "rx": 90, "ry": 36 },
        { "name": "Catalogue", "kind": "supporting", "x": 560, "y": 110, "rx": 90, "ry": 36, "note": "what's for sale" }
    ],
    "outside": [{ "name": "Stripe", "lines": ["Stripe,", "card payments"], "x": 160, "y": 240, "rx": 90, "ry": 34 }],
    "relationships": [
        { "from": "Ordering", "to": "Catalogue", "pattern": "customer-supplier", "crosses": "Products and prices" },
        { "from": "Ordering", "to": "Stripe", "pattern": "anticorruption-layer", "crosses": "Charges, through `StripeGateway`" }
    ],
    "key": { "x": 340, "y": 200, "columns": 1, "column_width": 300 }
}
```

- **`contexts`**: every bounded context, by its lexicon name. `kind` is `core`, `supporting` or `generic`; core
  contexts get a thick outline. A `note` adds a short line under the name.
- **`outside`**: systems the project talks to but doesn't own, with the words to write on the map in `lines`.
  `system` names the project for the key's "outside …" label.
- **`relationships`**: `from` depends on `to`, so the arrow points at `to`, the upstream. `crosses` says in one line
  what passes between them, with code names in backticks. `via` points bend a line around shapes. Partnership and
  shared kernel are two-way, so their order doesn't matter.
- **Layout** works as in sketch: `x` and `y` are each shape's centre, `rx` and `ry` its radii, and `seed` fixes the
  wobble.

## Notation

By default each pattern has its own colour, and one-way relationships have an arrow pointing upstream, explained in
the key. For readers who know DDD's formal notation, set `"notation": "formal"` to draw it as the DDD Crew's
[context mapping cheat sheet](https://github.com/ddd-crew/context-mapping) does:

- plain ink lines, with U and D at the upstream and downstream ends;
- the pattern's tag at the end it belongs to: ACL and CF boxed at the downstream end, OHS + PL boxed at the upstream
  end, CUS and SUP at the customer and supplier ends;
- SK boxed, and Partnership written out, in the middle of the line, with no U or D;
- a key that explains each tag the map uses.

The labels place themselves beside each line. If one collides with something, set `"flip": true` on that
relationship to move its labels to the other side of the line, or move a shape.

## Choosing the pattern

Name the relationship the code shows today, not the one you want. Write a target down as an open question instead.
The patterns are defined in the `ubiquitous-language` skill's
[context map reference](../ubiquitous-language/references/context-map.md).

| Pattern | Use it when |
| --- | --- |
| `upstream-downstream` | one context uses another's model and nothing more specific fits |
| `customer-supplier` | the downstream's needs shape what the upstream builds |
| `conformist` | the downstream takes the upstream's model as it is, with no translation |
| `anticorruption-layer` | the downstream translates the upstream's model into its own words; name the code that does it |
| `open-host-service` | the upstream publishes an interface, with its own language, for many downstreams |
| `partnership` | the two change together and neither leads |
| `shared-kernel` | the two share part of a model, often one class or table, and must agree on any change |

## Changing the map

1. **A new or renamed context starts in the lexicon.** With `--lexicon`, the map refuses a context the lexicon
   doesn't have.
2. **Edit the JSON, run `draw`,** and fix any collision by moving shapes or adding `via` points.
3. **Look at the picture** before committing, as the sketch skill says.
4. **If a relationship changed, run `table`** and paste it over the old table, wherever the project keeps one.

Tests: `node --test <skill-dir>/bin/context-map.test.mts`
