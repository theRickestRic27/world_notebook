# World Notebook — developer handoff

**Current release:** World Notebook client **0.8.0** and World Notebook Map Companion **0.4.0**, Minecraft Java **26.3**, Java **25**, Fabric Loader **0.20.1**. Client 0.8.0 extends the recovered client 0.7.0 source. The client and companion have independent version numbers.

Replace the previous World Notebook JAR on the client and install the map companion on the dedicated server. Both use Fabric API. Restart both and press **N** in a world. The binding can be reassigned in Controls.

## Start here

World Notebook is a personal in-game project board. A player can plan a wool farm, connect it to a Warden blocker that needs wool, and connect the blocker to an Ancient City expedition. A tag gives a different view of the same card. A map tag groups work at a location in one dimension. The player owns the notebook locally, including on a multiplayer server.

The release JARs were available; their original Java project was not present in the inspected workspace. This archive contains Java recovered from those JARs with Vineflower 1.11.2, their packaged resources, a new build script and model regression tests. Some local variables have generated names. Java generic types were restored where necessary for compilation. The duplicated networking classes in the two releases were identical in the recovered sources and are maintained once under `shared/`. The archive is intended to reproduce the release's behavior; JAR timestamps, compiler output and checksums can differ.

## Build and run

1. Extract the archive and open a terminal in the folder containing `build.py`. Install a **JDK 25** and Python 3. Set `JAVA_HOME` to the JDK root or put its `java`, `javac` and `jar` on PATH. Check `javac -version`.
2. On Windows, run `py -3 build.py --test`. On Linux or macOS, run `python3 build.py --test`. Omit `--test` for a build only. The resolver downloads Minecraft 26.3, its Java libraries, Fabric Loader and the Fabric API modules for compilation. The JARs include only project classes and resources.
3. Copy `build/world-notebook-0.8.0-fabric-26.3.jar` to the **client** profile's `mods/`. Install Fabric API. Replace any earlier client JAR with the same mod ID. Restart and press **N** in a world.
4. For multiplayer map imports, copy `build/world-notebook-map-companion-0.4.0-fabric-26.3.jar` to the **dedicated server's** `mods/` with Fabric API and restart it. Singleplayer registers the same map command through the client mod on the integrated server. Board editing works independently of multiplayer map import.
5. Hold a filled **level 4/4** map in either hand. Open **Map → Import held map**, or run `/notebookmap`. Expect a tile centered at the vanilla map’s X/Z in that map's dimension. A smaller-scale map should produce a message asking for a level 4/4 map. Import adds the explored terrain from that map.

Build dependencies live under `build/dependencies/`. For a fully populated offline cache, set `NOTEBOOK_DEPENDENCIES` to the absolute directory containing `client.jar` and `libs/`. The resolver deliberately skips network access when this override is set. Fabric API's pinned compile release is 0.169.0+26.3. Use the loader and API in the running Minecraft profile as well as the JDK used for compilation.

## What the release does

| Area | Player workflow and expected result |
| --- | --- |
| Board | Create a card, drag it anywhere, pan the background, or select a tag to filter. A card may appear on several boards. Edits and position belong to the one underlying card. Home resets the pan. |
| New card | Set a title, creative-item icon, tags, and optional X/Z. Add note or task lines and optional subtasks. Notes have free text. Tasks support To do, In progress, Complete, Blocked and Cancelled. **Lines to tasks** converts each nonblank note line into a task with unset status. |
| Picking and layers | Left-click selects. Drag moves. Right-click reads the card and opens the full overview. Use **Edit selected** to edit the card or the selected line. Up or down moves the selected card one layer. The saved notes array is the layer order. Hit testing visits it in reverse. The board suppresses empty coordinate space and previews multiline text with its first nonblank line and an ellipsis. Full text and tags are available in the detail view. |
| Card status | An active in-progress task sets the card to In progress. Completing every task sets it to Complete. Otherwise the card uses its manual status. Notes do not participate in that derivation. Collapsed cards show up to two in-progress tasks, then sample to-dos when none are in progress: two to-dos, including unset tasks, otherwise one remaining note, blocked task or cancelled task. Completed tasks stay out of the board preview and remain in the full overview. |
| Tags | Tags on the board create, rename, recolor, or delete tags. Open **Tags**, use the arrows to choose an existing tag, change its name or dye, then save. Delete asks for confirmation and removes that membership from every card. The card editor’s Tags control assigns tags. Use checkmarks for existing tags. Enter creates or selects a typed tag and clears the input. Matching is case-insensitive. Each assigned tag contributes a color to the card edge, one segment of the color strip. Untagged cards use gray. The first saved card carrying an old ordinary tag supplies its migrated dye. The color picker uses Minecraft dyes. Icon search includes creative item stacks and variants from the active registry. |
| Dependencies | Click a card edge, then a destination edge, to link them. Start on any edge, then click the target near the desired edge. Repeat between the same pair to change anchors. Escape or clicking the source cancels. Select an arrow to highlight its chain, then drag a corner or segment to reroute it. Right-click a selected arrow to delete it. Selecting a card highlights its upstream and downstream links. A tag filter can hide linked cards without deleting their links. In 0.7.0, arrow removal was a left-click on the line and then a right-click on that same line, and routes used fixed left/right geometry. |
| Arrange | **Arrange** shows all cards, fits the board, and recalculates routes to reduce crossings. It clears the tag filter and replaces manual routes with new routes. BoardLayout groups connected cards, places them on a compact grid, and searches the aisles for orthogonal paths. Routing penalizes bends, crossings and shared segments. Dense or nonplanar graphs can still have crossings. The 0.7.0 baseline had no released board auto-arranger. |
| Pin | **Pin** in the card or line editor tracks that card, task, or note during gameplay. **Pinned position** places the tracker: it previews the HUD list, then click the desired position and choose Done. The normalized position belongs to this notebook and the overlay clamps to the window. Pins and routes are saved with the notebook. |
| Atlas | **Map → New map tag:** click a location, then set name, color, and X/Z. The tag belongs to the current dimension and can sit on unexplored terrain. A card’s Tags can include one [Map] entry plus ordinary tags. Assigning a second map tag replaces the first. Click the map tag to expand its cards, or **Edit tag** to change it. Only map tags are map markers. Switching dimensions changes the atlas, including on custom dimensions. Map tags retain their own color and location. |
| Zoom | Mouse wheel zooms around the cursor. Middle click resets zoom. Shift-wheel scrolls details. Supplementary screens based on ZoomView send Shift + wheel to their content scrolling handler. |

Version 0.7.0 let each card own its color, kept line statuses editable, and grew board card height with line count. The model already contained a card status field. The card-status workflow, tag-owned edge colors, compact previews, layer order, reroutable arrows, Arrange and pins are the 0.8.0 behavior above.

## Design decisions to preserve

- **Tags are views.** A second category selector would introduce two competing ways to classify the same card. Cards have stable UUIDs, so an arrow continues to identify a card after a title change or a tag edit.
- **A card is a container.** Its content is an ordered list of note/task lines. Nesting is stored as a parent line ID. Deleting a parent line reparents its children to that line's parent. Old card descriptions are migrated into note lines.
- **Dependencies belong to cards.** The persisted endpoint still has an optional task field for compatibility. On load, old task-level arrows collapse into unique card-to-card connections. Self-links are discarded. Edges are directed; traversal maintains visited endpoints so cycles terminate.
- **One placement, many ordinary tags.** A map tag's dimension and X/Z identify its place. Replacing a card’s map tag does not alter its ordinary tags. Board coordinates are GUI positions and have no conversion to world coordinates.
- **The atlas reveals explored map pixels only.** The companion reads the held map from the authoritative server and sends one tile to the requesting client. It does not scan chunks. A named map tag can still record a proposed destination before the player surveys it. The current protocol has no Servux dependency. The atlas makes a GPU texture on first visible use of a tile, draws one textured rectangle per visible tile, refreshes imported terrain and releases textures when the view closes. The server companion and tile wire format are compatible with 0.4.0.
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

The JSON root holds `notes`, `arrows`, `knownTags` and `mapTags`. Each card stores its ID, title, ordered lines, tag names, GUI X/Y, optional location and dimension, pin state, manual status and creative icon. The root also stores tagDyes, routes and HUD coordinates. Older category, body, color and icon representations are still recognized. Task status is an integer index into the ordered status list; -1 means unset. Preserve these meanings when evolving the schema. Saves write a sibling temporary file and replace the original, using an atomic move where supported.

The tile directory is beside the notebook file: `<filename>.maps/<dimension-uuid>/<centerX>_<centerZ>.tile`. Each file contains 16,384 vanilla packed color bytes. A level-4 tile covers 2,048 × 2,048 world blocks. An incoming pixel with unsigned value 0–3 leaves any previously explored pixel intact. Each dimension gets its own directory, even with identical X/Z centers. To back up or move a notebook, copy the JSON **and** its sibling maps directory.

The custom payload ID is `worldnotebook:map_v1`. Field order is dimension identifier string (up to 256 characters), signed 32-bit center X, signed 32-bit center Z, then exactly 128 × 128 bytes. The command checks client channel support and returns the first eligible map in main-hand/offhand order. Retain this wire format, or add a new channel and explicitly negotiate it when supporting older companions.

## Verification

`build.py --test` compiles both modules. The 0.7.0 handoff asserted legacy categories and descriptions, collapsing old task links, upstream/downstream traversal, exclusive map tags, multiline splitting, JSON save/reload and deletion of attached arrows. Those assertions were also run against that released client. Packaged language resources and mod metadata should match their original counterparts.

The 0.8.0 model checks cover legacy migration, tags, status precedence, compact previews, cyclic layout around cards, and persistence of route geometry, layer order and pins. This build was compiled using the available Java 21 compiler with Minecraft 26.3 and Fabric compile dependencies copied locally with class-version headers adjusted for compiler readability. Only mod classes and resources ship in the JAR. Minecraft still requires Java 25. The included build script uses a normal JDK 25 and original dependency artifacts. An interactive game session and atlas frame-time measurements are outstanding. The per-tile texture cache is in this release; comparing pan and zoom frame times, and invalidating only changed tiles, is the remaining atlas check.

Before publishing another version, test left-click, drag, right-click, link cancellation, arrow removal and middle-click at several zoom levels. Import a partly explored level-4 map twice on a dedicated server and in singleplayer. Confirm old pixels survive and that Nether and Overworld tags at equal coordinates stay separate. Open an older saved notebook, edit it, close it and reopen it. For a change to the UI alone, the existing 0.4.0 companion should remain usable.

A useful end-to-end fixture is **Build Wool Farm → Build Warden Blocker → Explore Ancient City**, plus **Build Witch Farm → Build Warden Blocker**. Give the farms a Farms tag, the blocker a Builds tag and the city an Explore tag. Verify that filtering keeps card identity and links, then assign a map tag and rename it. This catches many unintended interactions between filtering, graph traversal and membership.

### Release fingerprints

- Original client 0.7.0 SHA-256: `7942d5e06f915d6e0c28127a2da7790fe59286c3be7b5a90d1964e413d5f04a7`
- Original companion 0.4.0 SHA-256: `991c1a43127b5ec21945791a2276ace9ef25f07ff67827f5f6c3cdd63e0cc77f`
