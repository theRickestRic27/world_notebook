# World Notebook — developer handoff

**Release baseline:** World Notebook client **0.7.0** and World Notebook Map Companion **0.4.0**, Minecraft Java **26.3**, Java **25**, Fabric Loader **0.20.1**. This is a source handoff for the two JARs linked on the Minecraft page. The client and companion have independent version numbers.

## Start here

World Notebook is a personal in-game project board. A player can plan a wool farm, connect it to a Warden blocker that needs wool, and connect the blocker to an Ancient City expedition. A tag gives a different view of the same card. A map tag groups work at a location in one dimension. The player owns the notebook locally, including on a multiplayer server.

The release JARs were available; their original Java project was not present in the inspected workspace. This archive contains Java recovered from those JARs with Vineflower 1.11.2, their packaged resources, a new build script and model regression tests. Some local variables have generated names. Java generic types were restored where necessary for compilation. The duplicated networking classes in the two releases were identical in the recovered sources and are maintained once under `shared/`. The archive is intended to reproduce the release's behavior; JAR timestamps, compiler output and checksums can differ.

## Build and run

1. Extract the archive and open a terminal in the folder containing `build.py`. Install a **JDK 25** and Python 3. Set `JAVA_HOME` to the JDK root or put its `java`, `javac` and `jar` on PATH. Check `javac -version`.
2. On Windows, run `py -3 build.py --test`. On Linux or macOS, run `python3 build.py --test`. Omit `--test` for a build only. The resolver downloads Minecraft 26.3, its Java libraries, Fabric Loader and the Fabric API modules for compilation. The JARs include only project classes and resources.
3. Copy `build/world-notebook-0.7.0-fabric-26.3.jar` to the **client** profile's `mods/`. Install Fabric API. Replace any earlier client JAR with the same mod ID. Restart and press **N** in a world; the binding can be reassigned in Controls.
4. For multiplayer map imports, copy `build/world-notebook-map-companion-0.4.0-fabric-26.3.jar` to the **dedicated server's** `mods/` with Fabric API and restart it. Singleplayer registers the same map command through the client mod on the integrated server. Board editing works independently of multiplayer map import.
5. Hold a filled **level 4/4** map in either hand. Open **Map → Import held map**, or run `/notebookmap`. Expect a tile centered at the vanilla map’s X/Z in that map's dimension. A smaller-scale map should produce a message asking for a level 4/4 map.

Build dependencies live under `build/dependencies/`. For a fully populated offline cache, set `NOTEBOOK_DEPENDENCIES` to the absolute directory containing `client.jar` and `libs/`. The resolver deliberately skips network access when this override is set. Fabric API's pinned compile release is 0.169.0+26.3. Use the loader and API in the running Minecraft profile as well as the JDK used for compilation.

## What the release does

| Area | Player workflow and expected result |
| --- | --- |
| Board | Create a card, drag it anywhere, pan the background, or select a tag to filter. A card may appear on several boards. Edits and position belong to the one underlying card. Home resets the pan. |
| Card contents | Give the card a title, optional X/Z, color and creative-item icon. Add note or task lines and optional subtasks. Notes have free text. Tasks support To do, In progress, Complete, Blocked and Cancelled. **Lines to tasks** converts each nonblank note line into a task with unset status. |
| Picking and viewing | Left-click selects; drag moves; right-click the card body opens the full overview. Use **Edit selected** to edit. The board suppresses empty coordinate space and previews multiline text with its first nonblank line and an ellipsis. Full text and tags are available in the detail view. |
| Tags and icons | Use checkmarks for existing tags. Enter creates/selects a typed tag and clears the input. Matching is case-insensitive. The color picker uses Minecraft dyes. Icon search includes creative item stacks and variants from the active registry. |
| Dependencies | Click the narrow right edge of the source card, then the destination card. Escape or clicking the source cancels. To remove an arrow, left-click the line and then right-click that same line. Selecting a card highlights its upstream and downstream links. A tag filter can hide linked cards without deleting their links. |
| Atlas | Only map tags are drawn as annotations. Create one with name, color and X/Z, even on a blank area. A card can have one map tag alongside ordinary tags. Assigning a second map tag replaces the first. Click a tag to expand its member cards. Switching dimensions changes the atlas, including on custom dimensions. |
| Zoom | Mouse wheel zooms around the cursor. Middle click resets zoom. Supplementary screens based on ZoomView send Shift + wheel to their content scrolling handler. |

## Design decisions to preserve

- **Tags are views.** A second category selector would introduce two competing ways to classify the same card. Cards have stable UUIDs, so an arrow continues to identify a card after a title change or a tag edit.
- **A card is a container.** Its content is an ordered list of note/task lines. Nesting is stored as a parent line ID. Deleting a parent line reparents its children to that line's parent. Old card descriptions are migrated into note lines.
- **Dependencies belong to cards.** The persisted endpoint still has an optional task field for compatibility. On load, old task-level arrows collapse into unique card-to-card connections. Self-links are discarded. Edges are directed; traversal maintains visited endpoints so cycles terminate.
- **One placement, many ordinary tags.** A map tag's dimension and X/Z identify its place. Replacing a card’s map tag does not alter its ordinary tags. Board coordinates are GUI positions and have no conversion to world coordinates.
- **The atlas reveals explored map pixels only.** The companion reads the held map from the authoritative server and sends one tile to the requesting client. It does not scan chunks. A named map tag can still record a proposed destination before the player surveys it. The current protocol has no Servux dependency.
- **Input has separate targets for moving, reading and linking.** BoardScreen tests widgets, cards, the link strip and arrow segments; position calculations must account for zoom and pan. Preserve the small drag threshold and the distinct click/release actions. This is a regression-sensitive area on 26.3.

## Where to change the code

| File or class | Responsibility |
| --- | --- |
| client / NotebookClient.java | Key binding, notebook file selection, singleplayer command registration, client payload receiver. |
| client / Notebook.java | Gson save model, migration, tag membership, graph traversal, line splitting, atomic save. The internal class named Note represents a **card**. Task represents either kind of line. |
| client / BoardScreen.java | Board layout, selection, dragging, filtering, arrow creation, routing and hit testing. Wire supplies the same polyline for drawing and hit testing. |
| client / NoteScreen.java, CardOverview.java | Editing and read-only expanded content, subtasks and task status. |
| client / Appearance.java, Picker.java, TagPicker.java, LocationPicker.java | Dye and item-stack appearance, creative search, tag selection and location references. Icons are encoded against the active item registry, including stack components. |
| client / AtlasScreen.java, MapTagForm.java, ZoomView.java | Dimension changes, tile files and rendering, world/screen coordinate conversion, map tag editing and zoomed widget input. |
| shared / MapCompanion.java, MapTile.java | Server command and wire format. Shared code must remain safe to load on a dedicated server. |
| client and server / src/main/resources/fabric.mod.json | Separate mod IDs, environments, versions and entrypoints. The client also ships its key-binding language file. |

The Java paths in this table start under the named module's `src/main/java/dev/worldnotebook/`. The server module uses the two shared classes as its entire implementation.

## Save files, migration and wire format

Singleplayer saves `world-notebook.json` in the world root. Multiplayer saves `config/world-notebook/<uuid>.json` on the client. The key is Java’s name-based UUID of the lowercased server address encoded as UTF-8. Connecting via a different address or port can open another notebook. The fallback file is `config/world-notebook/session.json`.

The JSON root holds `notes`, `arrows`, `knownTags` and `mapTags`. Each card stores its ID, title, ordered lines, tag names, GUI X/Y, optional location and dimension, dye and creative icon. Older category, body, color and icon representations are still recognized. Task status is an integer index into the ordered status list; -1 means unset. Preserve these meanings when evolving the schema. Saves write a sibling temporary file and replace the original, using an atomic move where supported.

The tile directory is beside the notebook file: `<filename>.maps/<dimension-uuid>/<centerX>_<centerZ>.tile`. Each file contains 16,384 vanilla packed color bytes. A level-4 tile covers 2,048 × 2,048 world blocks. An incoming pixel with unsigned value 0–3 leaves any previously explored pixel intact. Each dimension gets its own directory, even with identical X/Z centers. To back up or move a notebook, copy the JSON **and** its sibling maps directory.

The custom payload ID is `worldnotebook:map_v1`. Field order is dimension identifier string (up to 256 characters), signed 32-bit center X, signed 32-bit center Z, then exactly 128 × 128 bytes. The command checks client channel support and returns the first eligible map in main-hand/offhand order. Retain this wire format, or add a new channel and explicitly negotiate it when supporting older companions.

## Current stage and requested follow-up

The page currently distributes client 0.7.0 with companion 0.4.0. Cards still own their color, line statuses are editable, and board card height grows with line count. The model contains a card status field, but the requested card-status workflow and task-driven aggregation are pending. Routes have fixed left/right geometry. There is no released board auto-arranger in this baseline.

| Requested next change | Starting point and acceptance criterion |
| --- | --- |
| Dedicated tag management and tag-owned colors | Extend Notebook's schema and migrate existing known tags and card colors. Renaming a tag must update every membership. Allow multiple ordinary tag colors while keeping map tags exclusive. Decide how untagged cards and conflicting legacy colors should display. |
| Card status and compact previews | Add card status controls and an explicit rule for manual versus derived status. Any in-progress task should set the card in progress; all tasks complete should set it complete. Cover empty, mixed, blocked and cancelled sets in tests. Hide completed tasks on the board and prioritize active tasks, then to-dos. Keep every line accessible in the overview. |
| Atlas performance | AtlasScreen currently culls offscreen tiles, then scans visible rows and draws runs of equal color each frame. Measure an atlas with many tiles. Cache a per-tile texture or prepared geometry and invalidate only changed tiles. Compare pan/zoom frame times and verify revisiting a map still merges explored pixels. |
| Arrow editing, arrangement and highlighting | Add persistent attachment sides and optional bend points; reuse one geometry implementation for drawing, selection and deletion. Migrate old arrows to the current route as a default. Test arrows entering each side, selection of an entire chain from an arrow or card, graph cycles and dependencies across tag filters. Arrange should fit all cards and reduce overlaps/crossings while retaining manual edits according to an explicit rule. |

A useful end-to-end fixture is **Build Wool Farm → Build Warden Blocker → Explore Ancient City**, plus **Build Witch Farm → Build Warden Blocker**. Give the farms a Farms tag, the blocker a Builds tag and the city an Explore tag. Verify that filtering keeps card identity and links, then assign a map tag and rename it. This catches many unintended interactions between filtering, graph traversal and membership.

## Verification and remaining checks

`build.py --test` compiles both modules and runs assertions for legacy categories and descriptions, collapsing old task links, upstream/downstream traversal, exclusive map tags, multiline splitting, JSON save/reload and deletion of attached arrows. The same assertions were also run against the released client. Packaged language resources and mod metadata should match their original counterparts. The rebuild has not been exercised in an interactive Minecraft session for this handoff.

Before publishing another version, test left-click, drag, right-click, link cancellation, arrow removal and middle-click at several zoom levels. Import a partly explored level-4 map twice on a dedicated server and in singleplayer. Confirm old pixels survive and that Nether and Overworld tags at equal coordinates stay separate. Open an older saved notebook, edit it, close it and reopen it. For a change to the UI alone, the existing companion should remain usable.

### Release fingerprints

- Original client 0.7.0 SHA-256: `7942d5e06f915d6e0c28127a2da7790fe59286c3be7b5a90d1964e413d5f04a7`
- Original companion 0.4.0 SHA-256: `991c1a43127b5ec21945791a2276ace9ef25f07ff67827f5f6c3cdd63e0cc77f`
