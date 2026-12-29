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
- Put tokens in YAML front matter, followed by `##` sections in the specified order.
- Append extra product rules after the standard sections.
- Generate shared tokens from the locked `@putdotio/design` release.
- Define platform-only tokens in the platform’s front matter.
- Check generated tokens and lint the format in the repository’s verification gate.

For board changes, follow the [Paper workflow](../playbooks/design.md).
