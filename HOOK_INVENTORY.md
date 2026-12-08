# Hook Inventory — Ultimate Scrapper

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Ultimate Scrapper |
| Plugin ID | ultimate-scrapper |
| Release version | 1.2.6 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 de918b08a831188e06868536d50ae639261d42a8bab81b56f05cc71b62300495 |
| D2R build(s) audited | Not validated |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, ABI 5 |
| Audit status | Complete |

## Scope and method

Inspected the complete plugin source tree, including src/plugin.cpp, src/plugin.rc, src/default_config.hpp.in, CMakeLists.txt, the shipped TOML files, example layouts, and dependency notices. Searched for direct native hook and patch installation, including inline hooks, relative CALL/JMP patches, byte patches, vtable/shared-slot replacements, MinHook, and Win32 input/message hooks. Cube and stash messages use D2RLoader shared-event and item services.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|

No direct hook sites found in the audit.

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|

None identified in the current inventory; this is not a compatibility guarantee.

## Audit notes

The shared-event listener and item transaction calls are SDK callbacks/services. The shared installer mutex only coordinates filesystem operations. No direct hook-site changes were made from v0.2.4. No in-game validation was performed for this inventory.

Release 1.2.5 source review: TOML installation completion and configuration mirroring add no native hook, patch, vtable, or OS input-hook targets. Hook-site changes since the previous release: none. Startup completion was checked in the testing environment; the existing native validation limits above still apply.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
