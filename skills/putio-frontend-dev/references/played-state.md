# Played state

Use the [played-state spec](https://app.notion.com/p/429d546ba2f5811fa2fbe93f14fee380) before changing how a player saves `start_from` or marks a file played.
Each app implements the behavior independently.

## What to check

- Run the scenarios below against the app you change and name the ones you ran.
- Check the played mark in the file list.
- Open the file and verify the actual resume position separately.
- Inspect the outgoing `start_from` writes.
- For audio, repeat the check after the player reports its duration.

## Known differences

Preserve these differences in bug fixes. There is no planned alignment.
If the user asks for alignment, identify the known difference and plan that change separately.

| Case                       | Current behavior                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Rewatch past the threshold | `putio-web` keeps 1. Other apps save the position until close.                                                     |
| Invalid threshold          | `putio-web` and `putio-tv-legacy` fall back to 90. Android, iOS, tvOS and Roku clamp to 0–100.                     |
| Threshold 100              | `putio-web` and Android count position at the end. iOS, tvOS, Roku and `putio-tv-legacy` wait for the ended event. |

## Scenarios

Use a 300 s video and threshold 90 (played at 270 s) unless the row specifies another setup.
Each expected write is a `start_from` value sent by the app.

| Scenario                         | Setup                                | Steps                                                  | Expect                     |
| -------------------------------- | ------------------------------------ | ------------------------------------------------------ | -------------------------- |
| Short legacy position (web)      | threshold 0, `start_from` 3          | inspect row, open                                      | played mark, starts at 0   |
| Custom threshold (web)           | threshold 50, `start_from` 160       | open                                                   | writes 1, starts at 0      |
| Play to the end                  |                                      | play to 100 s, ended, close                            | writes 100, 1              |
| Leave past the threshold         |                                      | play to 100 s, seek to 280 s, close                    | writes 100, 1              |
| Open a played file               | `start_from` 1                       | play to 30 s, close                                    | starts at 0, no write      |
| Replay after the end             |                                      | play to 100 s, ended, replay, play to 15 s, close      | writes 100, 1              |
| Background past threshold        |                                      | play to 100 s, seek to 280 s, background, seek to 20 s | writes 100, 1              |
| Open a file saved past threshold | `start_from` 280                     | open                                                   | writes 1, starts at 0      |
| Audio without an API duration    | audio, no duration, `start_from` 280 | player reports 300 s                                   | writes 1, starts at 0      |
| Any progress, play to the end    | threshold 0                          | play to 100 s, ended, close                            | writes 100, 1              |
| Any progress, leave mid-file     | threshold 0, `start_from` 100        | play to 150 s, close                                   | resumes at 100, writes 150 |
