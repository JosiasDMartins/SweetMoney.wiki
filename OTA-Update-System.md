# SweetMoney OTA Update System

## Overview

SweetMoney includes a comprehensive Over-The-Air (OTA) update system that allows automatic detection and installation of updates directly from GitHub, Gitea, or GitLab repositories. The system supports both **local updates** (database migrations and scripts already present in the container) and **remote updates** (downloading new versions from a Git repository).

**Since v1.7.2**: after any update (local, GitHub, or backup restore of an older version), the system locks and the **post-update screen** (`/post-update/`) runs migrations/scripts, applies corrective steps and finalizes the version — see `POST_UPDATE_SCREEN.md`. Update scripts must **not** write `SystemVersion`; the post-update screen is the only writer.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  update_manager.js (UpdateManager class)                                ││
│  │  - Checks for updates on page load                                      ││
│  │  - Displays update modal to admin users                                 ││
│  │  - Handles backup creation before updates                               ││
│  │  - Shows progress and logs during update                                ││
│  │  - Polls /api/health-check/ after update to detect server restart       ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BACKEND                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  views_updater.py                                                     │  │
│  │  - check_for_updates(): Initial check on page load                    │  │
│  │  - manual_check_updates(): Manual check from settings page            │  │
│  │  - apply_local_updates(): Run migrations and update scripts           │  │
│  │  - download_github_update(): Download and install remote updates      │  │
│  │  - skip_updates(): Mark version as skipped                            │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  github_utils.py                                                      │  │
│  │  - get_latest_github_release(): Fetch latest release from Git repo   │  │
│  │  - check_github_update(): Compare versions                            │  │
│  │  - download_and_extract_release(): Download, VERIFY, extract zipball  │  │
│  │    (aborts before copying if the archive does not declare exactly the │  │
│  │    target version or would downgrade the installation)                │  │
│  │  - requires_container_update(): Check if container rebuild needed     │  │
│  │  - _get_auth_headers(): Build authentication headers                  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  docker_utils.py                                                      │  │
│  │  - create_reload_flag(): Signal Daphne to restart                     │  │
│  │  - create_migrate_flag(): Signal to run migrations                    │  │
│  │  - create_requirements_flag(): Signal to install dependencies         │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              DOCKER CONTAINER                                 │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  update_monitor.py (daemon)                                           │  │
│  │  - Monitors /app/flags/ directory for flag files                      │  │
│  │  - Captures ALL pending flags atomically, then executes one cycle:    │  │
│  │    * requirements.flag → pip install                                  │  │
│  │    * migrate.flag → python manage.py migrate                          │  │
│  │    * reload.flag → (signal only)                                      │  │
│  │    * restarts Daphne exactly ONCE at the end when any flag required it│  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  supervisord                                                          │  │
│  │  - Manages Daphne (ASGI server)                                       │  │
│  │  - Manages update_monitor daemon                                      │  │
│  │  - Handles process restarts                                           │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Update Flow

### 1. Local Updates (Database/Scripts Already in Container)

```
User logs in
    │
    ▼
check_for_updates() called
    │
    ▼
Compare DB version vs CODE version (context_processors.VERSION)
    │
    ├── DB version < CODE version
    │       │
    │       ▼
    │   Get available update scripts from /update_scripts/
    │       │
    │       ▼
    │   Server restarts with new files; PostUpdateRequiredMiddleware
    │   detects DB version != code version and locks the system
    │       │
    │       ▼
    │   User is redirected to /post-update/ (post-update screen)
    │       │
    │       ├── Run Django migrations
    │       │
    │       ├── Execute update scripts in version order
    │       │
    │       ├── Run corrective steps (e.g. assign missing emails)
    │       │
    │       └── User clicks OK: SystemVersion updated, system unlocked
    │               │
    │               ▼
    │       update_monitor detects flag
    │               │
    │               ▼
    │       supervisorctl restart daphne
    │               │
    │               ▼
    │       Frontend polls /api/health-check/
    │               │
    │               ▼
    │       Page reloads when server is ready
    │
    └── DB version == CODE version
            │
            ▼
        Check GitHub/Gitea for remote updates
```

### 2. Remote Updates (From Git Repository)

```
No local updates needed
    │
    ▼
check_github_update() called
    │
    ▼
Fetch latest release from Git API
    │
    ▼
Compare current VERSION vs latest release tag
    │
    ├── New version available
    │       │
    │       ▼
    │   Check if version was skipped (SkippedUpdate model)
    │       │
    │       ├── Not skipped
    │       │       │
    │       │       ▼
    │       │   Check if container rebuild required
    │       │       │
    │       │       ├── Container rebuild needed
    │       │       │       │
    │       │       │       ▼
    │       │       │   Show warning with manual instructions
    │       │       │
    │       │       └── OTA update possible
    │       │               │
    │       │               ▼
    │       │           Show modal with release notes
    │       │               │
    │       │               ▼
    │       │           User creates backup
    │       │               │
    │       │               ▼
    │       │           User clicks "Install Update"
    │       │               │
    │       │               ▼
    │       │           download_github_update() endpoint
    │       │               │
    │       │               ├── Download zipball from Git
    │       │               │
    │       │               ├── Extract to temp directory
    │       │               │
    │       │               ├── VERIFY the archive: its declared VERSION
    │       │               │   must match the target release version and
    │       │               │   must not downgrade the running code
    │       │               │   (mismatch → LOUD failure, nothing copied,
    │       │               │   no restart flags - this is what protects
    │       │               │   against releases cut from the wrong ref,
    │       │               │   issue #47 comment 476)
    │       │               │
    │       │               ├── Copy files to /app/
    │       │               │
    │       │               ├── Create migrate.flag
    │       │               │
    │       │               └── Create reload.flag
    │       │                       │
    │       │                       ▼
    │       │               On restart, the post-update screen
    │       │               finalizes SystemVersion (v1.7.2+)
    │       │
    │       └── Version skipped
    │               │
    │               ▼
    │           Don't show update notification
    │
    └── Already on latest version
            │
            ▼
        No action needed
```

---

## Key Files and Functions

### Frontend

#### `finances/static/finances/js/update_manager.js`

| Function | Description |
|----------|-------------|
| `constructor()` | Initialize manager, load i18n config |
| `checkForUpdates()` | Called on page load, checks for updates |
| `manualCheckUpdates()` | Triggered from settings page button |
| `showUpdateModal(data)` | Display update modal with appropriate content |
| `showLocalUpdate(data)` | Configure modal for local updates |
| `showGithubUpdate(data)` | Configure modal for GitHub/Gitea updates |
| `applyLocalUpdates()` | Send request to apply local updates |
| `installGithubUpdate()` | Send request to install remote update |
| `verifyAdminPassword()` | Prompt and verify admin password before updates (v1.7.2+) |
| `promptAdminPassword()` | Show modal dialog for admin password input (v1.7.2+) |
| `createBackup()` | Create database backup before update |
| `skipUpdate()` | Mark version as skipped |
| `waitForServerAndReload()` | Poll health check and reload when ready |
| `showSuccessWithReload(message)` | Show success and wait for server |
| `formatLogs(data)` | Format update logs for display |

### Backend

#### `finances/views/views_updater.py`

| Function | Description |
|----------|-------------|
| `get_db_version()` | Get current version from SystemVersion model |
| `check_for_updates(request)` | Main update check endpoint |
| `manual_check_updates(request)` | Manual check (clears skipped versions) |
| `get_available_update_scripts(from_ver, to_ver)` | Find applicable scripts |
| `apply_local_updates(request)` | Execute migrations and scripts |
| `execute_update_script(script_path)` | Run a single update script |
| `download_github_update(request)` | Download and install remote update |
| `verify_admin_password(request)` | Verify admin password before updates (v1.7.2+) |
| `skip_updates(request)` | Mark version as skipped |

#### `finances/github_utils.py`

| Function | Description |
|----------|-------------|
| `_is_gitea_server()` | Detect if using Gitea API |
| `_get_auth_headers()` | Build auth headers for Git platform |
| `get_latest_github_release()` | Fetch latest release from Git API |
| `check_github_update(current_version)` | Compare versions |
| `get_min_container_version_from_github()` | Check container requirements |
| `requires_container_update(from_ver, to_ver)` | Determine if rebuild needed |
| `download_and_extract_release(zipball_url)` | Download and extract release |

#### `finances/docker_utils.py`

| Function | Description |
|----------|-------------|
| `is_running_in_docker()` | Check if in Docker container |
| `create_reload_flag()` | Create flag to trigger Daphne restart |
| `create_migrate_flag()` | Create flag to run migrations |
| `create_requirements_flag()` | Create flag to install dependencies |

#### `extras/docker_build/build_scripts/update_monitor.py`

| Function | Description |
|----------|-------------|
| `collect_flags()` | Capture every pending flag file at once and remove them (atomic cycle, deterministic priority requirements → migrate → reload) |
| `process_flags(flag_names)` | Run the captured cycle (pip install / migrate once each) and restart Daphne exactly ONCE at the end when any captured flag requires it |
| `restart_daphne()` | Restart Daphne via supervisorctl |
| `install_requirements()` | Run pip install |
| `run_migrations()` | Run Django migrations |
| `monitor_loop()` | Main monitoring loop |

---

## Configuration

### Django Settings (`settings.py` or `local_settings.py`)

```python
# Update Repository Configuration
# ================================
# Default: Official GitHub repository
UPDATE_REPO_OWNER = "JosiasDMartins"
UPDATE_REPO_NAME = "SweetMoney"
UPDATE_RELEASES_URL = "https://api.github.com/repos/JosiasDMartins/SweetMoney/releases"
UPDATE_RAW_CONTENT_URL = "https://raw.githubusercontent.com/JosiasDMartins/SweetMoney/main"
UPDATE_REPO_TOKEN = ""  # Empty = public repository

# For Gitea:
# UPDATE_RELEASES_URL = "https://your-gitea.com/api/v1/repos/owner/repo/releases"
# Note: Gitea uses /releases/latest endpoint (auto-detected)

# For GitLab:
# UPDATE_RELEASES_URL = "https://gitlab.com/api/v4/projects/PROJECT_ID/releases"
# UPDATE_REPO_TOKEN = "glpat-xxxxxxxxxxxx"
```

### Authentication

| Platform | Header Format | Token Creation |
|----------|---------------|----------------|
| GitHub | `Authorization: token <TOKEN>` | Settings → Developer settings → Personal access tokens |
| Gitea | `Authorization: token <TOKEN>` | Settings → Applications → Access Tokens |
| GitLab | `PRIVATE-TOKEN: <TOKEN>` | Preferences → Access Tokens |

---

## Creating Update Scripts

Update scripts are Python files in `/update_scripts/` that run during updates.

### Naming Convention

```
v{VERSION}_{description}.py

Examples:
- v1.5.0_add_redis.py
- v1.5.2-beta_update_monitor_daphne.py
- v1.4.1_add_bank_reconciliation_mode.py
```

### Script Template

```python
#!/usr/bin/env python3
"""
Update script for SweetMoney v{VERSION} - {Description}

This script:
1. {What it does}
2. {More details}

Execution: This script runs during the update process via update_manager.py
"""

import os
import sys
import django

# Setup Django environment
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'wimm_project.settings')
django.setup()

from finances.models import SystemVersion  # only needed if the script queries the version


def log(message):
    """Print log message with prefix"""
    print(f"[Update v{VERSION}] {message}")


def run():
    """
    Main update process - called by the update manager.
    This function is REQUIRED by the update system.

    Returns:
        dict: {'success': bool, 'message': str}
    """
    log("Starting update to v{VERSION}")

    try:
        # =====================================================
        # Your update logic here
        # =====================================================

        # Example: Run Django commands
        # from django.core.management import call_command
        # call_command('migrate', verbosity=1)

        # Example: Modify data
        # from finances.models import SomeModel
        # SomeModel.objects.filter(...).update(...)

        # =====================================================
        # Do NOT write SystemVersion here. Since v1.7.2 the
        # post-update screen (/post-update/) finalizes the system
        # version after the server restarts with the new files.
        # =====================================================

        log("Update completed successfully!")

        return {
            'success': True,
            'message': 'Successfully updated to v{VERSION}'
        }

    except Exception as e:
        error_msg = f"Error during update: {str(e)}"
        log(error_msg)
        import traceback
        traceback.print_exc()

        return {
            'success': False,
            'message': error_msg
        }


def main():
    """Legacy main function for standalone execution"""
    result = run()
    return result['success']


if __name__ == '__main__':
    success = main()
    sys.exit(0 if success else 1)
```

### Important Notes for Update Scripts

1. **Version Order**: Scripts are executed in version order (semantic versioning)
2. **Idempotency**: Scripts should be safe to run multiple times
3. **Error Handling**: Always wrap logic in try/except
4. **Return Format**: Must return `{'success': bool, 'message': str}`
5. **Django Setup**: Always include Django environment setup
6. **Logging**: Use the `log()` function for consistent output

---

## Release Content Verification (v1.8.1, issue #47 comment 476)

Before **any** file of a downloaded release archive is copied into the live
tree, `download_and_extract_release()` verifies the archive content:

1. `_read_archive_version()` parses the `VERSION = "..."` declaration from the
   archived `finances/context_processors.py` (no code from the archive is
   imported or executed at this point).
2. The declared version must exist and be a parseable semantic version.
3. It must **exactly match** the target version of the release being
   installed (the endpoint passes `expected_version`, resolved from the Git
   release API — never from user input).
4. It must not be **older** than the version of the running tree on disk
   (downgrade protection; the disk tree is what the server serves after the
   restart).

Any failed check **aborts the update with a LOUD error** before a single file
is copied and before any restart flag is created — the modal shows the error
with the full logs instead of silently installing a no-op and re-advertising
the same update forever. Example abort message:

```
Release archive contains version 1.8.0, but the target version is 1.8.1.
The release was likely built from the wrong branch/ref. Update aborted;
no files were changed.
```

> **Release checklist (root cause of the v1.8.1 incident):** a release tag
> must point at a ref that actually contains the version's code. Merge the
> version branch into the default branch FIRST, then create the release from
> the merge result. The verification above is the safety net that turns this
> release mistake into a visible failure instead of an update loop.

---

## Container Update Detection

Some updates require a container rebuild (e.g., new Python dependencies, system packages).

### `need_container_update.txt`

This file in the repository root specifies the minimum version that requires a container update:

```
1.5.0
```

If the current version is below this value, the system shows a warning that manual container rebuild is required instead of allowing OTA update.

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/check-updates/` | GET | Check for updates (auto, on page load) |
| `/check-updates/manual/` | GET | Manual check (clears skipped versions) |
| `/apply-local-updates/` | POST | Apply local updates |
| `/download-github-update/` | POST | Download and install remote update |
| `/verify-admin-password/` | POST | Verify admin password before applying updates (v1.7.2+) |
| `/skip-updates/` | POST | Mark version as skipped |
| `/create-backup/` | POST | Create database backup |
| `/download-backup/{filename}/` | GET | Download backup file |
| `/api/health-check/` | GET | Server health check (used after restart). Returns `status`, `db_version`, `code_version` (code on disk — the pair instantly shows whether a restarted server is actually serving the new code) and `debug` |

---

## Troubleshooting

### Update Not Showing

1. Check if user is admin (only admins see GitHub updates)
2. Verify `UPDATE_RELEASES_URL` is correct
3. Check Django logs for API errors
4. Verify repository has releases published

### Server Not Restarting After Update

1. Check `/app/flags/` directory exists
2. Verify `update_monitor.py` is running
3. Check supervisord logs: `supervisorctl status`
4. Verify `reload.flag` was created

### Authentication Errors

1. Verify token has correct permissions
2. Check platform-specific header format
3. Test token with curl:
   ```bash
   curl -H "Authorization: token YOUR_TOKEN" \
        "https://api.github.com/repos/owner/repo/releases"
   ```

### Gitea API Not Working

Use the correct endpoint format:
```
# Correct (API endpoint):
https://your-gitea.com/api/v1/repos/owner/repo/releases

# Wrong (Web UI):
https://your-gitea.com/owner/repo/releases
```

---

## Security Considerations

1. **Backup First**: Always create backup before updates
2. **Token Security**: Store tokens in `local_settings.py`, never in version control
3. **HTTPS Only**: Always use HTTPS for repository URLs
4. **Version Verification**: Backend verifies zipball URL matches official release
5. **Admin Only**: Only admin users can apply updates
6. **Admin Password (v1.7.2+)**: Both local and remote updates require admin password verification before proceeding
7. **Local Updates Required**: Local updates cannot be skipped

---

## Version History

| Version | Changes |
|---------|---------|
| 1.8.1 | **Release content verification** (issue #47 comment 476): the OTA install reads the VERSION declared inside the downloaded archive and aborts — copying nothing, creating no restart flags — when it differs from the target release version, is unparseable, or would downgrade the running tree. Root cause of the reported update loop: release v1.8.1 was cut from `main`, which did not contain the v1.8.1 work, so the zipball installed 1.8.0 code as a silent no-op while the 1.8.1 release kept being advertised. The update-monitor daemon now captures all pending flags atomically and restarts Daphne exactly ONCE per cycle (migrate.flag + reload.flag used to produce two consecutive restarts — the "connection error" during "waiting for restart"). `/api/health-check/` now also reports `code_version`. `update_manager.js` is fully GenericModal-based (no native `alert`/`confirm`/`prompt`). New test suite: `test_ota_update.py` (run_tests.sh target `ota`). |
| 1.7.2 | Admin password required for OTA updates (local and remote). Added `/verify-admin-password/` endpoint. Changelog modal now scrollable. Update script: `v1.7.2_admin_elevation.py`. Local-update modal replaced by the standard **post-update screen** (`/post-update/`), which now owns version finalization for local, GitHub and backup-restore paths; update scripts no longer write `SystemVersion`. |
| 1.7.1 | Shopping Lists polish (Flow Group parity): amount money-mask + cursor positioning + calculator; mobile swipe fixes (Edit centers the row, swipe-right cancels edit, tap toggles realized); dashboard swipe fixes (no involuntary swipe on tap, hidden buttons no longer peek); totals row with Total + Realized. No schema changes. |
| 1.7.0 | Shopping Lists feature (ShopList / ShopListItem models, clone draft mode, GenericModal integration). |
| 1.5.2-beta | Update Monitor changed to Daphne/supervisorctl, Gitea support added |
| 1.5.0 | Initial OTA system with Redis/WebSocket support |
| 1.4.x | Legacy update system |
