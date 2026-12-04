# Minecraft QA case study: BFSMC.PL Duels

**Platform:** Minecraft Java Edition, PC  
**Test context:** Third-party server, Duels mode; player-side exploratory testing  
**Original report:** 6 November 2026  
**Client and server build:** Not recorded in the supplied report

I checked player visibility, the queue flow, lobby presentation and combat against a practice bot. I submitted the findings together in a support ticket. Staff credited four findings through the server’s Bug Bounty program. Three item-level fixes are clear in the staff response; the fourth is ambiguous. I do not have evidence of a post-fix retest.

## Findings

| ID | Observed behavior | Expected behavior | Report outcome |
| --- | --- | --- | --- |
| BFS-01 | The “WALKA Z BOTEM” NPC appeared partly inside a slab. | The NPC should sit flush with the surface without visually clipping into it. | Reported; no unambiguous resolution. |
| BFS-02 | The player visibility option in Settings had no visible effect. | Changing the option should show or hide other players. | Staff reported fixed; retest not documented. |
| BFS-03 | Right-clicking a block with the visibility dye appeared to toggle the setting twice, leaving visibility unchanged. | One normal use should toggle visibility once. | Staff reported fixed; retest not documented. |
| BFS-04 | After leaving the waiting area, the visibility dye disappeared from the hotbar. | The visibility dye should remain available or be restored upon returning to the lobby. | Staff reported fixed; retest not documented. |
| BFS-05 | A sign in a tree displayed “InsaneCraft.” | Verify whether the sign is intentional before reporting it. | Not a bug; the sign came from the map author. |
| BFS-06 | The practice bot appeared to hit the player through a wall. | Check against the intended line-of-sight rules before classifying. | Staff response is ambiguous; no verified fix claimed. |
| BFS-07 | The bot paused or attacked less often when the player was elevated or stood in a partial block. | The bot should continue to respond consistently on supported terrain. | Reported; no verified fix claimed. |

I observed that usable items could not be activated and captured the issue in a separate recording. It is tracked as **BFS-08 (pending review)**, not included in the original seven findings or the four credited findings. Exact items, steps and timestamps are not yet documented.

An additional instance of stutter occurred during knockback. I could not reproduce it and did not verify whether the cause was client- or server-side, so it remains an observation rather than a confirmed defect.

## Example checks

- **BFS-02:** With another player visible in the Duels lobby, change the player visibility option in Settings and compare the rendered state before and after the change.
- **BFS-03:** In the Duels lobby, use the visibility dye by right-clicking a block. Compare the result with a single toggle.
- **BFS-04:** Enter the waiting area, then leave it and return to the lobby. Check whether the visibility dye is still present in the hotbar.

## Video index

https://github.com/user-attachments/assets/7bd15766-cd1c-4982-97b1-8ae5d6fbc4e8

The timestamps below were supplied by the tester. The source video is not bundled and has not been independently reviewed for this draft.

| Timestamp | Finding |
| --- | --- |
| 00:00–00:02 | BFS-01: Lobby NPC clips into a slab |
| 00:02–00:18 | BFS-02: Player visibility setting does not work |
| 00:18–00:41 | BFS-03: Hotbar visibility toggle does not take effect |
| 00:41–00:51 | BFS-04: Leaving the queue removes the visibility dye from the hotbar |
| 01:13–01:33 | BFS-06: The practice bot appears to hit through walls |
| 01:34–02:19 | BFS-07: The practice bot stops on some elevation and partial-block interactions |
Additional Video with later found bug - Items that are normally usuable didn't work

https://github.com/user-attachments/assets/85e29463-87ad-4c5a-89aa-b5228d2b8455

## Ticket evidence

- [Original findings in the support ticket](evidence/01-reported-findings.png)
- [Staff response and four Bug Bounty point awards](evidence/02-staff-response.png)

The screenshots are excerpts from the tester’s support ticket. Account names are hidden in the portfolio copies. The screenshots document what was reported and acknowledged; they do not establish that the fixes were retested.
