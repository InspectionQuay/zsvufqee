# Fabric client for Minecraft 26.4.1: plan for 8 parallel chats

**Goal.** The player opens our launcher, signs in and presses Play. Our own copy of Minecraft 26.4.1 with Fabric starts with the client already loaded.

**What goes away.** The whole old loading system. Nothing searches for, attaches to or writes into a running game. The player's normal `.minecraft` folder is never changed.

This is a full rewrite on the `Fabric` branch. Versions and class names below were checked on 27 December 2026 against Mojang's and Fabric's own files.

## 1. Order of work

1. The owner does the "before start" items in section 2.
2. **Chat 1 starts alone** and delivers Gate 0: the project skeleton, the shared interfaces and working stubs.
3. When Gate 0 is merged, **chats 2–8 start at the same time**. They do not wait for each other, because everything one chat needs from another already exists as an interface with a stub.
4. **First playable:** the launcher starts the game, the menu opens, one module works and its setting survives a restart.
5. When everything is merged, Chat 1 runs the final check in section 9.

First message for each chat, with the right number instead of N:

```text
You are Chat N of 8. Run `git fetch origin Fabric` and create your working branch from `origin/Fabric`.
Read docs/fabric/PLAN.md in full, then do everything in the section "Chat N".
Follow "Rules for every chat". Open pull requests into Fabric only.
```

## 2. What only the owner can do

| When | What | Why |
|---|---|---|
| Before start | Decide whether this repository stays public | It is public now, so any source pushed here is visible to everyone |
| Before start | Push the old project to a branch named `legacy` | Modules are ported from it. Without it, chats 6 and 7 can build only the starter set (section 5) |
| Before start | Put the refactoring skill at `.claude/skills/module-refactoring/SKILL.md` on `Fabric` | Every chat then follows the same code rules |
| Before start | Register a Microsoft Entra app and submit the [Minecraft API review form](https://aka.ms/mce-reviewappid) | Until the app is approved, Minecraft sign-in answers 403 "Invalid app registration". No review time is published, so submit it first |
| Before release | Choose where updates are hosted | GitHub Releases can be downloaded without an account only from a public repository |
| Optional | Get a code-signing certificate | Without one, Windows SmartScreen warns about the installer |

The [Minecraft EULA](https://www.minecraft.net/en-us/eula) allows original mods, but not selling them and not distributing modified copies of the game. So the launcher downloads the game from Mojang on the player's PC, and we never commit or host Minecraft files.

## 3. Decisions taken as defaults

| Topic | Default | If the owner changes it |
|---|---|---|
| Launcher technology | Java 25 + JavaFX, one toolchain for everything | Only chats 2–4 change |
| First version | Launcher, menu, config and starter modules, then every module of the old client | Only the inventory changes |
| Lua scripts | Not in the first version | Chat 8 gets one more task |
| Platform | Windows 10/11 x64. Engine code stays system-neutral so it can be tested on Linux | Chat 4 adds installers |
| Accounts | Microsoft accounts that own the game | None |
| Name, mod id, base package | Taken from the old project, fixed by Chat 1 in Gate 0 | Must be final before chats 2–8 start, because it is part of every path. Written as `PKG` and `<id>` below |

## 4. Technical base

| Part | Version |
|---|---|
| Minecraft | 26.4.1 |
| Java | 25 (also needed on the build machine) |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.170.1+26.4.1 |
| Loom | 1.20.2, plugin id `net.fabricmc.fabric-loom` |
| Gradle | 9.9.4 |
| JavaFX | 25.0.5.1 |
| Template | [fabric-example-mod, branch 26.4.1](https://github.com/FabricMC/fabric-example-mod/tree/26.4.1) |

What is different from older versions:

1. **The game is not obfuscated.** No mappings, no remapping, no reflection. Dependencies use `implementation`, not `modImplementation`.
2. **Vulkan is the default renderer**, and OpenGL can still be selected. Direct OpenGL calls, NanoVG and ImGui over OpenGL are not allowed. Draw through `GuiGraphicsExtractor` and `GuiPipeline`; in the world use `Gizmos` or `LevelRenderEvents`.
3. **GLFW was replaced by SDL**, so key numbers changed: Right Shift was 344 and is now 229. Use `InputConstants.KEY_*` and save keys by name (`InputConstants.Key#getName()`), never by number.
4. **Drawing only records.** Screens and HUD draw in `extractRenderState(GuiGraphicsExtractor)`. Mouse position and screen size come from that object. Do not change game state there.
5. Screens open with `Minecraft.getInstance().gui.setScreen(...)`.
6. `ResourceLocation` is now `Identifier`.
7. Command arguments use Minecraft's `StringArgument`, `IntegerArgument` and so on, not Brigadier's types ([Fabric's 26.4 notes](https://fabricmc.net/2026/12/08/264.html)).

Mixins stay. They are a normal part of Fabric and change only our own game while it starts.

| If the old client has this | It becomes |
|---|---|
| Injector, process search, attach | Removed. The launcher starts the game itself |
| Native loader, JNI start code | Removed. Fabric calls our entry point |
| Name mappings, reflection wrappers | Removed. Game classes are used directly |
| Class patching at runtime | Fabric API events, or a mixin where no event exists |
| Own OpenGL overlay | `Draw` and `HudWidget` from section 6 |

## 5. Module inventory

Chat 1 writes `docs/fabric/INVENTORY.md` in Gate 0: one row per old module with category, new owner (Chat 6 or 7), hooks it needs, settings and status. It is the single list of what must be ported.

The starter set is built first in any case. Each module proves one part of the core:

| Module | Chat | Proves |
|---|---|---|
| FPS and coordinates | 6 | HUD drawing |
| Keystrokes | 6 | Key and mouse events |
| Block outline colour | 6 | Drawing in the world |
| Zoom | 6 | Held key, own mixin (field of view is computed in `Camera`) |
| Toggle sprint | 7 | Tick and movement input |
| Chat timestamps | 7 | Chat events |
| Lag warning | 7 | Packet events, notifications |
| Auto reconnect | 7 | Connection and screen events |

## 6. Layout, ownership and shared interfaces

```text
build files, gradle.properties, AGENTS.md            Chat 1
.github/workflows/ci.yml                             Chat 1
.github/workflows/release.yml                        Chat 4
docs/fabric/                                         Chat 1
client/src/main/resources/fabric.mod.json            Chat 1
client/src/main/java/PKG/
  api/            shared interfaces                  Chat 1
  core/           event hooks, module manager        Chat 1
  ui/             drawing, menu, HUD editor          Chat 5
  modules/visual/                                    Chat 6
  modules/gameplay/                                  Chat 7
  config/  command/                                  Chat 8
  mixin/{core,ui,visual,gameplay,config}/            same owner as the matching folder
client/src/gametest/                                 Chat 8
launcher/api/        shared interfaces               Chat 1
launcher/engine/     download and start the game     Chat 2
launcher/accounts/   Microsoft sign-in               Chat 3
launcher/app/        windows, installer, updates     Chat 4
```

Unit tests and resources belong to the owner of the code they cover.

### Client interfaces

```java
// PKG.api.module
public record ModuleInfo(String id, String name, String description, Category category) {}

public abstract class Module {
    protected Module(ModuleInfo info);
    public final ModuleInfo info();
    public final boolean enabled();
    public final void setEnabled(boolean enabled);
    public final List<Setting<?>> settings();
    protected final <S extends Setting<?>> S setting(S setting);
    protected final <E extends ClientEvent> void on(Class<E> type, Consumer<E> handler); // active only while enabled
    protected void onEnable() {}
    protected void onDisable() {}
}

public interface ModuleProvider { List<Module> modules(); } // one per module chat, so no shared list is edited

// PKG.api.setting
public abstract sealed class Setting<T>
        permits BoolSetting, NumberSetting, ChoiceSetting, ColorSetting, TextSetting, KeySetting {
    public final String id();
    public final String name();
    public final T get();
    public final void set(T value); // validates, then notifies listeners
    public final T defaultValue();
    public final void visibleWhen(BooleanSupplier condition);
    public final void onChange(Consumer<T> listener);
}

// PKG.api.event
public interface EventBus {
    <E extends ClientEvent> Subscription subscribe(Class<E> type, Consumer<E> handler);
    <E extends ClientEvent> E post(E event);
}

// PKG.api.ui
public interface Draw {
    void rect(float x, float y, float width, float height, int argb);
    void roundedRect(float x, float y, float width, float height, float radius, int argb);
    void text(String text, float x, float y, int argb);
    float textWidth(String text);
    float lineHeight();
    void clip(float x, float y, float width, float height, Runnable content);
    GuiGraphicsExtractor raw(); // item icons and other vanilla drawing
}

public abstract class HudWidget {
    public abstract String id();
    public abstract float width(Draw draw);
    public abstract float height(Draw draw);
    public abstract void draw(Draw draw); // starts at 0,0; the HUD editor sets the position
}

public interface Notifications { void show(String title, String text); }

// PKG.api.config
public interface ConfigService {
    void requestSave(); // cheap, may be called on every change
    List<String> profiles();
    void switchProfile(String name);
    void register(String key, ConfigSection section); // HUD positions, theme and similar
}
public interface ConfigSection { JsonElement write(); void read(JsonElement json); }
```

| Event | Source |
|---|---|
| `TickEvent.Start`, `TickEvent.End` | `ClientTickEvents.START_CLIENT_TICK`, `END_CLIENT_TICK` |
| `KeyInputEvent` (can be cancelled) | Mixin on `KeyboardHandler#keyPress` |
| `MouseButtonInputEvent`, `MouseScrollEvent` (can be cancelled) | Mixins on `MouseHandler#onButton`, `#onScroll` |
| `MovementInputEvent` | Mixin on `LocalPlayer#modifyInput` |
| `HudDrawEvent` | `HudElementRegistry.addLast` |
| `WorldDrawEvent` | `LevelRenderEvents.BEFORE_GIZMOS` |
| `PacketEvent.Send`, `PacketEvent.Receive` | Mixins on `Connection#send`, `#channelRead0`. Receive runs on the network thread |
| `ChatEvent.Send`, `ChatEvent.Receive` | `ClientSendMessageEvents`, `ClientReceiveMessageEvents` |
| `WorldJoinEvent`, `WorldLeaveEvent` | `ClientPlayConnectionEvents.JOIN`, `DISCONNECT` |
| `ScreenOpenEvent` | `ScreenEvents.AFTER_INIT` |

### Launcher interfaces

```java
// PKG.launcher.api
public record GameSession(String username, UUID uuid, String accessToken, String xuid, String clientId) {}

public interface AccountService { // Chat 3
    List<Account> accounts();
    CompletableFuture<Account> signIn(SignInUi ui);
    CompletableFuture<GameSession> openSession(Account account); // refreshes tokens silently
    void signOut(Account account);
}

public interface GameService { // Chat 2
    CompletableFuture<InstalledGame> prepare(ClientRelease release, Progress progress);
    RunningGame launch(InstalledGame game, GameSession session, LaunchOptions options);
}

public record ClientRelease(String clientVersion, String minecraft, String fabricLoader, List<ReleaseFile> files) {}
public record ReleaseFile(String path, URI url, String sha256, long size) {}
public record LaunchOptions(int memoryMb, int width, int height, boolean fullscreen, List<String> extraJvmArgs) {}
```

## 7. Rules for every chat

1. **Change only the folders your chat owns.** If you need something elsewhere, open a separate small pull request with only that change. The owner of that folder reviews it, and it is merged first.
2. Branch from the newest `Fabric` and merge `Fabric` in again before every pull request. Never push to `Fabric` directly. Name branches like `chat3-accounts`, or use the branch your tool already gave you. Never use `fabric/...`: on Windows it collides with the `Fabric` branch.
3. One feature per pull request, CI green. The description says what was run and what was not.
4. If `.claude/skills/module-refactoring/SKILL.md` exists, read it first. It decides code style and structure. Without it: one class has one job, one file per module, modules never call each other, no shared mutable static state, mixins only forward to normal classes.
5. Use a Fabric API event when one exists, and a mixin only when none does.
6. No code from the old loading system, no direct OpenGL, no GLFW, no reflection into game classes.
7. New libraries need a reason in the pull request. Versions go into `gradle.properties` through Chat 1.
8. Never commit Minecraft files, tokens or signing keys.
9. Read old code with `git fetch origin legacy` and `git show origin/legacy:<path>`. Never merge `legacy` into `Fabric`.
10. If an owner decision is missing, use the default from section 3, write that in the pull request and continue.

## 8. The eight chats

### Chat 1: Core and shared interfaces

**Gate 0, the first pull request:**

1. Fix the client's name, mod id and base package. If the old project does not show them, ask the owner before anything else.
2. Create the Gradle build from the official template: `client`, `launcher/api`, `launcher/engine`, `launcher/accounts`, `launcher/app`. Client and launcher read the same version numbers from `gradle.properties`.
3. Register now what would cause conflicts later: the entry point, one mixin config per owner (core, ui, visual, gameplay, config) and one empty `ModuleProvider` each for chats 6 and 7.
4. Write the interfaces from section 6 with working stubs: simple rectangles and the vanilla font for `Draw`, config kept in memory, a fake account and a fake game for the launcher.
5. Write `INVENTORY.md`. Without `legacy` it holds only the starter set.
6. CI for every pull request: build, unit tests, and a client game test on both renderers. Install `mesa-vulkan-drivers` and write `preferredGraphicsBackend` into the test's `options.txt`, as [Fabric API's own CI](https://github.com/FabricMC/fabric-api/blob/26.4.1/.github/workflows/build.yml) does.
7. Add a CI check that fails if old loader code appears: our own native sources or DLLs, `com.sun.tools.attach`, `java.lang.instrument`, `CreateRemoteThread`, `WriteProcessMemory`.
8. Add a short `AGENTS.md` that points to this plan and to the skill.

**Gate 0 is done when** `./gradlew build` and `./gradlew runClientGameTest` pass in CI, and the test enters a world with the mod loaded on both OpenGL and Vulkan.

**After Gate 0:**

1. Implement every event from section 6, each with a test.
2. Build the module manager: collect modules from the providers, toggle by key, keep handlers active only while a module is on.
3. Isolate faults: an error inside a module turns that module off, logs its id and shows a notification. The game keeps running.
4. Review interface changes from other chats before anything else.
5. Run the final check in section 9.

### Chat 2: Launcher engine

Implements `GameService`.

1. Own data folder `%APPDATA%\.<id>` with `versions`, `libraries`, `assets`, `runtime` and `instance` (saves, options and the player's own `mods`).
2. Read Mojang's `version_manifest_v2.json` and the 26.4.1 file, then Fabric's profile from `https://meta.fabricmc.net/v2/versions/loader/26.4.1/0.20.1/profile/json`, and merge them. If a library appears twice, Fabric's version wins.
3. Download in parallel with retry and resume. Check SHA-1 for Mojang files and SHA-256 for ours. Write to a temporary file, then move it. The first start loads about 485 MB of assets, so progress must be honest.
4. Download the Java runtime named in the version file (`java-runtime-epsilon`, Java 25) from Mojang. The player does not need Java.
5. Build the start command from the files, not by hand: library rules, `arguments.jvm`, `arguments.game`, `logging`, and the newer `default-user-jvm` block, which has Windows version ranges and selects the garbage collector. The memory setting becomes `-Xmx` and replaces the heap options of that block.
6. Load our jar and Fabric API with `-Dfabric.addMods=...` from a folder the launcher manages, separate from the player's mods.
7. Start the process, capture output, detect exit and crash, return the crash report path. Remove the access token from every log.

**Done when**

- In Linux CI, under a virtual display with software rendering, a real `prepare` and `launch` with a test session reaches the title screen and the log shows our client loaded.
- In Windows CI, download and command-building tests pass. GitHub's Windows machines have no graphics card, so the real Windows start is part of section 9.
- A second start downloads nothing, and a damaged or deleted file is repaired.
- A cancelled or interrupted download continues on the next start.

### Chat 3: Accounts

Implements `AccountService`.

1. Sign in through the system browser: authorization code with PKCE and a local return address, with device code as the fallback. Authority `login.microsoftonline.com/consumers`, scope `XboxLive.signin offline_access`.
2. Then Xbox Live (`user.auth.xboxlive.com`), XSTS (`xsts.auth.xboxlive.com`, relying party `rp://api.minecraftservices.com/`), and `api.minecraftservices.com/authentication/login_with_xbox`. Check ownership with `/entitlements/mcstore` and load `/minecraft/profile`.
3. Support several accounts and refresh silently before each start.
4. Encrypt refresh tokens with Windows DPAPI for the current user (`jna-platform`). Never store or log them as plain text.
5. Show a clear message for: no Xbox profile, child account, game not owned, region not supported, no internet, app not approved yet.
6. The app id comes from the build configuration. A desktop app has no client secret, so none may appear in the code.

**Done when** tests against a local fake server cover success, refresh, cancel and every error above; the token file is unreadable as text; and a test proves that logs contain no token. The real sign-in is checked by the owner after approval.

Nobody is blocked until then: `./gradlew :client:runClient` starts the game for singleplayer work without a Microsoft account.

### Chat 4: Launcher app, installer and updates

1. Screens: sign-in, home with one Play button and progress, accounts, settings (memory, window size, folder, Java arguments), log and crash view.
2. Start with the fakes from Gate 0, then switch to the real services from chats 2 and 3.
3. Handle every state: first install, update found, no internet, error with retry, game running.
4. Build the installer with `jpackage`: installs for the current user without admin rights and brings its own Java. It can only be built on Windows and needs the WiX Toolset, so use a Windows CI job.
5. Updates: read the release file (`ClientRelease`), check its Ed25519 signature and all SHA-256 values, then replace the client files. The launcher updates itself with the new installer. The signing key exists only as a CI secret.
6. Release job: tag, build, sign, publish.

**Done when** the CI installer works on a clean Windows without Java, a changed or unsigned release file is refused, an update keeps accounts and settings, and every screen was checked on screenshots at 100% and 150% Windows scaling.

### Chat 5: In-game interface

1. Final `Draw`: rounded shapes, outlines, shadows, smooth text. Custom shapes use `GuiPipeline.of(...)` with our own `RenderPipeline`.
2. Menu as a normal `Screen`: categories, search, every setting type, key binding. Default key: Right Shift.
3. HUD editor: drag, snap, scale, stick to screen edges. Positions are saved through `ConfigService`.
4. Theme: colours, text size, animations on or off.
5. Notifications.

**Done when** every setting type can be edited with mouse and keyboard, the layout holds at GUI scales 1–4 and in a small window, and screenshots from the client game test match on OpenGL and Vulkan.

### Chat 6: HUD and visual modules

1. Build the four starter modules.
2. Port every inventory row assigned to Chat 6, one pull request per group of related modules.
3. Keep the behaviour and the ids of modules and settings, so old configs can be imported.
4. HUD modules use `HudWidget` and `Draw`. World drawing uses `Gizmos` or `WorldDrawEvent`.

**Done when** every row is marked "done", or "dropped" with a reason, each module has a test or a screenshot on both renderers, and a disabled module has no active handlers.

### Chat 7: Gameplay modules

1. Build the four starter modules.
2. Port every inventory row assigned to Chat 7 (player, movement, world, utility), one pull request per group.
3. Keep behaviour and ids, as in Chat 6.
4. Use the game's own methods (`MultiPlayerGameMode`, `LocalPlayer`, `Options`) instead of building packets by hand.
5. `PacketEvent.Receive` runs on the network thread. Move any work on the world or player to the game thread with `Minecraft#execute`.

**Done when** every row is marked "done", or "dropped" with a reason, and each module has a client game test that checks its effect in a test world.

### Chat 8: Config, commands and whole-client tests

1. Implement `ConfigService`: JSON profiles in `config/<id>/profiles/` with a format version. Write to a temporary file, then move it. Save shortly after a change and on exit.
2. Profiles: create, copy, rename, delete, switch, export and import as one file.
3. Import configs of the old client: match module and setting ids, convert old key numbers to key names.
4. Commands through Fabric's `ClientCommands`: toggle, bind, profile, help.
5. Whole-client test: in a test world, turn every registered module on and off, open every screen and take screenshots, on both renderers. New modules are included automatically.
6. Only if the owner wants Lua: propose a design first, with a limited API and no access to files or the network.

**Done when** every setting type survives save and load, a broken or older config never crashes the game or loses data (the broken file is kept as a copy), and the whole-client test passes in CI.

## 9. Final check

Chat 1 prepares the build. The owner runs it on a Windows PC without Java and without Minecraft, because it needs a real account and a real graphics card.

1. The installer runs without admin rights.
2. Sign-in works with a real Microsoft account.
3. Play downloads the game and starts it, and Right Shift opens the menu.
4. Modules work, and settings survive a restart.
5. Joining an online server works.
6. With Options → Video Settings → Graphics API set to OpenGL, menu and HUD look the same as on Vulkan.
7. An existing `.minecraft` folder is unchanged.
8. An update from the previous version keeps accounts and settings.
9. The old-loader check in CI is green, and every inventory row is "done" or "dropped".
