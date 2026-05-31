# Desktop Storage Architecture — How it all fits together

The desktop app is a Python backend serving a TypeScript web-app. Storage spans both sides: the **Python server** owns the filesystem (`.canvas` files, media blobs), while the **TS web-app** owns the in-browser VCS and runtime entity state. A REST API bridges them.

```mermaid
flowchart TD
    FDS["CurrentProjectStore"]
    SS["StorageService"]
    PSM["ProjectStorageManager"]

    FDS -->|"commit(delta)"| SS --> PSM

    PSM --> REPO["Repository<br>(VCS + HashTree)"]
    PSM --> CACHE["Cache API<br>(media blobs)"]
    REPO --> IDB["IndexedDB<br>(commits, branches)"]

    PSM -->|HTTP| REST["REST API (FastAPI)"]

    REST --> DSS["DesktopStorageService"]
    DSS --> PFM["ProjectFolderManager"]
    PFM --> FSS["FileSystemSyncService"]
    PFM --> DISK[(".canvas + media<br>on disk")]
    FSS -->|watches| DISK
```

The TS side (everything above the HTTP line) handles VCS commits, hash-tree integrity, IndexedDB persistence, offline cache, and multi-device sync. This document focuses on everything **below** the HTTP line — the Python desktop server that owns the filesystem.

---

## DesktopStorageService

Thread-safe top-level service. Maps project IDs → `ProjectFolderManager` instances. The REST layer calls into it.

```
DesktopStorageService
  ├── load_project(id, repo_root)   → creates PFM, runs migrations, loads entities
  ├── unload_project(id)            → stops watcher, clears store
  └── project_folder_manager(id)    → returns the active PFM (or raises)
```

`load_project` is idempotent — calling it twice for the same project is a no-op. If no `.pamet/repo-settings.json` exists yet, it is created automatically with the folder name as the project title.

---

## ProjectFolderManager (PFM)

Per-project runtime. Owns an in-memory entity store (`PametInMemoryStore`) and all filesystem I/O.

### Load sequence

```mermaid
flowchart TD
    LOAD["pfm.load()"]
    LOAD --> MIG["MigrationManager<br>do_all_migrations()"]
    MIG --> READ["_load_all_entities()<br>walk repo, parse .canvas → store"]
    READ --> WATCH["fs_sync_service.start_watching()"]
```

1. **Migrations** — `MigrationManager` upgrades legacy `.canvas` files (V4 → V5 type unification, color roles, arrow restructuring, etc.). Originals are backed up in `__special_folders__`.
2. **Entity loading** — `_load_all_entities()` walks the repo (skipping `.pamet` and migration backup dirs), parses every `.canvas` file via `read_canvas_file()`, and inserts all entities (pages, notes, arrows) into the `PametInMemoryStore`.
3. **Watcher start** — `FileSystemSyncService` begins monitoring all directories under the repo root.

### Canvas file format

Each page is a single JSON `.canvas` file named `{page_id}.canvas`:

```json
{
    "id": "abc123",
    "type_name": "Page",
    "name": "My Page",
    "notes": [ { "id": "...", "type_name": "CardNote", ... } ],
    "arrows": [ { "id": "...", "type_name": "Arrow", ... } ]
}
```

`read_canvas_file()` (in `pamet.storage.canvas_file`) pops `notes` and `arrows` from the page dict and flattens everything into a `{entity_id → Entity}` map. It checks file size against `MAX_CANVAS_FILE_BYTES` and raises `CanvasParseError` on malformed JSON. The reverse — `_write_page_to_disk()` — reassembles a page + all children from the store and writes the JSON file under `write_lock`.

### Applying deltas from the web-app

When the web-app sends a delta (via `POST /changes`):

```mermaid
flowchart TD
    DELTA["delta_data (dict)"]
    DELTA --> PARSE["Delta.from_data()"]
    PARSE --> APPLY["store.apply_delta()"]
    APPLY --> RESOLVE["resolve affected page IDs"]
    RESOLVE --> WRITE["_write_page_to_disk()<br>for each affected page"]
    RESOLVE --> DEL["delete_page_canvas_file()<br>for deleted pages"]
    WRITE --> LOCK["write_lock held → watcher ignores"]
    DEL --> LOCK
```

`apply_delta()` determines affected page IDs by inspecting each change's `type_name` and `parent_id`. Pages are written; deleted pages have their `.canvas` files removed. The `write_lock` prevents the FileSystemSyncService from treating these writes as external edits.

### Media blob I/O

Media files (images, etc.) are stored at project-relative paths. The PFM validates paths are relative without `..` traversal. Content integrity is checked by SHA-256 hash (truncated to `CONTENT_HASH_HEX_LEN` chars).

---

## FileSystemSyncService

Watches the project folder for external edits (text editors, `git pull`, etc.). Purely reactive — all file I/O goes through the PFM; this service only detects and diffs changes.

### Event flow

```mermaid
flowchart TD
    FS["Filesystem event<br>(QFileSystemWatcher)"] --> ACC["Accumulate path<br>in pending sets"]
    ACC --> TIMER["Debounce timer<br>(100ms)"]
    TIMER --> PROC["_process_debounced_events()"]
    PROC --> LOCK{"write_lock<br>held?"}
    LOCK -->|Yes| DROP["Clear pending sets<br>(self-triggered)"]
    LOCK -->|No| DIR{"Directory<br>changed?"}
    DIR -->|Yes| SCAN["_scan_for_new_and_deleted_pages()<br>full tree scan vs store"]
    PROC --> FILE{"File<br>changed?"}
    FILE -->|Yes| DIFF["_diff_canvas_file()<br>delta arithmetic vs store"]
    SCAN --> DELTA["_pending_delta"]
    DIFF --> DELTA
    DELTA --> SIGNAL["_pending_delta_event.set()<br>→ polled by web-app"]
```

### Diff & sync details

**`_diff_canvas_file(path)`** — delta arithmetic between disk and store:

| Step | Operation |
|------|-----------|
| 1 | `disk_snapshot` = CREATE delta from parsed `.canvas` file |
| 2 | `store_snapshot` = CREATE delta from store entities for the same page |
| 3 | `diff` = `store_snapshot.reversed()` merged with `disk_snapshot` |
| 4 | Apply `diff` → update store + accumulate in `_pending_delta` |

**`_scan_for_new_and_deleted_pages()`** — compares `.canvas` files on disk vs Page entities in the store:
- **New** (on disk, not in store) → `_diff_canvas_file()`
- **Deleted** (in store, not on disk) → remove from store, add to `_pending_delta`

**`get_pending_delta(timeout_ms)`** — long-polls on `threading.Event`, returns accumulated delta as dict.

---

## REST API

The bridge between the TS web-app and the Python filesystem. Two routers: `desktop_router` (project lifecycle + entities) and `media_router` (blob I/O). All endpoints require Bearer token auth.

### Project lifecycle

```mermaid
sequenceDiagram
    participant Client as Web App
    participant REST as FastAPI
    participant DSS as DesktopStorageService
    participant PFM as ProjectFolderManager
    participant FSS as FileSystemSyncService
    participant Disk as Filesystem

    Client->>REST: PUT /projects/{id}/bridge {uri}
    REST->>DSS: load_project(id, repo_root)
    DSS->>PFM: PFM(id, root).load()
    PFM->>Disk: migrate + read all .canvas files
    PFM->>FSS: start_watching()

    Client->>REST: DELETE /projects/{id}/bridge
    REST->>DSS: unload_project(id)
    DSS->>PFM: unload() → stop watcher, clear store
```

### Applying edits (web-app → disk)

```mermaid
sequenceDiagram
    participant Client as Web App
    participant REST as FastAPI
    participant PFM as ProjectFolderManager
    participant Disk as Filesystem

    Client->>REST: POST /projects/{id}/changes {delta}
    REST->>PFM: apply_delta(delta)
    PFM->>PFM: store.apply_delta()
    PFM->>Disk: write .canvas (under write_lock)
```

### External edits (disk → web-app)

```mermaid
sequenceDiagram
    participant Client as Web App
    participant REST as FastAPI
    participant PFM as ProjectFolderManager
    participant FSS as FileSystemSyncService
    participant Disk as Filesystem

    Disk->>FSS: QFileSystemWatcher fires
    FSS->>FSS: debounce → diff → _pending_delta

    Client->>REST: GET /changes/pending?timeout_ms=30000
    REST->>PFM: get_pending_delta(30000)
    PFM->>FSS: get_pending_delta(30000)
    FSS-->>REST: delta (or null on timeout)
    REST-->>Client: {pendingDelta: ...}
```

### Endpoint reference

| Endpoint | Verb | What it does |
|---|---|---|
| `/desktop/projects/{id}/bridge` | PUT | Load project — parse URI, create PFM, run migrations, load entities, start watcher |
| `/desktop/projects/{id}/bridge` | DELETE | Unload project — stop watcher, clear store |
| `/desktop/projects/{id}/entities` | GET | Return all entities from the PFM store as dicts |
| `/desktop/projects/{id}/changes` | POST | Apply a delta to the store + write affected `.canvas` files. Returns 422 if the project exceeds the walk budget (`ProjectTooLargeError`). |
| `/desktop/projects/{id}/changes/pending` | GET | Long-poll for filesystem-detected deltas |
| `/desktop/projects/{id}/properties` | GET/PUT | Read/write project metadata (title, description, default page) |
| `/desktop/settings/user` | GET/PUT | User-level settings |
| `/media/item/{id}/{hash}` | POST | Upload media blob (with path validation + hash) |
| `/media/item/{id}/{hash}` | GET | Download media blob (hash-verified) |
| `/media/item/{id}/{hash}` | DELETE | Remove media blob |

The `write_lock` is the key mechanism preventing feedback loops — when the PFM writes a `.canvas` file, the watcher fires but sees the lock held and drops the event.
