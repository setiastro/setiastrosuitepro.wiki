A named group of SASpro views and / or disk files that can be targeted together with a single drop: drop a shortcut tile onto a bundle and that shortcut runs against every view in the bundle; drop a Function Bundle onto the group and every step runs against every target in order. Views are added by dragging their tab onto the dialog or a chip; files are added through a file picker, a recursive directory scan, or by dropping them from the OS. Each bundle has a persistent UUID so chips survive bundle reordering, and the file-path path runs **headlessly** — no view opens, no DocManager entry is created, so you can batch-process a hundred files without touching the MDI.

> **Workflow**<br> **Open View Bundles**. **Create a bundle** (New Bundle) and give it a name (F2 or double-click). **Add targets** three ways: drag view tabs onto the dialog / bundle chip, click **Add from Open…** for a checkbox picker of all open views (with Select All), or use **Add Files…** / **Add Directory (Recursive)…** for disk files. **Drop a shortcut** onto the dialog, the Views list, or the bundle's chip to apply it to every target in the bundle. **Drop a Function Bundle** to apply its whole step sequence to every target. **Compress to Chip** pins the bundle as an orange chip on the shortcut canvas.

> The signature behaviour of this tool is **mixed on-disk + in-memory targeting**. A single bundle can carry both open views (identified by their document pointer) and disk files (identified by path), and when a shortcut lands on the bundle, SASpro handles each kind correctly: views get the shortcut dispatched to their MDI subwindow and process in place; files are loaded headlessly into a transient `ImageDocument`, processed through the same dispatcher via a fake-subwindow shim, and saved to disk (as copies in a folder you pick, or over the originals; SASpro asks first, see §10) — without ever appearing in the MDI or the DocManager. The file path is the critical bit: it lets you batch 100 raw frames through a pipeline overnight without opening 100 tabs.

> **Contents**<br> [1. The bundle concept](#1-the-bundle-concept)<br> [2. Adding views](#2-adding-views)<br> [3. Adding files](#3-adding-files)<br> [4. Removing and per-item actions](#4-removing-and-per-item-actions)<br> [5. Applying a shortcut](#5-applying-a-shortcut)<br> [6. Applying a Function Bundle](#6-applying-a-function-bundle)<br> [7. The view-bundle chip](#7-the-view-bundle-chip)<br> [8. Technical details](#8-technical-details)

## 1. The bundle concept

A **View Bundle** is a named group of two kinds of targets:

- **Views** — identified by the Python `id()` of an open `ImageDocument`. These live in the bundle's `doc_ptrs` list and are resolved to their MDI subwindow at apply time (via DocManager's `resolve_doc_from_drag`, which handles proxies, ROI docs, and uid/path lookup).
- **Files** — identified by absolute path. These live in the bundle's `file_paths` list and are processed headlessly on apply.

Each bundle also has a persistent **UUID** (`uuid.uuid4()`) that identifies it independently of its name or position in the bundle list. Chips bind to the UUID, so renaming or reordering bundles never breaks a chip's binding. Bundle data lives in QSettings under `viewbundles/v3` as a JSON array; older `viewbundles/v2` and `viewbundles/v1` stores are automatically read on first launch.

```text
bundle = {
    "uuid":       "d4f1…",                   # stable identity
    "name":       "Narrowband set",
    "doc_ptrs":   [ 140234567, 140234592 ],   # id(doc) for open views
    "doc_uids":   { "140234567": "9c2e…", … },  # which document each pointer was added with
    "file_paths": [ "/data/H_1.fits", … ],   # absolute paths
}
```

The two panes mirror this: the left pane lists bundles, the right pane shows the targets in the currently selected bundle — views labelled `[view]` with their window title, files labelled `[file]` with their absolute path. Resolved view titles update automatically as the underlying windows are renamed.

## 2. Adding views

Three ways to add open views to the current bundle:

- **Drag a view tab onto the dialog** — the Views list immediately gains the dropped view. The tab's drag payload is the standard SASpro `MIME_VIEWSTATE` record (JSON with `doc_ptr` and `doc_uid`).
- **Drag a view tab onto a bundle chip** — same effect, but targets that chip's bundle regardless of what's selected in the dialog.
- **Add from Open…** button — opens a dialog listing every currently open view as a checkbox, with a top-level **Select all open views** that toggles everything at once. OK adds the checked views to the current bundle.

Views are stored by their current `id()`. If a view is closed and reopened, its pointer changes and the old entry becomes unresolvable (shown as `(unresolved) [<number>]` in the list); drag the new tab in to refresh. The alternative — binding by file path — is covered by the Files path (next section), where files are explicitly re-loadable on demand.

Duplicate adds are silently ignored: the bundle's view list dedupes on insert, preserving insertion order.

## 3. Adding files

Files — raw calibration frames, stacked lights, masters to update — can live in a bundle without ever being opened. Three ways to add them:

- **Add Files…** — file picker. Supported extensions: `.fits`, `.fit`, `.fts`, `.fits.gz`, `.fit.gz`, `.fz`, `.xisf`, `.tif`, `.tiff`, `.png`, `.jpg`, `.jpeg`.
- **Add Directory (Recursive)…** — pick a folder; every supported file under it (depth-unbounded) is added.
- **Drop file URLs** onto the dialog or a bundle chip — files added by path; directories dropped this way are walked recursively, same as the Add Directory button.

Files are stored as absolute paths and deduplicated on insert. The “last opened folder” QSetting is updated so the next picker opens where you were.

> The file path is the **unit of persistence**: a bundle saved and reloaded still references the exact same file on disk, even if the file was moved between sessions. If the file no longer exists at apply time, that one target errors (reported in the summary) but doesn't stop the rest of the batch.

## 4. Removing and per-item actions

The Views list supports multi-select and standard removal:

- **Remove Selected** — removes the selected rows (views and files alike).
- **Clear Views** — empties the bundle (both views and files).
- **F2** or **right-click → Rename…** on a bundle — rename the current bundle.
- **Right-click → Duplicate** on a bundle — copy the whole bundle (new UUID, “(copy)” suffix).
- **Right-click → Delete** on a bundle — drop the bundle and its chip (if any).

Per-target actions in the right pane (via right-click on a row):

- **Open in New View** on a file row — opens the file in the MDI without removing it from the bundle. If several file rows are selected, each is opened in its own view.
- **Focus View** on a view row — activates the view's subwindow in the MDI.
- **Double-click** — same as the right-click action for that row kind (open file in new view, or focus view).

## 5. Applying a shortcut

Drop a shortcut tile onto the dialog background, the Views list, or the bundle's chip. SASpro parses the payload and applies the shortcut to every target in the bundle:

- **For each view target** — the view's subwindow is activated and focused, then `mw._handle_command_drop(payload, target_sw=sw)` runs the shortcut in-place against that view, exactly as if the user had dropped the tile on that view directly.
- **For each file target** — see §9 for the headless file execution path.

Views are processed first, files second. All errors (per-view and per-file) are collected and summarised at the end in a single dialog. The summary distinguishes view errors from file errors so you can see where things went wrong.

> A per-target error does not stop the batch. A bundle of 50 files where 2 are corrupt will finish the remaining 48 and report the 2 errors at the end. If you need fail-fast behaviour, run the shortcut on views one at a time.

Dropping a **nested bundle** payload (`command_id = "bundle"`) onto a View Bundle is **ignored** — bundle recursion isn't allowed, since the semantics (apply this bundle's views to that bundle's views?) are undefined. A function\_bundle drop is the correct way to fan a multi-step sequence out across the view bundle; see the next section.

## 6. Applying a Function Bundle

Dropping a **Function Bundle** (`command_id = "function_bundle"`) onto the dialog or chip runs its whole step sequence against every target in the view bundle, in order:

```text
for target in view_bundle.targets:        # views, then files
    activate(target)
    for step in function_bundle.steps:
        apply(step, target)
        wait_for_change()                  # (views only; see Function Bundles doc)
```

The waiter between steps (described in the Function Bundles doc) applies to view targets but is skipped for file targets — the headless file path runs each step synchronously on the transient document, so there's no asynchronous completion to wait for.

A function bundle dropped from the **Function Bundle Chip** carries its full step payload inline (the chip was designed to be a dependency-free drop target); dropping from the **Function Bundles dialog** works the same way. If the function bundle is empty, nothing happens.

## 7. The view-bundle chip

**Compress to Chip** spawns an orange widget — the **view-bundle chip** — on the shortcut canvas. The chip is bound to the bundle's UUID (not its position), so it survives bundle reordering, renaming, duplication, and `.sass` import.

Chip behaviours:

- **Drop a view tab on the chip** → add that view to this bundle.
- **Drop files or folders from the OS** on the chip → add them to the bundle (directories walked recursively).
- **Drop a shortcut tile** on the chip → apply it to every target in the bundle (same semantics as dropping into the dialog).
- **Drop a Function Bundle** on the chip → apply its whole step sequence to every target.
- **Ctrl+drag a view's ⧉ tab** onto the chip (or the dialog) → copy that view's astrometric solution (WCS/SIP) to every open view in the bundle, exactly as Ctrl+dropping it on each view would. The source view is skipped if it is in the bundle. Files in the bundle are left unchanged, since copying to them would rewrite them on disk; open them as views first if they need the solution.
- **Ctrl+drag** the chip → starts an external drag with a `bundle` payload (`{"command_id": "bundle", "steps": […], "bundle_uuid": "…"}`). It doesn't run anything when dropped on an image. Drop it on a Function Icon Table category to add the bundle there, or on the empty workspace to put the chip there.
- **Left-drag** → move the chip within the canvas; position is clamped and saved on release.
- **Double-click** → reopen the dialog and focus this bundle.
- **Right-click → Move to Icon Table** — puts the bundle in the **Chips** category of the Function Icon Table and removes the chip from the canvas. The table item works like the chip: click it to open the bundle; drop a shortcut tile or a Function Bundle on it to run it on every target; drop view tabs, files or folders on it to add them; drag it onto the empty workspace to put the chip back. You can also Ctrl+drag the chip onto any Icon Table category. The item follows the bundle by UUID, so renaming the bundle renames the item.
- **Right-click → Delete Chip** — removes the chip (the bundle stays).
- **Delete** / **Backspace** while focused — same as Delete Chip.

The badge shows the total target count (views + files combined) and recolours by composition: brown-orange when the bundle has open views, dark amber when it has only files, grey when empty. The title tracks the bundle's name live.

Multiple chips can live on the canvas at once (one per bundle). On first spawn, chips land near the upper-centre of the canvas, offset slightly per chip, so function-bundle chips (which land upper-right) don't collide.

## 8. Technical details

*Internal mechanisms numbered continuing from the usage sections.*

### 9. Headless file execution

The file-path target is the technically interesting part. Rather than opening each file in the MDI (which would create a visible window, a DocManager entry, and a `documentAdded` signal cascade), SASpro runs each file through a shim chain that **reuses the normal command dispatcher** on a transient document.

For each file target, the chain is:

```text
1. load_image(path)              # legacy I/O, returns (img, header, bit_depth, is_mono)
2. ImageDocument(img, meta)      # transient — NOT registered with DocManager
3. view  = _HeadlessView(doc, mw)         # has .document and .apply_command()
4. sw    = _FakeSubWindow(view)           # has .widget() returning the view
5. for step in steps:
       mw._handle_command_drop(step, target_sw=sw)
6. save_image(doc.image, target, …)    # the original, or a copy in the chosen folder (§10)
```

The two shim classes are small by design:

- `_HeadlessView` — wraps the transient `ImageDocument`. Exposes `.document` (so command handlers that read `sw.widget().document` work) and a best-effort `.apply_command(cid, preset)` fallback that calls the main-window's `apply_command_to_view` hook if the normal dispatch path isn't taken for some reason.
- `_FakeSubWindow` — wraps a `_HeadlessView` and exposes `.widget()` and `.windowTitle()`. Any command handler that calls `sw.widget().document` gets the transient doc; any that calls `sw.windowTitle()` gets the document's display name.

This design means nearly every SASpro command works headlessly out of the box, because they already go through the `target_sw` interface. The transient document is never added to the DocManager, so no signals fire, no UI updates, and the garbage collector can reclaim it once the save completes.

### 10. Save-back behaviour

After all steps have run against the transient document, the result is saved back to disk via the legacy `save_image` writer, which mirrors DocManager's parameter mapping:

```text
save_image(
    img_array       = doc.image,
    filename        = target_path,
    original_format = ext,                           # inferred from target_path
    bit_depth       = doc.metadata["bit_depth"],
    original_header = doc.metadata["original_header"],
    is_mono         = doc.metadata["is_mono"],
    image_meta      = doc.metadata.get("image_meta"),
    file_meta       = doc.metadata.get("file_meta"),
)
```

When the bundle holds files, SASpro asks where the results go before anything runs:

- **Save Copies to a Folder…** (recommended) — pick a folder; each result is saved there under its own file name and the originals stay as they are. A name that is already taken in that folder (or used by another file of the same run) gets `_1`, `_2`, … added. The summary says which folder the copies are in.
- **Overwrite the Originals** — each result is saved over its file. There is no undo.

Cancel (or cancelling the folder picker) stops before any view or file is processed.

Format is inferred from the target path's extension. JPEG is normalised to `jpg`. Original header, bit depth, and mono flag flow through from the loaded document's metadata so round-tripping preserves what matters.

### 11. Doc resolution for views

Views are identified by `id()`, which is specific to a particular `ImageDocument` instance. Resolving a stored `doc_ptr` back to the live doc and its subwindow goes through two layers:

- **Preferred**: `DocManager.resolve_doc_from_drag(doc_ptr=…)`. The DocManager knows about proxies (undo-safe clones) and ROI documents (crops of a parent).
- **Fallback**: scan every subwindow in the MDI, comparing `id(sw.widget().document)` against the stored pointer, and also comparing the pointer against any `_doc` / `_document` / `_base` underlying attribute the doc might expose.

**Identity check.** Python can hand a closed document's `id()` to a document created later, so a pointer alone could pull a newly opened image into a bundle it was never added to. When a view is added, the bundle also records the UID of the document behind it (the view's base document, which stays the same whichever preview tab is active) in `doc_uids`. A pointer then counts only while that same document is behind it. UIDs are unique per document instance, so a closed and reopened file is a new document: drag its tab in again. Bundles saved by older versions have no `doc_uids` and resolve by pointer alone. The Export, Plate Solver and Function Bundle "Apply to View Bundle…" pickers use the same check (`view_bundle.resolve_bundle_member`).

If the view can't be resolved, it is marked `(unresolved)` in the targets list and skipped at apply time (not an error, just not applied).

### 12. Payload unwrap

Some older code paths and some third-party scripts wrap command payloads a layer too deep, like:

```text
{ "command_id": { "command_id": "stretch_statistical", "preset": … }, "preset": … }
```

The `_unwrap_cmd_payload` helper detects this shape (outer `command_id` is itself a dict containing `command_id`) and returns the inner dict. All drop handlers run their incoming payload through unwrap first, so wrapped payloads apply correctly without changes elsewhere.

### 13. Chip persistence

Chip positions are stored in QSettings under `viewbundles/chips_v1` as a JSON array of `{ "uuid": …, "x": …, "y": … }` records. Each record is keyed by the bundle UUID (not its index), so chips survive bundle reordering and renaming.

Writes happen on every drag release, bundle delete, and compress-to-chip call. Restore runs at dialog construction time: for each saved record, the matching bundle is looked up by UUID; if it still exists, a chip is spawned on the shortcut canvas with the saved position. Missing bundles (deleted outside the UI, or imported-away) are silently skipped.

Startup chip restore is driven by `restore_view_bundle_chips(parent)`, which constructs the dialog singleton with `auto_spawn_only=True` — the dialog stays hidden, but its chips land on the canvas.

### 14. UUID bundle identity

Each bundle gets a `uuid.uuid4()` on creation. The UUID is what makes chips independent of bundle ordering and renaming: when a chip looks up its bundle, it does so by UUID, not by index. Duplicating a bundle generates a fresh UUID (so the duplicate gets its own chip if compressed); importing bundles from a `.sass` file preserves the saved UUIDs unless they collide with existing ones (in which case the imported bundle keeps its data but may conflict — current import does not resolve collisions, which is a known edge case for cross-user bundle sharing).

The older `viewbundles/v2` and `viewbundles/v1` schemas didn't carry UUIDs; the loader back-fills a fresh UUID per bundle on first read, which is why upgrading SASpro doesn't lose existing bundles but may re-anchor any pre-existing chip layout.

## Credits

> **View Bundles** is a workflow tool for SetiAstro Suite Pro by **Franklin Marek**. It builds on standard SASpro machinery: the shortcut MIME protocol (`MIME_CMD`), the view-state tab-drag protocol (`MIME_VIEWSTATE`), the main-window drop dispatcher (`_handle_command_drop`), DocManager's `resolve_doc_from_drag`, the legacy image I/O (`load_image` / `save_image`), and the shortcut-canvas chip layer. The headless file-execution shim is new work for this tool; there are no external algorithmic references — this tool orchestrates SASpro's existing commands rather than introducing new image-processing primitives. Qt and PyQt6 provide the UI framework, drag-and-drop infrastructure, and QSettings persistence.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
