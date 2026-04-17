# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**N5OS Ode** — a "cognitive operating system" for the Zo Computer AI platform. It installs specialist AI personas, behavioral rules, and structured workflows into a Zo workspace. There is no traditional build system or test suite — this is a prompt + Python scripting framework for Zo.

## Key Commands

### System Scripts (`N5/scripts/`)

```bash
# Load task-specific context
python3 N5/scripts/n5_load_context.py <context>
# Contexts: build, strategy, research, writer, safety, scheduler, system

# Journal
python3 N5/scripts/journal.py start

# Directory protection
python3 N5/scripts/n5_protect.py protect <path> --reason "description"
python3 N5/scripts/n5_protect.py check <path>
python3 N5/scripts/n5_protect.py list

# Initialize a build workspace
python3 N5/scripts/init_build.py <slug> --title "Build Title"

# Safety check
python3 N5/scripts/n5_safety.py check delete <path>
```

### Meeting Ingestion Skill (`Skills/meeting-ingestion/`)

```bash
python3 Skills/meeting-ingestion/scripts/meeting_cli.py status
python3 Skills/meeting-ingestion/scripts/meeting_cli.py pull --dry-run
python3 Skills/meeting-ingestion/scripts/meeting_cli.py pull --batch-size 5
python3 Skills/meeting-ingestion/scripts/meeting_cli.py process
python3 Skills/meeting-ingestion/scripts/meeting_cli.py process /path/to/meeting --blocks B01,B05,B08
python3 Skills/meeting-ingestion/scripts/meeting_cli.py archive --execute
```

### Pulse Build Orchestration (`Skills/pulse/`)

```bash
python3 Skills/pulse/scripts/pulse.py start <slug>
python3 Skills/pulse/scripts/pulse.py status <slug>
python3 Skills/pulse/scripts/pulse.py tick <slug>
python3 Skills/pulse/scripts/pulse.py stop <slug>
python3 Skills/pulse/scripts/pulse.py resume <slug>
python3 Skills/pulse/scripts/pulse.py finalize <slug>
```

## Architecture

### Layered Structure

```
Prompts/ (*.prompt.md)        ← invokable via @Name in Zo conversations
    ↓ calls
N5/scripts/ (Python CLIs)     ← mechanics: state, protection, registry, context loading
    ↓ reads/writes
N5/prefs/ & N5/config/        ← configuration: context_manifest.yaml, prefs.md, drive_locations.yaml
    ↓ governs
Knowledge/ Records/ Personal/ ← persistent data: articles, journal entries, meetings
```

**Personas and Rules** live in Zo Settings (not in files) and are installed by `BOOTLOADER.prompt.md`. The Python scripts are the "mechanics" layer; the AI is the "judgment" layer.

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `N5/` | System core — scripts, config, prefs, schemas, build workspaces |
| `N5/prefs/` | User preferences (`prefs.md`), context manifest, system/operations/communication policy files |
| `N5/scripts/` | Python utilities backing all system features |
| `N5/builds/<slug>/` | Per-build workspaces created by `init_build.py` |
| `Prompts/` | Reusable `.prompt.md` workflows (Journal, Blocks, Build Capability, Close) |
| `Skills/` | Packaged multi-script workflow systems (meeting-ingestion, pulse) |
| `Knowledge/` | Long-term reference; `content-library/` for ingested articles |
| `Records/` | Date-organized records (journals, meeting notes) |
| `Personal/Meetings/` | Meeting transcript inbox and weekly archive folders |

### Context Loading System

`N5/prefs/context_manifest.yaml` defines which files load per context group (build, strategy, research, writer, safety, system). The `n5_load_context.py` script injects this context into the conversation.

### Safety System

- `.n5protected` marker files in directories prevent accidental bulk operations
- `N5/config/safety_exceptions.json` and `confidence_thresholds.json` tune auto-routing behavior
- `POLICY.md` files inside folders override global safety rules (folder policy wins over global prefs)
- Protected paths that should never be auto-routed: `N5/`, `Knowledge/`, `Lists/`, dotfiles, `.db`/`.env`/`.secret` files

### Build System (Pulse)

Builds live in `N5/builds/<slug>/`. The Pulse skill orchestrates parallel "Drops" (workers spawned via Zo API). Build state is stored in `meta.json`; human-readable progress in `STATUS.md`. Deposits (worker completion reports) land in `deposits/`; artifacts in `artifacts/`.

### Meeting Ingestion Pipeline

Transcripts: Google Drive → `Personal/Meetings/Inbox/` → classified → intelligence blocks generated (B01–B48) → archived to `Personal/Meetings/Week-of-YYYY-MM-DD/`. Meeting state tracked in a SQLite registry via `N5/scripts/meeting_registry.py`. Configuration (Drive folder IDs) in `N5/config/drive_locations.yaml`.

## File Conventions

- All markdown files should have YAML frontmatter (`created`, `last_edited`, `version`, `provenance`)
- Prompts use `.prompt.md` extension and are invoked with `@Name` in Zo
- Session state files are named `SESSION_STATE.md` (conversation-root level)
- Date-prefixed files: `YYYY-MM-DD-description.md`
- Config prefers YAML over JSON

## User Preferences (`N5/prefs/prefs.md`)

- **User**: Jay (jayjordz), startup founder, NYC, America/New_York
- **Style**: Concise and direct, proactive suggestions, somewhat technical
- **Do NOT**: suggest or integrate Notion; do NOT be verbose unless asked
- **Projects default to**: `Records/projects/`
