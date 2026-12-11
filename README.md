<h1 align="center">Krish Anand</h1>
<p align="center"><i>My brain be running DFS, pick a thing, go all the way down, backtrack only when there's nothing left to break.</i></p>
 
<p align="center">
  <a href="mailto:krishanand.dev@gmail.com">krishanand.dev@gmail.com</a> · <a href="https://www.linkedin.com/in/krish-anand-/">LinkedIn</a>
</p>
 
---
 
```text
$ whoami
security engineer in the making
majoring in computer science, learning all of it, obsessing over the security part
 
$ cat now.txt
> interning at FourCore — breach & attack simulation, detection rules, attack surfaces
> stretching attack-sim coverage into macOS and Linux
> co-wrote a paper on co-evolving LLM red/blue agents for writing detection rules (submitted, under review)
> poking at AWS and a home lab to see what falls over
> CTFs and hackathons on weekends
```
 
---
 
### Things I've Built
 
**[E-TAP](https://github.com/Krish-Anand-dev/E-TAP)** · [live](https://e-tap-azure.vercel.app) · [demo](https://youtu.be/wNBdwVTq4-0) · [docs](https://classy-particle-fa3.notion.site/E-TAP-Documentation-4262ec83607681e5b3e7c3d2e7069d4e)  
Cats catch fish, mine catches phish. Hand it a suspicious email or message and get a straight answer: how risky, why, and what to do next. Upload it, paste it, check it from Gmail, or forward it on WhatsApp (preview). It reads headers, links, QR codes and attachments, lets an XGBoost pre-filter decide whether the LLM is even worth calling, and grounds every verdict against an evidence ledger — a missing check is *unknown*, never "safe." Connects campaigns on a threat graph, and if you want, detonates the attachment in your own VM against 63 behaviour rules. Eight versions in, from a Smart India Hackathon prototype to a full platform. Team of three.
 
**[DarkLens](https://github.com/Krish-Anand-dev/darkweb-threat-intel-capstone)** · [live](https://darklens-seven.vercel.app)  
What the dark web says about you, in plain English. Pulls live ransomware claims, malicious indicators and known-exploited CVEs, scores each 0–100, and explains every score instead of just flashing red. Explainable noisy-OR scoring, a classifier that answers "not sure" instead of guessing, STIX/MISP exports. Honestly evaluated on unseen data — and the numbers live in CI so they can't quietly rot. Led the design on a five-person Samsung Innovation Campus capstone.
 
**[PhantomCtx](https://github.com/Krish-Anand-dev/phantomctx-go)**  
Took a published Windows technique, rebuilt it in Go, and pointed it at a default Elastic XDR to see if anything would notice. Nothing did — zero alerts. A small study of a detection blind spot, written up for the college newsletter: here's the gap, and here's what you'd actually need to catch it.
 
**[binja-goresym](https://github.com/Krish-Anand-dev/binja-goresym)** · [PR #94 → mandiant/GoReSym](https://github.com/mandiant/GoReSym/pull/94)  
Stripped Go binaries are a pain. This brings Mandiant FLARE's GoReSym to Binary Ninja — types, interfaces, function names, all restored — the parity IDA and Ghidra already had. Opened upstream to Mandiant as PR #94.
 
**[RCPT](https://github.com/Krish-Anand-dev/RCPT)** · [live](https://rcpt-v3.vercel.app/)  
Follow the ransomware money across Bitcoin, Ethereum, Solana and Tron. Scores a wallet from 14 laundering signals, each one backed by real transaction hashes, and hands you an evidence pack sealed with a SHA-256 hash. Start from a wallet, a single transaction, or a ransom note it reads the addresses out of.
 
<details>
<summary>Older / smaller work</summary>
 
- **MailSift**: bulk email verification that runs the cheap DNS/SMTP checks before spending API credits
- **Smart Digital Farm Portal** (SIH 2025): PWA for livestock medicine schedules
- **AI Image Detection**: live-camera human/animal classifier
 
</details>
 
---
 
### Achievements
 
- **Grand Finalist — 34th of 680, solo**: Capture The Flag, DSCI AISS 2026 (top 5%)
- **Winner**, AI/ML track: IIT Delhi Hackathon (Techgyan 2025)
- **Winner**, Cybersecurity & Blockchain track: Secret Cypher 3.0, MAIT
- **Best Documentation (Notion track)**: Hacktoberfest by SheBuilds
- **4th of 150+ teams**: Devlympics, GDG NSUT
- **TRIVARNA CTF**: 259/830 solo, 159/378 team
 
> Founded the first student research wing at my college's CSI branch (Joint Secretary, '26–). The team I started has since had work accepted at NeurIPS.
 
---
 
### Toolbox
 
**Break & Inspect**  
![Ghidra](https://img.shields.io/badge/Ghidra-2b3137?style=flat-square)
![Binary Ninja](https://img.shields.io/badge/Binary%20Ninja-2b3137?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-2b3137?style=flat-square&logo=burpsuite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2b3137?style=flat-square&logo=metasploit&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-2b3137?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-2b3137?style=flat-square&logo=wireshark&logoColor=white)
![CyberChef](https://img.shields.io/badge/CyberChef-2b3137?style=flat-square)
![VirusTotal](https://img.shields.io/badge/VirusTotal-2b3137?style=flat-square&logo=virustotal&logoColor=white)
 
**Detect & Emulate**  
![Sigma](https://img.shields.io/badge/Sigma-2b3137?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-2b3137?style=flat-square)
![Atomic Red Team](https://img.shields.io/badge/Atomic%20Red%20Team-2b3137?style=flat-square)
![Caldera](https://img.shields.io/badge/Caldera-2b3137?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-2b3137?style=flat-square)
![YARA](https://img.shields.io/badge/YARA-2b3137?style=flat-square)
 
**Languages**  
![Python](https://img.shields.io/badge/Python-2b3137?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-2b3137?style=flat-square&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-2b3137?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-2b3137?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-2b3137?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-2b3137?style=flat-square&logo=javascript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-2b3137?style=flat-square&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-2b3137?style=flat-square&logo=mysql&logoColor=white)
 
**Data / ML**  
![XGBoost](https://img.shields.io/badge/XGBoost-2b3137?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-2b3137?style=flat-square&logo=scikitlearn&logoColor=white)
![LLM agents](https://img.shields.io/badge/LLM%20agents%20%26%20eval-2b3137?style=flat-square)
 
**Operating Systems**  
![Ubuntu](https://img.shields.io/badge/Ubuntu-2b3137?style=flat-square&logo=ubuntu&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-2b3137?style=flat-square&logo=kalilinux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-2b3137?style=flat-square&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-2b3137?style=flat-square&logo=apple&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-2b3137?style=flat-square&logo=virtualbox&logoColor=white)
 
**Build**  
![FastAPI](https://img.shields.io/badge/FastAPI-2b3137?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-2b3137?style=flat-square&logo=react&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-2b3137?style=flat-square&logo=mongodb&logoColor=white)
![Git](https://img.shields.io/badge/Git-2b3137?style=flat-square&logo=git&logoColor=white)
 
**Currently Tinkering With**  
![AWS](https://img.shields.io/badge/AWS-2b3137?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2b3137?style=flat-square&logo=docker&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-2b3137?style=flat-square&logo=splunk&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-2b3137?style=flat-square&logo=elastic&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-2b3137?style=flat-square&logo=proxmox&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-2b3137?style=flat-square&logo=cloudflare&logoColor=white)
 
---
 
<p align="center"><i>If it has an attack surface, I'm curious about it.</i></p>
 
