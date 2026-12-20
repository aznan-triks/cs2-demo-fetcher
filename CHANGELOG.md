<!-- changelog: en -->
# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v3.4.1] - 2026-12-20 — Reliability, security and validation fixes

### Added

**Plain** :
- **Expanded automated checks**: added unit tests covering input validation, network fallbacks, safe reinstalls and cancellation behavior.

**Technical** :
- `cs2_demo_core.py`: added shared help URL constants (`STEAM_API_KEY_URL`, `STEAM_AUTH_HELP_URL`, `STEAM_ID_URL`), `BOILER_RETRY_DELAY`, `find_player_index()` and `mask_secret()`.
- `tests/test_core.py`: added 12 unit tests (45 total) for share-code bounds, strict SteamID64 parsing, protobuf wire types 1/5 truncation, settings validation, `urllib` `Content-Encoding`, staging reinstall, POSIX `pkill` escaping, cancellable GC retry and `gone` accounting.

### Fixed

**Plain** :
- **Safer boiler reinstall**: a failed network check or bad file signature no longer wipes a working copy before the replacement is verified.
- **Stuck helper cleanup on Windows**: background process checks no longer silently fail when Windows outputs legacy text encodings.
- **Cleaner cancellation and counts**: stopping a scan interrupts retry waits immediately, and demos permanently removed by Valve are counted separately from retryable errors.
- **Stronger input and save safeguards**: duplicate accounts are rejected, secrets stay masked when editing in the terminal, and disk save failures report cleanly instead of corrupting state.

**Technical** :
- `cs2_demo_core.py`: `reinstall_boiler` downloads and verifies into a temp staging dir before swapping `BOILER_DIR`; SHA-256 digest check is now case-insensitive.
- `cs2_demo_core.py`: `_run` passes `errors="replace"` for Windows OEM output (Python 3.15); `kill_boiler` escapes `full_path` with `--` for `pkill -f` on POSIX.
- `cs2_demo_core.py`: `_boiler_call` retry wait uses interruptible `_sleep(BOILER_RETRY_DELAY, cancel)`; `download_one` drops redundant per-worker `on_disk()` rglob; `run_scan` excludes `gone` (404/410) from `failed`.
- `cs2_demo_core.py`: hardened `encode_share_code` bounds, `valid_steam_id` (`re.ASCII` + `fullmatch`), `_pb_fields` wire types 1/5 length checks, `get_settings` type/range validation, and `_expected_content_length` for `urllib`.
- `cs2_demo_fetcher_GUI.py`: fixed `PlayerDialog` button `columnspan=4`, moved `_last_progress_update` inside `_dl_progress_lock`, guarded `_init_dl_path`/`_save` on `OSError` with rollback, added duplicate `steam_id` check and `_wait_close` worker drain on quit.
- `cs2_demo_fetcher_CLI.py`: added duplicate `steam_id` checks, masked `api_key`/`auth_code` prompt defaults via `mask_secret`, and guarded saves with `_save_cfg`.

### Changed

**Plain** :
- **Consistent license link**: updated the Unlicense reference URL to HTTPS.

**Technical** :
- `LICENSE`: aligned footer link to `<https://unlicense.org>` (matching the public repository).

## [v3.4.0] - 2026-09-26 — Rush mode, shared engine and reliability fixes

### Added

**Plain** :
- **Rush mode support**: 3v3 Rush demos are retrieved like every other mode, with each match displaying its mode and map.
- **Direct recent-match fallback**: recent matches of the locally logged-in Steam account are also fetched from Valve even when missing from the share code chain.
- **Clean scan cancellation**: a Cancel button in the desktop app and Ctrl+C in the terminal stop scans without losing saved progress.
- **Advanced settings and connection check**: settings can be tuned in the config file, and the GC test lists recent matches with their mode.

**Technical** :
- `cs2_demo_core.py`: `parse_match_list` decodes `CMsgGCCStrike15_v2_MatchList` protobuf (mode from reserved player count 10/4/6; raw `game_type` logged for Rush/unknown).
- `cs2_demo_core.py`: `recent_gc_tasks` (setting `fetch_recent_gc_matches`), `boiler_test`, `DEFAULT_SETTINGS`, and `threading.Event` cancellation across API, GC and downloads.
- `tests/test_core.py`: initial unittest suite (33 tests) with fixture `tests/fixtures/gc_recent_matches.bin`.

### Fixed

**Plain** :
- **Terminal downloads and broken launches**: fixed the terminal edition skipping every queued demo and corrected the Windows launch script.
- **Protected config and demo folder**: damaged config files are reported instead of wiped, and unplugged demo drives keep their saved folder path.
- **Reliable transfers and expired demos**: truncated or incomplete archives are rejected, deleted demos no longer block scans, and missing HTTP helpers still recognize auth errors.
- **Process cleanup and UI safety**: leftover helper processes are found reliably on modern Windows, and editing controls stay locked while a scan runs.

**Technical** :
- `cs2_demo_fetcher_CLI.py`: stopped pre-registering queued matches before download; fixed `run.bat` target script.
- `cs2_demo_core.py`: `load_config` raises `ConfigError`; `run_scan` aborts on missing folder; `Content-Length`, `BZ2Decompressor.eof` and `.dem` header checks.
- `cs2_demo_core.py`: HTTP 404/410 treated as permanent; `urllib` fallback maps 403/412 and 202; replaced `wmic` with `tasklist` + `Get-CimInstance`.
- `cs2_demo_fetcher_GUI.py`: disabled player/folder/action controls while busy; kept `download_path` when drive is missing.

### Changed

**Plain** :
- **Unified engine**: both the desktop app and the terminal edition now run the same backend logic and file naming.
- **Faster multi-player scans**: matches shared across tracked players are queried from Valve only once.
- **Responsive desktop window**: background operations no longer freeze the interface or flash console windows.

**Technical** :
- `cs2_demo_core.py`: extracted shared engine; cross-player `queued` map in `resolve_urls`; unified `match730_<mid>_<oid32>_<token>.dem` naming; Steam API key sent via `params=`.
- `cs2_demo_fetcher_GUI.py`: worker-to-UI queue pumped via `after()`; `CREATE_NO_WINDOW` on child processes.
- `README.md`: rewritten for current filenames, Rush, cancellation and `settings`; version read from `cs2_demo_core.__version__`.

## [v3.3.3] - 2026-08-08 — Cursor safety, exact deduplication and hardening

### Fixed

**Plain** :
- **No more permanently skipped matches**: the share code cursor stops at the first failure so failed matches are retried on the next scan.
- **Exact duplicate detection**: replaced an approximate ID distance heuristic with exact match and reservation ID matching.

**Technical** :
- `advance_cursor` / scan cursor logic: advances only through an unbroken prefix of completed matches (CLI and GUI).
- Deduplication: exact 64-bit and 32-bit match ID / reservation ID matching replacing the ~6T proximity heuristic.

### Security

**Plain** :
- **Safer binary and secret handling**: downloaded helper binaries are checked for integrity, temporary files are created safely, and secret fields are masked in the desktop form.

**Technical** :
- Verified `boiler-writter` SHA-256 before use, dropped `mktemp`-style temp creation, masked API key/auth code fields in GUI, tightened process termination and added `.gitignore`.

### Changed

**Plain** :
- **Verified extraction**: archives are validated before being reported as finished.

**Technical** :
- Extraction completion check runs before reporting download success.

## [v1.0.0] - 2026-04-02 — Initial public release

### Added

**Plain** :
- **Initial release**: first public version of CS2 Demo Fetcher for retrieving personal CS2 matchmaking demos.

**Technical** :
- Tag `CS2-demo-fetcher`: initial public release.
