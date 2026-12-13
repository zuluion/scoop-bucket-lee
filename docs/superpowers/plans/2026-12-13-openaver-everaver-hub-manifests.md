# OpenAver / EverAver HUB Manifests Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add two Scoop manifests to `bucket/` so OpenAver and EverAver HUB can be installed and updated as backup alternatives to JavSP.

**Architecture:** One self-contained JSON manifest per app. Both follow the bucket's existing pattern (versioned zip + `architecture.64bit` + `checkver`/`autoupdate`), differing only in version source, extraction layout and persisted data directory.

**Tech Stack:** Scoop manifest JSON, PowerShell validation via the repo's `Bucket.Tests.ps1` and `python -m json.tool`.

**Spec:** `docs/superpowers/specs/2026-12-13-openaver-everaver-hub-manifests-design.md`

## Global Constraints

- Do not modify any existing manifest or `bucket/javsp.json`.
- Do not commit; the user commits explicitly.
- All manifest string values (description, names) in English; no invented license for EverAver HUB.
- Verified hashes: OpenAver `112382a9e3c65c4d645192e7c4c8f16ed2e316b1a693890d10f3dc799aa2efe9`; EverAver HUB `07fa1a2fd246f9b262c51fbbdd32ac0f5cdcc4c8b3aa408897bf5db03a7b658c`.
- Verified data directories: OpenAver `app\output`; EverAver HUB `data` (resolved from exe directory, not cwd).

## Review Focus

- OpenAver `extract_dir` must be `OpenAver`, otherwise `bin`/`persist` paths are wrong.
- EverAver HUB `autoupdate` URL must keep the version inside the filename (`EverAverHUB-$version-win64.zip`); a `latest` filename would defeat version pinning.
- `persist` paths must stay outside the versioned app dir so `scoop update` cannot delete user libraries.
- Both `bin` entries launch a GUI/browser app; the shim must resolve relative paths from the install dir, not the caller's cwd.
- `checkver` must return a bare version (no `v` prefix) for GitHub and the exact four-part version for EverAver HUB.

---

### Task 1: OpenAver manifest

**Files:**
- Create: `bucket/openaver.json`

**Interfaces:**
- Consumes: nothing.
- Produces: Scoop app name `openaver`; command `openaver` (shim to `OpenAver.bat`); shortcut `OpenAver`.

- [ ] **Step 1: Write `bucket/openaver.json`**

```json
{
    "version": "0.19.16",
    "description": "Free open-source JAV metadata scraper that generates NFO and cover art for Jellyfin, Emby and Kodi",
    "homepage": "https://github.com/slive777/OpenAver",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/slive777/OpenAver/releases/download/v0.19.16/OpenAver-v0.19.16-Windows-x64.zip",
            "hash": "112382a9e3c65c4d645192e7c4c8f16ed2e316b1a693890d10f3dc799aa2efe9"
        }
    },
    "extract_dir": "OpenAver",
    "bin": "OpenAver.bat",
    "shortcuts": [
        [
            "OpenAver.bat",
            "OpenAver"
        ]
    ],
    "persist": "app\\output",
    "notes": "Requires Microsoft Edge WebView2 Runtime (preinstalled on Windows 11).",
    "checkver": "github",
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/slive777/OpenAver/releases/download/v$version/OpenAver-v$version-Windows-x64.zip"
            }
        }
    }
}
```

- [ ] **Step 2: Validate JSON syntax**

Run: `python -m json.tool bucket/openaver.json > /dev/null`
Expected: exit 0, no output.

- [ ] **Step 3: Verify the pinned URL and hash**

Run: `curl -sL <url> | sha256sum`
Expected: `112382a9e3c65c4d645192e7c4c8f16ed2e316b1a693890d10f3dc799aa2efe9`.

- [ ] **Step 4: Validate against the repo's bucket test**

Run: `pwsh -NoProfile -File Bucket.Tests.ps1` (or `powershell -NoProfile -File Bucket.Tests.ps1`)
Expected: no failure for `openaver`.

### Task 2: EverAver HUB manifest

**Files:**
- Create: `bucket/everaver-hub.json`

**Interfaces:**
- Consumes: nothing.
- Produces: Scoop app name `everaver-hub`; command `EverAverHUB`; shortcut `EverAver HUB`.

- [ ] **Step 1: Write `bucket/everaver-hub.json`**

```json
{
    "version": "1.0.48.1",
    "description": "Private media library manager that indexes local, WebDAV and online videos into a metadata cover wall",
    "homepage": "https://everaver.app/",
    "architecture": {
        "64bit": {
            "url": "https://everaver.app/download/EverAverHUB-1.0.48.1-win64.zip",
            "hash": "07fa1a2fd246f9b262c51fbbdd32ac0f5cdcc4c8b3aa408897bf5db03a7b658c"
        }
    },
    "bin": "EverAverHUB.exe",
    "shortcuts": [
        [
            "EverAverHUB.exe",
            "EverAver HUB"
        ]
    ],
    "persist": "data",
    "checkver": {
        "url": "https://everaver.app/version.json",
        "jsonpath": "$.version"
    },
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://everaver.app/download/EverAverHUB-$version-win64.zip"
            }
        }
    }
}
```

- [ ] **Step 2: Validate JSON syntax**

Run: `python -m json.tool bucket/everaver-hub.json > /dev/null`
Expected: exit 0, no output.

- [ ] **Step 3: Verify version source matches the pinned version**

Run: `curl -s https://everaver.app/version.json | python -c "import sys,json;print(json.load(sys.stdin)['version'])"`
Expected: `1.0.48.1`.

- [ ] **Step 4: Verify the pinned URL and hash**

Run: `curl -sL <url> | sha256sum`
Expected: `07fa1a2fd246f9b262c51fbbdd32ac0f5cdcc4c8b3aa408897bf5db03a7b658c`.

- [ ] **Step 5: Validate against the repo's bucket test**

Run: `pwsh -NoProfile -File Bucket.Tests.ps1` (or `powershell -NoProfile -File Bucket.Tests.ps1`)
Expected: no failure for `everaver-hub`.

## Self-Review

- Spec coverage: every table row in the spec maps to a manifest field above; the non-goals require no task.
- Step scan: each step has one checkable action; no TBD.
- Type consistency: app names, bin names and persist paths agree across tasks.
- Review Focus: each line is pinned by a validation step or verified during design recon.
- Proportion: plan is shorter than the spec; no code bodies beyond the two artifacts.
