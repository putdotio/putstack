# Design

## Precedence

Resolve disagreements in this order. Correct the lower-priority source.

1. [`@putdotio/design`](https://github.com/putdotio/putio-design) owns shared tokens, fonts and icons.
2. The surface’s design contract owns platform decisions and type scales.
3. The platform’s Paper file holds boards and reference captures. A choice becomes binding when it lands in `DESIGN.md`.

### Find the contract

Check the nearest agent guide first.

| Surface                   | Contract                                                                         |
| ------------------------- | -------------------------------------------------------------------------------- |
| Native apps               | Usually `DESIGN.md` at the repository root                                       |
| Web app, website and Auth | [Web contract](https://github.com/putdotio/putio-design/blob/main/DESIGN.md)     |
| Web TV                    | [TV contract](https://github.com/putdotio/putio-web/blob/main/apps/tv/DESIGN.md) |

## Rules

- Add missing shared values to `putio-design` first.
- After release, generate the `DESIGN.md` values from the locked dependency.
- Reference those tokens on the board. Keep hand-copied values out of both places.
- On web, follow Tailwind names and scales (`--space-N` is `p-N`) and keep the root font size at 100%.
- Use each TV or native platform’s own grid.
- Limit stories and Playwright assertions to behavior. `@putdotio/design` owns styles and copy.
- When porting a screen, preserve actions, order, copy and tokens.
- Build the screen with the target platform’s stock components.

## Loop

1. Capture the shipped app through its repository’s harness.
2. Find the platform’s [Paper file](#paper) and read the page immediately before editing it.
3. Start from the captures and put references beside the proposed change.
4. Record the chosen option in `DESIGN.md` in the implementation PR or an earlier docs PR.
5. Run the repository’s `DESIGN.md` lint.
6. Build the change and compare fresh captures with the board.

## `DESIGN.md`

- Use the [design.md format](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md).
- Put tokens in YAML front matter, followed by `##` sections in the specified order.
- Append extra product rules after the standard sections.
- Generate shared tokens from the locked `@putdotio/design` release.
- Define platform-only tokens in the platform’s front matter.
- Check generated tokens and lint the format in the repository’s verification gate.

## Paper

Use [Design canvases](https://app.notion.com/p/403d546ba2f581b89776c1760cf77bae) in put.io Notion to find each file, its owner and the team’s workflow.
Keep private Paper file links in Notion.

- Check for the Paper MCP and installed brand fonts before editing.
- If either is missing, name the board and describe the change for the user to make.
- Add new pages to the platform’s existing file.
- Give planning visuals their own page in that file.
- Use one-line titles and labels on boards.
- Keep specs, rationale, rules and parity lists in Notion.
- Put ecosystem app captures on the References page and label each with the app’s name.
