# Ransomware-Intel

Free, no-auth ransomware leak-site intelligence from [ThreatCluster](https://threatcluster.io/dark-web):
victims, groups, and the onion infrastructure behind them — snapshotted here daily so the git
history is a timestamped record.

**TLP:CLEAR.** Free to use in your own environment and in non-commercial community defence work, with attribution to ThreatCluster. Redistributing this data as part of a commercial product or service requires a licence; see the [terms](https://threatcluster.io/terms).

<!--STATS-->
_Last updated: 2027-01-02 13:59 UTC_

| | |
|---|---|
| Ransomware groups tracked | **116** |
| Victims in this snapshot (last 7 days, 24 hours behind) | **10** |
| Of those, read first-hand from leak sites | **1** |
| Onion addresses catalogued | **718** (131 confirmed up at last probe) |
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
_116 active groups; top 150 by claimed victims._

| Group | Claimed victims | Read first-hand | Last seen |
|---|---:|---:|---|
| [qilin](https://threatcluster.io/dark-web/group/qilin) | 2,489 | 392 | 2026-12-30 |
| [akira](https://threatcluster.io/dark-web/group/akira) | 1,496 | 0 | 2026-12-14 |
| [thegentlemen](https://threatcluster.io/dark-web/group/thegentlemen) | 1,300 | 0 | 2027-01-02 |
| [incransom](https://threatcluster.io/dark-web/group/incransom) | 1,022 | 221 | 2027-01-01 |
| [play](https://threatcluster.io/dark-web/group/play) | 1,019 | 34 | 2026-12-28 |
| [safepay](https://threatcluster.io/dark-web/group/safepay) | 635 | 153 | 2026-12-22 |
| [n0n](https://threatcluster.io/dark-web/group/n0n) | 459 | 137 | 2026-12-30 |
| [lockbit5](https://threatcluster.io/dark-web/group/lockbit5) | 411 | 352 | 2027-01-01 |
| [nightspire](https://threatcluster.io/dark-web/group/nightspire) | 369 | 24 | 2026-12-18 |
| [everest](https://threatcluster.io/dark-web/group/everest) | 323 | 291 | 2026-12-31 |
| [rhysida](https://threatcluster.io/dark-web/group/rhysida) | 308 | 0 | 2026-12-30 |
| [silentransomgroup](https://threatcluster.io/dark-web/group/silentransomgroup) | 228 | 0 | 2026-12-24 |
| [spacebears](https://threatcluster.io/dark-web/group/spacebears) | 180 | 84 | 2026-12-22 |
| [medusalocker](https://threatcluster.io/dark-web/group/medusalocker) | 179 | 0 | 2026-12-18 |
| [ransomhouse](https://threatcluster.io/dark-web/group/ransomhouse) | 160 | 0 | 2026-12-23 |
| [interlock](https://threatcluster.io/dark-web/group/interlock) | 159 | 57 | 2026-12-24 |
| [braincipher](https://threatcluster.io/dark-web/group/braincipher) | 157 | 201 | 2026-12-31 |
| [pear](https://threatcluster.io/dark-web/group/pear) | 154 | 76 | 2026-12-25 |
| [2027 dataleaks](https://threatcluster.io/dark-web/group/2027%20dataleaks) | 149 | 124 | 2026-12-29 |
| [direwolf](https://threatcluster.io/dark-web/group/direwolf) | 133 | 51 | 2026-12-23 |
| [genesis](https://threatcluster.io/dark-web/group/genesis) | 130 | 51 | 2026-12-17 |
| [anubis](https://threatcluster.io/dark-web/group/anubis) | 127 | 110 | 2027-01-02 |
| [booba project](https://threatcluster.io/dark-web/group/booba%20project) | 109 | 16 | 2026-12-29 |
| [payload](https://threatcluster.io/dark-web/group/payload) | 106 | 121 | 2027-01-01 |
| [payoutsking](https://threatcluster.io/dark-web/group/payoutsking) | 90 | 0 | 2027-01-02 |
| [emperador](https://threatcluster.io/dark-web/group/emperador) | 86 | 104 | 2026-12-29 |
| [orova](https://threatcluster.io/dark-web/group/orova) | 86 | 0 | 2026-12-29 |
| [aurora](https://threatcluster.io/dark-web/group/aurora) | 80 | 97 | 2026-12-23 |
| [metaencryptor](https://threatcluster.io/dark-web/group/metaencryptor) | 73 | 105 | 2026-12-23 |
| [vortex](https://threatcluster.io/dark-web/group/vortex) | 72 | 50 | 2026-12-21 |
| [m3rx](https://threatcluster.io/dark-web/group/m3rx) | 68 | 81 | 2026-12-31 |
| [global secret group](https://threatcluster.io/dark-web/group/global%20secret%20group) | 67 | 75 | 2026-12-23 |
| [abyss](https://threatcluster.io/dark-web/group/abyss) | 63 | 55 | 2026-12-24 |
| [gunra](https://threatcluster.io/dark-web/group/gunra) | 62 | 0 | 2026-12-27 |
| [dark project](https://threatcluster.io/dark-web/group/dark%20project) | 60 | 54 | 2026-12-29 |
| [wallstreet](https://threatcluster.io/dark-web/group/wallstreet) | 59 | 1 | 2026-12-20 |
| [termite](https://threatcluster.io/dark-web/group/termite) | 58 | 52 | 2027-01-01 |
| [lamashtu](https://threatcluster.io/dark-web/group/lamashtu) | 57 | 0 | 2026-12-07 |
| [insomnia](https://threatcluster.io/dark-web/group/insomnia) | 55 | 55 | 2026-12-29 |
| [panzer](https://threatcluster.io/dark-web/group/panzer) | 55 | 0 | 2027-01-02 |
| [whitearmor](https://threatcluster.io/dark-web/group/whitearmor) | 52 | 0 | 2027-01-02 |
| [nitrogen](https://threatcluster.io/dark-web/group/nitrogen) | 51 | 10 | 2026-12-27 |
| [ailock](https://threatcluster.io/dark-web/group/ailock) | 50 | 65 | 2026-12-17 |
| [vexy ransomware](https://threatcluster.io/dark-web/group/vexy%20ransomware) | 49 | 48 | 2026-12-24 |
| [majinahanashi](https://threatcluster.io/dark-web/group/majinahanashi) | 45 | 0 | 2027-01-02 |
| [eclipse](https://threatcluster.io/dark-web/group/eclipse) | 44 | 14 | 2027-01-01 |
| [blacknevas](https://threatcluster.io/dark-web/group/blacknevas) | 43 | 1 | 2026-12-19 |
| [securotrop](https://threatcluster.io/dark-web/group/securotrop) | 43 | 41 | 2027-01-01 |
| [bravox](https://threatcluster.io/dark-web/group/bravox) | 41 | 0 | 2026-12-27 |
| [alduin](https://threatcluster.io/dark-web/group/alduin) | 38 | 0 | 2026-12-29 |
| [hyflock](https://threatcluster.io/dark-web/group/hyflock) | 38 | 0 | 2026-12-28 |
| [soulgroup](https://threatcluster.io/dark-web/group/soulgroup) | 36 | 0 | 2026-12-18 |
| [aoqin](https://threatcluster.io/dark-web/group/aoqin) | 32 | 0 | 2026-12-22 |
| [iah6477](https://threatcluster.io/dark-web/group/iah6477) | 32 | 32 | 2026-12-31 |
| [redwire](https://threatcluster.io/dark-web/group/redwire) | 31 | 0 | 2026-12-26 |
| [barracuda](https://threatcluster.io/dark-web/group/barracuda) | 29 | 2 | 2026-12-20 |
| [wasp](https://threatcluster.io/dark-web/group/wasp) | 29 | 0 | 2027-01-01 |
| [byod](https://threatcluster.io/dark-web/group/byod) | 28 | 0 | 2026-12-14 |
| [inception](https://threatcluster.io/dark-web/group/inception) | 28 | 0 | 2026-12-12 |
| [morpheus](https://threatcluster.io/dark-web/group/morpheus) | 28 | 0 | 2026-12-22 |
| [climax inc](https://threatcluster.io/dark-web/group/climax%20inc) | 27 | 17 | 2026-12-30 |
| [scarlettgroup](https://threatcluster.io/dark-web/group/scarlettgroup) | 26 | 0 | 2026-12-15 |
| [silentvault](https://threatcluster.io/dark-web/group/silentvault) | 26 | 0 | 2026-12-12 |
| [ven0m](https://threatcluster.io/dark-web/group/ven0m) | 26 | 0 | 2026-12-19 |
| [black x](https://threatcluster.io/dark-web/group/black%20x) | 25 | 0 | 2026-12-22 |
| [doommageddon](https://threatcluster.io/dark-web/group/doommageddon) | 24 | 24 | 2026-12-25 |
| [memory hole](https://threatcluster.io/dark-web/group/memory%20hole) | 24 | 9 | 2026-12-27 |
| [kazu](https://threatcluster.io/dark-web/group/kazu) | 21 | 0 | 2026-12-20 |
| [osiris](https://threatcluster.io/dark-web/group/osiris) | 21 | 0 | 2027-01-01 |
| [falcon](https://threatcluster.io/dark-web/group/falcon) | 20 | 16 | 2026-12-29 |
| [moneymessage](https://threatcluster.io/dark-web/group/moneymessage) | 20 | 0 | 2026-12-21 |
| [sanguis](https://threatcluster.io/dark-web/group/sanguis) | 20 | 24 | 2026-12-29 |
| [netrunner](https://threatcluster.io/dark-web/group/netrunner) | 19 | 19 | 2026-12-22 |
| [endzone](https://threatcluster.io/dark-web/group/endzone) | 18 | 584 | 2026-12-19 |
| [everstake](https://threatcluster.io/dark-web/group/everstake) | 18 | 19 | 2026-12-27 |
| [bluewhale](https://threatcluster.io/dark-web/group/bluewhale) | 17 | 0 | 2027-01-01 |
| [obsoft](https://threatcluster.io/dark-web/group/obsoft) | 17 | 14 | 2026-12-30 |
| [gorgona](https://threatcluster.io/dark-web/group/gorgona) | 16 | 0 | 2026-12-17 |
| [blackout](https://threatcluster.io/dark-web/group/blackout) | 15 | 0 | 2026-12-26 |
| [exodus](https://threatcluster.io/dark-web/group/exodus) | 14 | 0 | 2026-12-30 |
| [h4x0r laab](https://threatcluster.io/dark-web/group/h4x0r%20laab) | 14 | 0 | 2027-01-02 |
| [redpipe](https://threatcluster.io/dark-web/group/redpipe) | 14 | 0 | 2027-01-02 |
| [shard](https://threatcluster.io/dark-web/group/shard) | 13 | 12 | 2026-12-13 |
| [spirals](https://threatcluster.io/dark-web/group/spirals) | 13 | 15 | 2026-12-31 |
| [tempest](https://threatcluster.io/dark-web/group/tempest) | 12 | 0 | 2026-12-18 |
| [shiba](https://threatcluster.io/dark-web/group/shiba) | 11 | 0 | 2026-12-29 |
| [takahashi](https://threatcluster.io/dark-web/group/takahashi) | 11 | 0 | 2026-12-26 |
| [handsome boy hacking club](https://threatcluster.io/dark-web/group/handsome%20boy%20hacking%20club) | 10 | 4 | 2026-12-19 |
| [mimori](https://threatcluster.io/dark-web/group/mimori) | 10 | 8 | 2026-12-27 |
| [red john](https://threatcluster.io/dark-web/group/red%20john) | 10 | 0 | 2026-12-30 |
| [kotik](https://threatcluster.io/dark-web/group/kotik) | 9 | 9 | 2026-12-12 |
| [runsomewares](https://threatcluster.io/dark-web/group/runsomewares) | 9 | 14 | 2026-12-22 |
| [paradox](https://threatcluster.io/dark-web/group/paradox) | 8 | 6 | 2027-01-01 |
| [thecabal](https://threatcluster.io/dark-web/group/thecabal) | 7 | 0 | 2026-12-25 |
| [vantacore](https://threatcluster.io/dark-web/group/vantacore) | 7 | 7 | 2026-12-27 |
| [x corp](https://threatcluster.io/dark-web/group/x%20corp) | 7 | 0 | 2026-12-27 |
| [kodot](https://threatcluster.io/dark-web/group/kodot) | 6 | 0 | 2027-01-01 |
| [sub-rosa](https://threatcluster.io/dark-web/group/sub-rosa) | 6 | 0 | 2026-12-30 |
| [azur](https://threatcluster.io/dark-web/group/azur) | 5 | 6 | 2026-12-15 |
| [blackledger](https://threatcluster.io/dark-web/group/blackledger) | 5 | 0 | 2027-01-01 |
| [kn0tt](https://threatcluster.io/dark-web/group/kn0tt) | 5 | 4 | 2026-12-22 |
| [syntax](https://threatcluster.io/dark-web/group/syntax) | 5 | 6 | 2026-12-29 |
| [team13](https://threatcluster.io/dark-web/group/team13) | 4 | 4 | 2026-12-27 |
| [cuckleaks](https://threatcluster.io/dark-web/group/cuckleaks) | 3 | 0 | 2027-01-02 |
| [exfs](https://threatcluster.io/dark-web/group/exfs) | 3 | 0 | 2026-12-27 |
| [nullset](https://threatcluster.io/dark-web/group/nullset) | 3 | 0 | 2026-12-31 |
| [sovcali](https://threatcluster.io/dark-web/group/sovcali) | 3 | 0 | 2026-12-10 |
| [atlas](https://threatcluster.io/dark-web/group/atlas) | 2 | 0 | 2026-12-28 |
| [ivy glimmer](https://threatcluster.io/dark-web/group/ivy%20glimmer) | 2 | 2 | 2026-12-28 |
| [rooklocker](https://threatcluster.io/dark-web/group/rooklocker) | 2 | 0 | 2026-12-23 |
| [takeover](https://threatcluster.io/dark-web/group/takeover) | 2 | 2 | 2026-12-23 |
| [ammit](https://threatcluster.io/dark-web/group/ammit) | 1 | 0 | 2026-12-27 |
| [nothing](https://threatcluster.io/dark-web/group/nothing) | 1 | 0 | 2026-12-30 |
| [onslaught](https://threatcluster.io/dark-web/group/onslaught) | 1 | 3 | 2026-12-11 |
| [rx00rx](https://threatcluster.io/dark-web/group/rx00rx) | 1 | 2 | 2026-12-27 |
| [samurai](https://threatcluster.io/dark-web/group/samurai) | 1 | 0 | 2026-12-27 |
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
