# ANIIMO-001: Player can fall through the floor after returning to the lobby

**Reproducibility:** Intermittent; frequency not measured.  
**Environment:** [PC test setup](../Environment%2013.10.26%20-%20UPD.md)


## Preconditions

- Either by causing lags or preventing the game from loading textures and models during teleportation to another location (best if not one the same world) can cause a character to spawn under the map.

## Steps to reproduce

1. Go to party event building, preferably next to a wall or any other object with similar hitboxes
2. Change worlds to open world
3. Change world to lobby
4. While in loading screen cause any kind of lag that will make loading longer but do not freeze the game
5. Rarely but if done right most models should not load in time causing the player to phase through an object or floor

## Actual result
After returning to the lobby, the player can fall through the floor when loading takes longer than usual.

## Expected result
The player should spawn on solid ground after returning to the lobby, even if loading takes longer than usual.

## Notes
The issue was observed after switching from the party event area to the open world and then back to the lobby. The root cause was not verified.

## Evidence

![Aniimo screenshot 1](evidence/aniimo-001-1.png)

![Aniimo screenshot 2](evidence/aniimo-001-2.png)
