<!-- Banner: assets/banner.svg — single theme-invariant SVG committed under assets/. -->
<p align="center">
  <a href="https://www.linkedin.com/in/manuel-sanchez-brito/"><img src="assets/banner.svg" width="100%" alt="Manuel Sánchez Brito — Security Engineer · Offensive security · OSINT/GEOINT · Edge cloud · Murcia, Spain · Remote-first"></a>
</p>

<div align="center">

<sub>**Independent researcher** · computation, physics simulations, old puzzles · **Security engineer** by trade · Murcia, Spain (CET)</sub>

</div>

## About

I research on my own, outside any institution or company, on questions I find hard to leave alone: the digits of π, the geometry of quantum entanglement, the wiring of a fly brain, a manuscript nobody can read.

I try to hold to the same rules. State the test before looking at the data, and say so when I didn't. Run controls that should fail. Publish what comes out, including when nothing does. So far, most of it is nothing, and I say so.

My trade is security engineering. I trained as an electronics technician, taught myself security, and spent six years mentored inside real network infrastructure.

## Research

### Published

| Project | Question | Result |
|---|---|---|
| **[pi-digit-dependencies](https://github.com/Manuel-1312/pi-digit-dependencies)** | Do digits of π at arithmetically related positions depend on each other? First 10⁹ digits, preregistered protocol, power calibrated before reading any digit. `Python` · `NumPy` · `SciPy` | No rejection in any of the six tests. AI tools assisted the design, code and audit, as declared in the manuscript. |

### Finished or paused, not published yet

| Project | Question | Where it stands |
|---|---|---|
| **Emergent dimension from entanglement** | Does the measurement-induced phase transition change the spectral dimension of a graph rebuilt from quantum correlations? 24,500 simulated circuits, up to 1,024 qubits. | Closed. No robust evidence of a dimensional change in the models and sizes tested. Not independently reproduced. |
| **Fly brain simulation** | Can a published model of the fruit fly connectome be reproduced exactly on a GPU? | Simulator matches the Brian2 reference spike for spike in the 16 conditions tested, in float64. No new biological claim. |
| **The 26-second microseism** | Is the narrow seismic peak attributed to the Gulf of Guinea visible in public data? | Reproduced at three stations, near 26.6 s. I did not locate the source. |
| **Boyajian's star** | Do the published brightness dips survive a check against a control star? | Reproduced from Kepler data. The control star shows none. |
| **Voynich manuscript** | What does it say? | Paused. Words deciphered: 0. |

## Open source · maintained

| Project | What it is | State |
|---|---|---|
| **[lazyios](https://github.com/Manuel-1312/lazyios)** | Terminal app for iPhones over USB, no jailbreak: syslog, per-app processes and network, packet capture with per-app connections, privacy score, tracker detection, anomaly rules, offline session diffs and reports. `Python` · `Textual` | Released on [PyPI](https://pypi.org/project/lazyios/), signed binaries for Windows, macOS and Linux, CI on three OSes |
| **[minimeters-bridge](https://github.com/Manuel-1312/minimeters-bridge)** | Real-time audio metering (LUFS R128, FFT, true peak, correlation) streamed over WebSocket from WASAPI loopback. `Python` | Companion service for RealMeters |
| **[realmeters-spotify](https://github.com/Manuel-1312/realmeters-spotify)** | Mastering-style audio visualizer for Spotify, a Spicetify custom app. `TypeScript` | Listed on the Spicetify Marketplace |

## Upstream contributions

| Project | Contribution | State |
|---|---|---|
| **[projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei/pull/8140)** | `*RawStringSlice.String()` dereferenced a nil receiver, so a template with no `Reference` could panic; added a nil-safe override with a test. `Go` | Merged |

## Skills

| | |
|---|---|
| **Offensive & DFIR** | Ghidra · Metasploit · Nmap · Masscan · Tshark · T-Pot · malware analysis · incident response · honeypots · OSINT attribution · network traffic analysis · beaconing detection |
| **Cloud & edge** | Cloudflare (Workers, Pages, D1, R2, KV, WAF) · Docker · Stripe · AWS Lightsail · Tailscale · DNS · segmentation · controlled egress |
| **Languages & crypto** | Python (Flask) · TypeScript (Zod) · Go · C#/.NET (Blazor, EF Core) · Rust (PyO3) · AES-GCM · HKDF · Ed25519 |
| **Monitoring** | Prometheus · Grafana · Blackbox · Uptime Kuma · DNS filtering |
| **Hardware & firmware** | KiCad · Flux.ai (multilayer RF PCB) · reverse engineering · chip programming · board-level repair · ESP32 / ESP-IDF · MT7612U |

## Background

**National Medical Library of Cuba · infrastructure, mentored** — Havana, 2018–2024

Six years learning network infrastructure on a production network, not in a lab: as the mentee of the library's systems administrator, starting young, inside the daily operation of **Infomed**, Cuba's national health network and one of the oldest and largest in the region.

- **Firewalls and perimeter** of a public institution
- **Public and web services** of the library
- **Network administration and day-to-day operations**

**Electronics and hardware workshop · apprenticeship** — Havana, 2016–2018

Hands-on work beside technicians with more than 15 years in the trade: board-level repair, chip programming and hardware reverse engineering. It is the origin of my firmware work (ESP32 / ESP-IDF) and of the RF board design I still do.

**Education** — IT Professional Training, Universidad de las Ciencias Informáticas (UCI), Havana (2021–2023) · Técnico Medio en Electrónica, Havana (2016–2019)

**Languages** — Spanish (native) · French (upper-intermediate) · English (C1)

## Separate from the above

I also build security software under the name [no-do.dev](https://no-do.dev): TRACEZ (OSINT) and GRIMZ (authorised pentesting). It is a separate project and has no part in this research. Technical detail is in the [architecture notes](ARCHITECTURE.md).

## Contact

For research: questions, errors you found, or a failed reproduction are all welcome.

For work: open to remote or hybrid roles in Security Engineering, Product Security and Cloud Security.

[LinkedIn](https://www.linkedin.com/in/manuel-sanchez-brito/) · [Email](mailto:nodo.automatizacion@gmail.com) · [CV (PDF)](Manuel-Sanchez-CV.pdf)

<sub>Manuel Sánchez Brito · Murcia · 2026</sub>
