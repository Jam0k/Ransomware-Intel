# Ransomware-Intel

Free, no-auth ransomware leak-site intelligence from [ThreatCluster](https://threatcluster.io/dark-web):
victims, groups, and the onion infrastructure behind them — snapshotted here daily so the git
history is a timestamped record.

**TLP:CLEAR.** Free to use in your own environment and in non-commercial community defence work, with attribution to ThreatCluster. Redistributing this data as part of a commercial product or service requires a licence; see the [terms](https://threatcluster.io/terms).

<!--STATS-->
_Last updated: 2026-11-30 19:40 UTC_

| | |
|---|---|
| Ransomware groups tracked | **175** |
| Victims in this snapshot (last 7 days, 24 hours behind) | **10** |
| Of those, read first-hand from leak sites | **6** |
| Onion addresses catalogued | **683** (98 confirmed up at last probe) |
| Known data breaches | **0** |
<!--/STATS-->

---

## Why this repo exists

Most public ransomware-victim datasets on GitHub stopped updating years ago, and the ones still
alive republish the same aggregator rows as each other. This one is different in one specific way:
**a growing share of it is read directly off the leak sites by our own crawler**, not imported
from an aggregator. Those rows are marked `first_party=yes` and have no equivalent elsewhere.

What this repo holds is the **listing**: who was named, by which group, when, and whether the post
is still up. What our crawler extracts from each post (claimed data size, file counts, publication
and negotiation state, the ransom figure, the victim's legal name and headquarters, our own summary
and screenshot) is the enriched record, and that lives in the
[API](https://threatcluster.io/api) rather than in these files. See
[Enriched records](#enriched-records) below.

Everything is **the group's claim, not a confirmed breach.** Treat it as such.

---

## Files in this repo

Refreshed daily from the API. Use these for a pinned, versioned copy — or `git log -p` to see when
a victim first appeared, when a post was delisted, or when a leak site went dark.

| File | Contents |
|---|---|
| [`data/victims.csv`](data/victims.csv) | The latest victims from the last **7 days**, delayed 24 hours (up to 25 rows) |
| [`data/victims.json`](data/victims.json) | The same window as JSON, same fields as the CSV (plus `website` where known) |
| [`data/groups.csv`](data/groups.csv) | Every extortion group tracked: activity window, claimed-victim count, how many we verified first-hand, mirrors currently up |
| [`data/onions.csv`](data/onions.csv) | Leak-site and underground `.onion` addresses, with our own up/down probe result |

```bash
# pin to this repo
curl -s https://raw.githubusercontent.com/Jam0k/Ransomware-Intel/main/data/victims.csv
```

**This free mirror covers the last 7 days, delayed 24 hours.** The 90- and 365-day snapshots
were retired on 22 Nov 2026; the git history keeps every earlier snapshot. For the archive and
real-time listings, use the ThreatCluster API (Starter and up): https://threatcluster.io/pricing

---

## Quick start

```bash
# Victims, last 7 days, 24 hours behind (CSV)
curl https://threatcluster.io/api/darkweb/public/victims.csv

# Same, JSON
curl https://threatcluster.io/api/darkweb/public/victims.json

# Groups and onion infrastructure
curl https://threatcluster.io/api/darkweb/public/groups.csv
curl https://threatcluster.io/api/darkweb/public/onions.csv

# Headline counts
curl https://threatcluster.io/api/darkweb/stats
```

All endpoints are unauthenticated and rate-limited to 60 requests/minute.

---

## Victims

`victims.csv` — without a key: the last 7 days, up to 25 rows, listing fields, 24 hours behind.
History and real-time listings are on the API (Starter and up): https://threatcluster.io/pricing

| Column | Meaning |
|---|---|
| `group` | Extortion group that listed the victim |
| `victim` | Organisation name as the group wrote it |
| `country`, `sector` | Where known; blank means unknown, never guessed |
| `discovered` | Date the listing was first seen |
| `post_url` | The leak-site post |
| `status` | `listed` or `delisted` — see below |
| `delisted_date` | When the post stopped being reachable |
| `first_party` | `yes` if the row was read off the leak site by ThreatCluster; `no` if imported from an aggregator |

`victims.json` carries the same columns, plus `website` where the leak page states it.

### Enriched records

Everything our crawler extracts from the post itself is in the API, one call per victim:

```bash
curl -H "X-API-Key: $TC_KEY" \
  "https://threatcluster.io/api/public/v1/darkweb/ransomware/victim/{id}"
```

That record carries the claimed data size and file count, publication and negotiation state
(`listed` · `countdown` · `published` · `negotiating` · `sold`, normalised from the site's own
wording), the ransom figure, the `.onion` page it was read from, the victim's legal name,
headquarters, revenue and employee count, extracted data categories, our screenshot, and a short
summary generated only from what we collected. It costs 10 credits; a free key is minted on every
account with 100 credits a day, no card. `/api/public/v1/darkweb/ransomware/victims` lists victims
with the same filters as the CSV. Quick start: https://threatcluster.io/api

**`status=delisted`** means the post is no longer reachable on the leak site. It is an
observation, not a claim that a ransom was paid — groups remove posts for their own reasons.

**`first_party=yes`** is the point of this dataset. Our crawler fetched the group's index, then
each victim's own page, and extracted the fields from what the site actually says. Where a
first-party value and an aggregator value both exist, the first-party one wins.

---

## Groups

Every active group, linked to its ThreatCluster page (leak-site status, mirrors,
claimed victims, our own screenshot). Regenerated daily.

<!--GROUPS-->
_175 active groups; top 150 by claimed victims._

| Group | Claimed victims | Read first-hand | Last seen |
|---|---:|---:|---|
| [qilin](https://threatcluster.io/dark-web/group/qilin) | 2,623 | 284 | 2026-10-17 |
| [lockbit3](https://threatcluster.io/dark-web/group/lockbit3) | 2,016 | 71 | 2025-12-05 |
| [akira](https://threatcluster.io/dark-web/group/akira) | 1,690 | 0 | 2026-11-20 |
| [clop](https://threatcluster.io/dark-web/group/clop) | 1,303 | 139 | 2026-09-10 |
| [incransom](https://threatcluster.io/dark-web/group/incransom) | 1,071 | 77 | 2026-10-15 |
| [dragonforce](https://threatcluster.io/dark-web/group/dragonforce) | 667 | 55 | 2026-10-14 |
| [safepay](https://threatcluster.io/dark-web/group/safepay) | 632 | 134 | 2026-10-12 |
| [everest](https://threatcluster.io/dark-web/group/everest) | 443 | 263 | 2026-10-17 |
| [lynx](https://threatcluster.io/dark-web/group/lynx) | 417 | 0 | 2026-08-27 |
| [lockbit5](https://threatcluster.io/dark-web/group/lockbit5) | 408 | 334 | 2026-10-16 |
| [nightspire](https://threatcluster.io/dark-web/group/nightspire) | 369 | 24 | 2026-10-13 |
| [rhysida](https://threatcluster.io/dark-web/group/rhysida) | 345 | 0 | 2026-10-11 |
| [n0n](https://threatcluster.io/dark-web/group/n0n) | 305 | 110 |  |
| [killsec](https://threatcluster.io/dark-web/group/killsec) | 286 | 237 | 2026-09-18 |
| [ransomhouse](https://threatcluster.io/dark-web/group/ransomhouse) | 217 | 0 | 2026-10-05 |
| [silentransomgroup](https://threatcluster.io/dark-web/group/silentransomgroup) | 217 | 0 | 2026-08-27 |
| [krybit](https://threatcluster.io/dark-web/group/krybit) | 179 | 394 | 2026-10-04 |
| [handala](https://threatcluster.io/dark-web/group/handala) | 175 | 0 | 2026-04-07 |
| [spacebears](https://threatcluster.io/dark-web/group/spacebears) | 173 | 71 | 2026-10-15 |
| [funksec](https://threatcluster.io/dark-web/group/funksec) | 172 | 0 | 2025-03-18 |
| [shinyhunters](https://threatcluster.io/dark-web/group/shinyhunters) | 161 | 0 | 2026-09-24 |
| [apt73](https://threatcluster.io/dark-web/group/apt73) | 158 | 389 | 2026-07-24 |
| [interlock](https://threatcluster.io/dark-web/group/interlock) | 154 | 57 | 2026-10-12 |
| [pear](https://threatcluster.io/dark-web/group/pear) | 144 | 58 | 2026-10-14 |
| [medusalocker](https://threatcluster.io/dark-web/group/medusalocker) | 134 | 0 | 2026-10-05 |
| [genesis](https://threatcluster.io/dark-web/group/genesis) | 133 | 39 | 2026-09-30 |
| [anubis](https://threatcluster.io/dark-web/group/anubis) | 123 | 107 | 2026-11-26 |
| [payoutsking](https://threatcluster.io/dark-web/group/payoutsking) | 122 | 0 | 2026-10-01 |
| [settra](https://threatcluster.io/dark-web/group/settra) | 122 | 0 | 2026-09-25 |
| [arcusmedia](https://threatcluster.io/dark-web/group/arcusmedia) | 118 | 85 | 2026-10-09 |
| [toufan](https://threatcluster.io/dark-web/group/toufan) | 117 | 0 | 2023-12-27 |
| [braincipher](https://threatcluster.io/dark-web/group/braincipher) | 115 | 111 | 2026-07-22 |
| [deadlock](https://threatcluster.io/dark-web/group/deadlock) | 115 | 47 |  |
| [eldorado](https://threatcluster.io/dark-web/group/eldorado) | 112 | 0 | 2025-01-22 |
| [chaos](https://threatcluster.io/dark-web/group/chaos) | 100 | 198 | 2026-10-09 |
| [threeam](https://threatcluster.io/dark-web/group/threeam) | 100 | 0 | 2026-10-09 |
| [payload](https://threatcluster.io/dark-web/group/payload) | 93 | 101 | 2026-10-08 |
| [abyss](https://threatcluster.io/dark-web/group/abyss) | 91 | 54 | 2026-08-26 |
| [storm](https://threatcluster.io/dark-web/group/storm) | 89 | 0 |  |
| [ransomexx](https://threatcluster.io/dark-web/group/ransomexx) | 86 | 11 | 2026-06-20 |
| [aurora](https://threatcluster.io/dark-web/group/aurora) | 76 | 82 | 2026-11-26 |
| [metaencryptor](https://threatcluster.io/dark-web/group/metaencryptor) | 72 | 105 | 2026-10-12 |
| [auditteam](https://threatcluster.io/dark-web/group/auditteam) | 70 | 52 | 2026-08-27 |
| [booba project](https://threatcluster.io/dark-web/group/booba%20project) | 70 | 16 |  |
| [orova](https://threatcluster.io/dark-web/group/orova) | 70 | 0 |  |
| [emperador](https://threatcluster.io/dark-web/group/emperador) | 62 | 74 |  |
| [global secret group](https://threatcluster.io/dark-web/group/global%20secret%20group) | 59 | 63 |  |
| [insomnia](https://threatcluster.io/dark-web/group/insomnia) | 55 | 50 | 2026-09-17 |
| [termite](https://threatcluster.io/dark-web/group/termite) | 55 | 49 | 2026-10-09 |
| [gunra](https://threatcluster.io/dark-web/group/gunra) | 54 | 0 | 2026-09-04 |
| [panzer](https://threatcluster.io/dark-web/group/panzer) | 53 | 0 |  |
| [ailock](https://threatcluster.io/dark-web/group/ailock) | 51 | 61 | 2026-08-26 |
| [pixelleaks](https://threatcluster.io/dark-web/group/pixelleaks) | 51 | 86 |  |
| [blacknevas](https://threatcluster.io/dark-web/group/blacknevas) | 48 | 1 | 2026-09-17 |
| [dark project](https://threatcluster.io/dark-web/group/dark%20project) | 48 | 42 |  |
| [wallstreet](https://threatcluster.io/dark-web/group/wallstreet) | 48 | 1 |  |
| [m3rx](https://threatcluster.io/dark-web/group/m3rx) | 44 | 44 | 2026-09-29 |
| [cmdorganization](https://threatcluster.io/dark-web/group/cmdorganization) | 43 | 3 | 2026-07-31 |
| [embargo](https://threatcluster.io/dark-web/group/embargo) | 41 | 17 | 2026-09-09 |
| [j](https://threatcluster.io/dark-web/group/j) | 41 | 0 | 2025-11-01 |
| [global](https://threatcluster.io/dark-web/group/global) | 38 | 10 | 2026-09-12 |
| [bravox](https://threatcluster.io/dark-web/group/bravox) | 37 | 0 | 2026-10-16 |
| [crpxo](https://threatcluster.io/dark-web/group/crpxo) | 37 | 0 |  |
| [moneymessage](https://threatcluster.io/dark-web/group/moneymessage) | 36 | 0 | 2026-09-21 |
| [majinahanashi](https://threatcluster.io/dark-web/group/majinahanashi) | 35 | 0 |  |
| [vexy ransomware](https://threatcluster.io/dark-web/group/vexy%20ransomware) | 35 | 35 |  |
| [dan0n](https://threatcluster.io/dark-web/group/dan0n) | 33 | 0 | 2024-08-23 |
| [vortex](https://threatcluster.io/dark-web/group/vortex) | 33 | 25 |  |
| [alphalocker](https://threatcluster.io/dark-web/group/alphalocker) | 31 | 2 | 2026-02-28 |
| [eclipse](https://threatcluster.io/dark-web/group/eclipse) | 30 | 13 |  |
| [fulcrumsec](https://threatcluster.io/dark-web/group/fulcrumsec) | 30 | 30 | 2026-09-11 |
| [soulgroup](https://threatcluster.io/dark-web/group/soulgroup) | 30 | 0 |  |
| [whitearmor](https://threatcluster.io/dark-web/group/whitearmor) | 30 | 0 |  |
| [l group](https://threatcluster.io/dark-web/group/l%20group) | 28 | 0 |  |
| [hyflock](https://threatcluster.io/dark-web/group/hyflock) | 27 | 0 |  |
| [titan](https://threatcluster.io/dark-web/group/titan) | 26 | 26 | 2026-09-22 |
| [werewolves](https://threatcluster.io/dark-web/group/werewolves) | 26 | 0 | 2024-03-04 |
| [morpheus](https://threatcluster.io/dark-web/group/morpheus) | 25 | 0 | 2026-10-01 |
| [zawoo](https://threatcluster.io/dark-web/group/zawoo) | 25 | 0 |  |
| [shadowbyt3$](https://threatcluster.io/dark-web/group/shadowbyt3%24) | 24 | 23 | 2026-08-29 |
| [barracuda](https://threatcluster.io/dark-web/group/barracuda) | 23 | 2 |  |
| [iah6477](https://threatcluster.io/dark-web/group/iah6477) | 23 | 23 | 2026-10-15 |
| [climax inc](https://threatcluster.io/dark-web/group/climax%20inc) | 22 | 12 |  |
| [daixin](https://threatcluster.io/dark-web/group/daixin) | 22 | 53 | 2025-09-11 |
| [doommageddon](https://threatcluster.io/dark-web/group/doommageddon) | 22 | 21 |  |
| [aoqin](https://threatcluster.io/dark-web/group/aoqin) | 20 | 0 |  |
| [black x](https://threatcluster.io/dark-web/group/black%20x) | 20 | 0 |  |
| [helix](https://threatcluster.io/dark-web/group/helix) | 20 | 22 |  |
| [kazu](https://threatcluster.io/dark-web/group/kazu) | 20 | 0 | 2026-09-07 |
| [byod](https://threatcluster.io/dark-web/group/byod) | 19 | 0 |  |
| [ralord](https://threatcluster.io/dark-web/group/ralord) | 19 | 2 | 2025-04-27 |
| [curious worm](https://threatcluster.io/dark-web/group/curious%20worm) | 18 | 39 |  |
| [alp-001](https://threatcluster.io/dark-web/group/alp-001) | 17 | 0 | 2026-04-08 |
| [scarlettgroup](https://threatcluster.io/dark-web/group/scarlettgroup) | 16 | 0 |  |
| [exfilsquad](https://threatcluster.io/dark-web/group/exfilsquad) | 15 | 18 |  |
| [netrunner](https://threatcluster.io/dark-web/group/netrunner) | 15 | 17 | 2026-10-08 |
| [silentvault](https://threatcluster.io/dark-web/group/silentvault) | 15 | 0 |  |
| [blackout](https://threatcluster.io/dark-web/group/blackout) | 14 | 0 | 2026-11-23 |
| [inception](https://threatcluster.io/dark-web/group/inception) | 14 | 0 |  |
| [orion](https://threatcluster.io/dark-web/group/orion) | 14 | 21 | 2026-07-27 |
| [everstake](https://threatcluster.io/dark-web/group/everstake) | 13 | 18 |  |
| [icarus](https://threatcluster.io/dark-web/group/icarus) | 12 | 0 | 2026-06-23 |
| [imncrew](https://threatcluster.io/dark-web/group/imncrew) | 12 | 0 | 2025-09-16 |
| [blackwater](https://threatcluster.io/dark-web/group/blackwater) | 11 | 22 | 2026-08-24 |
| [dysphor1a](https://threatcluster.io/dark-web/group/dysphor1a) | 11 | 0 |  |
| [endzone](https://threatcluster.io/dark-web/group/endzone) | 11 | 576 |  |
| [falcon](https://threatcluster.io/dark-web/group/falcon) | 10 | 8 |  |
| [redact](https://threatcluster.io/dark-web/group/redact) | 10 | 10 |  |
| [umbra](https://threatcluster.io/dark-web/group/umbra) | 10 | 0 |  |
| [leakbazaar](https://threatcluster.io/dark-web/group/leakbazaar) | 9 | 0 | 2026-05-09 |
| [secp0](https://threatcluster.io/dark-web/group/secp0) | 8 | 9 | 2026-09-22 |
| [the seven deadly sins](https://threatcluster.io/dark-web/group/the%20seven%20deadly%20sins) | 8 | 8 |  |
| [ulose](https://threatcluster.io/dark-web/group/ulose) | 8 | 0 |  |
| [vanhelsing](https://threatcluster.io/dark-web/group/vanhelsing) | 8 | 0 | 2025-04-05 |
| [0mega](https://threatcluster.io/dark-web/group/0mega) | 7 | 0 | 2024-01-25 |
| [gammax](https://threatcluster.io/dark-web/group/gammax) | 7 | 9 |  |
| [karma](https://threatcluster.io/dark-web/group/karma) | 7 | 0 | 2021-10-04 |
| [malekteam](https://threatcluster.io/dark-web/group/malekteam) | 7 | 0 | 2024-04-05 |
| [obsoft](https://threatcluster.io/dark-web/group/obsoft) | 7 | 0 |  |
| [runsomewares](https://threatcluster.io/dark-web/group/runsomewares) | 7 | 12 | 2025-07-10 |
| [shiba](https://threatcluster.io/dark-web/group/shiba) | 7 | 0 |  |
| [vypr](https://threatcluster.io/dark-web/group/vypr) | 7 | 0 |  |
| [0day syndicate](https://threatcluster.io/dark-web/group/0day%20syndicate) | 5 | 0 |  |
| [exitium](https://threatcluster.io/dark-web/group/exitium) | 5 | 9 | 2026-10-10 |
| [gdlockersec](https://threatcluster.io/dark-web/group/gdlockersec) | 5 | 0 | 2025-01-26 |
| [ms13089](https://threatcluster.io/dark-web/group/ms13089) | 5 | 9 | 2026-08-15 |
| [prinzeugen](https://threatcluster.io/dark-web/group/prinzeugen) | 5 | 1 | 2026-06-04 |
| [spirals](https://threatcluster.io/dark-web/group/spirals) | 5 | 6 |  |
| [valencialeaks](https://threatcluster.io/dark-web/group/valencialeaks) | 5 | 0 | 2024-09-18 |
| [handsome boy hacking club](https://threatcluster.io/dark-web/group/handsome%20boy%20hacking%20club) | 4 | 4 |  |
| [satanlockv2](https://threatcluster.io/dark-web/group/satanlockv2) | 4 | 0 | 2025-07-07 |
| [triple x](https://threatcluster.io/dark-web/group/triple%20x) | 4 | 0 |  |
| [blacklocks](https://threatcluster.io/dark-web/group/blacklocks) | 3 | 0 |  |
| [d1r](https://threatcluster.io/dark-web/group/d1r) | 3 | 0 |  |
| [ethics](https://threatcluster.io/dark-web/group/ethics) | 3 | 0 |  |
| [puppeteer](https://threatcluster.io/dark-web/group/puppeteer) | 3 | 0 |  |
| [rebornvc](https://threatcluster.io/dark-web/group/rebornvc) | 3 | 0 | 2025-07-09 |
| [timc](https://threatcluster.io/dark-web/group/timc) | 3 | 0 | 2026-04-09 |
| [blackfield](https://threatcluster.io/dark-web/group/blackfield) | 2 | 0 |  |
| [bluewhale](https://threatcluster.io/dark-web/group/bluewhale) | 2 | 0 |  |
| [imnotavillain](https://threatcluster.io/dark-web/group/imnotavillain) | 2 | 1 |  |
| [mimori](https://threatcluster.io/dark-web/group/mimori) | 2 | 0 |  |
| [sensayq](https://threatcluster.io/dark-web/group/sensayq) | 2 | 0 | 2024-06-04 |
| [the green blood group](https://threatcluster.io/dark-web/group/the%20green%20blood%20group) | 2 | 0 |  |
| [black-eris](https://threatcluster.io/dark-web/group/black-eris) | 1 | 0 |  |
| [destello](https://threatcluster.io/dark-web/group/destello) | 1 | 2 |  |
| [loki](https://threatcluster.io/dark-web/group/loki) | 1 | 0 | 2026-03-12 |
| [notpetya](https://threatcluster.io/dark-web/group/notpetya) | 1 | 0 |  |
| [robinhood](https://threatcluster.io/dark-web/group/robinhood) | 1 | 0 | 2021-12-06 |
| [sovcali](https://threatcluster.io/dark-web/group/sovcali) | 1 | 0 |  |
<!--/GROUPS-->


`groups.csv`

| Column | Meaning |
|---|---|
| `group` | Canonical lowercase name |
| `active` | Whether our crawler could reach a leak site recently — not whether the group has disbanded |
| `first_seen`, `last_seen` | Activity window |
| `victim_count` | Total claimed victims (aggregated) |
| `first_party_victims` | Victims we read off this group's own site |
| `mirrors_up` | Onion addresses that answered on the last probe |
| `screenshot_url` | Our own capture of the leak site front page, face-blurred |

Every group has a page at `https://threatcluster.io/dark-web/group/{group}` and every victim at
`https://threatcluster.io/dark-web/victim/{slug}`.

---

## Onion infrastructure

`onions.csv`

| Column | Meaning |
|---|---|
| `onion_url` | The address |
| `kind` | `leak_site` (actively monitored) or an archived category (`market`, `forum`, …) |
| `operator` | Group / site name where known |
| `reachability` | `up` / `down` from **our own probe**; blank means archived and no longer probed |
| `last_checked` | When we last probed it |

This is a directory of criminal infrastructure published for research, blocking and
monitoring — the same basis on which other public trackers publish theirs. Addresses are ones
the operators advertise themselves; nothing here is a credential or an access route.

---

## Caveats

- **Claims, not confirmations.** A listing means a group *said* it breached an organisation.
- **Names are as the group wrote them**, including typos and stylisation. Match on `website`
  where present rather than on `victim`.
- **Claimed sizes are verbatim** in the API record. `0.00 GB` alongside a large file count is
  the group's page being wrong, faithfully recorded; we don't correct it.
- **Screenshots are ours** — captured by our crawler with faces blurred. No third-party images
  are redistributed.

---

## Reporting

Listed in error, or an organisation that wants its entry reviewed:
[hello@threatcluster.io](mailto:hello@threatcluster.io).

## Links

- Browse: [threatcluster.io/dark-web](https://threatcluster.io/dark-web) · [all groups](https://threatcluster.io/dark-web/groups) · [recent victims](https://threatcluster.io/dark-web/victims)
- IOC feeds (domains, IPs, hashes, wallets): [Public-Feeds-IOCs](https://github.com/Jam0k/Public-Feeds-IOCs)
- API quick start: [threatcluster.io/api](https://threatcluster.io/api) · [leak-site endpoints](https://threatcluster.io/about/dark-web-api) · client and examples: [Cyber-Threat-Intelligence-API](https://github.com/Jam0k/Cyber-Threat-Intelligence-API)
