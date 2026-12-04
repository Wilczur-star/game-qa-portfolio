# Dungeon Depths: Manual Game QA

**Project:** My in-development Minecraft Java mod for Fabric (Minecraft 26.3).  
**My role:** Project owner and playtester. I ran gameplay sessions, provided crash logs, wrote feedback and set acceptance criteria. Diagnosis and patch preparation were AI-assisted; an implementation note is not a test result.

Dungeon Depths is a dungeon-crawler mod with solo and co-op runs, class tutorials, traps and custom bosses. This case study covers a puzzle defect, a combat crash, a tutorial usability issue and a visual acceptance check.

## DD-01: Sanctuary instructions reference lights that do not exist

- **Steps observed:** Enter a Sanctuary with four lights and compare the puzzle prompt to the fixtures.
- **Expected:** The prompt references only available lights and provides a completable sequence.
- **Observed:** The prompt said to activate 1, 3, 5 and then 2, 4, 6, but the room had only four lights.
- **Disposition:** The 0.9.12-alpha release notes report generating the instructions from the difficulty's light count. The original observation is documented; a post-fix gameplay pass is not.
- **Proposed regression matrix:** Easy (4): 1, 3 → 2, 4. Medium (5): 1, 3, 5 → 2, 4. Hard (6): 1, 3, 5 → 2, 4, 6. Check the prompt against the actual fixtures and verify that the correct sequence completes the puzzle.

## DD-02: Server crash during combat

- **Build:** 0.9.20-alpha. **Impact:** The server session stopped.
- **Expected:** A combat ability resolves without interrupting the run.
- **Observed:** A server log recorded a `ConcurrentModificationException` in the mod's mob AI. The stack led through `grasp → release → tick`. The two submitted logs also contained server-tick backlog warnings; those were tracked separately, not assumed to be the cause of the exception.
- **Disposition:** The 0.9.24-alpha source update introduced defensive handling for iteration and player state. The original failure is evidenced by the log; a targeted post-fix gameplay retest is not documented.
- **Retest to run:** Repeat the relevant encounter in solo and co-op, then cover a player dying or leaving during combat. Check the original stack signature and completion of the run. The latter scenarios are proposed coverage, not confirmed triggers.

## DD-03: Tank tutorial cannot demonstrate the skills it teaches

- **Expected:** The practice setup visibly demonstrates whom the taunt targets and how much health the self-heal restores.
- **Observed:** The targets were passive dummies, so the change in aggro could not be demonstrated. Automatic regeneration also made it hard to distinguish the Tank's self-heal from normal recovery.
- **Retest (0.9.77-alpha):** I still could not verify the taunt during the Tank tutorial. I proposed briefly turning the dummy toward the player and resetting its orientation when the effect ends, plus starting the heal exercise at three hearts. This was a tutorial feedback change, not proof that enemy aggro worked in combat.
- **Suggested acceptance checks:** Use an active target to verify the aggro change, and let the player take controlled damage without automatic recovery masking the heal. Reset health and cooldowns between stages.
- **Disposition:** Observed tutorial design issue; the revised scenarios are proposed checks, not verified fixes.

## DD-VIS-01: Pharaoh sarcophagus animation review

- I accepted the V3 model geometry separately from its motion. In the animation preview, I flagged arms clipping through one another or the torso, an exit that slid instead of stepping, glowing lid eyes that should go dark when the lid is forced open, and a lid that should settle flat shortly after landing on its side.
- I reviewed a later preview and moved on to the next animation work. This was an **asset-level review**, not confirmation that the ritual was integrated, stable in co-op, or balanced in Minecraft.

![Pharaoh sarcophagus ritual, standalone animation preview](evidence/pharaoh-sarcophagus-preview-v3.gif)

*Rendered from the project's 3D assets, not recorded in Minecraft. I checked arm clipping, whether the exit looked like a step rather than a slide, and whether the lid came to rest flat after the break.*

## DD-04: Forge Lord build differs from the approved asset

- **Build:** 0.9.51-alpha. **Expected:** The installed build uses the approved boss model and animations; the furnace clearly animates during the appropriate sequence.
- **Observed:** In playtesting, the boss looked different from the approved version, furnace flames did not animate, and the intended conveyor belts were absent. The screenshot documents the model as it appeared in the game; motion and arena behavior were recorded in my written test notes.
- **Disposition:** Review of the submitted JAR identified an older model and animation system. The 0.9.52-alpha source package included an updated asset and renderer. Follow-up feedback was tentative; I do not claim a full pass of the boss fight or arena mechanics.
- **What to verify:** Test the packaged JAR, not just the standalone model. Compare against the approved asset, then check flame animation, movement and the arena mechanics in game.

![Forge Lord in the installed 0.9.51-alpha build](evidence/forge-gameplay-before.jpg)

*Original in-game capture from the test report. A still frame establishes which model was displayed, not how it moved.*

## DD-05: Enemy health label displays 19/18 HP

- **Expected:** When a label represents current and maximum health, it should not display a current value above the displayed maximum unless that state is intentional and explained.
- **Observed:** A single in-game screenshot shows two swordsmen with **19/18** HP labels. The image does not establish whether combat health or only the display was affected.
- **Disposition:** 0.9.12-alpha notes report a display fix. A repeat check after the fix is not documented.

![Two swordsmen with labels reading 19 out of 18 HP](evidence/swordsmen-19-of-18-hp.png)

## Evidence

[Visual comparisons and log evidence](evidence.md): earlier and later Forge Lord gameplay, paired Pharaoh previews, and observed-versus-expected comparisons where no matching post-fix capture exists.
