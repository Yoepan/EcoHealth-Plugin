# EconHealth

## What it does

EconHealth takes regular snapshots of the money in your Minecraft server's economy. Staff can see how much money exists, who holds it, and how the total has changed. You can send an alert in-game or to Discord when money grows faster than your limit.

## Requirements

EconHealth supports Paper and Folia only. Paper 1.20.1 is the minimum. Testing covered only the builds in the [tested setups table](#tested-versions-and-economy-plugins). Spigot, plain Bukkit, and other Paper forks are unsupported and untested.

Vault is a separate plugin that connects economy plugins such as EssentialsX to other plugins. Download Vault for Paper or VaultUnlocked for Folia, then install one economy plugin from a tested setup. [Vault downloads](https://github.com/MilkBowl/Vault/releases/tag/1.7.3) and [VaultUnlocked downloads](https://modrinth.com/plugin/vaultunlocked/versions).

| Minecraft server tested | Java |
| --- | ---: |
| Paper 1.20.1 | 17 |
| Paper 1.21.11 | 21 |
| Paper 26.3 | 25 |
| Folia 26.3 | 25 |

These are the normal Java versions for the tested servers. [Paper Java requirements](https://docs.papermc.io/paper/getting-started/#requirements).

## Install

1. Stop the server.
2. Put the EconHealth JAR, the Vault bridge, and one economy plugin in the server's `plugins` folder. Include any dependencies your economy plugin requires.
3. Start the server. EconHealth creates `config.yml` and `messages.yml` in `plugins/EconHealth`.
4. Run `/econhealth status` as an operator. If the first snapshot is still running, check again after it finishes.

## Commands and permissions

Use `/econhealth`, `/eh`, or `/ehealth`. If another plugin owns an alias, use `/econhealth`. Help lists the aliases that currently belong to EconHealth. Operators have all three permissions by default.

| Command or action | What it does | Permission |
| --- | --- | --- |
| `/econhealth` or `/econhealth status` | Shows the latest saved report. | `econhealth.view` |
| `/econhealth top [number]` | Shows the richest players. The default is 10, and the maximum is 50. | `econhealth.view` |
| `/econhealth history [days]` | Shows the last saved snapshot of each UTC day. The default is 7 days, and the maximum is 90. | `econhealth.view` |
| `/econhealth reload` | Reloads both settings files and checks for the economy provider again. | `econhealth.admin` |
| `/econhealth help` | Shows the commands you can use. | `econhealth.view` |
| Receive in-game alerts | Shows eligible alerts while you are online. | `econhealth.alerts` |

## How to read the status screen

The first lines show the economy plugin, the currency, and how old the latest saved snapshot is.

| Label | What it means |
| --- | --- |
| Money in circulation | This is the sum of all included balances. |
| Players holding money | This counts players whose included balance is above zero. |
| Typical player balance | This is the middle balance among players with money, or the average of the two middle balances when the count is even. |
| Share held by the richest 10 players | This is the percentage of all money held by the ten richest players. |
| Money held by players who stopped playing | This shows the amount and share held by players who have been away for at least the number of days you set. |
| Change in the last 24 hours | This shows how much the total rose or fell in money and percent compared with the saved total closest to 24 hours earlier in the same economy. |
| Change in the last 7 days | This shows how much the total rose or fell in money and percent compared with the saved total closest to seven days earlier in the same economy. |

Each change needs saved history in the same economy going back at least that far.

## Alerts

- EconHealth checks when it saves a snapshot. The percentage growth must be higher than `alerts.supply-growth-percent`. Growth equal to the limit does not trigger an alert.
- The same provider and currency must have a snapshot at or before the start of `alerts.window-hours`. EconHealth compares the newest total with the oldest earlier total inside that window. A zero reference total cannot be used for a percentage change.
- After an alert, EconHealth waits at least `alerts.cooldown-minutes` before sending another. The wait survives a server restart.
- With `alerts.notify-staff-in-game` on, online players with `econhealth.alerts` see the alert.
- For Discord, open your Discord server settings and go to **Integrations → Webhooks**. Create a webhook, choose its channel, and copy its URL into `alerts.discord-webhook-url` in `plugins/EconHealth/config.yml`. Run `/econhealth reload`. [Discord webhook setup](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).

**The webhook URL is a secret. Never share or post it. Hide it in screenshots and remove it from any config file you send to someone.**

## Configuration

Edit `plugins/EconHealth/config.yml`, then run `/econhealth reload`.

| Setting | Default | What it controls |
| --- | --- | --- |
| `snapshot.interval-minutes` | `30` | This is how often EconHealth tries to start a snapshot. |
| `snapshot.exclude-accounts` | `[]` (none) | Add exact player names or UUIDs here to leave those accounts out of future snapshots. |
| `history.keep-days` | `90` | This is how many days of saved snapshots EconHealth keeps. |
| `inactive.days` | `14` | This is how long a player can be away before their money counts as inactive. |
| `alerts.enabled` | `true` | Turn this off to stop growth alerts. |
| `alerts.supply-growth-percent` | `15` | Growth must exceed this percentage before EconHealth alerts you. |
| `alerts.window-hours` | `24` | This is the number of hours EconHealth looks back for alert growth. |
| `alerts.cooldown-minutes` | `180` | This is the minimum wait before another growth alert. |
| `alerts.notify-staff-in-game` | `true` | Turn this off to stop in-game delivery for staff. |
| `alerts.discord-webhook-url` | Empty | Set this to a private Discord webhook URL to receive alerts there. |

## Snapshot interval guidance

All rows below were measured on an empty Paper 26.3 test server with EssentialsX and simulated accounts. The machine was an AMD Ryzen 3 5300U laptop. Cold means the first collection in that server process. Warm means a later collection in the same process.

| Accounts | Evidence | Cold | Warm | Result at 30 min | Suggested starting interval |
| ---: | --- | ---: | ---: | --- | --- |
| 5,000 | Measured | 18 min 12 sec | 2 min 16 sec | Both finished | 30 min, tested |
| 20,000 | Measured cold | 57 min 56 sec | Untested | Cold missed | 90 min, untested estimate |
| 50,000 | Measured cold | 3 hr 9 min 50 sec | Untested | Cold missed | 5 hr, untested estimate |

The two estimates allow at least 1.5 times the measured cold collection time. Leave extra margin. These numbers come from an empty test server. Check that your server finishes a collection before its next interval. A scheduled start is skipped while a collection is still running. [Full pacing measurements](docs/TEST-RECORD.md#collection-pacing).

## Tested versions and economy plugins

| Server build | Java used | Vault bridge | Economy plugin | Test coverage |
| --- | ---: | --- | --- | --- |
| Paper 1.20.1 build 196 | 17 | Vault 1.7.3-b131 | EssentialsX 2.20.1 | Server checklist |
| Paper 1.21.11 build 132 | 21 | Vault 1.7.3-b131 | EssentialsX 2.22.1-dev+2-26a5447 | Server checklist |
| Paper 26.3 build 272 | 25 | Vault 1.7.3-b131 | EssentialsX 2.22.1-dev+28-f8724e2 | Server checklist and scale tests |
| Folia 26.3 build 30 | 25 | VaultUnlocked 2.20.3 | OpenEco 1.7.0 | Server checklist |
| Paper 1.21.11 build 132 | 21 | Vault 1.7.3-b131 | XConomy 2.26.3 | Late registration, reload, and saved balances (tested on earlier development builds, not rerun on 1.0.0) |
| Paper 26.3 build 272 | 25 | Vault 1.7.3-b131 | XConomy 2.26.3 | Database upgrade and saved balances (tested on earlier development builds, not rerun on 1.0.0) |
| Paper 1.21.11 build 132 | 25 | Vault 1.7.3-b131 | ExcellentEconomy 2.8.0 with NightCore 2.15.2 | Saved balances and a switch from Money to Coins (tested on earlier development builds, not rerun on 1.0.0) |

CMI is untested. Other economy plugins, server builds, and combinations outside this table are untested. [Server checklist results](docs/TEST-RECORD.md#stage-8-release-preparation) and [provider tests](docs/TEST-RECORD.md#provider-fix-tests).

## Known limitations

- All performance figures come from an empty test server on one laptop. Impact under real player load is unverified.
- Collections read every known account, including accounts whose players are inactive. At 50,000 accounts the cold run took about 3 hours 10 minutes. Status can show data that old or older while it waits for a complete snapshot.
- A single slow Vault call can freeze the server for a fraction of a second, with the longest observed call taking about 708 ms.
- Vault has no standard balance-change event. EconHealth checks balances on each collection. Player files imported from outside the server are picked up after a restart or when those players first join.
- EconHealth sees one currency from the active Vault provider. A provider or currency switch starts a new run of comparable snapshots. Older snapshots stay visible in history, and changes across that switch or against an unknown provider are left blank.
- A snapshot is an estimate because balances can change while accounts are being read. A growth alert needs saved history covering the whole window for the current provider and currency.
- The death-screen and alert-delivery fixes saved complete snapshots while a player stayed on the death screen, delivered alerts without waiting on an unresponsive player scheduler, and preserved balances on a mid-read disconnect in 1.0.0 checks on Paper 1.20.1, Paper 1.21.11, Paper 26.3, and Folia 26.3. If an account stays unavailable after a retry, EconHealth keeps the last complete snapshot. [Stage 8 test results](docs/TEST-RECORD.md#stage-8-release-preparation).
- CMI and any provider outside the tested table are untested.
- Bedrock through Geyser, native Minecraft 26.3 clients, and graphical chat rendering across supported clients are unverified.
- The owner confirmed live delivery to their own Discord channel on the final 1.0.0 JAR on 2026-12-05, after an earlier Paper 1.21.11 check. Automated webhook tests used a local receiver. A failed webhook still uses the cooldown. EconHealth does not retry it. [Owner and Stage 8 test record](docs/TEST-RECORD.md#stage-8-release-preparation).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| EconHealth is red in `/plugins` | Read the startup error in `logs/latest.log`. Check your Paper version and the Java version the server is using against the [requirements](#requirements). |
| Economy not detected | Install the Vault bridge and one economy plugin from a tested setup, then start the server again. If the provider is already installed, check its startup log and run `/econhealth reload` to check again. |
| No history yet | Wait for the first snapshot to finish. After a new install or an economy switch, allow enough time to collect the history needed for each change figure. |
| Webhook alert does not arrive | Check the server log for an invalid URL or a failed send. Copy the URL from the intended Discord webhook again and reload. Check that alerts are on, the history covers the window, growth exceeds the limit, and the cooldown has ended. A failed send waits for the next eligible alert. |

## Support and license

- **Support link** — https://github.com/Yoepan/EconHealth-Plugin/issues
- **License** — All Rights Reserved. See [LICENSE](LICENSE).

EconHealth is an independent plugin. It is not affiliated with Mojang or Microsoft.
