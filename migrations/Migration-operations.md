# Migration operations

The migration process assumes that we transition from one major version to another, and that we're mostly migrating pamet's internal files configs/backups/etc and the canvas page files. All other files (including media) should be ignored. Failed canvas file migrations should be reported but the migration should not interrupt. Only if all migrations fail - should we raise some critical error and abort. The source files (before migration) are moved to a backup folder to avoid data loss.

Special operations upon migration may include:
* Model corruption fixes (duplicate ids, bad note/arrow properties (because of bugs))
* Hyperlink fixes (page link fixes upon id schema changes)

## Project load sequence

```mermaid
graph LR
    A["desktop_app/main"] --> B["PFM.load()"]
    B --> C["MigrationManager<br/>.do_all_migrations()"]
    C --> D["_load_all_entities()<br/>read .canvas files"]
    D --> E["FileStorageAdapter<br/>.rebuild_index()"]
    E --> F["FSSyncService<br/>.start_watching()"]
```

## Automatic migration (V4→V5)

Only V4→V5 runs automatically because `.pam4.json` files are unambiguous. Runs inside `migrate_v4_to_v5(repo_path)`, called by the MigrationManager:

```mermaid
graph TD
    A["Scan for .pam4.json files"] --> B["Convert each to V5 format<br/>+ resolve images → ImageItem"]
    B --> C["Write &lt;page_id&gt;.canvas"]
    A --> D["migrate_repo_properties_file()<br/>settings.json → properties.json<br/>home_page → default_page_id"]
    C --> E["migrate_legacy_project_config()<br/>fold project.pamet.json<br/>into page payloads"]
    B -.-> F["backup → __migration_backup_v4_to_v5__/"]
```

1. **Page conversion**: Each `.pam4.json` is converted to `<page_id>.canvas` with schema version 5. Image notes are resolved in the same pass — local files are copied to `<repo>/images/`, `ImageItem` entities are created in the page payload, and notes get `content.image: { id, path, width, height }` instead of `content.image`.
2. **Repo properties migration**: `.pamet/settings.json` → `.pamet/properties.json`, key rename `home_page` → `default_page_id`
3. **Legacy project config**: `project.pamet.json` (if present) has its `image_items` folded into the owning pages' `file_items` arrays, then the config file is deleted

Details: [v4-to-v5.md](v4-to-v5.md)

## Manual (mega-legacy) migrations

V2→V3 and V3→V4 must be invoked manually due to ambiguous file extensions (`.misl`, `.json`):

```mermaid
graph LR
    subgraph "V2 → V3"
        A1[".misl<br/>(INI format)"] -->|migrate_v2_to_v3| A2[".json"]
        A2 -.-> A3["backup → __migration_backup_v2_to_v3__/"]
    end

    subgraph "V3 → V4"
        B1[".json"] -->|migrate_v3_to_v4| B2[".pam4.json"]
        B2 --> B3["fix internal page links"]
        B2 -.-> B4["backup → __migration_backup_v3_to_v4__/"]
    end
```

- **V2→V3** (`v2_to_v3.py`): Parses INI-like `.misl` files into `.json`. Handles duplicate IDs, property renames, arrow extraction. Details: [v2-to-v3.md](v2-to-v3.md)
- **V3→V4** (`v3_to_v4.py`): Introduces page IDs, composite element IDs, coord scaling (×20), note type specialization from text prefixes, arrow geometry inference, post-migration internal link fixing. Details: [v3-to-v4.md](v3-to-v4.md)

## Version format summary

| Version | Extension | ID Format | Colors | Note Types | File Naming |
|---|---|---|---|---|---|
| V2 | `.misl` | Integer per page | `"r;g;b;a"` string | Text prefix | `<page_name>.misl` |
| V3 | `.json` | Integer per page | `[r,g,b,a]` array | Text prefix | `<page_name>.json` |
| V4 | `.pam4.json` | `[page_id, own_id]` | `[r,g,b,a]` normalized floats | `TextNote`, `ImageNote`, `ScriptNote`, `CardNote` | `<slug>-<page_id>.pam4.json` |
| V5 | `.canvas` | `"pageId-ownId"` string | Named color roles | `CardNote` (unified) | `<page_id>.canvas` |
