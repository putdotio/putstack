# Design a screen

Start with the platform’s [design contract](../references/design.md).

## Capture and compare

1. Capture the shipped app through its repository’s harness.
2. Find the platform’s [Paper file](#paper) and check for the Paper MCP and installed brand fonts.
   If either is missing, stop before editing and describe the change for the user to make on the named board.
3. Read the page immediately before editing it.
4. Start from the captures and put references beside the proposed change.
5. For board work alone, return the design and stop.
6. For a requested docs or implementation change, record the chosen option in `DESIGN.md` in the implementation PR or an earlier docs PR.
7. Run the repository’s `DESIGN.md` lint.
8. For implementation, build the change and compare fresh captures with the board.

## Paper

Use [Design canvases](https://app.notion.com/p/403d546ba2f581b89776c1760cf77bae) in put.io Notion to find each file, its owner and the team’s workflow.
Keep private Paper file links in Notion.

- Add new pages to the platform’s existing file.
- Give planning visuals their own page in that file.
- Use one-line titles and labels on boards.
- Keep specs, rationale, rules and parity lists in Notion.
- Put ecosystem app captures on the References page and label each with the app’s name.
