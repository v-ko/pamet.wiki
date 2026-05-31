# Overview
Pamet is very much designed with local storage in mind. And similarly to VSCode it assumes a folder corresponds to a project. The app mostly deals with canvas-like pages. Each one is stored as a file (for the desktop app). Markdown files will also be native citizens (still not implemented), as well as media files.

## Special folders
The storage conventions are inspired by VSCode to some extent
* App hidden folder (`.pamet`) - for workspace settings, backups, and other
* Auto-generated migration artifact folders - when updating the app, on major versions the serialization schema can change which requires migration of the canvas files and possibly other changes in the project. In case of failure - backups are saved in `__special_folders__`.

## Legacy storage conventions and serialization
From the beginning the storage has been file-storage centric, where each page is serialized as a single file.

The migration typically deals with pamet-managed files/folders and regular ones (media files, scripts, etc.).
