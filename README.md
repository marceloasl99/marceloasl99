<div align="center">

<a href="#user-content-ot"><picture><source media="(max-width: 480px)" srcset="assets/rung-ot-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/rung-ot-dark.svg"><img src="assets/rung-ot-light.svg" width="560" align="top" alt="OT and industrial networks: Cisco, Modbus and PowerShell"></picture></a>
<a href="#user-content-ai"><picture><source media="(max-width: 480px)" srcset="assets/rung-ai-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/rung-ai-dark.svg"><img src="assets/rung-ai-light.svg" width="560" align="top" alt="AI, LLMs and RAG: llama.cpp, n8n and Python"></picture></a>
<a href="#user-content-infra"><picture><source media="(max-width: 480px)" srcset="assets/rung-infra-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/rung-infra-dark.svg"><img src="assets/rung-infra-light.svg" width="560" align="top" alt="Infrastructure and self-hosted: Docker, LXD and Linux"></picture></a>
<a href="#user-content-data"><picture><source media="(max-width: 480px)" srcset="assets/rung-data-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/rung-data-dark.svg"><img src="assets/rung-data-light.svg" width="560" align="top" alt="Data and analysis: Streamlit, Jupyter and Python"></picture></a>

<sub>Select a row to explore my projects in that area.</sub>

### IT/OT · Industrial Networks · Automation · Cybersecurity · Local AI

Production Engineer with more than 15 years in industrial automation, OT infrastructure and industrial networks.<br/>
I build practical tools for industrial networks, infrastructure and local AI: lightweight, auditable and well documented.

<a href="https://www.linkedin.com/in/marcelo-as-lopes"><img src="assets/btn-linkedin.svg" height="34" alt="LinkedIn"></a>
<a href="https://github.com/marceloasl99?tab=repositories"><img src="assets/btn-repositories.svg" height="34" alt="All repositories"></a>

</div>

---

## About me

I work where IT meets the plant floor: PLCs, SCADA, industrial protocols, Cisco switching, servers and the security controls that keep them running. I hold postgraduate degrees in **Industrial Automation** and **Occupational Safety Engineering** from the University of São Paulo.

Most of what I publish follows the same principles: minimal impact on the network, read-only collection from devices, bounded scope, offline use and clear documentation.

## What I'm building now

<table>
<tr>
<td colspan="2">
<a href="https://marceloasl99.github.io/scan-it-ot-network/"><img src="assets/shot-topology.webp" width="100%" alt="Topology map with IT switches in blue and OT switches in green, under two firewalls and two core switches"></a><br/>
<b><a href="https://github.com/marceloasl99/scan-it-ot-network">scan-it-ot-network</a></b> <a href="https://marceloasl99.github.io/scan-it-ot-network/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a><br/>
Read-only inventory of Cisco switches and FortiGate firewalls with an offline topology map. This plant is fictitious.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/marceloasl99/n8n-workflow-atendimento"><img src="assets/shot-n8n-bot.webp" width="100%" alt="The bot answers a billing question in Portuguese and cites its sources"></a><br/>
<b><a href="https://github.com/marceloasl99/n8n-workflow-atendimento">n8n-workflow-atendimento</a></b> <a href="https://t.me/nondez26_bot"><img src="assets/bot.svg" height="20" align="top" alt="Try the bot"></a><br/>
A Telegram customer-service bot whose n8n workflow is generated from Python, with RAG over a knowledge base. Image rendered from a real reply.
</td>
<td width="50%" valign="top">
<a href="https://github.com/marceloasl99/local-llm"><img src="assets/shot-local-llm.webp" width="100%" alt="Terminal chat with a local model, showing response time and tokens per second"></a><br/>
<b><a href="https://github.com/marceloasl99/local-llm">local-llm</a></b><br/>
A terminal launcher for running GGUF models locally with llama.cpp on Windows, Linux and macOS.
</td>
</tr>
</table>

---

## Projects

### <a name="ot"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/coil-ot.svg"><img src="assets/coil-ot.svg" height="22" align="top" alt=""></picture> OT and industrial networks

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/marceloasl99/cisco-c9200-ot-investigation-collector"><img src="assets/shot-cisco.webp" width="100%" alt="Collector window with five switches, two of them finished"></a><br/><sub><b>Cisco collector</b>: five switches in one run, sample data</sub></td>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/portscanner/"><img src="assets/shot-portscanner.webp" width="100%" alt="Grid of hosts and ports with open, attention and risk marks"></a><br/><sub><b>portscanner</b>: open ports by host and risk, demo data</sub></td>
</tr>
</table>

| Project | What it does | Stack |
|---|---|---|
| [scan-it-ot-network](https://github.com/marceloasl99/scan-it-ot-network)<br/><a href="https://marceloasl99.github.io/scan-it-ot-network/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Read-only inventory of Cisco switches and FortiGate firewalls across IT/OT networks: consolidated TXT reports and an interactive, offline, bilingual topology map | PowerShell · HTML |
| [cisco-c9200-ot-investigation-collector](https://github.com/marceloasl99/cisco-c9200-ot-investigation-collector) | Time-bounded, read-only collector for Catalyst 9200 investigations: health, logs, interfaces, VLANs, STP, MAC and ARP in one report | PowerShell · Plink |
| [Modbus-TCP-Server-Monitor](https://github.com/marceloasl99/Modbus-TCP-Server-Monitor) | Modbus TCP server simulator with a real-time GUI: RX/TX frames, per-client counters and session logs | PowerShell · Windows Forms |
| [ot-network-discovery](https://github.com/marceloasl99/ot-network-discovery) | IPv4 neighbor discovery and OT network inventory on Windows | PowerShell |
| [industrial-toolkit](https://github.com/marceloasl99/industrial-toolkit)<br/><a href="https://marceloasl99.github.io/industrial-toolkit/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | ForgeTools: 52 offline converters, calculators and diagnostic tools for IT, OT, IoT and Industry 4.0 | JavaScript · PWA |
| [windows-full-system-report](https://github.com/marceloasl99/windows-full-system-report) | Hardware, OS, network and security inventory of a Windows machine in one TXT report | PowerShell |
| [portscanner](https://github.com/marceloasl99/portscanner)<br/><a href="https://marceloasl99.github.io/portscanner/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | TCP port checker in two modes: PHP web scanner and local PowerShell inspector for ports, firewall and traffic | PowerShell · PHP |

> Network and security tools in this profile are meant only for systems the operator owns or is explicitly authorized to test.

### <a name="ai"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/coil-ai.svg"><img src="assets/coil-ai.svg" height="22" align="top" alt=""></picture> AI, LLMs and RAG

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/marceloasl99/local-doc-consolidator"><img src="assets/shot-consolidator.webp" width="100%" alt="Terminal listing ten processed documents and the files generated from them"></a><br/><sub><b>local-doc-consolidator</b>: ten files into one knowledge base</sub></td>
<td width="50%" valign="top"><a href="https://github.com/marceloasl99/antigravity-api-dashboard"><img src="assets/shot-antigravity.webp" width="100%" alt="Dashboard with enabled accounts, reasoning effort and token usage"></a><br/><sub><b>antigravity-api-dashboard</b>: accounts, effort and token usage</sub></td>
</tr>
</table>

| Project | What it does | Stack |
|---|---|---|
| [local-llm](https://github.com/marceloasl99/local-llm) | Terminal launcher for local GGUF models: responsive TUI, automatic CPU/Metal/Vulkan/CUDA tuning, Web UI, local API and a model benchmark | Python · llama.cpp |
| [canonical-rag](https://github.com/marceloasl99/canonical-rag) | Two-stage RAG engine that needs no GPU and about 40 MB of RAM: SQLite FTS5, a local FlashRank reranker and semantic caching | Python · FastAPI |
| [n8n-workflow-atendimento](https://github.com/marceloasl99/n8n-workflow-atendimento)<br/><a href="https://t.me/nondez26_bot"><img src="assets/bot.svg" height="20" align="top" alt="Try the bot"></a> | Telegram customer-service bot with the n8n workflow generated by code: RAG, guided support, tickets and a queue. Learning project with fictional data | Python · n8n |
| [local-doc-consolidator](https://github.com/marceloasl99/local-doc-consolidator) | Fully offline consolidator and OCR indexer for PDF, Word, Excel, PowerPoint and images, designed to feed Microsoft 365 Copilot | Python · RapidOCR |
| [antigravity-api-dashboard](https://github.com/marceloasl99/antigravity-api-dashboard) | OpenAI-compatible API gateway and web dashboard for the Antigravity CLI, with multi-account round-robin | Python · Flask |
| [agy-cli-toolbar](https://github.com/marceloasl99/agy-cli-toolbar) | Two-line status bar for the Antigravity CLI: live API cost, context caching, quota bars and token speed | Python |

### <a name="infra"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/coil-infra.svg"><img src="assets/coil-infra.svg" height="22" align="top" alt=""></picture> Infrastructure and self-hosted

<table>
<tr>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/dashboard-financeiro/"><img src="assets/shot-finance-os.webp" width="100%" alt="Monthly overview with balance, spending by category and yearly cash flow"></a><br/><sub><b>Finance OS</b>: one month at a glance, demo data</sub></td>
<td width="50%" valign="top"><a href="https://github.com/marceloasl99/AcupunctureOS"><img src="assets/shot-acupuncture.webp" width="100%" alt="Body maps with acupuncture points and the record of the selected point"></a><br/><sub><b>AcupunctureOS</b>: interactive map of acupuncture points</sub></td>
</tr>
</table>

| Project | What it does | Stack |
|---|---|---|
| [linux-homelab-dashboard](https://github.com/marceloasl99/linux-homelab-dashboard) | Zero-database monitoring portal for Ubuntu, LXD containers and Docker, with real-time metrics and a service catalog | Python · Flask |
| [dashboard-financeiro](https://github.com/marceloasl99/dashboard-financeiro)<br/><a href="https://marceloasl99.github.io/dashboard-financeiro/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Finance OS: personal finance with accounts, credit cards, recurring expenses, budgets, cash-flow projection and statement import. Runs in the browser or on your own Linux server | JavaScript · FastAPI · nginx |
| [AcupunctureOS](https://github.com/marceloasl99/AcupunctureOS) | Management system for an acupuncture practice: schedule, patients, records with AI, treatment plans and finances | Django · Docker |

### <a name="data"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/coil-data.svg"><img src="assets/coil-data.svg" height="22" align="top" alt=""></picture> Data and analysis

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/marceloasl99/radar-imoveis"><img src="assets/shot-radar.webp" width="100%" alt="Map of São Paulo with 600 property listings colored by score"></a><br/><sub><b>radar-imoveis</b>: 600 listings on the map, colored by score</sub></td>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/brasileirao-rebaixamento-2026/"><img src="assets/shot-brasileirao.webp" width="100%" alt="Relegation probability by club next to the league table"></a><br/><sub><b>brasileirao-rebaixamento-2026</b>: relegation probability by club</sub></td>
</tr>
</table>

| Project | What it does | Stack |
|---|---|---|
| [radar-imoveis](https://github.com/marceloasl99/radar-imoveis) | Real estate pipeline and opportunity scoring for São Paulo listings: scraping, cleaning and deduplication | Python · Streamlit |
| [mega-sena](https://github.com/marceloasl99/mega-sena)<br/><a href="https://marceloasl99.github.io/mega-sena/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Educational statistical study of the Mega-Sena lottery: randomness tests, Monte Carlo simulation and expected loss, using official CAIXA data | Python · Streamlit |
| [brasileirao-rebaixamento-2026](https://github.com/marceloasl99/brasileirao-rebaixamento-2026)<br/><a href="https://marceloasl99.github.io/brasileirao-rebaixamento-2026/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Monte Carlo simulator of relegation scenarios in the 2026 Brazilian league, with a calibrated stochastic model and 20,000 simulated seasons per run | HTML · JavaScript |
| [astro-history](https://github.com/marceloasl99/astro-history)<br/><a href="https://marceloasl99.github.io/astro-history/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Reproducible statistical research comparing historical events with astronomical datasets | Python |
| [deteccao-anomalias-transacoes](https://github.com/marceloasl99/deteccao-anomalias-transacoes) | Anomaly detection in credit card transactions | Jupyter Notebook |

<details>
<summary><b>🎮 Web apps, games and learning projects</b></summary>

<br/>

<table>
<tr>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/arcade-retro-web/"><img src="assets/shot-arcade.webp" width="100%" alt="Menu of the retro arcade with one card per game"></a><br/><sub><b>arcade-retro-web</b>: the cabinet menu</sub></td>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/cyber-bbs/"><img src="assets/shot-cyber-bbs.webp" width="100%" alt="ANSI art gallery inside the BBS terminal"></a><br/><sub><b>cyber-bbs</b>: ANSI art gallery</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/calculator/"><img src="assets/shot-calculator.webp" width="100%" alt="Scientific calculator plotting three functions"></a><br/><sub><b>calculator</b>: three functions on the plotter</sub></td>
<td width="50%" valign="top"><a href="https://marceloasl99.github.io/football-manager-en/"><img src="assets/shot-football.webp" width="100%" alt="Title screen of the football management game"></a><br/><sub><b>football-manager-en</b>: title screen</sub></td>
</tr>
</table>

| Project | What it does |
|---|---|
| [cyber-bbs](https://github.com/marceloasl99/cyber-bbs)<br/><a href="https://marceloasl99.github.io/cyber-bbs/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | 1990s BBS simulator for the browser: ANSI terminal, live news, weather, Netmail and games |
| [arcade-retro-web](https://github.com/marceloasl99/arcade-retro-web)<br/><a href="https://marceloasl99.github.io/arcade-retro-web/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | 13 classic arcade games with a CRT look, synthesized sound and touch controls |
| [football-manager-en](https://github.com/marceloasl99/football-manager-en)<br/><a href="https://marceloasl99.github.io/football-manager-en/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Football management simulation that runs entirely in the browser |
| [calculator](https://github.com/marceloasl99/calculator)<br/><a href="https://marceloasl99.github.io/calculator/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Scientific calculator with a function plotter, finance lab and CIDR subnet calculator |
| [universal-toolkit](https://github.com/marceloasl99/universal-toolkit)<br/><a href="https://marceloasl99.github.io/universal-toolkit/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | More than 80 offline browser tools: text, cryptography, finance, math and networking |
| [wearos-gym-app](https://github.com/marceloasl99/wearos-gym-app) | Wear OS gym app that works without a phone and counts repetitions from arm movement |
| [espanhol-aulas-para-it](https://github.com/marceloasl99/espanhol-aulas-para-it)<br/><a href="https://marceloasl99.github.io/espanhol-aulas-para-it/"><img src="assets/demo.svg" height="20" align="top" alt="Live demo"></a> | Spanish lessons for IT professionals |
| DIO challenges | [finance app with Plaid Sandbox](https://github.com/marceloasl99/dio-app-exemplo) · [vibe-coding finance app](https://github.com/marceloasl99/dio-lab-vibe-coding-app-financas) · [AI-made podcast](https://github.com/marceloasl99/dio-podcast-ia) · [LLM notebook](https://github.com/marceloasl99/dio-notebook-llm) |

</details>

---

## Stack

<picture><source media="(max-width: 600px)" srcset="assets/stack-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="Stack drawn as a PLC rack with one module per area. The same list is in the text version below."></picture>

<details>
<summary>Stack as text</summary>

<br/>

| Area | Tools |
|---|---|
| Languages | PowerShell · Python · JavaScript · PHP · Bash · SQL |
| Automation | PLCs (Siemens, Rockwell, WEG, Phoenix Contact, Delta, Schneider Electric) · Elipse SCADA · Rapid SCADA |
| Industrial protocols | Modbus RTU/TCP · PROFINET · PROFIBUS · CAN · MQTT · OPC UA |
| Networks | Cisco IOS and IOS-XE · VLAN · STP · EtherChannel · ACL · firewalls · VPN |
| Infrastructure | Linux · Windows Server · Proxmox · LXD · Docker · Portainer · nginx |
| AI | llama.cpp · RAG · n8n · OpenAI-compatible APIs · Gemini · Whisper · FlashRank · RapidOCR |

</details>

## Education and certifications

- **MBA in Industrial Automation**, University of São Paulo (PECE)
- **Specialization in Occupational Safety Engineering**, University of São Paulo (PECE)
- **Production Engineering**, Anhembi Morumbi University
- Google Cybersecurity Professional Certificate · Microsoft Azure Fundamentals (AZ-900) · CCNAv7: Introduction to Networks

**Languages:** Portuguese (native) · English (fluent) · Spanish (basic)

## Engineering principles

```text
Safety before convenience.
Visibility before assumptions.
Simple solutions before unnecessary complexity.
Documentation as part of the solution.
```

<details>
<summary><b>🇧🇷 Resumo em português</b></summary>

<br/>

Engenheiro de Produção com mais de 15 anos em automação industrial, infraestrutura OT e redes industriais, com pós-graduação em Automação Industrial e em Engenharia de Segurança do Trabalho pela USP.

Publico aqui ferramentas práticas: coletores somente leitura para redes Cisco e OT, simuladores de protocolo industrial, painéis para HomeLab e, mais recentemente, projetos com LLMs locais, RAG e n8n. A maioria funciona offline e tem documentação em português ou inglês.

</details>

---

<div align="center">

<a href="https://www.linkedin.com/in/marcelo-as-lopes"><img src="assets/btn-linkedin.svg" height="34" alt="LinkedIn"></a>

<sub>Last updated: January 2027</sub>

</div>
