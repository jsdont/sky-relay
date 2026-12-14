# Sky Relay

A Windows platform game by Daniyal, built with Blueprints in Unreal Engine 5.7. The campaign and both final levels are available from the main menu.

## Downloads

| Submission item | Download |
| --- | --- |
| Playable Windows x64 build | [Windows ZIP](https://github.com/jsdont/sky-relay/releases/download/v2.0/SkyRelay-Windows.zip) |
| Editable Unreal project | [Source ZIP](https://github.com/jsdont/sky-relay/releases/download/v2.0/SkyRelay-Source.zip) or clone this repository |
| Full campaign gameplay | [Endterm video](https://github.com/jsdont/sky-relay/releases/download/v2.0/SkyRelay-Campaign.mp4) |
| Both new levels | [Eclipse and The Sunworks video](https://github.com/jsdont/sky-relay/releases/download/v2.0/SkyRelay-Final-Gameplay.mp4) |

### Play on Windows

Extract the **whole** Windows ZIP. Open the Windows folder and run **SkyRelay.exe**. The game does not require the editor. If Windows reports a missing Visual C++ runtime, install the included `vc_redist.x64.exe` and retry.

Click a journey or use its shortcut. **Space** jumps and **M** returns to the main menu. **R** starts the selected course or exhibition over. A restart clears your inventory. Checkpoints retain collected items through death within a run.

| Menu key | Journey | Controls and goal |
| --- | --- | --- |
| Enter or 1 | The Ascent | WASD and mouse. Cross 15 sections, strike the exposed Sol Warden with F, then claim the sun in the vault. |
| 2 | Eclipse | A and D. Move right, jump at the cyan diamonds and reach the sun seal. |
| 3 | The Sunworks | WASD and mouse. Follow the gold arrows, touch the exhibits and read the credits at the far end. |

## Eclipse · Upside Down

![The side-view Eclipse course](docs/eclipse.jpg)

A fixed side view looks across inverted temples, waterfalls that flow upward and an animated solar eclipse. Only the scenery is inverted. The runner still falls down. Six sections lead to a **Good Job** dialog with pickup totals and a button to return to the menu.

1. **First Shadow** teaches the jump distance across rising platforms.
2. **Twin Orbits** splits the route. Risk the upper ledges for coins or drop for an extra life.
3. **Red Transit** pairs a one-hit shield with patrolling Sun Hawks and hot strips.
4. **Broken Arc** places a checkpoint before the chasm. The video shows a fall and recovery.
5. **Vanishing Line** pairs an eight-second speed boost with a ten-second bridge and enemies.
6. **Rising Sun** combines gaps and heat on the approach to the sun seal.

## The Sunworks · Interactive exhibition

![A gallery in The Sunworks](docs/sunworks.jpg)

| Gallery | What to try |
| --- | --- |
| Surface Lab | Compare world-space stone tiles, silk banners, the gold rings of a solar armillary, emissive bloom, animated water and color-coded material instances. |
| Motion Workshop | Trigger the coin spawner, collect a life and shield, meet a patrolling Sun Hawk, jump the hot strip and test the speed boost. |
| Crossing | Raise a gate, activate a checkpoint and lower a drawbridge. |
| Collision Lab | Trigger a spline-driven orb and watch it shatter two crates. |
| Sky Dial | Stand on the night, dawn and day discs to switch sky materials. |
| Credits | Read about the game, its development and external assets. Press M to return or R to repeat the exhibits. |

## Open the project

Open `SkyRelay.uproject` in Unreal Engine 5.7 and press Play. No C++ compilation, external plugins or Git LFS downloads are required. Maps and gameplay Blueprints live in `Content/SkyRelay`. The packaging settings include all six maps.

| Feature | Source assets |
| --- | --- |
| Menu, player, inventory and respawn | L_Menu, BP_Panel, BP_Runner, BP_State |
| Campaign | L_Run, L_Arena, L_Vault |
| Eclipse | L_Mirror, BP_Profile, BP_SunSeal, M_Eclipse, M_Updraft |
| Museum | L_Museum, BP_Curator, BP_SkyDial, BP_SolarClock, M_Exhibit |
| Courier and Sun Hawk | BP_DawnCourier, BP_SunHawk, Courier, Sanctuary |
| Shared actors | BP_Collectible and its children, BP_Spawner, BP_Enemy, BP_Hazard, BP_Checkpoint, BP_Echo, BP_Gate, BP_Bridge, BP_SplineBall, BP_Crate |

The two additional levels share a new set of costumes and props. The courier wears a solar crest that follows the head and a winged ornament attached to the spine. The Sun Hawk turns toward the player while patrolling. Its damage check uses distance to its core. In the museum, a ring of light turns behind a brass armillary sphere. The Ascent retains the original character and enemy art.

Editable Blender models are in [ArtSource](ArtSource). SolarWorkshop contains the armillary, column, broken pillar, olive tree and planter. Sentinel contains the Sun Hawk. Sunwing-Editor contains the winged ornament. The game loads imported meshes from the Unreal Content folder.

The videos show scripted playthroughs in Unreal. The recording uses the game's sounds synchronized to its event log. The campaign video is the original Endterm recording, so its menu predates the two additions. Normal play uses manual controls.

## Credits

**Developer · Daniyal**

Epic Games supplied Unreal Engine, the Third Person template, Quinn mannequin, its original textures, animations and basic shapes. The interface and exhibit labels use Microsoft Segoe UI and Times New Roman. The score and effects were synthesized for the game. Third-party assets retain their respective terms.

The following [Poly Haven textures use CC0](https://polyhaven.com/license). The project includes their 1K diffuse, DirectX normal and roughness maps with custom world-space projection and color grading.

| Surface | Artist | Source |
| --- | --- | --- |
| Pale gallery floor | Rob Tuytel | [Floor Tiles 04](https://polyhaven.com/a/floor_tiles_04) |
| Dark platform paving | Christopher Melani | [Stone Tiles](https://polyhaven.com/a/stone_tiles) |
| Sandstone columns and ruins | Rob Tuytel | [Large Sandstone Blocks 01](https://polyhaven.com/a/large_sandstone_blocks_01) |
