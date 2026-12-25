# MOUSE: P.I. for Hire — Archipelago v1.0.0

**New player? Read [START_HERE.md](START_HERE.md) first.**

## 1.0.0 final release polish

The tested v0.9.0 gameplay rules and v0.9.1 shop implementation are retained.
The final client adds a full authoritative AP receipt sync before grants,
a fail-closed server rollback check, cross-process locks for the game link and
saved-state folder, durable ledger validation, efficient stable table refreshes,
in-logic and unconfirmed check filters, copy/prepare-hint actions, server hint
priority editing only for your own uncollected hints, a scrollable setup panel,
and local diagnostic export. No automatic priority choices or hint purchases.

The installer accepts the MOUSE.exe path or its parent folder, checks the
required local references and SDK, verifies the supported build when reflection
metadata is readable, refuses an exact duplicate Live DLL outside its managed
folder, stages and hashes the new DLL, and replaces it with a uniquely named
backup. On unsupported game builds the native plugin still fails closed.
Retired diagnostics are reversibly disabled as before. Game saves and all AP
bindings/receipt journals remain untouched.

## Upgrade an existing room (including Dani's)

**No regeneration or campaign reset is required for 1.0.0.** Close every client
and the game, back up saves and the old client folder, extract over the existing
folder (keep state and settings), run Install Live Plugin.cmd and reconnect
to the same room/slot with the same campaign. The installer retains the previous
Live DLL as `MousePI.Live.dll.previous-<timestamp>-<id>`. If using a packaged Windows
EXE, rebuild it with Build Windows EXE.cmd and keep it beside the old state folder,
or launch the Python client with Launch Client.cmd.

Mapping 10 (161 core / 175 with extras) remains accepted. New seeds use mapping 11;
IPC protocol 4 and logic version 2 remain unchanged. All legacy location/item IDs,
names, classifications and campaign/room identities are unchanged.

## v0.9.0 finale safety loadout

With finale_assistance: true (default, including existing mapping-10 rooms), the
plugin restores every missing mapped native ability and weapon once the bound
campaign is confirmed to be in the final stretch:
- All 7 abilities: Pipe Warp, Grappling Hook, Helicopter, Multi Jump, Wall Run,
  Dash, Wall Climb.
- All 11 mapped weapons: Portable Freezer, Boomstick, Cartoon Cannon, Chainsaw,
  Concious Gun, Dynamite, Mauser, Ray Gun, Shotgun, Thompson, Turpentine Gun.
  Starting gear is left to the game; temporary/non-storable gear is not forced.
- Pipe Warp and Portable Freezer are prioritized. One assisted grant per tick;
  total active tick native permanent/supply mutations capped at two. Grants are
  idempotent, read back, rechecked after reload and retried after a cooldown.
- Confirmed S_BurnedOffice is sufficient. Later known finale scenes also need
  serialized native quest evidence of the burned-office mission's progress or
  the distinct Zeppelin23MainQuestWS2 (final Zeppelin, NOT the shared prologue).
  A rollback to an earlier save cannot newly trigger assistance merely because
  clues were previously received. No assistance in level replays.
- Weapons use the verified native silent unlock route: normal ownership,
  upgrade entry and initial ammo for a newly acquired gun, without emitting
  the event that may automatically switch weapons. No forced equip, ammo
  refill for an already-owned gun, health, quest flag, or story/cutscene changes.
- Existing four AP traversal receipts and clue threshold still govern the
  experimental native finale gate and AP goal. A safety grant changes native
  ownership only, never the AP item history, location checks, or clue count.
- Finale scene status displays skills x/7 and weapons x/11, with native-only
  receipt count. FINALE_ASSIST_APPLIED/RETRY/ERROR lines report individual grants.
  FINALE_COMBAT_STATE is a bounded read-only holster/pause diagnostic; it does
  not attempt to override the game's combat restrictions.

## Weapon and ability pickup locations (NEW seeds only)

Set pickup_checks: true (default). 18 one-time bonus locations are added: one
per mapped weapon/ability. A genuine native source interaction sends its check,
including when the AP item was already received, or when the experimental AP
pickup lock prevents vanilla unlock. Multiple instances of the same gun do not
give extra AP checks. AP item delivery, finale assistance, opening loadout,
ammo-only pickups and inventory ownership recovery do not count.

| Seed settings | Locations |
| --- | ---: |
| Core, pickup checks disabled | 161 |
| Core + pickup checks | 179 |
| Experimental extras, pickup checks disabled | 175 |
| Extras + pickup checks | 193 |

The new source hooks are verified in the supplied managed Mouse.dll
(UsablePickupWeapon.Use and UnlockAbility.UnlockPlayerAbility). Not all source
placements have been playtested. Consequently these are **filler-only bonus
checks**, excluded from advancement/useful placement, so no player depends on an
unverified pickup to finish. 18 extra non-useful filler items are guaranteed even
with all schematic weights. Actual source events send immediately (do not hold
checks merely because a clue or ability is missing).
This avoids false claims of reachability, including when a vanilla skill source
is hidden because AP already granted the skill. If it can be interacted with
later, including in a native level replay, it can still count. The live client
never infers acquisition from ownership alone.

To use new pickup locations, replace mouse_pi_for_hire_live.apworld and generate a
new seed. Old rooms cannot acquire additional locations after generation.
Use the new client AND native plugin for mapping-11 rooms. Setting pickup_checks
false retains the legacy location counts.

## Performance changes

- Cached native reflection metadata and enum mapping; capped grant bursts;
  idempotent permanent grant retry with cooldown.
- Supply journal outcomes cached per verified room/campaign; at most 8 old
  receipt files loaded per tick instead of reopening all journals continuously.
  Claims still use CreateNew and durable flush before mutation.
- Preparse and sort supply IDs only when the authoritative heartbeat changes.
  Inventory recovery collects up to 32 entries and appends a batch per tick,
  preserving actual observed collectibles. Game and desktop use transient,
  coalesced heartbeats with immediate publication on changed contents.
- Client skips unchanged log files, reuses receipt/clue sets for location
  requirements, and avoids identical table redraws.
- Hub finale trace remains off by default. Installer disables only an exact
  retired MousePI.Discovery.dll basename when present, with a reversible
  renamed backup. To retain it, run install-live.ps1 with -KeepDiscovery.
  Live checks use room-scoped Live journals, not Discovery logs.
- SLOW_TICK reports ticks >=40 ms at most once per 15 seconds. If lag remains,
  send the newest MousePI-live report and BepInEx LogOutput.log and indicate
  whether it is periodic stutter or continuous low FPS.
- No Unity FPS measurement or in-game C# compile/run was performed here.

See EDGE_CASES.md for detailed test coverage and known gaps.

## Install
1. Close the old client and game, back up saves, extract this ZIP to a new folder.
2. Double-click Install Live Plugin.cmd; paste the folder containing MOUSE.exe.
   The script compiles against your local BepInEx/Unity references; .NET 8 SDK
   and a working BepInEx 5 install are required. It replaces the Live plugin.
3. Replace mouse_pi_for_hire_live.apworld in Archipelago/custom_worlds.
   Put **one** of the provided YAMLs into Players, plus the other players' YAMLs:
   - MousePIForHire_Test.yaml: first smoke test, starts with traversal abilities,
     weapons and two of each supply. No restrictions or DeathLink.
   - MousePIForHire_FeatureTest.yaml: finale gate and DeathLink enabled.
     Requires another DeathLink-enabled player for meaningful DeathLink testing.
   - MousePIForHire_LogicTest.yaml: experimental native traversal restrictions,
     non-local Multi Jump, no DeathLink or native finale hook by default.
   - MousePIForHire.yaml: ordinary AP clue logic, supplies, vanilla teaches/pickups.
4. Generate and host a NEW seed; Launch Client.cmd, enter server/folder/slot,
   Connect, launch the game (manually if Windows elevation prevents button launch).
5. Start a fresh dedicated campaign; in a playable level wait for UNBOUND,
   choose Bind current campaign, then wait for ACTIVE. Never bind your main
   save. Stop during disconnect, wrong save, errors or unsupported game builds.

## What changed
- 161 legacy core checks / 175 with experimental extras, plus 18 optional pickup bonus checks; 33 fixed pool items
  (18 native weapons/abilities + 15 Case Clues), plus 128 supplies in the
  legacy default pool. Extra collectibles add 14 weighted supplies; pickup bonuses add 18 non-useful fillers.
- No virtual filler generated by default. Spare Supplies (Virtual) remains
  in the old item ID map only for compatibility with data/name lookup.
- Supply weights are options in the YAML. The default weights sum to 128:
  40 Ammo Pack, 32 Cash, 24 Cheese, 16 Armor, 16 Weapon Schematic.
  Extra checks scale these proportions using integer largest remainders.
  All-zero weights fall back to Cash. Schematics are useful, others filler.
- All four traversal items and Case Clues are AP progression; earlier
  conservative traversal rules are unchanged. Other weapons/abilities useful.
- 13 core finale locations (BurnedOffice, Mansion, FairGrounds, Zeppelin)
  require the specified Case Clue count in addition to all four traversal
  receipts. This is now a location-access requirement, not only a goal check.
  The AP fill should not put necessary progression exclusively beyond itself.
  As before, physical check reachability needs full real playtesting.
- Victory: final boss positively observed, server confirmed, traversal
  receipts and configured AP clue requirement met.

## Real supply receipts
| Item | Native reward |
| --- | --- |
| Ammo Pack | Up to 12 rounds for an owned weapon accepted by the game's CanAddAmmo |
| Cash | +25 native cash |
| Cheese | Up to +25 health (clamped by the native maximum) |
| Armor | Up to +25 native armor (max 100, as vanilla pickup code) |
| Weapon Schematic | +1 native schematic |

The exact native methods/types were examined in the user's managed Mouse.dll:
Cash and Schematics properties; Ammunition constructor, CanAddAmmo and
AddAmmo(ammunition, ammoPackageCount); PlayerHealth.SetHealth(health, armor).
The native calls are on Unity's main thread with the verified campaign bound.
A full health/armor/ammo receipt remains pending until it can help. One supply
is attempted per plugin tick; grants are not performed in replay or when a
safe gameplay player isn't ready.

For each AP ReceivedItems history index and item ID the plugin writes a
receipt journal in BepInEx/config/MousePI-Live before the mutation. This is
scoped to AP room and campaign. APPLIED means native readback verified it;
REVIEW or CLAIMED indicates uncertain mutation. These are **never replayed
blindly**, including across reconnect or reload. Do not delete journal files.

**Limitation:** This is conservative at-most-once delivery, not atomic with
a game save. If you reload an older checkpoint after receiving or spending
a supply, the game can roll back the grant but the journal will not duplicate
it. Save at the next normal opportunity. Crash after claim and before grant
can likewise leave a review item. A native save-transaction marker is needed
to recover those cases safely. Permanent weapons and abilities retain their
existing restore behavior. The UI Received items shows Applied N/total and
Review count; pending supplies are not virtual.

## DeathLink (opt-in)
Set death_link: true in YAML. The client advertises AP DeathLink via
ConnectUpdate and sends native local death as a standard Bounce packet.
Incoming Bounced events are deduplicated by source/time; self echoes are
ignored. One remote death may be pending for 25 seconds; duplicates or
additional simultaneous deaths coalesce. Remote death is attempted only
in an active verified campaign with live player, unpaused movement,
positive time scale and unended level, outside the two hub scenes.
The implementation sets health to zero via the native SetHealth and calls
the observed PlayerHealth.Die(DamageTypes.Normal) routine. Deaths initiated
by AP do not emit another DeathLink. Pending remote deaths are dropped on
disconnect/game-session changes or timeout, not replayed later.
**Actual native death flow/cutscene guards are experimental.**

## Finale gate (opt-in native test; updated in v0.8.6)
Set clues_required: 10 (range 0–15) to require that many AP Case Clues.
The APWorld requires all four traversal items as well. With
experimental_finale_gate: true, v0.8.6 replaces only the verified
ToUnlockBMP corkboard variable-arithmetic condition (four specific
CorkB flags, not a native numerical clue count). It additionally verifies
the exact hierarchy, group, persistent trigger event, and burned-office
source-of-truth variable. When the verified campaign has the AP clue
threshold and all four AP traversal unlocks verified in the game, the
native board can run its normal lead sequence. A board recheck invokes
the normal pending condition evaluation once while active, not the
quest or UnityEvent directly. All other conditions retain their results.
Native clue pickups are unchanged; AP clues remain separate tokens.

The original EndLevel barrier in the bound hub also requires those AP
clues and traversal unlocks for the exact burned-office destination.

**Experimental early progression warning:** this can offer the native
burned-office lead before all vanilla clue quests are completed. It does
not force the rest interaction, directly set quest variables, or mark
individual native clues acquired. The game may make earlier story levels
or checks inaccessible after burning the office; this has not been tested.
Back up the test campaign, and do not take the irreversible transition
while other players still rely on unchecked pre-finale locations. Use
the default false setting for ordinary campaigns until verified.

## Shop hints (v0.9.1)

**Existing rooms:** install the new Live plugin and run the updated client.
No world regeneration or save reset is necessary. The current room's
shop_information setting still applies.

- `full` (default): opening the in-game shop automatically scouts all currently
  available mapped collectible offers across the shop's declared collectible
  tabs and creates free, persistent Archipelago location hints. The client
  batches them with LocationScouts create_as_hint=2 (broadcast new hints only).
  The server defaults new ordinary location hints to **Unspecified**; traps
  follow its usual Avoid default. Existing hint statuses, e.g. a receiving
  player's Priority or No Priority, are not changed.
- `classification`: see only the item's class, without publishing item names,
  recipients or automatic hints. Uses create_as_hint=0.
- `hidden`: no scouting or hints.

The native source is the actual game's ShopCollectibleLoader.GetItems()
for each declared collectible tab: its native unlocked-to-buy list is
filtered against real inventory. The game uses the same loader when
generating purchase buttons. Price uses the native existing AvailableCollectible
price, or its tab's base price; real visible button price/label supersedes it.
No global database sweep, guessed assignment, forced tab opening, purchase,
cash change or new location IDs. If a loader is unavailable, the active
collectible buttons are the fallback. Unmapped/disabled, already server-checked,
and locally observed pending/deferred checks cannot trigger a scout. Ammo,
powerups and other ordinary purchases do not represent AP checks.

The client Shop tab shows available offers and AP rewards; selected native
preview annotation is best-effort and independent of hint creation. The
Hints tab now has a **Server hints** list with actual server-provided
item, recipient, location and status. It subscribes to the player's
_read_hints key and loads its initial value on connection, so previously
created hints remain visible, and recipient priority/found changes refresh.
The Messages subtab retains the old manual hint transcript and commands.
Hint creation does not consume hint points or report location completion.
The game still charges its regular cash price if you buy a collectible.

Stock capture is triggered by open/tab/purchase-refresh hooks, with a
bounded refresh while open and a closed-shop heartbeat. No need to select
every tab or keep the desktop Shop tab open. Reopening the same shop
uses the cached scout results; server-side new-only creation handles
reconnects. Actual server hints are intentionally persistent after closing.

### Shop smoke test
1. In the existing bound campaign (full mode), open a shop with unpurchased
   collectibles. Wait a few seconds. The desktop Shop tab should show
   current offers; the Hints / Server hints list and other relevant AP
   clients should show real hints, ordinarily Unspecified.
2. Close and reopen the shop; no duplicate hint spam or charges. Manually
   mark a hint Priority from the receiving player's AP client; reopening
   does not reset it. Purchase a collectible as usual and confirm Found.
3. Check that ammo and ordinary purchases don't create hints; no collected,
   unmapped, or disabled location is hinted. Buy one mapped collectible and
   verify its location check and item delivery.
4. Test reconnect while the shop is open, and the classification/hidden
   options in separate rooms. If empty, send SHOP_API_READY / SHOP_OPEN /
   SHOP_SCAN / SHOP_STOCK_ERROR and shop-stock.tsv with the shop open.
5. Native compilation, Unity shop behavior and live server integration
   still need the real Windows/in-game smoke test.

## Playtest in this order
1. Use Test YAML: verify all six starting permanent items; watch Received
   items for cash and schematic receipts. 2x Cash should add 50; 2x
   Schematics should add 2. Spend/fire/take damage naturally; pending
   ammo, cheese and armor should apply when the game can accept them.
   At a full bar they should stay pending.
2. Save normally, then reload the same campaign. Check permanent
   items restore; already-applied supply receipts must not duplicate.
   If using an older save, supply loss on rollback is a known limitation.
3. New FeatureTest room: confirm both slots have DeathLink enabled.
   Die naturally; the other player should receive exactly one event.
   Have the other player die; verify the normal MOUSE death/loading flow,
   with no echo. Test only after ACTIVE, in ordinary combat.
4. For the finale test, use a fresh room with the native gate enabled
   and a remote partner; hold back enough clues to be below threshold.
   Reach the story's ordinary rest objective. Make a backup before sleeping.
   At the point of no return, attempt the native rest. Expect the exact
   FINALE_BLOCKED log and WAITING message if the hook is reached.
   Send remaining clues; expect FINALE_RELEASED and the vanilla transition.
   If an animation, quest, or game state is stuck, do not force any debug
   transitions. Stop and send the report.
5. If the native finale begins below threshold, client still holds the
   13 AP finale locations. Send log with FINALE_TRANSITION_PROBE and/or
   FINALE_REST_OBJECTIVE so we can identify the real native route.
6. Use LogicTest in a separate test room for the movement gate pilot.
   Don't mix experimental feature tests until each works individually.

## Known verification limits
All Python mock-world and local fake WebSocket/IPC regression tests passed.
Shop scouts, reveal modes and cross-game name resolution also passed
local fake server tests. Actual Archipelago generation not run in this workspace. C# source is
build-specific (verified Mouse.dll MVID), but compilation and Unity tests
must be performed against your game/BepInEx installation. We are not yet
claiming complete physical reachability, actual native feature success, or
safe early story skipping. Report errors and game logs in
BepInEx/config/MousePI-Live; do not share a normal save or try unsupported builds.

## v0.8.4 live troubleshooting
The previous supply temp filenames exceeded the Windows path limit *after* native mutation was attempted. The commit now uses a short same-directory name, with bounded sharing retries and readback reporting on failure. Existing CLAIMED/REVIEW entries remain uncertain and are never replayed. Verify a newly received supply (not an old receipt). Shop capture now tries active collectible components under the active shop tab/controller; if it remains empty, leave the shop open and capture the new SHOP_OPEN/SHOP_SCAN report entries and shop-stock.tsv. Do not delete existing bindings, receipt journals, or client state. The Windows native changes are uncompiled in the development environment; run the installer.


## Historical v0.8.5 finale discovery
v0.8.5 was a diagnostic build, not the actual native clue-gate override. No
native clue grant, story flag write, forced event, quest skip, or fake check
has been added. Existing experimental finale gate is unchanged. The AP
clue counter is labeled explicitly in the desktop client.

On the same disposable campaign, close game/client, extract over the
existing package, run Install Live Plugin.cmd again, connect the client,
start MOUSE and confirm ACTIVE. Keep client state and BepInEx binding and
receipt files. No new seed/APWorld needed for this diagnostic.

1. Go to the hub. Open the corkboard and wait 5 seconds.
2. If an actual clue is available to attach, attach it normally.
3. Close and reopen the board, try the normal rest/office action if offered.
4. If AP clues arrive meanwhile, repeat the board/rest test. Do not force
   any quest or manipulate the save. If the action is not offered, report that.
5. Send the newest BepInEx/config/MousePI-Live/MousePI-live-*.tsv report
   (FINALE_TRACE_* rows), plus BepInEx/LogOutput.log if a hook fails.
   Include whether the board/rest was offered and native/AP clue counts.

Read-only probe: exact build-validated method hooks, registered condition
object results by value, serialized condition groups, variable IDs and
expected values, persistent UnityEvent target/method names and argument
metadata, hub scene transition candidates, and native clue inventory count.
No UnityEvent invocation or extra native condition evaluation is performed.
Trace runs only in verified bound hub scenes, deduplicates and caps output.
The game DLL exposes methods but not the scene's serialized trigger values;
the report is needed to identify the exact finale condition before overriding it.


## v0.8.6 playtest
Keep the same AP room and bound test save. Back up the save before the
native finale; close the game and client, extract over the existing
package, rebuild with Install Live Plugin.cmd, reconnect and start MOUSE.
Confirm ACTIVE. In the hub, open the corkboard and wait 5 seconds.
With AP clues >= threshold and all four traversal unlocks verified, look
for the normal burned-office lead. If it appears, send a screenshot and
the newest report with FINALE_GATE_READY, FINALE_GATE_EVAL and
FINALE_GATE_RECHECK (if applicable). Do not rest yet until earlier checks
are safe or a disposable rollback test is planned. A normal lead may still
need its native resolution interaction. No new seed required.
