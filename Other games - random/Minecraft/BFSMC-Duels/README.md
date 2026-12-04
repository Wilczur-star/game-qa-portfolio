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
| BFS-04 | Leaving the waiting area after entering it removed the ability to change player visibility. | Returning to the lobby should restore the visibility control. | Staff reported fixed; retest not documented. |
| BFS-05 | A sign in a tree displayed “InsaneCraft.” | If the sign is not intentional, it should match the current lobby or be removed. | Staff attributed it to the map author; not counted here as a confirmed defect. |
| BFS-06 | The practice bot appeared to hit the player through a wall. | Check against the intended line-of-sight rules before classifying. | Staff response is ambiguous; no verified fix claimed. |
| BFS-07 | The bot paused or attacked less often in some terrain interactions. | The bot should continue to respond consistently on supported terrain. | Reported; no verified fix claimed. |

An additional instance of stutter occurred during knockback. I could not reproduce it and did not verify whether the cause was client- or server-side, so it remains an observation rather than a confirmed defect.

## Example checks

- **BFS-02:** With another player visible in the Duels lobby, change the player visibility option in Settings and compare the rendered state before and after the change.
- **BFS-03:** In the Duels lobby, use the visibility dye by right-clicking a block. Compare the result with a single toggle.
- **BFS-04:** Enter the waiting area, then leave it and return to the lobby. Check whether the player visibility control is available and responds.

## Evidence and follow-up

The support ticket records the observations and the staff response. The original video is not included in this draft; there are no verified video timestamps. Add edited gameplay excerpts as evidence once reviewed, and keep private ticket details out of the public copy.
