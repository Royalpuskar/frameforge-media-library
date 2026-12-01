# Frameforge Media Library

An offline-first browser catalog for local video, audio, and image assets. Media is stored in the browser's IndexedDB; files are not uploaded.

## Use

Serve the folder from a local web server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000`. Add one or more media files, search by filename or tags, edit comma-separated tags, preview videos, and download or remove items. Video duration is read from browser metadata.

Export saves catalog metadata and tags, not media bytes. Import restores tags for matching assets already in this browser library (by ID or matching name, size, and media type); it does not copy media files. Re-add original files on a new browser before restoring their tags.

Browser storage quotas vary. Clearing site data deletes the catalog, so keep original media files elsewhere.
