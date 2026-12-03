<div align="center">

<img src="assets/forma-logo.png" alt="FORMA logo" width="180">

# FORMA
### Train. Track. Progress.

A personal, account-free fitness tracker built around local workspaces, workout planning, exercise discovery, and training data ownership.

[Features](#features) · [Architecture](#architecture--storage) · [Backups](#backups--recovery) · [Development](#development-testing--deployment)

</div>

---

## About

FORMA is a static, installable fitness application designed to bring workout planning and training tracking into one focused experience.

It uses independent local workspaces and does not require an account or backend for workout tracking. Your training data is stored locally, with backup and recovery tools to help you manage it.

## Features

### Workout planning and tracking

- Built-in workout programs.
- Custom workout program creation.
- Exercise selection while building custom programs.
- Search exercises by the muscle groups they target.
- Coach Library with exercises organized by targeted muscle groups.
- Workout session tracking and training history.
- Workout-in-progress confirmation before switching workspaces.

### Workspaces

- Multiple independent workspaces on one installation.
- Workspace name, avatar, and colour customization.
- Quick workspace switching.
- Rename and edit existing workspaces.
- Export or delete individual workspaces, with an export-first option.
- Workout counts for each workspace.
- First-launch onboarding.
- Automatic restoration of the last active workspace.
- Migration of existing single-user installations into a workspace named **My Training**, while preserving the original data.

### Appearance

- Dedicated **FORMA** theme based on the application's logo palette.
- Workspace-level colour and avatar personalization.
- Consistent visual styling throughout the application.

### Backups and recovery

- Versioned JSON backups for one workspace or all workspaces.
- Import validation for structure, version, and data.
- ID-conflict handling during import.
- Support for older FORMA backups.
- Automatic safety snapshots before every restore.
- Retention of the last three snapshots per workspace.
- Restore-point management.
- Automatic rollback if a restore fails.

### Progressive Web App

- Installable PWA.
- Offline application shell.
- Static hosting support.
- No account or backend required for workout tracking.

## Architecture & storage

`index.html` contains the application. The first `<script>` implements the **workspace layer**. It wraps `localStorage` so the existing synchronous workout engine transparently reads and writes keys namespaced by workspace:

```text
forma.workspace.data.<workspaceId>.<key>
```

The workspace registry and active-workspace pointer use these keys:

| Purpose | Storage key |
|---|---|
| Workspace registry | `forma.workspaces.v1` |
| Active workspace | `forma.workspace.active` |
| Workspace data | `forma.workspace.data.<workspaceId>.<key>` |
| Safety snapshots | `forma.workspace.snap.<id>.<timestamp>` |

Workspace isolation is enforced in the storage layer, not only in the interface.

Workspace changes are mirrored, using debounced updates, to IndexedDB (`forma-local-v1`). If `localStorage` is cleared but IndexedDB survives, workspaces can be restored on the next launch.

**Current storage limitation:** `localStorage` remains the primary store because the workout engine is synchronous. IndexedDB is a recovery mirror, not the primary database. Moving to IndexedDB-primary storage would require making the engine asynchronous.

## Backups & recovery

### Workspace backup

Filename pattern:

```text
forma-<name>-<date>.json
```

Format: `forma.workspace`  
Version: `2`

A workspace backup includes its ID, name, avatar, colour, export date, and workspace data.

### Full backup

Format: `forma.all`

A full backup contains every workspace and the active workspace ID.

Export uses the Web Share API with file sharing where supported, and falls back to a download. Import uses a standard file picker.

**Privacy note:** Workspaces are local profiles; they are not encrypted or password-protected. Anyone with access to the device and browser storage may be able to access them.

## Development, testing & deployment

### Run locally

Start a local server from the project directory:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

The service worker requires `localhost` or HTTPS.

### Run tests

```bash
node tests/workspace-tests.js
```

The test suite checks data-layer behaviour in a Node.js VM with a simulated `localStorage`, along with static UI and PWA checks.

**Testing limitation:** These tests do not run a real browser, IndexedDB, a service worker, or a physical device.

### Deploy

Upload the application folder to any static HTTPS host.

When application shell files change, bump the `CACHE` version in `sw.js`. Application updates are designed not to touch user data.

## Project direction

FORMA is being developed as a cohesive personal fitness platform, bringing workout creation, exercise discovery, training history, personalization, and dependable data management together.

---

<div align="center">

**FORMA — Train. Track. Progress.**

</div>
