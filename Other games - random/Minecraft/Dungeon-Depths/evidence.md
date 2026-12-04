# Dungeon Depths: QA Evidence Comparisons

These comparisons use existing gameplay captures and 3D previews. A later source build or prettier preview does not, by itself, prove that a defect is fixed in Minecraft.

## 1. Forge Lord — earlier and later gameplay

| Earlier: 0.9.51-alpha in game | Later: playtest after the 0.9.53 arena update |
| --- | --- |
| ![Forge Lord seen in the earlier Minecraft build](evidence/forge-gameplay-before.jpg) | ![Forge Lord in the revised industrial arena during a later Minecraft playtest](evidence/forge-gameplay-later.jpg) |

**What changed:** The earlier image captures the model that shipped in the tested JAR. The later image shows the boss in the revised industrial arena. These are two different scenes, not a controlled comparison of animation or AI.  
**What the later playtest found:** The boss could still get stuck. The tester also reported persistent ingots and that conveyors did not move the player as expected. Keep pathfinding and conveyor behavior open for retest; the screenshots only establish visual state.

## 2. Pharaoh sarcophagus — animation preview V2 vs V3

| Before: ritual animation V2 | Revised: ritual animation V3 |
| --- | --- |
| ![Earlier sarcophagus exit and lid motion preview](evidence/pharaoh-ritual-v2.gif) | ![Revised sarcophagus exit and lid motion preview](evidence/pharaoh-sarcophagus-preview-v3.gif) |

**What I checked:** Whether the Pharaoh takes a visible step rather than sliding, and whether the lid settles flat after being forced open. The lid's eye effect was a separate visual acceptance item.  
**Status:** Standalone 3D animation review only. The clips show different iterations; neither establishes in-game timing, boss balance or multiplayer integration.

## 3. Judgement of Ra — effect preview V1 vs V2

| Before: combat preview V1 | Revised: combat preview V2 |
| --- | --- |
| ![V1 Judgement of Ra beam active](evidence/ra-beam-v1.png) | ![V2 Judgement of Ra beam active](evidence/ra-beam-v2.png) |

**What changed:** Comparable moments from the beam-active phase show a thin effect in V1 and a broader, brighter effect in V2. The versions use different camera framing, so screen pixels are not a measurement of beam width.  
**Status:** V2 remained a work-in-progress visual. Further feedback requested a substantially larger, more luminous beam. No hitbox or gameplay change is verified by these images.

## 4. Sanctuary and health labels — actual vs expected

| Check | Observed in the tested build | Expected / planned regression check |
| --- | --- | --- |
| Sanctuary prompt | A room with four lights asked for 1, 3, 5 → 2, 4, 6. | With four lights, only valid indices are shown: 1, 3 → 2, 4. Repeat on the five- and six-light variants. |
| Enemy health label | Two enemies showed 19/18 HP. | Check the displayed current/max values against the underlying values, including at full HP and after damage or healing. |

![In-game screenshot showing two swordsmen with 19 out of 18 HP](evidence/swordsmen-19-of-18-hp.png)

These are observed-versus-expected comparisons, not fabricated “after” screenshots. The expected results are documented; an in-game pass of the fixes on these exact scenarios is not.

## 5. Combat crash: log evidence, not a before/after image

Selected lines from the submitted server log. This is not the full stack trace; names, addresses and unrelated chat or connection details are omitted.

```text
[Server thread/ERROR]: Encountered an unexpected exception
java.util.ConcurrentModificationException
    at ... DungeonMobAI.grasp(DungeonMobAI.java:55)
    at ... DungeonMobAI.release(DungeonMobAI.java:315)
    at ... DungeonMobAI.tick(DungeonMobAI.java:185)
    at ... DungeonSession.tick(DungeonSession.java:353)
```

The stack trace establishes where the server-side exception surfaced. It does not by itself establish the exact gameplay trigger or that any later build fixed it.

