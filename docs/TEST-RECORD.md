# EconHealth test record

This is the release test record. Command examples use local runner fixtures. In the examples, `test-lab` stands for the folder containing those fixtures.

## Which threads read balances

Vault's `hasAccount(OfflinePlayer)` and `getBalance(OfflinePlayer)` methods do not promise that implementations are safe to call from other threads. EssentialsX's Vault provider can create an account when a balance is requested for a missing user. EconHealth checks that the account exists before asking for its balance. [Vault economy API](https://github.com/MilkBowl/VaultAPI/blob/1.7/src/main/java/net/milkbowl/vault/economy/Economy.java) and [EssentialsX provider source](https://github.com/EssentialsX/Essentials/blob/2.x/Essentials/src/main/java/com/earth2me/essentials/economy/vault/VaultEconomyProvider.java).

| Option | What we considered |
| --- | --- |
| Run every Vault read on an async worker | This would free the tick thread, but the test covers one provider and does not establish a guarantee for other providers, live player changes, or every account state. |
| Run all reads in one tick | A provider can read from disk. Thousands of calls in one tick can delay the server. |
| Spread reads over ticks | Take at most 32 accounts per batch and stop starting more reads after about 2 ms of work. Use the global scheduler for offline accounts and the owning entity scheduler for online players. A slow individual call can still take longer than that budget. |

EconHealth uses the third option. The count and time limits apply to the work started by each global batch. If a scheduled player read cannot finish, EconHealth keeps the previous complete snapshot and tries again at the next interval. The async database task uses the captured plain balance records. Stage 2 called Paper's `getOfflinePlayers()` at every collection. The performance round moved it to startup. Paper exposes no paged form of that call. [Paper scheduler guide](https://docs.papermc.io/paper/dev/folia-support/) and [Paper player enumeration Javadoc](https://jd.papermc.io/paper/26.3/org/bukkit/Server.html#getOfflinePlayers()).

## EssentialsX async read experiment

On Paper 26.3 build 272 with Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+28-f8724e2, a temporary probe collected 512 simulated offline player handles on the tick thread. A single Paper async task then ran 50 passes. Each pass checked `hasAccount` and read `getBalance` for every sampled account, comparing the result to the seeded balance. All 25,600 pairs returned the expected result without an exception. The worker confirmed that it was off the primary thread and took 3.03 seconds. The test used existing offline accounts with stable balances. It did not cover active players, concurrent changes to those balances, or the provider path that creates a missing account.

## 5,000-account measurement

The Paper test used an isolated world with 5,000 simulated saved player records and matching EssentialsX accounts. Balances repeated from 1 through 20, and every second player had an older login. The exclusion list used one name with different capitalization and one UUID. The server ran on Windows with an AMD Ryzen 3 5300U, Corretto 25.0.5.1, and a 1.5 GiB Java heap. Both samples were taken after EssentialsX had migrated its files, with no connected players. A Gradle build overlapped part of the first sample. The second sample ran after another server restart, with the async probe active briefly at startup.

| Measurement | First sample | Second sample |
| --- | ---: | ---: |
| Listing 5,000 players on the tick thread | 25.189 ms | 20.170 ms |
| Collection batches | 4,998 ticks | 4,727 ticks |
| Total tick-thread time in collection batches | 57,689.302 ms | 15,657.450 ms |
| Slowest collection batch | 119.376 ms | 30.083 ms |
| Average over the listing tick and collection batch ticks | 11.55 ms per tick | 3.32 ms per tick |
| Estimated average over the then-default ten-minute interval at 20 TPS | 4.81 ms per tick | 1.31 ms per tick |

The estimate divides the measured listing and collection work by 12,000 ticks. It excludes SQLite work on the async scheduler and the idle scheduling checks. Both runs missed the 1 ms average target in effect at the time. The time budget limits when EconHealth starts another account read, so an individual call can still delay a tick. These samples describe an offline file-backed setup. Live player load remains unmeasured.

The first SQLite snapshot contained 4,998 balances totaling 52,493. The median was 11 and inactive money was 24,997. The EssentialsX console command `essentials:eco give Account0001 7` then changed that player's balance from 2 to 9. After restart, the new snapshot totaled 52,500 and the initial snapshot remained. An artificially expired snapshot was removed during startup. The cutoff was also covered by a unit test. The test server was not left running for 24 hours.

## Storage

Paper and Folia 26.3 provide SQLite JDBC 3.49.1.0 at runtime. The plugin JAR contains no SQLite driver. The compatibility build runs standalone tests with SQLite JDBC 3.42.0.0, the version provided by Paper 1.20.1. [Paper SQLite documentation](https://docs.papermc.io/paper/dev/using-databases/#sqlite).

One transaction replaces the latest balances and writes the aggregate row from those same balances. Readers keep seeing the previous complete snapshot until the transaction commits. Excluded names are compared without case, and UUIDs also work. The `last_seen` column stores the player's last login time because the spec defines inactivity by when a player last joined. Timestamps are UTC epoch milliseconds. The three tables are `snapshots`, `balances`, and `alerts`. Startup and the daily cleanup remove expired rows from `snapshots` only.

## Folia test

On Folia 26.3 build 30, VaultUnlocked 2.20.3 and OpenEco 1.7.0 registered a Vault-compatible economy. EconHealth saved an empty snapshot before the three test accounts were seeded. After restart it kept the first row and saved all three balances, totaling 35 with a median of 10 and inactive money of 10. The final JAR repeated that result. A separate run put a directory at the database path and verified that EconHealth logged the path and SQLite error, then disabled itself while Folia continued starting. These tests used offline accounts. EssentialsX's project currently lists Folia as unsupported, so the EssentialsX read experiment used Paper. [EssentialsX compatibility](https://essentialsx.net/downloads), [VaultUnlocked](https://modrinth.com/plugin/vaultunlocked), and [OpenEco](https://modrinth.com/plugin/openeco/version/1.7.0).

## Stage 2 follow-up

### How much work lands on a tick

The figures below include one player-listing tick and the batch ticks from the original runs. The window is the equivalent duration at 20 ticks per second. It excludes time before the listing starts and the async SQLite write after the last batch.

| Original run | Collection window at 20 TPS | Average within the window | Slowest measured tick |
| --- | ---: | ---: | ---: |
| First | 4,999 ticks / 249.95 s (4 min 10 s) | 11.55 ms | 119.376 ms |
| Second | 4,728 ticks / 236.40 s (3 min 56 s) | 3.32 ms | 30.083 ms |

Those averages apply only to the collection window. The slowest ticks are the batch measurements, which were higher than the listing ticks of 25.189 ms and 20.170 ms. A tick normally has 50 ms for all server work at 20 TPS. The longest measured batch alone exceeded that allowance.

#### Earlier proposal for section 7

The adopted wording is in [Stage 7 benchmark wording](#proposed-section-7-benchmark-wording).

> On a simulated 5,000-account server running at 20 TPS, EconHealth should use at most 5 ms of tick-thread time on any tick during a snapshot collection. Complete the collection within 60 seconds (1,200 ticks), measured from the first player lookup until the last account's balance and player details have been read. Count player listing and online-player callbacks toward the tick budget. On Folia, measure the global thread and each affected region separately. Report the slowest tick and the full collection window. Report the async database write time separately.

### Where collection time went

A temporary profiler ran two consecutive passes over the same 5,000 offline accounts in one Paper 26.3 build 272 process, with Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+28-f8724e2. It reused the same player handles and checked every balance against the expected value. Both passes had zero errors. The probe timed each call and used Java Flight Recorder to count file reads on the Paper tick thread. It listed players once before timing and used its own batches to measure the cost per account.

| Mean work per account | First pass | Immediate repeat |
| --- | ---: | ---: |
| Paper player name | 9.234 ms | 0.390 ms |
| Vault `hasAccount` in EssentialsX | 11.137 ms | 1.800 ms |
| Vault `getBalance` after `hasAccount` | 0.014 ms | 0.005 ms |
| Paper last login | 0.431 ms | 0.355 ms |
| All account work, including player lookup and probe overhead | 20.820 ms | 2.553 ms |

The original async probe averaged **0.118 ms per pair of Vault calls** after repeating the same 512 accounts 50 times. It skipped name and last-login lookups. The two full passes averaged **11.151 ms and 1.805 ms per pair of Vault calls**. That comparison changes the number of distinct accounts and how often each is reused, so it cannot isolate the effect of moving work off the tick thread.

Both full passes read all 5,000 Paper player files and all 5,000 EssentialsX user files on the tick thread. Java Flight Recorder counted 20,000 Paper file-read events and 10,000 EssentialsX file-read events per pass. Time recorded inside those reads fell from 1.93 s to 1.29 s. The entire account path took 104.10 s and 12.76 s of tick-thread time. EssentialsX loads user data during `hasAccount`, and Paper can read saved player data for the name and last login. The trace does not establish how long physical disk access took or separate the costs of opening files, parsing their contents, and JVM or operating-system warm-up. [EssentialsX user cache source](https://github.com/EssentialsX/Essentials/blob/2.x/Essentials/src/main/java/com/earth2me/essentials/userstorage/ModernUserMap.java) and [Paper offline player source](https://github.com/PaperMC/Paper/blob/main/paper-server/src/main/java/org/bukkit/craftbukkit/CraftOfflinePlayer.java).

### Larger collections and scheduling

At one account per tick and 20 TPS, 20,000 accounts would take about 16 minutes 40 seconds and 50,000 would take about 41 minutes 40 seconds. These are estimates before listing, database writes, and any waits or tick delays. One account per tick is a planning scenario. A slow provider or an online-player callback can reduce throughput further.

The Stage 2 collector measured the interval from the start of the last attempt. Polls during an active collection or database save returned immediately. If the interval had already passed by the time the existing run finished, one new collection could start on the next check, usually within one second at 20 TPS. See [collection pacing](#collection-pacing) for the current rule. Repeated server-load notifications reuse the same collector. If a batch fails, the collector waits for any already-scheduled player reads to finish before allowing a new run. The unit tests cover the normal interval, several missed intervals, and a failed batch with an outstanding player read. On Folia 26.3, replaying the load notification twice produced one startup message and one complete snapshot containing the three offline test balances.

### Player listing and the join cache

EconHealth registers the join listener before the startup scan. It holds a list of UUIDs and caches names and last-login times from the latest SQLite balances or from joins. A fresh or imported account without stored metadata may need one lookup during a collection. Later collections use the in-memory value. Imports that happen without a join appear on the next restart or when those players join. Vault does not offer a list of accounts that have never joined the server.

### Manual online-player test

The descriptor sets `folia-supported: true` because the plugin saved valid offline snapshots on a real Folia 26.3 server with VaultUnlocked and OpenEco. The Paper online-player results for the compatibility build are recorded below. To check the same path on Folia, use the steps here.

Run this on a fresh, disposable Paper 26.3 server with Vault and EssentialsX, and repeat on Folia 26.3 with VaultUnlocked and OpenEco. Use two Java Edition accounts and replace `FirstName` and `SecondName` with their actual names. Keep other players out of the test world.

1. In `plugins/EconHealth/config.yml`, change `interval-minutes` to `1` and `exclude-accounts` to `[]` under `snapshot`. Set the top-level `debug` option to `true`. Start the server and connect both clients. On Folia, have the players stand at least 1,024 blocks apart in already-generated terrain. Keep both connected through both collections.
2. In the server console run `eco set FirstName 10` and `eco set SecondName 20`. Confirm both commands succeed. Wait for the next `[EconHealth] Saved 2 balances from 2 known players` line. If you see a row from before the commands finished, wait for the following line.
3. Open `plugins/EconHealth/economy.db` in a SQLite viewer and run the queries below. The two players should have balances of 10 and 20. The latest snapshot should show two holders and total money of 30. Both `updated_at` values must equal the newest `taken_at`. Both `last_seen` values should match the players' recent login times.
4. While both clients remain connected, run `eco give FirstName 7` in the console. Wait for a later `Saved 2 balances` line and rerun the queries. Expect balances of 17 and 20, a new total of 37, and a previous snapshot with a total of 30. Reopen the database in the viewer if it is still showing an earlier result.
5. Fail the test if a connected account is missing, the balances or totals are wrong, the two balance rows refer to different snapshot timestamps, or Paper or Folia reports a thread violation or an EconHealth exception. Also fail if no complete snapshot appears within two minutes of a successful balance command on this two-account server while it is ticking normally.

In the test database, compare the latest snapshot total and holder count with the saved player balances and their timestamps.

The 20,000- and 50,000-account figures were estimates in the Stage 2 follow-up. See [the performance round](#performance-round) for the later server tests. The follow-up did not run the online-client test or reproduce a failed online batch on a live server. The missed-interval and pending-read cases were tested with simulated times and callbacks.

## Paper 1.20.1 to 26.3 compatibility

Paper 1.21.11 build 132 rejected the original JAR after remapping. The following lines appeared before the plugin instance was created. The old JAR also used Java 25 class files. The compatibility build compiles against `paper-api:1.20.1-R0.1-SNAPSHOT` with JDK 21 and `--release 17`.

```text
[ModernPluginLoadingStrategy] Could not load plugin 'econhealth-0.1.0-SNAPSHOT.jar' in folder 'plugins\.paper-remapped'
org.bukkit.plugin.InvalidPluginException: Unsupported API version 26.3
```

The initial Paper 1.20 release lacks the async, global, and entity schedulers. Paper 1.20.1 provides all three, so the same snapshot code can run on Paper and Folia. The descriptor still uses `api-version: '1.20'` because Paper only began accepting patch versions for that field in 1.20.5. [Scheduler API merge](https://github.com/PaperMC/Paper/pull/9360) and [descriptor format](https://docs.papermc.io/paper/dev/plugin-yml/#api-version).

All production calls compile against Paper 1.20.1 and VaultAPI 1.7. The version checks below used Paper API and server archives. The oldest archive checked for the Bukkit commands and SQLite was Paper 1.8.8.

| API or library | Earliest checked availability |
| --- | --- |
| Bukkit `JavaPlugin.getCommand`, `PluginCommand.setExecutor`, `PluginCommand.setTabCompleter`, and `TabExecutor` | Present in Paper 1.8.8 build 445. EconHealth uses these with its `plugin.yml` commands. |
| Paper `BasicCommand` | Paper 1.20.6. Absent from the 1.20.5 API checked here. |
| Paper `JavaPlugin.registerCommand` overload used by the old JAR | Paper 1.21.4. Absent from the 1.21.3 API checked here. |
| Paper global, async, and entity schedulers | Paper 1.20.1. Absent from the initial 1.20 API. |
| Adventure MiniMessage | Bundled in Paper 1.18.2 build 388 and absent from Paper 1.18.1 build 216. Paper 1.20.1 bundles MiniMessage 4.14.0. [Paper MiniMessage issue](https://github.com/PaperMC/Paper/issues/7520). |
| SQLite JDBC | Paper 1.8.8 build 445 already bundles 3.7.2. Paper 1.20.1 bundles 3.42.0.0. [Paper SQLite documentation](https://docs.papermc.io/paper/dev/using-databases/#sqlite). |
| Vault economy API | EconHealth uses VaultAPI 1.7. The server owner installs a Vault plugin or compatible bridge. [Vault economy API](https://github.com/MilkBowl/VaultAPI/blob/1.7/src/main/java/net/milkbowl/vault/economy/Economy.java). |

The same JAR was copied into a fresh test folder for each run. Every run created `config.yml` and `messages.yml` and answered `/econhealth help` and `/ehealth help`. Each run with a provider logged `Plugin started.` and committed the first snapshot in SQLite. Each run without Vault logged the installation instructions and returned them from `/econhealth`.

| Server build | Java used | Economy setup | With provider | Without Vault |
| --- | --- | --- | --- | --- |
| Paper 1.20.1 build 196 | Corretto 17.0.21.1 | Vault 1.7.3-b131 and EssentialsX 2.20.1 | Passed | Passed |
| Paper 1.21.11 build 132 | Temurin 21.0.11 | Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+2-26a5447 | Passed | Passed |
| Paper 26.3 build 272 | Corretto 25.0.5.1 | Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+28-f8724e2 | Passed | Passed |
| Folia 26.3 build 30 | Corretto 25.0.5.1 | VaultUnlocked 2.20.3 and OpenEco 1.7.0 | Passed | Passed |

### Online players

Two headless Minecraft clients stayed connected on Paper 1.21.11 build 132 and on Paper 26.3 build 272. Both servers used Vault and EssentialsX, with the same versions as above. Paper 1.21.11 accepted the clients directly. For Paper 26.3, ViaVersion and ViaBackwards 5.12.3 translated the clients' 1.21.11 protocol. Both test servers bound to localhost and disabled account authentication. The protocol translators were installed only for the Paper 26.3 online test.

| Server | First snapshot | After giving one player 7 | Tab completion |
| --- | --- | --- | --- |
| Paper 1.21.11 build 132 | Balances 10 and 20. Total 30. | Balances 17 and 20. Total 37. | Operators saw `help` and `reload`. Other players saw no suggestions. |
| Paper 26.3 build 272 | Balances 10 and 20. Total 30. | Balances 17 and 20. Total 37. | Operators saw `help` and `reload`. Other players saw no suggestions. |

Both servers kept the first snapshot and recorded two holders, recent logins, and matching balance and snapshot timestamps. The same JAR was used for all eight startup runs and both passing online runs. Connected-player snapshots on Paper 1.20.1 and Folia, native 26.3 clients, account authentication, and other server builds were outside these checks.

### Commands used

The build ran in JDK 21. All 11 classes in the plugin JAR have class-file version 61, the Java 17 format. These Gradle commands passed with 31 tests and zero Checkstyle violations.

```powershell
$taskTools = Join-Path ([System.IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat clean build --warning-mode all --no-daemon
.\gradlew.bat test --offline --rerun-tasks --warning-mode all --no-daemon
```

The original test scripts and each server's `logs/latest.log` were stored under `econhealth-compat` in the local temporary folder. Each command below ran from the repository root and completed with exit code 0.

```powershell
$compat = Join-Path ([System.IO.Path]::GetTempPath()) 'econhealth-compat'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-matrix.ps1') -Target 'paper-1.20.1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-matrix.ps1') -Target 'paper-1.21.11'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-matrix.ps1') -Target 'paper-26.3'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-matrix.ps1') -Target 'folia-26.3'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-online.ps1') -Target '1.21.11' -Attempt '-verified'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File (Join-Path $compat 'run-online.ps1') -Target '26.3' -Attempt '-verified'
```

The scripts started the listed JDK and server JAR for each target with these flags.

```text
java -Xms384M -Xmx1000M -XX:ActiveProcessorCount=4 -Dterminal.jline=false -Dterminal.ansi=false -Dpaper.disableStartupVersionCheck=true -jar <server.jar> --nogui
```

## Economy registration and snapshot history

EconHealth checks the selected Vault economy when the server finishes starting, when Bukkit reports an economy service registration or removal, and after `/econhealth reload`. It combines pending refreshes on the global scheduler and reads the current selection from Bukkit. The first successful connection starts the snapshot and cleanup schedules. A replacement reuses the same schedules and makes a new collection due as soon as the old one finishes. Each collection keeps the provider and currency it started with. If the connection changes before the write starts, EconHealth skips that write. A write that has already started can finish under its original economy. [Bukkit registration event](https://jd.papermc.io/paper/1.20.1/org/bukkit/event/server/ServiceRegisterEvent.html) and [Bukkit removal event](https://jd.papermc.io/paper/1.20.1/org/bukkit/event/server/ServiceUnregisterEvent.html).

The connection line uses the plugin that registered the economy and Vault's currency name. When Vault itself registers a bridge, EconHealth uses the bridge's advertised provider name. An empty currency name is shown as unnamed and excluded from comparisons. [Vault economy interface](https://github.com/MilkBowl/VaultAPI/blob/1.7/src/main/java/net/milkbowl/vault/economy/Economy.java).

The version 1 migration sets SQLite `user_version` in the same transaction that adds the snapshot columns. It leaves old rows readable and their economy fields unknown. New rows store the provider, currency, and time of the first snapshot in the current series. Returning to a previously used provider and currency starts another series. Status and history show the most recent switch while its predecessor is retained. A provider switch cannot produce an apparent gain or loss by comparing two currencies. [SQLite schema version field](https://www.sqlite.org/pragma.html#pragma_user_version).

### Provider fix tests

Each run used the same EconHealth JAR. The provider runs used Vault 1.7.3-b131, XConomy 2.26.3, and ExcellentEconomy 2.8.0 with NightCore 2.15.2 where listed. The test servers used copies of the saved accounts from the earlier provider tests. The timing fixture held back the real XConomy service for 100 ticks after startup. To test reload independently, the fixture disabled EconHealth's registration listener before releasing the service in that run.

| Server and Java | Scenario | Result |
| --- | --- | --- |
| Paper 1.21.11 build 132, Java 21 | XConomy registers five seconds late, followed by three repeated registration events | Passed. One connection line, one saved snapshot totaling 365.75, and status showed `Tracking: XConomy (dollar)`. |
| Paper 1.21.11 build 132, Java 21 | XConomy reconnect through `/econhealth reload` | Passed. Status was unavailable before reload. Reload connected and saved one snapshot totaling 365.75. |
| Paper 26.3 build 272, Java 25 | XConomy with an existing database from the old JAR | Passed. SQLite advanced to schema version 1, preserved the old total with unknown economy, and saved a tagged snapshot totaling 365.75. Status and history explained the older data. |
| Paper 1.21.11 build 132, Java 25 | ExcellentEconomy switches its Vault currency from Money to Coins across a restart | Passed. The database kept the Money total of 365.75 and added the Coins total of 731. Status and history showed the switch and skipped the cross-currency change. |
| Paper 1.21.11 build 132, Java 25 | Both providers installed, then ExcellentEconomy's Vault service removed while running | Passed. XConomy took over. One snapshot was saved for each provider, and both reports showed the switch. |
| Paper 1.21.11 build 132, Java 21 | Startup without Vault | Passed. The installation message appeared and no database was created. |

The late-registration log showed the missing provider warning at 13:13:55 and `Using XConomy (dollar) for the economy.` at 13:14:00. The currency test backdated the Money snapshot in the test copy by 25 hours to exercise the 24-hour comparison. Folia, provider changes during online-player reads, and a change to a backing datastore reporting the same provider and currency were outside these server tests.

Run the build from the repository root. It passed 84 tests with zero Checkstyle violations.

```powershell
$taskTools = Join-Path ([System.IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon
```

The server runner and its logs are in the local temporary folder. Each command below exited successfully. To run the tests again, pass an unused value for `-Attempt` in both commands. Run `money` before `coins` with the same attempt because the second run reuses the first run's test database.

```powershell
$fix = Join-Path ([System.IO.Path]::GetTempPath()) 'econhealth-compat/provider-fix-20261202-060645'
$runner = Join-Path $fix 'run-fix.ps1'
foreach ($mode in 'late', 'reload', 'x26', 'money', 'coins', 'switch') {
    powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Mode $mode -Attempt 2
}
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Mode missing
```
## How to test alerts

Use a disposable Paper server with Vault, EssentialsX, and EconHealth. Start with two Java clients named `AlertStaff` and `AlertGuest`. Keep other accounts out of the test. Put these values in `plugins/EconHealth/config.yml`.

```yaml
snapshot:
  interval-minutes: 1
  exclude-accounts: []
history:
  keep-days: 1
inactive:
  days: 14
alerts:
  enabled: true
  supply-growth-percent: 5
  window-hours: 1
  cooldown-minutes: 3
  notify-staff-in-game: true
  discord-webhook-url: ""
debug: true
```

1. With both players online, run `op AlertStaff`, `eco set AlertStaff 100`, and `eco set AlertGuest 100` from the console. Wait for a saved snapshot and use `econhealth status` to confirm the total is 200. Leave the balances at 200 for at least 61 minutes so there is a snapshot before the one-hour window and another inside it.
2. Run `eco give AlertStaff 36`. The next snapshot should send AlertStaff an alert for 18% growth in the last 1 hour, from 200 to 236. AlertGuest should receive no alert.
3. Within three minutes of the alert, run `eco give AlertStaff 36` again. The next snapshot should show 272. Staff should receive no second alert during the cooldown. To check restart persistence, restart and reconnect both accounts in time for another snapshot before the cooldown ends.
4. To test Discord on a channel you control, set `discord-webhook-url` to the HTTPS URL copied from that channel's webhook settings and run `econhealth reload`. Trigger another eligible alert after the cooldown. Expect one embed with the growth and totals, and an accent matching `theme.warning` in `messages.yml`.

The alert uses the oldest snapshot inside the configured window after confirming the current economy series has a snapshot at or before the window start. The SQLite record reserves the cooldown before delivery. A failed webhook attempt still occupies that cooldown. There is no automatic resend.

## Performance round

EconHealth registers the join listener before listing player UUIDs. It restores names and last-login times from SQLite off the tick thread and updates them when players join. For an account with neither stored metadata nor a join, the first eligible collection reads the metadata once and remembers it. Player files imported without a join appear after a restart or that player's first join. The bundled interval is 30 minutes. An existing configuration keeps its interval.

The scale tests used Paper 26.3 build 272, Vault 1.7.3-b131, EssentialsX 2.22.1-dev+28-f8724e2, Corretto 25.0.5.1, and a 1.5 GiB Java heap on Windows with an AMD Ryzen 3 5300U. Test worlds used simulated files and had no connected players. The benchmark servers ran one at a time. A separate Paper 1.21.11 process already running on the host remained active. The 5,000-account test copied the earlier world's player files, migrated EssentialsX user files, and original EconHealth database. Two exclusions left 4,998 balances totaling 52,500. The larger tests used the same balance pattern and exclusions with generated data and a populated metadata cache. Cold means the first collection in the server process. The operating system's file cache was left in place. The warm pass used the same process with the one-minute test interval, so it started as soon as the previous collection finished.

Times for ticks and Vault calls are elapsed times measured inside the global collection callback. The five-millisecond check subtracts at most one measured Vault call per tick. The database write runs asynchronously. The full collection window is wall time from scheduling the collection until the SQLite write returns, including waits between ticks. Startup listing time covers Paper's listing and EconHealth's UUID cache insertion.

| Accounts and pass | Startup listing | Tick work per balance | Vault work per balance | Mean / slowest collection tick | Full window | Async write |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 5,000 cold | 28.339 ms | 25.822 ms | 25.788 ms | 25.811 / 280.034 ms | 4m 10.406s | 203.845 ms |
| 5,000 warm | Same startup | 1.794 ms | 1.775 ms | 3.061 / 30.935 ms | 2m 26.519s | 65.161 ms |
| 20,000 cold | 83.748 ms | 23.151 ms | 23.130 ms | 23.149 / 383.881 ms | 16m 40.594s | 345.363 ms |
| 50,000 cold | 261.585 ms | 23.400 ms | 23.380 ms | 23.399 / 586.413 ms | 41m 42.582s | 850.894 ms |

| Accounts and pass | Ticks over 5 ms | Vault calls over 5 ms | Slowest Vault call | Ticks still over 5 ms after one call | Slowest remainder | Section 7 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 5,000 cold | 4,999 | 4,998 | 280.011 ms | 1 | 13.951 ms | Missed the tick limit. Met the ten-minute target. |
| 5,000 warm | 11 | 11 | 30.905 ms | 0 | 2.141 ms | Met both targets. |
| 20,000 cold | 19,999 | 19,997 | 381.303 ms | 2 | 31.246 ms | Outside the stated size. Missed both limits if applied here. |
| 50,000 cold | 49,999 | 49,998 | 586.356 ms | 1 | 20.188 ms | Outside the stated size. Missed both limits if applied here. |

Paper sampled 19.950 to 20.001 TPS during the two passes. EconHealth read player metadata once for an uncached account during the cold pass and zero times in the warm pass. Both collections finished within the 30-minute default. The shortened one-minute benchmark interval elapsed during both passes.

The 20,000-account run saved 19,998 balances totaling 209,993. Paper sampled 19.914 to 20.001 TPS. The collection finished 13 minutes and 19 seconds before the next default interval. It read metadata for one uncached account.

The 50,000-account run saved 49,998 balances totaling 524,993. Paper sampled 19.617 to 20.001 TPS. The collection overran the 30-minute interval by 11 minutes and 43 seconds. It read metadata for one uncached account. At both larger sizes, the first collection read about one account per tick. The collector's existing guard prevents an overlapping collection when the interval elapses.

Console command times are the median and maximum of five requests sent after a completed snapshot. The test measured from the request sent to the console until the final report line. It separately timed the command handler on the primary thread. Database reads and report assembly run on the async scheduler. The simulated day replayed 48 transactions on a copy of the database, one per 30-minute slot. Each transaction replaced the current balances and added an aggregate row.

| Accounts | Status median / max | Top 10 median / max | History 7 median / max | Longest synchronous dispatch, status / top / history | Database after simulated day |
| --- | ---: | ---: | ---: | ---: | ---: |
| 5,000 (warm) | 107.126 / 288.984 ms | 77.093 / 96.975 ms | 73.862 / 99.564 ms | 36.289 / 0.181 / 0.185 ms | 634,880 bytes |
| 20,000 | 224.807 / 619.350 ms | 90.616 / 95.796 ms | 72.816 / 96.453 ms | 40.865 / 0.244 / 0.164 ms | 2,486,272 bytes |
| 50,000 | 240.145 / 683.529 ms | 96.105 / 119.528 ms | 92.988 / 96.939 ms | 13.111 / 0.231 / 0.314 ms | 6,230,016 bytes |

The longest synchronous dispatches were the first `status` requests. The other four `status` dispatches at each size took under 0.3 ms each. The end-to-end measurements include the wait for the console reply to run on the global scheduler. The database replay uses the 48 nominal half-hour slots at all sizes. The measured cold pass at 50,000 accounts took longer than a nominal slot.

One option remains for servers that exceed the targets.

1. Keep the full scan and profile the time left after the longest Vault call. If a second Vault call overruns the budget, defer it to a later tick. On servers where a sweep exceeds the configured interval, allow more time between sweeps. This preserves coverage of every account and reduces continuous collection, at the cost of fewer snapshots. It cannot shorten a single slow provider call.

The measurements cover an EssentialsX workload with offline accounts. They do not establish worst-case timing on a busy server, for Folia's online-player callbacks, or with another economy provider. They do not identify the cause of the ticks that exceeded five milliseconds after the provider call allowance. No 24-hour wall-clock soak or live player-file import was run.

### Alert regression after the listing change

Each alert test started with an empty player list and connected two headless clients. The first saved balances for those accounts included the names and last-login times from their joins. The test seeded reference snapshots covering the one-hour alert window, then used the provider's commands to raise the total from 1,200,000 to 1,416,000. The operator received the 18% alert. The other player received none. The same growth was still inside the alert window after a full restart, and the cooldown saved in SQLite suppressed a repeat. The test also confirmed that the invalid Discord URL warning kept the URL out of the log.

| Server | Java | Economy | Join metadata, live alert, and restart cooldown |
| --- | --- | --- | --- |
| Paper 1.20.1 build 196 | 17 | Vault and EssentialsX | Passed |
| Paper 1.21.11 build 132 | 21 | Vault and EssentialsX | Passed |
| Paper 26.3 build 272 | 25 | Vault and EssentialsX | Passed |
| Folia 26.3 build 30 | 25 | VaultUnlocked and OpenEco | Passed |

The 26.3 alert tests used 1.21.11 headless clients through ViaVersion and ViaBackwards. The Paper 1.21.11 and Folia cases were rerun on D: after the temporary C: volume ran out of space. Live Discord delivery was outside this regression. The local HTTP webhook tests ran in the Gradle build.

### Commands

Run these commands from the repository root. The build passed 122 tests with zero Checkstyle violations. All three scale runner calls and all four alert runner calls below exited with code 0. The fixture runners and raw logs are local to this workstation. The scale runner executes the appropriate Java server process and stores its output in `scale.log`. The alert runner stores its output in `stage5.log`.

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon

$scaleRunner = './test-lab/EconHealth-scale-lab/run-scale.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 5000 -Attempt '1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 20000 -Attempt '1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 50000 -Attempt '1'
python './test-lab/EconHealth-scale-lab/summarize-scale.py'

$alertRunner = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-compat/run-scale-alerts.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $alertRunner -Target 'paper-1.20.1' -Attempt '1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $alertRunner -Target 'paper-26.3' -Attempt '1'

$alertRunner = './test-lab/EconHealth-scale-lab/run-scale-alerts.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $alertRunner -Target 'paper-1.21.11' -Attempt '3'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $alertRunner -Target 'folia-26.3' -Attempt '3'
```

## Stage 6 hardening

| Work | Scheduler and ownership |
| --- | --- |
| Startup account listing, Vault service discovery, snapshot cadence, offline provider reads and online recipient listing | Global scheduler. A live player is handed to its entity scheduler for the balance read. |
| Online balance reads, alert permission checks and delivery, and player command replies | Owning entity scheduler. Retired entities are skipped when scheduling is declined. The balance collection discards an incomplete pass. |
| Command block replies | Region scheduler using the location captured during the command. |
| Console replies | Global scheduler. |
| SQLite, command report assembly, config reload, and webhook delivery | Paper async scheduler. The alert path carries a player scheduler and a reference for delivery. Async code does not inspect entity state. The JDK handles the HTTP exchange. |

Disable unregisters the listeners, closes admission to new scheduled work and database connections, cancels both global and async scheduler tasks, and cancels tracked entity and region callbacks. The HTTP request is cancelled with its original JDK future. On Java 21 and newer, the client closes on the async worker. Java 17 has no public client close method, so the finished client is released after the request is cancelled. JDBC uses per-operation try-with-resources. A native call already in progress can finish before releasing its connection. The server thread does not wait for it. A snapshot writer that observes shutdown before commit rolls back. [Paper entity scheduler](https://jd.papermc.io/paper/26.3/io/papermc/paper/threadedregions/scheduler/EntityScheduler.html), [Java 17 HttpClient](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpClient.html), and [Java 21 HttpClient](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html).

Production SQL uses prepared statements. Bound values are separate from fixed schema and query text. Snapshot writes reuse the decimal sum used by status and store it in the existing SQLite format. Invalid config and message YAML is reported by file or setting name. Files are parsed as plain values without Bukkit object deserialization. MiniMessage accepts formatting and text tooltips. Its only command links are `/econhealth top` and `/econhealth history`. The plugin never dispatches those strings. A player can choose to run them with their usual command permissions. Webhook errors omit the request URL, response body and exception text. Database diagnostics report the path and error code without including raw exception text.

### Server checklist setup

Each case starts in a fresh folder and waits for the default snapshot before shortening the interval to one minute. Two offline-mode Java protocol clients join and receive seeded balances through the real provider's `/eco give` command. The test exercises the console reports and a report from an online player. It seeds two earlier reference snapshots instead of waiting for a full hour and raises the current total by 18% with another `/eco give` command.

The test JVM resolves `discord.com` to its local HTTPS receiver using a private hosts file and a test-only trust store. The receiver checks a `POST` with an application/json embed, warning color, and mentions disabled. It returns HTTP 204, then holds the next eligible delivery open while the fixture disables EconHealth. The fixture checks that the connection closes, all four registered listeners are removed, SQLite releases its file on Windows, and there is only one snapshot per interval after repeated config reloads. The fixture then stops and restarts the process, checks history, and repeats startup with Vault removed and with a directory at `economy.db`. No live Discord channel receives a request.

| Server | Java | Economy | Defaults and saved balances | Reload, live disable and restart | Staff alert and local HTTPS | Missing Vault, bad files and unreadable database |
| --- | --- | --- | --- | --- | --- | --- |
| Paper 1.20.1 build 196 | 17 | Vault 1.7.3-b131 and EssentialsX 2.20.1 | Passed | Passed | Passed | Passed |
| Paper 1.21.11 build 132 | 21 | Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+2-26a5447 | Passed | Passed | Passed | Passed |
| Paper 26.3 build 272 | 25 | Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+28-f8724e2 | Passed | Passed | Passed | Passed |
| Folia 26.3 build 30 | 25 | VaultUnlocked 2.20.3 and OpenEco 1.7.0 | Passed | Passed | Passed | Passed |

All four runs used the same final JAR and finished with exit code 0. The 26.3 runs used 1.21.11 headless clients with ViaVersion and ViaBackwards 5.12.3. Their first fixture runs stopped at the whitelist. The reruns explicitly disabled the whitelist on the disposable servers. The private hosts files also blocked unrelated server and provider lookups, so the raw server logs can contain third-party network diagnostics. The tests found no EconHealth stack traces for the expected error cases and no test webhook token in console output.

This round did not exercise a live Discord channel, a real one-hour wait for alert history, native 26.3 clients, graphical chat or Geyser, command-block or proxied replies, provider swaps during collection, or a long-running heap and multi-region load test. The live disable check used an open webhook connection. It did not force a provider or native SQLite call to hang indefinitely.

### Commands and artifacts

The final build ran 133 tests and reported zero Checkstyle violations. The JAR contains 42 EconHealth class files with Java 17 bytecode, the manifest, and `plugin.yml`, `config.yml`, and `messages.yml`. It is 114,785 bytes. Its largest resource is `messages.yml` at 10,790 uncompressed bytes. The SHA-256 is `7722073f4676cf2a4dc5793b2c5aad1ec49178dab2082ef1621c4347c657b929`.

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon
$target = (Resolve-Path 'build/libs/econhealth-0.1.0-SNAPSHOT.jar').Path
jar tf $target | Set-Content -Encoding UTF8 -LiteralPath './test-lab/EconHealth-stage6/jar-contents.txt'
python './test-lab/EconHealth-stage6/check-jar.py'
```

The runner logs the exact Java arguments to `stage6.log` in each test directory. The Paper 1.21.11 and 1.20.1 runs used their own loopback address for the local webhook receiver. Run these two blocks in separate PowerShell processes to keep that environment setting scoped to those cases.

```powershell
$env:ECONHEALTH_TEST_LOOPBACK = '127.0.0.2'
$runner = './test-lab/EconHealth-stage6/run-stage6.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'paper-1.21.11' -Attempt '3'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'paper-1.20.1' -Attempt '3'
```

```powershell
$runner = './test-lab/EconHealth-stage6/run-stage6.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'paper-26.3' -Attempt '3'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'folia-26.3' -Attempt '3'
```

## Collection pacing

After each batch, EconHealth waits at least one tick and reserves one tick slot for every five milliseconds of measured work, rounded up. A 23 ms batch reserves five slots, with four intervening ticks before the next batch. The final batch reserves its slots before the asynchronous write begins. Work on player entity schedulers is included when the collector receives the completed reads. This spreads the load across ticks and still allows individual Vault calls to take longer than five milliseconds. Scheduled tick averages include the deliberate gaps. The slowest global batch remains a separate reading.

While a collection is reading, waiting between batches, or saving, its interval cannot start another collection. A due time reached during that run is skipped. The next scheduled interval can start one collection. A failed or cancelled batch leaves the previous complete snapshot in place.

A separate startup delay would move the first collection away from the first few ticks after startup. Player listing already happens before collection and would still happen then. The expensive cold EssentialsX account reads would still be required after a delay, and the first report would become available later. Startup timing was kept unchanged for this benchmark. No controlled startup-delay comparison was run.

The scale runner uses copies of the earlier Paper 26.3 build 272 test worlds with the same Vault and EssentialsX builds and a 1.5 GiB heap. The 5,000-account fixture keeps the one-minute test interval for a prompt second pass in the same JVM. Results can also be compared to the 30-minute default. EssentialsX limits its user cache and expires entries, so a second pass does not imply that every account stayed cached. The larger fixtures keep the 30-minute default. Benchmark worlds remain closed to players. Tests can share the host while the largest pass waits between batches. The runner refreshes the copied fixture's message templates so the new debug timing fields appear. [EssentialsX cache source](https://github.com/EssentialsX/Essentials/blob/2.x/Essentials/src/main/java/com/earth2me/essentials/userstorage/ModernUserMap.java).

At 20 TPS, the new budget allows 100 milliseconds of tick-thread work per wall-clock second. If the earlier cold work times carried over exactly, they would require at least 21.5 minutes at 5,000 accounts, 77.2 minutes at 20,000 accounts, and 195 minutes at 50,000 accounts. These are planning estimates before rounding to whole ticks. They are separate from the new measurements.

| Pass | Mean over paced ticks | Mean / slowest active batch | Slowest Vault call | Ticks over 5 ms after one call | Full collection | Async write | TPS range |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 5,000 cold | 4.439 ms | 21.410 / 174.626 ms | 172.499 ms | 1 | 20m 5.821s | 120.942 ms | 20.000–20.000 |
| 5,000 warm | 3.101 ms | 3.212 / 40.115 ms | 39.682 ms | 0 | 2m 53.293s | 90.278 ms | 20.000–20.000 |
| 20,000 cold | 4.275 ms | 14.849 / 240.880 ms | 240.822 ms | 3 | 57m 55.681s | 818.575 ms | 19.738–20.005 |
| 50,000 cold | 4.448 ms | 20.259 / 708.650 ms | 708.632 ms | 29 | 3h 9m 49.622s | 1,315.476 ms | 19.768–20.005 |
| 5,000 cold at 30 minutes | 4.523 ms | 19.748 / 215.728 ms | 215.682 ms | 2 | 18m 11.614s | 111.703 ms | 19.985–20.000 |
| 5,000 warm at 30 minutes | 2.925 ms | 3.071 / 246.628 ms | 246.614 ms | 0 | 2m 16.320s | 69.641 ms | 20.000–20.000 |

The 5,000-account cold pass used 24,113 scheduled ticks. Its arithmetic average met the five-millisecond pacing target. It missed both limits in the previous Section 7. One active tick still used 12.066 ms after subtracting its longest Vault call and the pass exceeded ten minutes. The warm pass used 3,463 scheduled ticks and met both previous limits. Both passes took longer than the one-minute fixture interval and finished in less than the bundled 30 minutes. The saved start times were 21 minutes and 1.053 seconds apart, so the first repeat waited about 55 seconds after the cold write finished. Both rows held the expected 4,998 accounts totaling 52,500.

The 20,000-account run used 69,473 scheduled ticks and saved 19,998 balances totaling 209,993. The 50,000-account run used 227,709 scheduled ticks and saved 49,998 balances totaling 524,993. The median TPS samples were 19.999 at both sizes. Both met the pacing average. Both exceeded the configured 30-minute interval and would have missed both previous Section 7 limits if those limits had been applied at their sizes. The highest tick-thread costs after the one-call allowance were 44.217 ms and 162.362 ms, respectively.

The extra 5,000-account fixture verified the actual 30-minute setting. The cold and warm rows began 30 minutes and 0.072 seconds apart, saved 4,998 balances totaling 52,500 each, and finished within their intervals. The cold pass missed the previous duration and active-tick limits, with a largest remainder of 32.370 ms after the one-call allowance. The warm pass met both previous limits, with a largest remainder of 2.224 ms. It recorded two TPS samples during collection, each at 20.000 TPS.

### Proposed Section 7 benchmark wording

Stage 7 adopted the following performance wording. The larger runs establish that the bundled interval misses the window target on those fixtures. Longer intervals at those sizes need separate validation.

> On simulated 5,000-, 20,000-, and 50,000-account test servers at 20 TPS, EconHealth should average at most 5 ms of tick-thread work per tick during collection. Include the idle ticks between batches and the final pacing delay in that average. Measure and report the slowest tick and any individual Vault calls that exceed 5 ms. A collection meets the window target at a tested size when it finishes before the next configured snapshot interval. Report the interval, whether the run met it, the full collection time, and the asynchronous database write time separately. Player listing happens once at startup and is measured separately. The 30-minute default is evaluated at 5,000 accounts. Report the results for larger sizes with their tested intervals.

| Alert regression | Runtime environment | Result |
| --- | --- | --- |
| Paper 1.21.11 build 132 | Java 21, Vault and EssentialsX | Passed staff-only in-game delivery, local HTTPS delivery, live disable during a pending request, and saved history and cooldown records on restart. |
| Folia 26.3 build 30 | Java 25, VaultUnlocked and OpenEco | Passed the same checks with headless 1.21.11 clients through ViaVersion and ViaBackwards. |

Both cases used seeded reference history and real provider balance changes. In both cases the in-game alert reported 18% growth from 1,200,000 to 1,416,000. A separate cooldown run on each server kept alerts enabled after a full restart. Both passed the check that the saved cooldown suppressed an otherwise eligible alert, with both players online. The local HTTPS receiver accepted the embed. No request was sent to an actual Discord channel.

The build command completed with 137 passing tests and zero Checkstyle violations. The local scale runner writes `scale.log` for each size. The alert runners write `stage6.log` and `stage5.log`. An initial 50,000-account setup pass lacked the new debug template. A later session restart stopped both large fixtures before any new snapshot was saved. The measured repeat runs reused those disposable fixtures with fresh JVMs and ran through on-demand Windows tasks with no recurring triggers. The interrupted output is kept separately. All completed benchmark and alert runs exited with code 0. The temporary Windows tasks were removed after the runs and no fixture processes remained.

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon

$scaleRunner = './test-lab/EconHealth-pacing/run-scale-pacing.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 50000 -Attempt '1' -ReusePrepared
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 5000 -Attempt '1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 20000 -Attempt '1' -ReusePrepared
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $scaleRunner -Size 5000 -Attempt default -UseDefault
python './test-lab/EconHealth-pacing/summarize-pacing.py'

$runner = './test-lab/EconHealth-stage6/run-stage6.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'paper-1.21.11' -Attempt 'pacing'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Target 'folia-26.3' -Attempt 'pacing'

$cooldownRunner = './test-lab/EconHealth-stage6/run-pacing-alert-cooldown.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $cooldownRunner -Target 'paper-1.21.11' -Attempt 'pacing-cooldown'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $cooldownRunner -Target 'folia-26.3' -Attempt 'pacing-cooldown'
```

## Stage 7 release documentation

Section 7 uses the approved paced average and checks whether a collection finishes before its configured interval. The README explains installation, permissions, reports, alerts, interval guidance, and troubleshooting. The changelog records the features in the existing code. The listing drafts cover Modrinth and BuiltByBit, and the asset checklist gives the owner steps for the icon and five images. The changelog entry is unreleased. The build version at this stage was `0.1.0-SNAPSHOT`.

### Release evidence

- The [compatibility tests](#paper-1201-to-263-compatibility) and [Stage 6 checklist](#server-checklist-setup) supply the exact Paper, Folia, Java, Vault, and economy versions in the README. The compatibility log records `Unsupported API version 26.3` when Paper 1.21.11 loads the old JAR. The replacement JAR was tested on that server.
- The [provider tests](#provider-fix-tests) supply the XConomy and ExcellentEconomy results. These cover late registration, reload, and the ExcellentEconomy Money-to-Coins switch on their listed setups. The [Vault economy interface](https://github.com/MilkBowl/VaultAPI/blob/1.7/src/main/java/net/milkbowl/vault/economy/Economy.java) supports the explanation of polling and why Vault alone cannot provide balance-change events.
- The [pacing tests](#collection-pacing) supply the cold and warm times and the slowest Vault call shown in the release copy. All measured passes met the 5 ms paced average. The window passed at 5,000 accounts with the 30-minute default and failed at both larger sizes with that same interval. The initial README used estimates of 60 minutes and 3 hours 30 minutes. The [Stage 7 follow-up](#stage-7-follow-up) updates those estimates.
- The [alert instructions](#how-to-test-alerts), [Stage 6 checklist](#server-checklist-setup), and [pacing regression](#collection-pacing) supply the saved cooldown, permission checks, local HTTPS embed tests, and webhook troubleshooting. The source and bundled YAML files supply current command limits, permissions, defaults, and alert behavior.

These are the completed pacing runs from the existing logs. The startup listing is measured once per process and shown separately. The tests ran on an empty AMD Ryzen 3 5300U laptop server with Paper 26.3 build 272, Vault, and EssentialsX. Source logs are the `scale.log` files for `scale-5000-1`, `scale-5000-default`, `scale-20000-1`, and `scale-50000-1` referenced in the pacing test record.

| Accounts and pass | Interval | Average per tick | Slowest tick | Vault calls over 5 ms | Slowest Vault call | Full window | Async write | Window met |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 5,000 cold | 1 min | 4.439 ms | 174.626 ms | 4,998 | 172.499 ms | 20m 5.821s | 120.942 ms | No |
| 5,000 warm | 1 min | 3.101 ms | 40.115 ms | 12 | 39.682 ms | 2m 53.293s | 90.278 ms | No |
| 5,000 cold | 30 min | 4.523 ms | 215.728 ms | 4,998 | 215.682 ms | 18m 11.614s | 111.703 ms | Yes |
| 5,000 warm | 30 min | 2.925 ms | 246.628 ms | 12 | 246.614 ms | 2m 16.320s | 69.641 ms | Yes |
| 20,000 cold | 30 min | 4.275 ms | 240.880 ms | 18,366 | 240.822 ms | 57m 55.681s | 818.575 ms | No |
| 50,000 cold | 30 min | 4.448 ms | 708.650 ms | 48,440 | 708.632 ms | 3h 9m 49.622s | 1,315.476 ms | No |

| Startup listing | Time |
| --- | ---: |
| 5,000 accounts, 1-minute fixture | 22.917 ms |
| 5,000 accounts, 30-minute fixture | 61.219 ms |
| 20,000 accounts | 82.929 ms |
| 50,000 accounts | 185.842 ms |

The Gradle build reran all seven tasks and passed 137 tests with zero failures, errors, skips, or Checkstyle violations. Stage 7 reused existing server tests for the release copy.

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon --rerun-tasks
```

### Unverified at the initial Stage 7 pass

The [Stage 7 follow-up](#stage-7-follow-up) records the owner confirmations and final license choice.

- Performance under real player load, a warm pass at 20,000 or 50,000 accounts, and collections with the suggested longer intervals. The pacing logs give counts and the slowest call. They lack a separate timing for each call above 5 ms.
- Runtime compatibility with CMI, other economy plugins, and server or provider combinations outside the listed tests.
- Bedrock through Geyser, native 26.3 clients, graphical chat rendering, and the planned screenshot captures.
- Live Discord delivery, including an owner test, was unverified at this point. The recorded automated deliveries went to a local receiver. The server alert tests used seeded history. The full wait in the screenshot instructions remains unverified.
- The red marker in `/plugins`. The startup rejection and its log message were verified.
- Author review and testing for the BuiltByBit disclosure had yet to be recorded. Listing acceptance and release-name availability remain unverified.
- The support link and license were owner placeholders at this point. No 1.0.0 artifact was built in this stage.

## Snapshot reads while a player is on the death screen

On Paper 1.21.11 build 132 with Vault 1.7.3-b131 and EssentialsX 2.22.1-dev+2-26a5447, a player died and stayed connected. EconHealth kept reporting `Could not finish reading balances (CompletionException)` at each one-minute interval. A short Java Flight Recorder trace on the running test server showed the entity scheduler's retired callback calling `BalanceSnapshotTask` and completing the read with `IllegalStateException`. The collector's `CompletableFuture.join()` wrapped that error. The previous snapshot stayed in SQLite.

The original JAR reproduced the warning in a separate Paper test world. Two accounts had balances of 100 and 200. After a snapshot of 300, the provider gave 25 more to the player who stayed on the death screen. The next read failed and the snapshot stayed at 300.

The collector now reads the player directly when the current tick thread owns that player. This lets Paper read the balance while the player is on the death screen. When another region owns the player, the collector still uses the player's entity scheduler. A retired callback queues only that account for one fresh UUID lookup in a later batch. An account that remains unavailable still prevents an incomplete snapshot from replacing the last complete one. An unexpected provider error now logs its exception type rather than the future's wrapper, without the exception text or a stack trace. [Paper region ownership](https://jd.papermc.io/paper/1.20.1/org/bukkit/Server.html#isOwnedByCurrentRegion(org.bukkit.entity.Entity)) and [entity scheduler](https://jd.papermc.io/paper/1.20.1/io/papermc/paper/threadedregions/scheduler/EntityScheduler.html).

| Server | Result |
| --- | --- |
| Paper 1.21.11 build 132, Java 21, Vault and EssentialsX | The old JAR kept 300. The fixed JAR wrote 325, with balances of 100 and 225, while the second player was still on the death screen. |
| Folia 26.3 build 30, Java 25, VaultUnlocked 2.20.3 and OpenEco 1.7.0 | The fixed JAR wrote the same totals with two 1.21.11 test clients through ViaVersion and ViaBackwards. |

Both fixed runs completed without a balance-read warning and stopped cleanly. The Gradle build passed 140 tests with no Checkstyle violations. The three new tests simulate retiring only one pending read, retiring again on the retry, and receiving an exception from the provider. The live tests did not force a disconnect during a read. Paper 1.20.1 and Paper 26.3 were not rerun for this fix.

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon

$runner = './test-lab/EconHealth-snapshot-fix/run.ps1'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Platform paper -Build before
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Platform paper -Build after
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File $runner -Platform folia -Build after
```

## Stage 7 follow-up

- The README now states which platforms are supported, limits test claims to the listed builds, and links to the Vault and VaultUnlocked download pages. It also records the [death-screen fix](#snapshot-reads-while-a-player-is-on-the-death-screen) and points readers to the startup log and version requirements when EconHealth shows red in `/plugins`.
- The 30-minute default passed at 5,000 accounts on the empty test server. The new estimates are 90 minutes at 20,000 accounts and 5 hours at 50,000. Both allow at least 1.5 times the measured cold collection time. The [pacing tests](#collection-pacing) measured 57m 55.681s and 3h 9m 49.622s for those cold runs. The longest Vault call was 708.632 ms. Both listings describe the timings and the chance of a brief server pause.
- The owner confirmed that a live alert reached their own Discord channel on Paper 1.21.11 on an earlier development build on 2026-12-05 (and later repeated the live test on the final `1.0.0` JAR; see [Stage 8 release preparation](#stage-8-release-preparation)). The automated webhook tests used a local receiver. A failed send still uses the cooldown and receives no automatic retry.
- The owner confirmed that they tested EconHealth in game. The BuiltByBit disclosure says the plugin was developed with AI-assisted coding tools and tested by the author in game. Both listings include the Mojang and Microsoft non-affiliation line. The public repository URL was later set to `https://github.com/Yoepan/EconHealth-Plugin`.
- The owner reported that the screenshots use test accounts on a disposable server. For the history capture, the owner moved database timestamps back by 25 hours. The asset checklist labels these as demonstration data and records the icon as placeholder created, owner may replace.
- The owner selected All Rights Reserved. The project includes the [license text](../LICENSE), the release checklist requires a license, and the listing notes which Modrinth license option to select.

### Unverified at the Stage 7 follow-up

- See [Still unverified](#still-unverified) under Stage 8 for the current unverified list after the 1.0.0 build and acceptance runs.

## Stage 8 release preparation

Stage 8 set `version = "1.0.0"` in `build.gradle.kts` and ran the full acceptance fixture (`./test-lab/EconHealth-stage8/run-acceptance.ps1` and `acceptance.cjs` with `Stage8Probe.jar`), which exercises the Stage 6 server checklist, death-screen snapshot and alert checks, and a mid-read player disconnect (`stage8disconnect`) against `build/libs/econhealth-1.0.0.jar`.

### Initial 1.0.0 Paper 1.20.1 failure and fix

The first `1.0.0` JAR (`120,717` bytes, SHA-256 `dcdce36c1a57300f9d87e62e2f3c9961616a78c9d892c1bf54432e164a03f989`) passed on `paper-1.21.11-1`, `paper-26.3-1`, and `folia-26.3-1`, and **failed** on `paper-1.20.1-1` at `acceptance.cjs:226` (`Timed out waiting for second eligible webhook request held open`), so `RESTART`, `Stage8Probe`, `MISSING`, and `BAD_DB` did not run in `paper-1.20.1-1`.

- **Root cause evidence:** In `./test-lab/EconHealth-stage8/paper-1.20.1-1/FRESH.stdout.log` and `economy.db`, `Stage6Bob` died at `15:41:54` (`Stage6Bob died` at `15:41:54`), and snapshots kept saving (`1,416,001` at `15:42:54` and `15:43:54`) because `BalanceSnapshotTask` uses `isOwnedByCurrentRegion`. However, `GrowthAlertDispatcher.scheduleDelivery` awaited `CompletableFuture.allOf(checks)` over every online player's `EntityScheduler` before reserving cooldown or calling `webhook.send(...)`. Bytecode inspection of Paper 1.20.1 build 196 `MinecraftServer` (`entity.dD()` check over `EntityLookup.getAllCopy()`, versus Paper 1.21.11's `EntitySchedulerTickList`) confirmed that Paper 1.20.1 skips ticking `EntityScheduler` for dead players until disconnect: `economy.db` recorded zero alerts during the `15:42:54` and `15:43:54` snapshots, then wrote two identical rows at `1796460244455` (`15:44:04.455`) at the moment `stop` disconnected `Stage6Bob` (`15:44:04`) without delivering the webhook.
- **Fix:** Added `PluginTasks.scheduleEntity` cancellation support and `AlertDelivery`, and updated `GrowthAlertDispatcher` so each online player's check runs independently on their `EntityScheduler` (no `isOwnedByCurrentRegion` call added, preserving Folia entity-thread ownership), Discord webhooks reserve cooldown and send immediately on the async scheduler without waiting for in-game recipient checks, and a 40-tick (`CHECK_TIMEOUT_TICKS`) timeout cancels any check whose scheduler never ran or retired and counts skipped players without blocking others.
- **New unit tests:** `GrowthAlertDispatcherTest` adds four tests covering a dead/unresponsive player skipped and counted after timeout without blocking living staff, disconnects before and during the check, immediate Discord webhook delivery while one player is unreachable, and multiple living staff sharing one cooldown reservation.

### Accepted class-length exception for 1.0.0

Three main classes remain slightly above the ~250-line guideline as an accepted exception for `1.0.0` instead of splitting them late in release testing: `BalanceSnapshotTask.java` (275 lines, snapshot batching and retry loop), `EconHealthCommand.java` (269 lines, `/econhealth` subcommand dispatch and async report replies), and `SnapshotStorage.java` (257 lines, SQLite queries and row mapping).

### Final 1.0.0 build and acceptance results

The rebuilt `build/libs/econhealth-1.0.0.jar` is `129,707` bytes, contains `60` file entries (`56` `.class` files plus `META-INF/MANIFEST.MF`, `config.yml`, `messages.yml`, and `plugin.yml`), and has SHA-256 `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d`. The offline Gradle build passed **144 unit tests** (`0` failures, `0` errors, `0` skips) and Checkstyle `14.5.0` with **0 violations** across 27 main files and 15 test files.

Because the JAR changed, all four acceptance targets were rerun from scratch (`-Attempt 2`) with `./test-lab/EconHealth-stage8/run-acceptance.ps1`. The owner also repeated the live Discord alert test with their own channel on the final `1.0.0` JAR (SHA-256 `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d`) on 2026-12-05. XConomy and ExcellentEconomy were tested on earlier development builds (local `%TEMP%/econhealth-compat` runners no longer exist) and were not rerun on `1.0.0`; the 5,000/20,000/50,000-account scale benchmarks were not rerun on `1.0.0`.

| Run | Server build | Java | Economy setup | Checks covered | Result | JAR SHA-256 |
| --- | --- | ---: | --- | --- | --- | --- |
| `paper-1.20.1-1` (pre-fix) | Paper 1.20.1 build 196 | 17 | Vault 1.7.3-b131 + EssentialsX 2.20.1 | Defaults, reload, online status/top/history, 1st webhook, dead player snapshot + 2nd webhook | **Failed** at `acceptance.cjs:226` (2nd webhook hung while dead player stayed connected; `RESTART`, `Stage8Probe`, `MISSING`, `BAD_DB` not reached) | `dcdce36c1a57300f9d87e62e2f3c9961616a78c9d892c1bf54432e164a03f989` |
| `paper-1.20.1-2` | Paper 1.20.1 build 196 | 17 | Vault 1.7.3-b131 + EssentialsX 2.20.1 | Defaults, reload, online reports, local HTTPS webhook, death screen + held webhook + live disable, restart cooldown, `Stage8Probe` mid-read disconnect, missing Vault, bad DB | **Passed** | `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d` |
| `paper-1.21.11-2` | Paper 1.21.11 build 132 | 21 | Vault 1.7.3-b131 + EssentialsX 2.22.1-dev+2-26a5447 | Same full acceptance suite (`FRESH`, `RESTART`, `Stage8Probe`, `MISSING`, `BAD_DB`) | **Passed** | `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d` |
| `paper-26.3-2` | Paper 26.3 build 272 | 25 | Vault 1.7.3-b131 + EssentialsX 2.22.1-dev+28-f8724e2 (with ViaVersion/ViaBackwards 5.12.3) | Same full acceptance suite (`FRESH`, `RESTART`, `Stage8Probe`, `MISSING`, `BAD_DB`) | **Passed** | `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d` |
| `folia-26.3-2` | Folia 26.3 build 30 | 25 | VaultUnlocked 2.20.3 + OpenEco 1.7.0 (with ViaVersion/ViaBackwards 5.12.3) | Same full acceptance suite (`FRESH`, `RESTART`, `Stage8Probe`, `MISSING`, `BAD_DB`) | **Passed** | `d4519ed6da71a3c86798bea1b96f8a950de178d05db05ef2e0712665d3c59e0d` |

```powershell
$taskTools = Join-Path ([IO.Path]::GetTempPath()) 'econhealth-stage0-tools'
$env:GRADLE_USER_HOME = Join-Path $taskTools 'gradle-home'
.\gradlew.bat build --offline --warning-mode all --no-daemon --rerun-tasks

powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File ./test-lab/EconHealth-stage8/run-acceptance.ps1 -Target 'paper-1.20.1' -Loopback '127.0.0.1' -Attempt '2'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File ./test-lab/EconHealth-stage8/run-acceptance.ps1 -Target 'paper-26.3' -Loopback '127.0.0.2' -Attempt '2'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File ./test-lab/EconHealth-stage8/run-acceptance.ps1 -Target 'paper-1.21.11' -Loopback '127.0.0.3' -Attempt '2'
powershell.exe -NoLogo -NoProfile -ExecutionPolicy RemoteSigned -File ./test-lab/EconHealth-stage8/run-acceptance.ps1 -Target 'folia-26.3' -Loopback '127.0.0.4' -Attempt '2'
python './test-lab/EconHealth-stage8/prepare-public.py'
```

### Still unverified

- Performance under real player load, warm runs at 20,000 or 50,000 accounts, the 90-minute and 5-hour intervals, timings for individual Vault calls over 5 ms, and rerunning the scale benchmarks on `1.0.0`.
- XConomy and ExcellentEconomy on `1.0.0` (tested only on earlier development builds), CMI, Spigot, plain Bukkit, other Paper forks, startup on unsupported platforms, and the red `/plugins` indicator.
- Bedrock through Geyser, native 26.3 clients, graphical chat across supported clients, and per-platform live Discord coverage beyond the owner's channel checks (confirmed on an earlier Paper 1.21.11 build and repeated on the final `1.0.0` JAR on 2026-12-05; automated `1.0.0` acceptance checks on all four builds used a local HTTPS receiver).
- A real elapsed alert-window wait (automated server tests used seeded history) and a live alert while a staff member with `econhealth.alerts` is dead on the death screen.
- The author's separate source-code review (not done), optional owner replacement of the `512 × 512` placeholder icon (`assets/icon/icon.png`), uploading `public-repo/` to `https://github.com/Yoepan/EconHealth-Plugin`, Modrinth/BuiltByBit listing acceptance, and release-name availability.
