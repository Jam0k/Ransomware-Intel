# Ransomware-Intel

Free, no-auth ransomware leak-site intelligence from [ThreatCluster](https://threatcluster.io/dark-web):
victims, groups, and the onion infrastructure behind them — snapshotted here daily so the git
history is a timestamped record.

**TLP:CLEAR.** Free to use in your own environment and in non-commercial community defence work, with attribution to ThreatCluster. Redistributing this data as part of a commercial product or service requires a licence; see the [terms](https://threatcluster.io/terms).

<!--STATS-->
_Last updated: 2026-12-17 13:42 UTC_

| | |
|---|---|
| Ransomware groups tracked | **100** |
| Victims in this snapshot (last 7 days, 24 hours behind) | **10** |
| Of those, read first-hand from leak sites | **4** |
| Onion addresses catalogued | **697** (106 confirmed up at last probe) |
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
_100 active groups; top 150 by claimed victims._

| Group | Claimed victims | Read first-hand | Last seen |
|---|---:|---:|---|
| [qilin](https://threatcluster.io/dark-web/group/qilin) | 2,441 | 353 | 2026-12-16 |
| [akira](https://threatcluster.io/dark-web/group/akira) | 1,496 | 0 | 2026-12-14 |
| [thegentlemen](https://threatcluster.io/dark-web/group/thegentlemen) | 1,214 | 0 | 2026-12-17 |
| [incransom](https://threatcluster.io/dark-web/group/incransom) | 1,009 | 77 | 2026-12-16 |
| [play](https://threatcluster.io/dark-web/group/play) | 1,003 | 17 | 2026-12-16 |
| [clop](https://threatcluster.io/dark-web/group/clop) | 851 | 139 | 2026-12-02 |
| [safepay](https://threatcluster.io/dark-web/group/safepay) | 626 | 144 | 2026-12-14 |
| [n0n](https://threatcluster.io/dark-web/group/n0n) | 426 | 120 | 2026-12-17 |
| [lockbit5](https://threatcluster.io/dark-web/group/lockbit5) | 394 | 347 | 2026-12-15 |
| [nightspire](https://threatcluster.io/dark-web/group/nightspire) | 363 | 24 | 2026-12-14 |
| [everest](https://threatcluster.io/dark-web/group/everest) | 304 | 272 | 2026-12-13 |
| [rhysida](https://threatcluster.io/dark-web/group/rhysida) | 283 | 0 | 2026-12-17 |
| [silentransomgroup](https://threatcluster.io/dark-web/group/silentransomgroup) | 227 | 0 | 2026-12-17 |
| [spacebears](https://threatcluster.io/dark-web/group/spacebears) | 174 | 76 | 2026-12-14 |
| [krybit](https://threatcluster.io/dark-web/group/krybit) | 172 | 452 | 2026-11-19 |
| [ransomhouse](https://threatcluster.io/dark-web/group/ransomhouse) | 156 | 0 | 2026-12-07 |
| [interlock](https://threatcluster.io/dark-web/group/interlock) | 154 | 57 | 2026-12-12 |
| [pear](https://threatcluster.io/dark-web/group/pear) | 152 | 73 | 2026-12-17 |
| [braincipher](https://threatcluster.io/dark-web/group/braincipher) | 149 | 184 | 2026-12-15 |
| [medusalocker](https://threatcluster.io/dark-web/group/medusalocker) | 139 | 0 | 2026-12-17 |
| [direwolf](https://threatcluster.io/dark-web/group/direwolf) | 132 | 50 | 2026-11-27 |
| [genesis](https://threatcluster.io/dark-web/group/genesis) | 130 | 51 | 2026-12-17 |
| [anubis](https://threatcluster.io/dark-web/group/anubis) | 124 | 110 | 2026-12-16 |
| [settra](https://threatcluster.io/dark-web/group/settra) | 122 | 0 | 2026-11-20 |
| [deadlock](https://threatcluster.io/dark-web/group/deadlock) | 117 | 48 | 2026-12-01 |
| [2027 dataleaks](https://threatcluster.io/dark-web/group/2027%20dataleaks) | 114 | 0 | 2026-12-16 |
| [apt73](https://threatcluster.io/dark-web/group/apt73) | 100 | 392 | 2026-11-30 |
| [booba project](https://threatcluster.io/dark-web/group/booba%20project) | 97 | 16 | 2026-12-14 |
| [payload](https://threatcluster.io/dark-web/group/payload) | 93 | 107 | 2026-12-15 |
| [orova](https://threatcluster.io/dark-web/group/orova) | 85 | 0 | 2026-12-13 |
| [payoutsking](https://threatcluster.io/dark-web/group/payoutsking) | 85 | 0 | 2026-12-04 |
| [aurora](https://threatcluster.io/dark-web/group/aurora) | 78 | 95 | 2026-12-16 |
| [emperador](https://threatcluster.io/dark-web/group/emperador) | 78 | 91 | 2026-12-15 |
| [beast](https://threatcluster.io/dark-web/group/beast) | 70 | 49 | 2026-11-29 |
| [vortex](https://threatcluster.io/dark-web/group/vortex) | 68 | 46 | 2026-12-17 |
| [metaencryptor](https://threatcluster.io/dark-web/group/metaencryptor) | 66 | 105 | 2026-12-14 |
| [m3rx](https://threatcluster.io/dark-web/group/m3rx) | 65 | 77 | 2026-12-17 |
| [global secret group](https://threatcluster.io/dark-web/group/global%20secret%20group) | 60 | 68 | 2026-12-04 |
| [lamashtu](https://threatcluster.io/dark-web/group/lamashtu) | 57 | 0 | 2026-12-07 |
| [wallstreet](https://threatcluster.io/dark-web/group/wallstreet) | 56 | 1 | 2026-12-16 |
| [dark project](https://threatcluster.io/dark-web/group/dark%20project) | 53 | 47 | 2026-12-11 |
| [insomnia](https://threatcluster.io/dark-web/group/insomnia) | 53 | 53 | 2026-12-09 |
| [panzer](https://threatcluster.io/dark-web/group/panzer) | 53 | 0 | 2026-11-30 |
| [pixelleaks](https://threatcluster.io/dark-web/group/pixelleaks) | 51 | 88 | 2026-11-26 |
| [crypto24](https://threatcluster.io/dark-web/group/crypto24) | 50 | 10 | 2026-11-19 |
| [ailock](https://threatcluster.io/dark-web/group/ailock) | 48 | 63 | 2026-12-08 |
| [vexy ransomware](https://threatcluster.io/dark-web/group/vexy%20ransomware) | 42 | 41 | 2026-12-10 |
| [blacknevas](https://threatcluster.io/dark-web/group/blacknevas) | 41 | 1 | 2026-12-09 |
| [bravox](https://threatcluster.io/dark-web/group/bravox) | 40 | 0 | 2026-12-12 |
| [majinahanashi](https://threatcluster.io/dark-web/group/majinahanashi) | 40 | 0 | 2026-12-04 |
| [whitearmor](https://threatcluster.io/dark-web/group/whitearmor) | 39 | 0 | 2026-12-16 |
| [alduin](https://threatcluster.io/dark-web/group/alduin) | 35 | 0 | 2026-12-14 |
| [soulgroup](https://threatcluster.io/dark-web/group/soulgroup) | 35 | 0 | 2026-12-13 |
| [hyflock](https://threatcluster.io/dark-web/group/hyflock) | 34 | 0 | 2026-12-14 |
| [eclipse](https://threatcluster.io/dark-web/group/eclipse) | 33 | 14 | 2026-12-11 |
| [iah6477](https://threatcluster.io/dark-web/group/iah6477) | 31 | 31 | 2026-12-14 |
| [byod](https://threatcluster.io/dark-web/group/byod) | 28 | 0 | 2026-12-14 |
| [inception](https://threatcluster.io/dark-web/group/inception) | 28 | 0 | 2026-12-12 |
| [aoqin](https://threatcluster.io/dark-web/group/aoqin) | 27 | 0 | 2026-12-16 |
| [morpheus](https://threatcluster.io/dark-web/group/morpheus) | 26 | 0 | 2026-12-08 |
| [scarlettgroup](https://threatcluster.io/dark-web/group/scarlettgroup) | 26 | 0 | 2026-12-15 |
| [silentvault](https://threatcluster.io/dark-web/group/silentvault) | 26 | 0 | 2026-12-12 |
| [barracuda](https://threatcluster.io/dark-web/group/barracuda) | 25 | 2 | 2026-12-11 |
| [black x](https://threatcluster.io/dark-web/group/black%20x) | 23 | 0 | 2026-12-12 |
| [doommageddon](https://threatcluster.io/dark-web/group/doommageddon) | 23 | 22 | 2026-12-04 |
| [climax inc](https://threatcluster.io/dark-web/group/climax%20inc) | 22 | 12 | 2026-11-25 |
| [helix](https://threatcluster.io/dark-web/group/helix) | 20 | 22 | 2026-11-18 |
| [memory hole](https://threatcluster.io/dark-web/group/memory%20hole) | 20 | 0 | 2026-12-16 |
| [ven0m](https://threatcluster.io/dark-web/group/ven0m) | 19 | 0 | 2026-12-14 |
| [curious worm](https://threatcluster.io/dark-web/group/curious%20worm) | 18 | 41 | 2026-11-18 |
| [netrunner](https://threatcluster.io/dark-web/group/netrunner) | 17 | 17 | 2026-11-26 |
| [endzone](https://threatcluster.io/dark-web/group/endzone) | 16 | 580 | 2026-12-17 |
| [everstake](https://threatcluster.io/dark-web/group/everstake) | 16 | 18 | 2026-12-16 |
| [gorgona](https://threatcluster.io/dark-web/group/gorgona) | 16 | 0 | 2026-12-17 |
| [osiris](https://threatcluster.io/dark-web/group/osiris) | 16 | 0 | 2026-12-14 |
| [blackout](https://threatcluster.io/dark-web/group/blackout) | 14 | 0 | 2026-11-23 |
| [shard](https://threatcluster.io/dark-web/group/shard) | 13 | 12 | 2026-12-13 |
| [falcon](https://threatcluster.io/dark-web/group/falcon) | 12 | 8 | 2026-12-12 |
| [obsoft](https://threatcluster.io/dark-web/group/obsoft) | 12 | 9 | 2026-12-15 |
| [h4x0r laab](https://threatcluster.io/dark-web/group/h4x0r%20laab) | 11 | 0 | 2026-12-05 |
| [sanguis](https://threatcluster.io/dark-web/group/sanguis) | 11 | 0 | 2026-12-17 |
| [tempest](https://threatcluster.io/dark-web/group/tempest) | 11 | 0 | 2026-12-16 |
| [kotik](https://threatcluster.io/dark-web/group/kotik) | 9 | 9 | 2026-12-12 |
| [redwire](https://threatcluster.io/dark-web/group/redwire) | 9 | 0 | 2026-12-17 |
| [spirals](https://threatcluster.io/dark-web/group/spirals) | 9 | 11 | 2026-12-15 |
| [takahashi](https://threatcluster.io/dark-web/group/takahashi) | 9 | 0 | 2026-12-15 |
| [handsome boy hacking club](https://threatcluster.io/dark-web/group/handsome%20boy%20hacking%20club) | 8 | 4 | 2026-12-15 |
| [runsomewares](https://threatcluster.io/dark-web/group/runsomewares) | 8 | 13 | 2026-12-16 |
| [shiba](https://threatcluster.io/dark-web/group/shiba) | 8 | 0 | 2026-12-14 |
| [fulcrumsec](https://threatcluster.io/dark-web/group/fulcrumsec) | 7 | 30 | 2026-11-19 |
| [azur](https://threatcluster.io/dark-web/group/azur) | 5 | 6 | 2026-12-15 |
| [thecabal](https://threatcluster.io/dark-web/group/thecabal) | 5 | 0 | 2026-12-11 |
| [puppeteer](https://threatcluster.io/dark-web/group/puppeteer) | 3 | 0 | 2026-11-28 |
| [secp0](https://threatcluster.io/dark-web/group/secp0) | 3 | 9 | 2026-11-24 |
| [sovcali](https://threatcluster.io/dark-web/group/sovcali) | 3 | 0 | 2026-12-10 |
| [black-eris](https://threatcluster.io/dark-web/group/black-eris) | 2 | 0 | 2026-11-30 |
| [sub-rosa](https://threatcluster.io/dark-web/group/sub-rosa) | 2 | 0 | 2026-12-16 |
| [syntax](https://threatcluster.io/dark-web/group/syntax) | 2 | 3 | 2026-12-14 |
| [onslaught](https://threatcluster.io/dark-web/group/onslaught) | 1 | 2 | 2026-12-11 |
| [takeover](https://threatcluster.io/dark-web/group/takeover) | 1 | 0 | 2026-12-17 |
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
