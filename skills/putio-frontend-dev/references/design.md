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

## `DESIGN.md`

- Use the [design.md format](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md).
- Put product rules after the standard sections.
- Define platform-only tokens in the platform’s YAML front matter.
- Check generated tokens and lint the format in the repository’s verification gate.

## Loop

1. Capture the shipped app through its repository’s harness.
2. Check for the [Paper file](#paper), Paper MCP and installed brand fonts.
   If any is missing, stop before editing and describe the change for the user to make on the named board.
3. Read the page immediately before editing it.
4. Start from the captures and put references beside the proposed change.
5. For board work alone, return the design and stop.
6. For a requested docs or implementation change, record the chosen option in `DESIGN.md` in the implementation PR or an earlier docs PR.
7. Run the repository’s `DESIGN.md` lint.
8. For implementation, build the change and compare fresh captures with the board.

## Paper

Find the platform’s file and owner in [Design canvases](https://app.notion.com/p/403d546ba2f581b89776c1760cf77bae).
Keep private Paper file links in Notion.

- Add new pages to the platform’s existing file.
- Give planning visuals their own page in that file.
- Use one-line titles and labels on boards.
- Keep specs, rationale, rules and parity lists in Notion.
- Put ecosystem app captures on the References page and label each with the app’s name.
