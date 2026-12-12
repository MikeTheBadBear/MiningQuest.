# The Mining Quest

Version **2.13** separates persistence responsibilities, bounds shutdown, fixes reconnect/reload lifecycle races, and improves tree and saved-definition caching. All four engineering areas were reassessed against current tests and measured server workflows. The 15,000 quest combinations, wording, saved work, and prior releases are retained. See the [2.13 engineering and verification report](docs/release-2.13.md); the [2.12 report](docs/release-2.12.md) remains available as historical evidence.

## Build and install

Build and check with Java 21 and Maven 3.9+: `mvn -o -B verify`. The shaded output is `target/the-mining-quest-2.13.jar`; the same prebuilt JAR is included at [releases/the-mining-quest-2.13.jar](releases/the-mining-quest-2.13.jar). Copy that JAR to a Paper, Spigot, or Purpur server's `plugins` directory and restart. Back up the existing data folder before the schema 5 upgrade. Keep all server edits and player data; see the 2.12 operational notes below. SQLite and Gson are bundled. Install Vault and a compatible economy provider to pay money quests and level bonuses. The plugin still loads without them and leaves money work ready without consuming deliveries.

The Spigot 1.21.10 API is the compile target. Paper's documented runtime requirement is Java 21 through 1.21.11 and Java 25 for 26.1 onward. Minecraft 26.3 Paper and Purpur builds are experimental. A successful compile or server boot alone does not prove gameplay compatibility.

## Campaign data

There are 75 editable files in `src/main/resources/quests/`, one per level. Each level has 30 slots: 10 mining, 10 shovel, and 10 tree jobs. The first 20 slots have seven variants and the remaining 10 have six: 200 variants per level and 15,000 overall. Each has a title, request, acceptance and completion dialogue, work, optional delivery, and reward. The first five jobs per category are Easy, followed by two Medium, two Hard, and one Very Hard. Work scores and price bands remain unchanged from 2.11. No premade location or NPC is required. The editable files are copied to the plugin data folder, and the single `quests.yml` file can override any of them. Startup and `/mq admin reload` validate all definitions; a failed reload retains the active catalog.

### Editing any quest with YAML

On first start, the plugin creates `plugins/TheMiningQuest/quests.yml`. Its `quests:` mapping starts empty. Add any of the 15,000 stable IDs shown in the book or `plugins/TheMiningQuest/quests/level-NN.json`; you can list one ID or all 15,000 in the same YAML file. Only the fields you include override the editable JSON base. For example:

```yaml
quests:
  L01-S04-V07:
    title: "My Stone Job"
    description: "Mine 10 stone blocks to patch up a wall."
    objective:
      count: 10
    reward:
      min: 30
      max: 32
```

You can edit the title, description, acceptance and completion dialogue, difficulty, objective type/material/count, delivery material/count, and reward type/min/max/item/command. Use `delivery: none` to remove a delivery. IDs, levels, slots, variants, and categories are fixed to protect campaign structure. Prices must fit the chosen difficulty's cap. Run `/mq admin reload` after editing; unknown IDs, duplicate or misspelled fields, invalid values, or malformed YAML reject the entire reload. Existing personal assignments keep their saved work, reward, and progress; newly created assignments use the edited catalog.

The campaign has 15,000 distinct objective-and-delivery combinations and requests. Different IDs, difficulty labels, or prices do not count as different work. Common tree species can require logs, crafted planks, or sticks; whole-tree and individual-log objectives can vary between variants. Beginner material limits, difficulty work bands, and effort-based rewards still apply. Version 2.11 gives the jobs readable project titles and short requests about repairs, tools, furniture, and supplies. Titles name the job rather than encoding its quantities. Delivery appears once, and the placed-block, planted-tree, tool, and whole-tree rules appear on the overview page.

`src/main/resources/quest-writing.json` contains the material-specific writing briefs. `tools/rewrite_quest_wording.py` applies those briefs to the retained 2.10 mechanics without changing work or reward values. `tools/generate_quests.py` also uses those briefs, so regenerating the catalog does not bring back the old repeated wording. The runtime writer uses each saved job's own quantities when updating older assignments.

When upgrading from a shipped 2.5 through 2.10 catalog, startup replaces catalog definitions only when they exactly match those releases. Custom JSON edits and `quests.yml` remain untouched. A separate transaction updates only the title, request, and dialogue of saved assignments that exactly match shipped definitions. It writes the request from each job's saved requirements, including jobs from older balance versions. Requirements, deliveries, prices, payout state, active/completed flags, progress, instance IDs, and reservations stay intact. Custom saved definitions remain untouched. Admin-authored overrides can deliberately duplicate work; the uniqueness guarantee applies to the shipped base. Back up `plugins/TheMiningQuest/` before updating a live server.

Each player gets a persistent personal assignment for all 30 slots in their current level, with a unique instance UUID. A unique per-level mix signature prevents two players from receiving the same initial set. Money is rolled once at assignment creation and never rerolled on abandon. Only one active quest is allowed. An authored variant can be reserved by one active player at a time. If the assigned variant is busy, the player reviews and confirms a changed variant. When all authored variants for that slot are active, the plugin offers a generated overflow job that also requires confirmation. This supports concurrent players across the campaign, including crowded slots, but overflow jobs are generated and are not part of the 15,000 authored catalog target.

The 31-page book has one overview and one compact page per quest. The 30-segment bar shows completed slots in green and remaining slots in red. Quest slots must be completed in order: Quest 1, then Quest 2, through Quest 30. Later slots are shown as locked and `/mq accept <slot>` rejects attempts to skip ahead, including changed-job confirmations. A player advances only after completing all 30 distinct slots. Existing out-of-order active work from older releases is paused on startup until its earlier slots are finished; recorded work progress remains saved. Level bonuses are fixed and configured separately. Level 76 is the final state after level 75.

## Changing prices

Edit `plugins/TheMiningQuest/config.yml` on the server, then run `/mq admin reload`. Every setting has an explanation in that file. Set each `reward` tier to an inclusive `[minimum, maximum]` of whole dollars. For example, `easy: [50, 100]` keeps all newly assigned Easy money rewards between $50 and $100. The authored quest price progression is scaled into that range. Tier caps still apply: Easy $1–200, Medium $201–600, Hard $601–10,000, and Very Hard $3,001–10,000. Set both endpoints equal for a fixed tier price.

For a particular money variant, add its book/JSON ID under `reward.quest-overrides`, for example `L01-S01-V01: [75, 75]`. That price setting takes priority over the tier setting when a new assignment initially selects the variant. It can be a fixed amount or a range, but must remain within the quest's difficulty cap. The plugin rejects invalid or unknown IDs at startup or reload. Edit authored money, item, or command reward definitions in `quests.yml` or the level JSON; `config.yml` controls money payout mapping only. `level-bonus.base` and `level-bonus.per-level` set the separate fixed payment after all 30 slots; a level's bonus equals `base + per-level × completed level`.

Money is rolled and saved when each player's 30 personal assignments for a level are first created, often when they open the book. Changed prices only apply to assignments created after the reload, including future levels and new players. The historical 2.8 balance migration rerolled some untouched inactive assignments; 2.11 preserves saved mechanics and payouts while refreshing shipped wording. Price edits do not alter saved payouts or bonuses already queued. The database filename setting needs a full restart and does not move existing player data.

## Playing

- `/mq` or `/mq quests`: open the personal interactive book.
- `/mq accept <slot>`: accept a current-level slot.
- `/mq confirm <token>`: confirm a changed job shown by the book.
- `/mq active`: show active work, delivery, reward, and status.
- `/mq progress`: show the level and 30-slot progress.
- `/mq turnin`: submit work and full delivery, then receive the reward.
- `/mq abandon`: reset unfinished work and release the active variant, retaining the original reward roll.
- `/mq help`: list player commands.

Only successful uncancelled Survival block breaks made with the appropriate pickaxe, shovel, or axe count. Player-placed blocks, generated player trees, and blocks moved by pistons are tracked as tainted. A whole tree requires a bounded scan of one supported natural species with a ground root and nonpersistent leaves, followed by every recorded log being broken by one player. Supported species are oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, and pale oak. External world-edit plugins that bypass Bukkit events can defeat provenance tracking; coordinate with those plugins before relying on this for abuse prevention.

The full item delivery is checked before any removal. Items acquired before work is done never finish the quest by themselves. For money, the plugin first checks Vault availability, then records an in-flight payout, removes a complete delivery, and calls the provider. It never automatically retries an interrupted or ambiguous payout. Such payouts require an admin to inspect the economy ledger and reconcile them. Level bonuses use the same in-flight rule.

## Administration

`miningquest.admin` defaults to server operators. Player targets accept a full UUID or a case-insensitive username known to the server, including previously joined offline players. Unknown names and ambiguous cached names are rejected; a full UUID remains usable even if its name is unknown.

- `/mq admin uuid <player|uuid>`: find a player's UUID, displayed as `UUID (username)`.
- `/mq admin inspect <player|uuid>`: inspect level, active slot, payout state, and unpaid bonuses.
- `/mq admin reload`: validate and load edited definitions and settings.
- `/mq admin stats`: view database queue, processing, rejection, failure and commit counters without waiting for a database query.
- `/mq admin release <variant-id>`: reset an unfinished active reservation.
- `/mq admin setlevel <player|uuid> <1-76>`: correct the current level.
- `/mq admin setprogress <player|uuid> <slot> <count>`: correct active work only.
- `/mq admin reconcile <player|uuid> <slot> paid|unpaid`: resolve an uncertain quest payout after checking the economy ledger and inventory.
- `/mq admin reconcilebonus <player|uuid> <level> paid|unpaid`: resolve an uncertain level bonus.

Tab completion filters command names, slots, levels, confirmation tokens, payment states, and variant IDs by the typed prefix. Admin player suggestions show `UUID (username)` and match either a username or UUID prefix. A selected label works directly in commands and keeps the following numeric arguments in the correct position. For example, `/mq admin uuid Fixit` finds a known player's identity and `/mq admin inspect Fixit` inspects it. Lookup uses server-known identities without a remote profile request.

Administrative changes and uncertain payouts are logged. Marking an uncertain payout `unpaid` permits a new attempt; only use it after proving the earlier transaction did not pay. Player-level bonus payments remain queued if Vault is unavailable.

## Storage and verification

SQLite is the default and runs on a dedicated single database worker. Schema version is stored in `PRAGMA user_version`; migration 1 creates players, assignments, reservations, completions, placed-block provenance, tree sessions, and bonus payout state. Migration 2 adds unique personal mix signatures and backfills existing assignments. Migration 3 records trees damaged before a whole-tree job begins. Keep regular backups of the plugin data folder. Seven days without progress resets an unfinished active job. A restart converts any in-flight payout to `UNCERTAIN` for manual reconciliation.

Run `mvn test` for catalog balance and prices, global workload uniqueness, command completion and identity lookup, YAML overrides and validation, saved-assignment retention, concurrent reservations, strict slot order, 30-slot advancement, one-page book text, saved-data migration, persistence, expiry, provenance/tree tracking, full-delivery atomicity, and duplicate payout tests. `tools/audit_quest_copy.py` checks all 15,000 quests against the retained 2.7 JAR for stable IDs and categories, beginner counts, readable descriptions, work bands, and fair authored payouts. `python tools/audit_quest_uniqueness.py --check` independently rejects repeated objective/delivery combinations or requests anywhere in the catalog. `tools/boot_test.ps1` runs a local startup check against a test server JAR; `tools/player_flow_test.ps1` can run the focused `tools/sequence_smoke_bot.js` player check.

Local checks on 2026-09-29: startup reached `Done` and loaded the catalog on Paper, Spigot, and Purpur at both 1.21.10 and 26.3. The 26.3 Paper and Purpur builds were beta/experimental. A headless 1.21.10 Paper player opened the book, completed natural Survival work, saw the no-economy hold, and later completed two Vault/EssentialsX payouts with exact balance changes. One of those turn-ins required three dirt and rejected a two-item delivery without removing it. A live invalid catalog reload was rejected while existing quests stayed usable, followed by a successful valid reload. The available headless client rejected Minecraft 26.3 as an unsupported protocol, so no 26.3 player flow was verified. No long-running 300-player server load test or live whole-tree gameplay test was performed; the 300-claim and tree checks are isolated tests.

Version 2.6 checks on 2026-09-29: all 18 Maven tests passed. A Paper 1.21.10 boot with the full original 2.5 catalog upgraded exactly 15,000 entries and validated them. Another boot with copied older SQLite data refreshed those 15,000 files and 30 saved player assignments. A boot with one edited title preserved that title and refreshed the other 199 entries in its level. A headless player was refused `/mq accept 5`, accepted Quest 1, and was refused Quest 2 until Quest 1 is completed. The catalog audit found no old invented landmark names and confirmed all non-text quest fields still match 2.5. This version was not player-flow tested on 26.3.

Version 2.7 checks on 2026-09-29: all 19 Maven tests passed and the catalog audit checked every one of the 15,000 rebalanced variants. A separate Paper 1.21.10 test server copied from a 2.6 installation booted the 2.7 JAR, validated all 15,000 definitions, updated 14,999 unchanged old catalog entries and 29 unaccepted player jobs, and preserved one custom catalog edit and one active assignment. Its saved Quest 4 became Easy with eight natural stone blocks and a $29 payout. A headless player opened the 31-page book; its Quest 4 page showed Easy mining, nine natural stone, no delivery, a $29 rolled payout, and the lock on Quest 1. The page texts were also checked against a conservative 14-line book estimate. This does not prove in-game pixel-perfect layout on every Minecraft client, and 2.7 has not been player-flow tested on 26.3.

Version 2.8 checks on 2026-09-29: all 22 Maven tests passed. The independent audit checked every one of the 15,000 variants against actual work scores and authored payout ranges: Easy 6–27 points and $17–$84, Medium 55–119.35 and $213–$492, Hard 135–518.75 and $654–$2,672, Very Hard 625–1,879.5 and $3,031–$9,680. The packaged JAR contained all 75 current JSON files and the exact 2.5, 2.6, and 2.7 definition manifests. A copied Paper 1.21.10 installation upgraded 14,999 untouched 2.7 catalog entries and 58 inactive zero-progress player jobs while preserving one custom catalog entry, two protected jobs, every instance ID, and all saved state. A headless player opened the 31-page book and saw a Very Hard copper order for 250 natural blocks plus 83 raw copper at $3,197; a second player was refused Quest 5 and Quest 2 until Quest 1 is finished. The source and packaged content were checked, but 2.8 has not been player-flow tested on 26.3.

Version 2.9 checks on 2026-09-30: all 28 Maven tests passed, including partial and full 15,000-ID YAML overrides, duplicate-key rejection, and saved assignments surviving a catalog swap and restart. `tools/verify_release_jar.py` checked the shaded 2.9 JAR, all 75 JSON files, `quests.yml`, and the three legacy manifests. A copied Paper 1.21.10 server loaded 2.9 and validated all 15,000 variants. `/mq admin reload` accepted valid YAML and rejected duplicate keys while retaining the previous catalog; a new headless player's saved quest title came from that prior valid YAML after the rejection. The copy retained all 75 JSON files and all 120 preexisting assignment rows, along with all other preexisting SQLite rows. This checks startup, reload, and assignment creation on Paper 1.21.10; it does not establish a full gameplay or load test for 2.9.

Version 2.10 checks on 2026-10-01: all 36 Maven tests passed. Two independent audits confirmed 15,000 distinct workloads, titles, and descriptions, stable IDs and categories, and valid effort bands and payouts. `tools/verify_release_jar.py` checked all 75 JSON files, YAML, five legacy manifests, version metadata, identity lookup, and bundled dependencies. A copied Paper 1.21.10 server upgraded 14,998 untouched definitions and preserved one custom definition, YAML, config, language, all 150 preexisting assignments, and every other preexisting SQLite row. A headless operator verified offline and online username lookup, `UUID (username)` output and command targets, prefix-filtered suggestions, numeric and payment arguments after the label, unknown-name rejection, and a correction using a new test identity. Duplicate YAML keys rejected a live reload; restoring valid YAML allowed a successful reload. The retained 2.10 JAR was the tested server artifact. This verifies upgrade and command behavior on Paper 1.21.10; it is not a full 15,000-quest gameplay run or a load test.

Version 2.11 checks on 2026-12-01: all 40 Maven tests passed, including a comparison of all 15,000 rewrites with the 2.10 mechanics, coverage for every editable material, a default-font book-row estimate, single hand-in text, and a text-only migration of active, completed, uncertain, and older saved jobs. Both independent catalog audits passed. The inspected JAR includes all 75 JSON files, YAML, writing briefs, and six legacy manifests. A copied Paper 1.21.10 server updated 14,999 shipped definitions and 148 saved requests while preserving one custom base definition, two custom saved definitions, YAML/config/language files, every existing assignment's requirements and reward values, progress, instance IDs, and reservations. A headless player received a 31-page book with readable titles, rewritten requests, a single hand-in, and an Accept button. `tools/verify_wording_paper_copy.py` compared every saved field after shutdown. This checks the copied-server upgrade and actual book packets; it is not a full campaign playthrough or a visual check with every client font or resource pack.

## 2.12 operational notes

Replacement offers now save their own fixed reward quote. Confirming an item or command offer cannot inherit the previous money amount. Existing saved assignments retain their approved amounts; this release does not guess how to rewrite previously confirmed custom rewards.

The database uses schema 5. Back up the world and plugin data together before upgrading. Older JARs remain available, but 2.11 cannot open a schema 5 database; binary rollback alone is insufficient. Never overwrite newer live progress with a test fixture or an old snapshot.

Tracking fails closed if provenance cannot be saved. `plugins/TheMiningQuest/provenance-unsafe.lock` exists while tracking is running and is removed after a safe shutdown. An interrupted shutdown or tracking error retains it and blocks quest enable on restart. Check the log, back up the affected state, and audit/restore world and quest provenance consistently before removing a genuine unresolved marker. Pending or uncertain money, item, command, and bonus payouts still require explicit admin reconciliation rather than automatic retry.

Development checks: `mvn -o -B test package`, `mvn -o -B spotbugs:check`, the catalog audits, and `tools/verify_release_jar.py`. GitHub CI runs `mvn -B verify` and the audits, and retains test, coverage, static-analysis and workload reports. Newly introduced Maven plugins must first be downloaded when populating an offline cache. Do not run Maven clean: target contains the publishing checkout and disposable server fixtures.


## 2.13 operational notes

Schema 5 and existing payout states remain unchanged. `QuestStore` is now an asynchronous facade over assignment, reservation/offer, payment, bonus, provenance and migration services. The worker owns JDBC resources and transactions. Queue admission remains bounded to 2,048 waiting requests; commit batches hold at most 64 independently isolated operations. Futures acknowledge committed work. A fatal database/commit failure quarantines the worker and fails accepted futures.

Database shutdown has a five-second caller deadline. A stalled drain or interrupted shutdown fails pending work, retains the provenance safety marker, and prevents late success acknowledgement. JDBC cleanup stays on its owner thread; an uncooperative native operation can outlive the deadline, so a timeout requires the same world/provenance audit described above. Startup database, wording migration and sequence-repair waits each have a 30-second deadline. These bounds do not limit the server's entire startup or shutdown.

Main-thread dispatches and catalog reloads have explicit owners. Disable cancels queued dispatches and prevents late reload publication. Repeated reload requests share one in-progress load; malformed runtime settings leave the valid snapshot active. Session epochs prevent an old database response from recreating an offline player's cache or replacing a newer reconnect's state.

Tree snapshots are invalidated near relevant placements and growth rather than for every placement in the world. Bounds, species checks, next-tick confirmation, and placed/planted provenance protections remain enforced. Saved definition parsing uses a bounded cache keyed by the exact saved JSON, so changed custom definitions cannot reuse stale parsed data.

`mvn -o -B verify` now enforces per-class coverage for lifecycle/cache components (90% lines, 80% branches) and the extracted persistence services (90% lines, 70% branches), alongside formatting, strict compilation, tests and SpotBugs. These are selected critical paths, not an aggregate coverage claim. See the release report for the 109-test result, actual provider failure/recovery, sustained persistence work, connected-client measurements, reproduction commands and remaining limits.
