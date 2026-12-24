<p align="center">
  <a href="https://www.linkedin.com/in/manuel-sanchez-brito/"><img src="assets/banner.svg" width="100%" alt="Manuel Sánchez Brito, independent researcher. The line is a walk drawn from the first 3,000 decimals of pi."></a>
</p>

I'm an independent researcher in Murcia, Spain. I run computational experiments in my own time and write up the results, including the negative ones. The first one I've made public looks for dependencies between the first billion decimals of π and finds none. I'm a security engineer by trade.

I try to write down the test before I look at the data, and I say so when I didn't. I use AI tools in this work. In the π study, Claude wrote the code, ran the statistics and drafted text under my direction, and ChatGPT audited the calculations. No human researcher has reviewed it yet.

## Research: one public study, five unpublished

| Project | Question | Result |
|---|---|---|
| [Digits of π](https://github.com/Manuel-1312/pi-digit-dependencies) (public, in Spanish) | Do decimals of π at arithmetically related positions depend on each other? | None of the six tests on the first 10⁹ decimals found a dependency. One of the six repeats an earlier test. The current protocol was preregistered; the first version was not. |
| Dimension from entanglement | Does the measurement-induced phase transition change the spectral dimension of a graph rebuilt from quantum correlations? | I found no convincing change in 24,500 simulated circuits, the largest with 1,024 qubits. The method can't detect three dimensions at that size. Nobody else has reproduced it yet. |
| Fly brain | Can a published model of the fruit fly connectome run on a GPU with identical output? | In double precision it matches the Brian2 reference spike for spike in the 16 conditions I tested. It says nothing new about the fly. |
| 26-second microseism | Does the seismic peak attributed to the Gulf of Guinea show up in public data? | Yes, at three stations, near 26.6 s. Stations on two Atlantic islands gave no clear detection, and I haven't located the source. |
| Boyajian's star | Do the published dips in brightness appear in the Kepler data and not in a control star? | Yes. The two deepest are close to the published depths, and the control star shows no dip above 1%. |
| Voynich manuscript | What does it say? | I don't know. I stopped with no words deciphered. |

## Tools I maintain

| Project | What it is | State |
|---|---|---|
| [lazyios](https://github.com/Manuel-1312/lazyios) | Terminal app for iPhones over USB, no jailbreak: syslog, per-app processes and network, packet capture with per-app connections, privacy score, tracker detection, anomaly rules, offline session diffs and reports. `Python` · `Textual` | Released on [PyPI](https://pypi.org/project/lazyios/), binaries for Windows, macOS and Linux with SHA-256 checksums, CI on three OSes |
| [minimeters-bridge](https://github.com/Manuel-1312/minimeters-bridge) | Real-time audio metering (LUFS R128, FFT, true peak, correlation) streamed over WebSocket from WASAPI loopback. `Python` | Companion service for RealMeters |
| [realmeters-spotify](https://github.com/Manuel-1312/realmeters-spotify) | Mastering-style audio visualizer for Spotify, a Spicetify custom app. `TypeScript` | Listed on the Spicetify Marketplace |

## Merged upstream

| Project | Contribution | State |
|---|---|---|
| [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei/pull/8140) | `*RawStringSlice.String()` dereferenced a nil receiver, so formatting a template with no `reference` field caused a panic that Go recovered. I added a nil-safe override with a test. `Go` | Merged |

## Security and engineering skills

| | |
|---|---|
| **Offensive & DFIR** | Ghidra · Metasploit · Nmap · Masscan · Tshark · T-Pot · malware analysis · incident response · honeypots · OSINT attribution · network traffic analysis · beaconing detection |
| **Cloud & edge** | Cloudflare (Workers, Pages, D1, R2, KV, WAF) · Docker · Stripe · AWS Lightsail · Tailscale · DNS · segmentation · controlled egress |
| **Languages & crypto** | Python (Flask) · TypeScript (Zod) · Go · C#/.NET (Blazor, EF Core) · Rust (PyO3) · AES-GCM · HKDF · Ed25519 |
| **Monitoring** | Prometheus · Grafana · Blackbox · Uptime Kuma · DNS filtering |
| **Hardware & firmware** | KiCad · Flux.ai (multilayer RF PCB) · reverse engineering · chip programming · board-level repair · ESP32 / ESP-IDF · MT7612U |

## Networks and electronics in Havana, 2016–2024

**National Medical Library of Cuba**, infrastructure trainee, 2018–2024

I learned network infrastructure on a production network, mentored by the library's systems administrator, inside the daily operation of Infomed, Cuba's national health network. The work covered firewalls, the library's public and web services, and network administration.

**Electronics and hardware workshop**, apprentice, 2016–2018

I did board-level repair, chip programming and hardware reverse engineering beside technicians with more than 15 years in the trade. My firmware work (ESP32 / ESP-IDF) and the RF board design I still do started there.

**Education:** IT Professional Training, Universidad de las Ciencias Informáticas (UCI), Havana (2021–2023) · Técnico Medio en Electrónica, Havana (2016–2019)

**Languages:** Spanish (native) · French (upper-intermediate) · English (C1)

## Security software at no-do.dev

I also build TRACEZ (OSINT) and GRIMZ (authorised pentesting) under the name [no-do.dev](https://no-do.dev). The research above is personal and isn't part of it. The [architecture notes](ARCHITECTURE.md) explain how both products work.

## Contact

[Email me](mailto:nodo.automatizacion@gmail.com) if you find a mistake in the research or can't reproduce a result.

I'm also open to remote or hybrid jobs in security engineering, product security and cloud security. My [CV is here as a PDF](Manuel-Sanchez-CV.pdf), and I'm on [LinkedIn](https://www.linkedin.com/in/manuel-sanchez-brito/).
