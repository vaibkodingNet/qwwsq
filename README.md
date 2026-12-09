# RamirVisuals (Fabric, Minecraft 1.21.11)

Client-side visual mod with a ClickGUI (Right Shift) in the style of your mockup.

## Modules
**Combat:** Hit Effects, Damage Numbers, Criticals, Totem Animation, Weapon Effects, Arrow Tracers, Kill Effect
**Render:** Zoom (hold C), Jump Circle, Jump Cube, Trails
**HUD:** Watermark (name / ping / FPS), Coordinates (small pill), Keystrokes, Target HUD,
Custom Crosshair, Health Indicator, Cooldowns, Armor Warning
**Cosmetics (particle based, only you see them, best in third person / F5):**
Halo, Crown, Angel Wings, Demon Wings, China Hat, Orbit Stars, Aura
**Misc:** UI Sounds, Hit Sound, Mouse Particles, Death Coords
**Profiles:** 3 slots (Save / Load). **Settings:** accent color, reset all.

Everything is cosmetic and client-side (particles, HUD, sounds). All code, icons and sounds were
created for this project. Config: `config/ramirvisuals.json`.

## How to build
1. Go to https://fabricmc.net/develop/template and create a project:
   - Minecraft version: **1.21.11**
   - Mod name: RamirVisuals, Mod ID: **ramirvisuals**, Package: **com.ramir.visuals**
   - Mappings: **Yarn** (the code uses Yarn names)
   - Leave "Split client and common sources" **OFF**
   - Add Fabric API (default). Download and unzip.
2. In the new project DELETE everything inside `src/main/java` and `src/main/resources`
   (including the generated example mixin json and `fabric.mod.json`).
3. Copy the `src` folder from this archive into the project (merge, overwrite).
4. Build: `gradlew build` (jar will be in `build/libs/`, take the one without `-sources`),
   or test with `gradlew runClient`.
5. In-game: **Right Shift** opens the menu. Zoom key: **C** (can be changed in Controls).

## If the build shows errors
The code was written without being compiled against Minecraft 1.21.11, so a few API
names might differ. Send me the exact error text. The most likely places:
- `gui/ClickGuiScreen.java` - `mouseClicked(Click, boolean)`, `Click.x()/y()/button()`
- `gui/Draw.java` - `DrawContext.drawTexture(RenderPipelines.GUI_TEXTURED, ...)` (12-arg tinted overload)
- `fx/HudRenderer.java` - `ctx.getMatrices().pushMatrix()/translate/scale` and `tickCounter.getTickProgress(true)`
- `RamirVisualsClient.java` - `HudElementRegistry` (`attachElementAfter` / `replaceElement` for the crosshair), `VanillaHudElements`, `ScreenEvents.afterRender`, `KeyBinding.Category`
- `fx/HudRenderer.java` - `getItemCooldownManager().getCooldownProgress(stack, tickDelta)` (Cooldowns module)
- `fx/CosmeticsFx.java` - `Particle.setMaxAge(int)` and `ParticleManager.addParticle(...)`
- `fx/HudRenderer.java` - `drawHead()` uses `PlayerSkinDrawer.draw(ctx, skinTextures, x, y, size)`; if it does not compile, change only that one line (or delete the call)
- `mixin/ClientPlayNetworkHandlerMixin.java` - totem detection (if it fails the mod still loads, only Totem Animation won't trigger)
