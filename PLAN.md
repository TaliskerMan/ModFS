# Plan for ModFS
- Untrack sonar-project.properties from GitHub and add to .gitignore

## 2026-11-21 — MOD-13 Snyk Code Path Traversal Remediation (v1.0.4+40)
- [x] Anchor `safe_path()` in `scripts/macos/write_security_report.py` to static canonical roots (`REPO_ROOT`, `TEMP_ROOT`) with `..` rejection and `os.path.commonpath` containment
- [x] Route `--bundled`, `--static-libs`, `--gates`, `--dmg`, and `--output` file operations through validated helpers (`read_json_manifest`, `read_summary`, `sha512`, `write_report`)
- [x] Add `test/test_write_security_report.py` unit tests and verify `0` Snyk Code findings (`snyk code test`)

## 2026-10-16 — macOS release 1.0.4 (Apple Silicon, macOS 14+)
Decisions (Chuck): macOS only; no sort UI (claim removed); keep the 200/500
result cap and say so; search-syntax help button; GPLv3-or-later; build the C
libraries from source for macOS 14 instead of bundling Homebrew's (macOS 27).

- [x] Claims fixed (see CHANGELOG 1.0.4) and Linux packaging removed
- [x] Rebuild/Settings crash fixed; failures reported; result cap explained
- [x] About page per CP-AboutPage; LICENSE = GPLv3
- [x] Core no longer links GTK/Pango; sort leak fixed; ASan/UBSan clean
- [x] build_macos.sh in git; scripts/macos/ (preflight, gates, deps, bundle,
      smoke test, security report)
- [x] Snyk authenticated on the build Mac (`snyk auth`)
- [x] build_deps.sh run on the Mac (PCRE2 10.49, ICU 78.3, GLib 2.90.1)
- [x] Quality gates pass (analyze, tests, C core meson tests, SonarCloud `OK` 0/0/0, Snyk Code & OSS, OSV, Grype)
- [x] Signed, notarized DMG (`7aeb3723-d120-45a9-a2d6-43b61ac78370`); NOBuilds drop (`~/NOBuilds/ModFS-macOS-11-28-2026-v1.0.4+42/`)
- [x] Commit, push, GitHub release `v1.0.4+42` published; website updated (`https://nordheim.online/modfs/`)
