<a href="manuel-1312.nfo"><img src="assets/manuel-1312.svg" width="100%" alt="ASCII art in block characters: a kitten with its tongue out, next to the name MANUEL 1312"></a>

# Manuel Sánchez Brito

I'm a security engineer in Murcia, Spain. I build [lazyios](https://github.com/Manuel-1312/lazyios), a terminal app that shows which servers the apps on an iPhone talk to. I also reverse engineer malware: [this analysis](https://github.com/Manuel-1312/salat-stealer-analysis) goes from an obfuscated Go loader to the Salat Stealer family. I'm open to remote or hybrid work: [LinkedIn](https://www.linkedin.com/in/manuel-sanchez-brito/), [email](mailto:nodo.automatizacion@gmail.com), [CV](Manuel-Sanchez-CV.pdf).

## lazyios shows iPhone traffic by app, over USB

[![lazyios on demo data: a live capture, connections with their domains and a privacy score per app](https://raw.githubusercontent.com/Manuel-1312/lazyios/main/docs/demo.gif)](https://github.com/Manuel-1312/lazyios)

lazyios reads the phone's own packet stream over USB, with no jailbreak, proxy or VPN profile. It takes domain names from DNS answers and TLS handshakes, matches them to the app that owns each connection, and flags trackers listed in AdGuard's companiesdb. It also reads the system log, lists processes and compares saved sessions offline.

- Packets and session files are treated as hostile input, with limits on size, nesting and number ranges.
- Version 0.6.1 has 276 tests, run on Windows, macOS and Linux. The release binaries come with SHA-256 sums and a build provenance attestation. I tested this release with the suite and demo data, not on a real iPhone.
- It can't name a server when the app uses encrypted DNS, Encrypted Client Hello, iCloud Private Relay or QUIC without a visible DNS lookup. Those rows show the IP address.

It is written in Python with Textual and published on [PyPI](https://pypi.org/project/lazyios/). The repo has the [architecture](https://github.com/Manuel-1312/lazyios/blob/main/docs/ARCHITECTURE.md) and a [technical audit](https://github.com/Manuel-1312/lazyios/blob/main/docs/AUDIT.md).

## Fixes and reports sent to nuclei, objection and pymobiledevice3

One fix is merged and one is waiting for review. The third report turned out to be iOS behaviour.

| Project | What I found | State |
|---|---|---|
| [projectdiscovery/nuclei #8140](https://github.com/projectdiscovery/nuclei/pull/8140) | When a template had no `reference` field, every word matcher hit a nil pointer and Go recovered from the panic. I added a nil-safe method and a test. `Go` | Merged |
| [sensepost/objection #827](https://github.com/sensepost/objection/pull/827) | On Windows, a recursive download could write files outside the destination folder (path traversal). The pull request has the fix and tests. `Python` | Open, no review yet |
| [doronz88/pymobiledevice3 #2092](https://github.com/doronz88/pymobiledevice3/issues/2092) | On iOS 27.2 every connection I captured with `NetworkMonitor` had process ID −2. The maintainer reproduced it and traced it to a permission check on the phone, also present in earlier iOS versions. | Closed, cause is in iOS |

## Design notes for TRACEZ and GRIMZ, my private products

I build two commercial products at [no-do.dev](https://no-do.dev): TRACEZ, for OSINT investigations, and GRIMZ, for authorised penetration testing. The code is private. The [architecture notes](ARCHITECTURE.md) explain the design decisions, such as why evidence reports are signed with Ed25519 and how GRIMZ refuses targets outside the agreed scope.

## Audio meters for Spotify

[minimeters-bridge](https://github.com/Manuel-1312/minimeters-bridge) captures the system's audio output, measures loudness (LUFS), true peak and spectrum, and streams the numbers over a local WebSocket. [realmeters-spotify](https://github.com/Manuel-1312/realmeters-spotify) draws them inside Spotify and is listed on the Spicetify Marketplace. The code is Python and TypeScript.

## No dependency found between digits of π

[pi-digit-dependencies](https://github.com/Manuel-1312/pi-digit-dependencies) (in Spanish) asks whether decimals of π at arithmetically related positions depend on each other. Six tests on the first billion decimals found no dependency; one of the six repeats an earlier test.

Claude designed the index sets, wrote the code, ran the statistics and drafted text under my direction, and ChatGPT audited the calculations. No human researcher has reviewed it yet. I fixed the current protocol before running it on π, but published it together with the results, so the order rests on my word.

## Where to see each skill

| Skill | Evidence |
|---|---|
| Python, packet parsing (pcap, DNS, TLS) | [lazyios `parsing.py`](https://github.com/Manuel-1312/lazyios/blob/main/src/lazyios/parsing.py) and its [tests](https://github.com/Manuel-1312/lazyios/blob/main/tests/test_parsing.py) |
| Malware reverse engineering, YARA and Sigma rules | [Salat Stealer analysis](https://github.com/Manuel-1312/salat-stealer-analysis) and its [rules](https://github.com/Manuel-1312/salat-stealer-analysis/tree/main/rules) |
| Release security: checksums, provenance, trusted publishing | [lazyios `release.yml`](https://github.com/Manuel-1312/lazyios/blob/main/.github/workflows/release.yml) |
| TypeScript and React | [realmeters-spotify `src/`](https://github.com/Manuel-1312/realmeters-spotify/tree/main/src) |
| Go | [nuclei #8140](https://github.com/projectdiscovery/nuclei/pull/8140) |

## Networks and electronics in Havana, 2016–2024

I learned network infrastructure at the National Medical Library of Cuba (2018–2024), mentored by its systems administrator, inside the daily operation of Infomed, the national health network. The work covered firewalls, the library's public and web services, and network administration. Before that I was an apprentice in an electronics workshop (2016–2018), doing board-level repair and chip programming.

I did IT professional training at the Universidad de las Ciencias Informáticas in Havana (2021–2023) and a Técnico Medio in electronics (2016–2019). I speak Spanish (native), English (C1) and French (upper-intermediate).
