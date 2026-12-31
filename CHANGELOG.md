## 1.31.2 (2026-12-31)


### Bug Fixes

* the app is built with collector v0.3.4, so reopening Raid no longer sends its last Tag Team round again as a fourth round (59adab3)
* the README says a reopened Raid sends nothing old from collector 0.3.4, and its one known limit (d9ae940)

## 1.31.1 (2026-12-31)


### Bug Fixes

* a clanmate's Clan Boss fight is tested as no change, with the owner's full record as collector 0.3.1 reads it (1563c4d)
* the app is built with collector v0.3.1, so clanmates' Clan Boss hits stop making it upload (6ada78c)
* the app is built with collector v0.3.2, so Tag Team rounds carry their own start and rewards, and shields soaked show in Fight History (88f33e9)
* the app is built with collector v0.3.3, so each quick Tag Team round is sent once with its own id and a reopened Raid sends nothing old (acf7095)
* the app's bundled 12.00 layout has the Clan Boss and Hydra record offsets collector 0.3.1 needs (9c6b2b4)
* the README gives a quick Tag Team round's own id and how to check rounds after installing collector 0.3.3 (6899bec)
* the README says how to check Tag Team rounds and soaked shields after installing collector 0.3.2 (64daeac)

# 1.31.0 (2026-12-30)


### Bug Fixes

* the partial-upload test sends a refused full upload as one, so it tests what it says (30aba43)


### Features

* "Show What We Send" offers your last full upload and your latest upload, without opening the data folder (8de1af6)
* "Show What We Send" opens the folder with a copy of your last full upload beside the most recent one (9d74636)
* a part of your game that can't be read is flagged in the log, the window and the upload, instead of being sent silently from an old read (d518428)
* clanmates' Clan Boss hits and clan rating changes no longer upload your whole account; they go with your next upload, within 15 minutes (04e9b8d)
* only the parts of your account that changed are uploaded, when the server takes partial uploads (8736f1d), closes #98
* the app is built with collector v0.3.0, so it sends your Talent Tree and its Scorched Visage (3e90f17)
* the app sends your Great Hall Talent Tree, so the website can show your pins and what to unlock next (95698c4), closes #100
* the readable copy of the last upload is written at most once a minute (5de80af)

## 1.30.1 (2026-12-23)


### Bug Fixes

* a regenerating Clan Boss key no longer uploads every 10 s; a 15-minute heartbeat keeps the site fresh (0d020d0)

# 1.30.0 (2026-12-23)


### Bug Fixes

* a battle the server always refuses no longer stops a player's whole sync (ff7e0f8)
* a failed upload is tried again with a growing wait and the latest data, and errors show the server's own message (879b5dc)
* a refused link is kept and tried again, and nothing opens over the game (318d5f1)
* a release can't be tagged unsigned once the app checks signatures (dafe158)
* after a Raid update the app checks for its own update at once, and no longer offers to exit (6da2038)
* an update no longer turns start-with-Windows back on (cba4d86)
* an upload is never redirected, and a redirect says where it pointed (f461072)
* each class-name scan's time goes to the log, and Push Now retries a failed one (6b31a50)
* pin raid-collector-rs v0.2.0 (90f6632)
* the collector pin is always a released collector, and the pre-commit hook no longer re-pins it (2180ad6)
* the data list says Progressive Chance is a card on the Shard mercy page (184662c)
* two upload tests answer the gzip probe as a server without gzip (fa43036)


### Features

* bump raid-collector-rs for its own version number and a spaced-out class-name scan (d5fc3b3)
* the app keeps a log file, and a start that fails says why (1c04286)
* the app shows and logs the collector's own version beside its own (a38fced)
* uploads carry the Progressive Chance event (picks and multipliers) (695fdd3)
* uploads go gzipped to a server that says it takes them (3ec57bb)

# 1.29.0 (2026-12-18)


### Bug Fixes

* a mission reward lists its champions once (c883748)
* a new install links and uploads without surprises: upload on link, a message when permission is refused, one copy at a time, Raid Aegis wording (31e179c)
* the error dialog is wide enough to read (54f0a28)


### Features

* the daemon carries the Raid Aegis shield, its own logo, in place of the TF Gaming crest (c281e6c)

# 1.28.0 (2026-12-17)


### Bug Fixes

* the TF Gaming crest is redrawn without the pale fringe on dark backgrounds (50d986d)
* the tray icon fills its slot, using the crest cropped tight (80214c1)
* the window shows each battle captured, and battle capture errors that last (eaa32d2)


### Features

* battles are sent with what they paid: rewards, points and mastery (6c4321e)

# 1.27.0 (2026-12-16)


### Bug Fixes

* quick battles are sent too, and Hydra fights only once their result is kept (f6c017a)
* the tray menu keeps its Quit after a Live Updates or auto-start toggle (8afbc36)
* tournament and event rewards say which champions they give (c509928)


### Features

* send a summary of each finished battle, with Clan Boss and Hydra damage per champion (de5a6bb)
* send the player's Abyss Devourer (Live Boss) state for the website's page (663feff)

## 1.26.1 (2026-12-09)


### Bug Fixes

* support Raid 12.00.0 (layout raid_v2026_12, picked automatically for that build) (a25d2b5)

# 1.26.0 (2026-12-04)


### Features

* capture path events (Hero's Path) for the website's map (a3dbd8e)

## 1.25.1 (2026-12-02)


### Bug Fixes

* pin raid-collector-rs 7677035, the app sends the roster and vault capacities (1d5e8bc)

# 1.25.0 (2026-11-30)


### Bug Fixes

* pin raid-collector-rs 121e571, the app sends the Summon Pool (Prism Shard) event, the player's counters there and Prism Crystals (d55acae)
* pin raid-collector-rs a0ee5fa, the app sends what each event rule scores (the Gear Ascension Tournament's oils), so the event planner can plan it (fa2fd6e)


### Features

* layout auto-detection, the daemon picks the layout made for the installed Raid (7fcf2e4)

## 1.24.2 (2026-11-20)


### Bug Fixes

* pin raid-collector-rs 316fd74, event titles and pictures read again on Raid 11.90 and later (63a770a)

## 1.24.1 (2026-11-19)


### Bug Fixes

* built for Raid 11.95, so the app no longer warns of a version mismatch after the game update (c22d2d7)
* Raid 11.95 layout with the new TypeInfo addresses, so captures no longer fail with a layout mismatch (adb365c)

# 1.24.0 (2026-11-17)


### Features

* event rules sent with their shard type and champion rarity, for the Summon Rush page (dc91fc2)

# 1.23.0 (2026-11-16)


### Bug Fixes

* the app notices when Raid closes or crashes, instead of carrying on with the last data (2cceeeb)


### Features

* the Grim Forest upload includes where this rotation's chests are under fog (nothing else about fogged slots); bump raid-collector-rs (3045ff7)
* the update check runs 5 s after start, retries a failed check within minutes and checks on wake; the debug log names every captured part that changed instead of "possible JSON key-order change" (dc81cbe)
* uploads Grim Forest progress (slots opened and cleared, squad level, what this rotation put on the opened slots); bump raid-collector-rs (fef23be), closes #62

# 1.22.0 (2026-11-13)


### Features

* Demon Coalition event definition is captured (battle milestones, points rules, gift and personal tracks, ranking prizes by rank and level bracket, relic prizes named); bump raid-collector-rs (f8157c2)

# 1.21.0 (2026-11-11)


### Features

* Demon Coalition (cooperation) events: coalition total, gifts and multipliers, personal rewards and claims are captured (7f7f39c)
* prizes name their gemstones and artifact sets (e.g. "Rare Gemstone", "6-star Epic Immortal set") instead of "+1 other item" (77d6e30)

## 1.20.3 (2026-11-11)


### Bug Fixes

* built for Raid 11.90: the new 11.90.1 layout, where AppModel's user wrapper moved 8 bytes (a5f6561)

## 1.20.2 (2026-11-02)


### Bug Fixes

* ship the collector that reads event rule points from the right place, with each artifact rule's conditions (c4a3bf2)

## 1.20.1 (2026-10-30)


### Bug Fixes

* the accolades capture grows its buffer, so the Faction Guardians fit and the accolades reach the server (ccfd38e)

# 1.20.0 (2026-10-23)


### Bug Fixes

* window keeps its layout after being minimised and restored (d0b793e)


### Features

* send champion fragments and fusions (hero_parts) for fusion progress (4133009)
* ship the collector whose rewards name their champion fragments (1542aef)

## 1.19.1 (2026-10-22)


### Bug Fixes

* ship the collector that reports the Clan Boss key limit and regeneration time (f40f1ba)

# 1.19.0 (2026-10-21)


### Features

* a button in the window and a tray item to open your profile on raid.tf-gaming.com (fe50864)
* keep a readable copy of the last upload, tray items to open it and the transparency page, and a manifest of every field sent (8bd484c)
* upload the account's mission progress (Arbiter, Ramantu and Marius) (3f53ae3)

## 1.18.2 (2026-10-21)


### Bug Fixes

* releases publish a checksums.txt listing the installer, so the updater can install them (b1b260a)

## 1.18.1 (2026-10-21)


### Bug Fixes

* built for Raid 11.85 (no field offsets moved, so the existing layout still applies) (9c5ff5c)

# 1.18.0 (2026-10-16)


### Bug Fixes

* capture buffers grow when the game data outgrows them (artifacts failed with "buffer too small") (b000fce)
* harden the auto-updater (pinned GitHub hosts, required checksums, protected download folder, optional Ed25519 signatures) and build with a supported Go (93b5ace)
* install under Program Files (admin) so the elevated app and its DLL cannot be swapped by programs running as the user (26c9643)
* ship the collector that no longer leaks a process handle per capture or aborts the daemon on a panic (0a9cf66)
* the installer looked for the old per-user install under the wrong registry key, so it was never removed (efab6b9)


### Features

* send the account's lifetime summon totals so the Shard Mercy page can count pulls (6180a71)

## 1.17.5 (2026-10-14)


### Bug Fixes

* pin raid-collector-rs with the account XP fix (the XP to finish a level was one level ahead) (1b700d0)

## 1.17.4 (2026-10-14)


### Bug Fixes

* pair against raid.tf-gaming.com instead of the old v2 staging address (63b6f40)

## 1.17.3 (2026-10-09)


### Bug Fixes

* pin the collector that ignores stale rarity-0 substat reveal rows (7b3987f)

## 1.17.2 (2026-10-09)


### Bug Fixes

* bundle the layout with the hero experience offsets and pin the collector that reads them (7fbd45e)

## 1.17.1 (2026-10-08)


### Bug Fixes

* pin the collector that finds the newest layout, and test layout drift (f532e76)
* support Raid 11.80 — new layout, built-for version and collector pin (9ddaa3b)

# 1.17.0 (2026-10-05)


### Features

* pin collector for Universal (Titan) event capture; widen the tournaments buffer to 256 KB (5f5f549)

# 1.16.0 (2026-10-02)


### Features

* capture and push Battle Pass family seasons (Forge Pass, ...) (b1d0ddb), closes #34

# 1.15.0 (2026-09-28)


### Bug Fixes

* pin raid-collector-rs ref for the black-market item fix (74f6b31)
* pin raid-collector-rs ref for the tournament points fix (69f13b9)


### Features

* pin raid-collector-rs ref for tournament reward ladder capture (664f748)

## 1.14.4 (2026-09-23)


### Bug Fixes

* release raid-collector-rs 4edc0ee (auto-resolve tournament titles/images) (f7fc579)

## 1.14.3 (2026-09-18)


### Bug Fixes

* sync layouts/ from raid-collector-rs (Hero.Power field) + CI single-source-of-truth guard (3eccf5f)

## 1.14.2 (2026-09-17)


### Bug Fixes

* pin raid-collector-rs b865c7f (Advanced Quest Milestone counter) (c25debf)

## 1.14.1 (2026-09-17)


### Bug Fixes

* release raid-collector-rs a6cde26 (periodic quest naming + prize) (12fcf6a)

# 1.14.0 (2026-09-16)


### Features

* capture Daily/Weekly/Monthly quest group progress + Advanced Quests (3dea156)
* push currently time-boxed tournament/event standings (c5555f6), closes #26
* push the claimed tournament/event prize (3d13391), closes #26

# 1.13.0 (2026-09-10)


### Bug Fixes

* sync runtime layout JSONs — daemon was exiting silently on startup (1ed0507)


### Features

* wire Player Info accolades capture through the daemon (899e922)

# 1.12.0 (2026-09-09)


### Bug Fixes

* bound every update-check HTTP call with a timeout, log failures (293595b)
* update-checker never fired for local (dev) builds, tighten interval to 15m (6453e50)


### Features

* proper item-level diffing for artifacts and relics in debug mode (0b76486), closes #4
* split core-capture failures so one bad field doesn't lose the whole tick (7326b0d), closes #4
* wire Doom Tower capture into the poll loop and push payload (d008a27)
* wire Doom Tower rotation state through the capture pipeline (03beb53)


### Reverts

* keep local dev builds from ever checking for updates (was intentional) (441d1fe)

## 1.11.1 (2026-09-07)


### Bug Fixes

* sync layout (Grim Forest offset) + add rc_capture_foggy_forest_types_json header (af6f09a)

# 1.11.0 (2026-09-04)


### Features

* sync layout + pin raid-collector-rs for Blessing capture (0057fe0)

# 1.10.0 (2026-09-03)


### Bug Fixes

* bump builtForGameVersion for Raid 11.75.0 (877e1f3)


### Features

* declare rc_capture_stage_bosses_json (dungeon boss identity capture) (7dedf63)

# 1.9.0 (2026-08-19)


### Features

* bump to layout raid_v2026_08b.json for Raid 11.71.0 (fb0f272)

## 1.8.2 (2026-08-17)


### Bug Fixes

* default endpoint/identity_endpoint to production, not empty (a70733c)

## 1.8.1 (2026-08-17)


### Bug Fixes

* cap automatic re-pair attempts to stop hammering the identity server (e4150b2)

# 1.8.0 (2026-08-17)


### Features

* point device pairing at raid-aegis-web (Phase 5) (a726f12)

## 1.7.2 (2026-08-14)


### Bug Fixes

* sync raid_v2026_08.json layout — daemon wouldn't start (v1.7.1) (ed50803)

## 1.7.1 (2026-08-14)


### Bug Fixes

* bump resources capture buffer from 2048 to 8192 bytes (0473cd2)

# 1.7.0 (2026-08-06)


### Features

* updated Raid client to 11.70.0 (fe707ca)

## 1.6.2 (2026-07-29)


### Bug Fixes

* Gear Scoring update (97d072a)

## 1.6.1 (2026-07-24)


### Bug Fixes

* pin raid-collector-rs to soul-collection commit (055a42c)

# 1.6.0 (2026-07-24)


### Features

* Soul collection output with upgrades, and souls that aren't required. (f8ad744)

# 1.5.0 (2026-07-23)


### Features

* Added clan information (f6119b7)

# 1.4.0 (2026-07-22)


### Features

* Added auth for account signups and account linking (2049602)

# 1.3.0 (2026-07-17)


### Features

* added raid account creation date to account page (c486c0d)

# 1.2.0 (2026-07-16)


### Bug Fixes

* bump built-for game version to 11.67 and sync IL2CPP layout (759e861)


### Features

* great hall improvements to show current bonus, and upgrade cost. (17f11fa)

# 1.1.0 (2026-07-13)


### Features

* added more currency items to the collection (42dffbc)

## 1.0.7 (2026-07-13)


### Bug Fixes

* Changelog should now generate the correct content on release. (b0c1c41)

## 1.0.6 (2026-07-13)


### Bug Fixes

* use git rather than Github for the ChangeLog generation in the release process (9cc6e28)

## 1.0.5 (2026-07-13)


### Bug Fixes

* release building for the goreleaser disabled (ba860d1)
* Raid not running triggered the incorrect version popup (5488e93)

## 1.0.4 (2026-07-12)


### Bug Fixes

* release action (53262f9)

## 1.0.3 (2026-07-10)


### Bug Fixes

* raid-collector-rs/rust-toolchain.toml pins a bare channel = "stable" with no host triple (71bd701)
* added application icon (9cbbb5f)

## 1.0.2 (2026-07-10)


### Bug Fixes

* replaced the dtolnay/rust-toolchain + cross-target approach with a direct rustup toolchain install stable-x86_64-pc-windows-gnu (a real, separate GNU-host toolchain) before switching to it with rustup default. That's what makes cargo build --release actually pick up raid-collector-rs/.cargo/config.toml's MinGW linker settings and produce libraid_collector.dll.a. (f498f88)

## 1.0.1 (2026-07-10)


### Bug Fixes

* release workflow bug fix (289576a)

## 1.0.0 (2026-07-10)


### Features

* added installer for Raid Aegis Daemon (c55c023)
* added avatar and frame to account page (b502e93)
* dungeon teams area added (a35daaa)
* Boss battles data collected - stage 1 (e022f57)
* Added mastery to champion page (2723e60)
* updated Raid client to 11.65.0 (e05a58b)
* Great hall, Inbox, Resources, Chimera, Master information now captured. (5c497f7)
* **layout:** add experience, full_experience, static_gameplay_data offsets (56e623f)
* **item-26:** update layout JSON and header for static hero types (a53f4c9)


### Bug Fixes

* resolve hero names reliably to allow ticks to push data correctly. (742c5be)
* correctly dumped before updating this time (b6978ed)
* ascended, awakened levels should now work as expected (11d4343)
* **push:** treat 3xx as a config error not success (ddd2983)
* **push:** load config from exe dir; block HTTP→HTTPS redirect (a8c5314)
