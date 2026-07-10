<!--
  v2 rebuild — reason for the redo:
  v1 mixed capsule-render gradient banners + solid-color shields.io chips + card widgets,
  each with their own background fill that didn't match GitHub's real page background
  (#0d1117 dark / #ffffff light) — that mismatch is what read as "uneven and tacky."

  v2 drops every external banner/badge/card and renders the whole profile as ONE
  continuous terminal session using GitHub's native code fences (which auto-match the
  page's real theme, so there's no seam) plus exactly one transparent, theme-matched
  animated element (the typing line). Everything else is plain monospace text.

  v3 — cross-checked against Balamurali_Resume.pdf. Added experience/skills from the resume
  and REMOVED the guessed tool badges from v2 (Kali/Wireshark/Nmap/Burp Suite) — those were
  never confirmed and the resume doesn't list them, so keeping them would've been an invented
  claim.

  v4 — per feedback: dropped education/certifications sections and the "FISST" mention in the
  animated tagline (kept generic "analyst // engineer" there; full employer/dates still live
  in experience.log) to match how profile READMEs are typically scoped.

  v5 — replaced the #gh-dark-mode-only / #gh-light-mode-only URL-fragment badges (only hidden
  by GitHub's own CSS; every other renderer showed both) with real <picture> elements using
  prefers-color-scheme. Added LinkedIn; dropped the X/blog placeholder rows since neither is
  maintained. Remaining open gap: whether the 5 resume projects have public repos to link to
  (see TODO below).
-->

<div align="center">

```text
          _       __    __                                        
   ____  (_)___ _/ /_  / /__________ __   _____  ____        _  __
  / __ \/ / __ `/ __ \/ __/ ___/ __ `/ | / / _ \/ __ \______| |/_/
 / / / / / /_/ / / / / /_/ /  / /_/ /| |/ /  __/ / / /_____/>  <  
/_/ /_/_/\__, /_/ /_/\__/_/   \__,_/ |___/\___/_/ /_/     /_/|_|  
        /____/                                                    
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com/?size=18&duration=3000&pause=1000&color=88C0D0&background=00000000&center=true&vCenter=true&width=560&height=40&lines=cybersecurity+analyst+%2F%2F+engineer%3Bbuilding+tools+for+exploit+dev%3Bsecure+golang+enjoyer%3Bstatus%3A+analyzing+packets%2C+not+scrolling+feeds">
  <img alt="status" src="https://readme-typing-svg.demolab.com/?size=18&duration=3000&pause=1000&color=5E81AC&background=00000000&center=true&vCenter=true&width=560&height=40&lines=cybersecurity+analyst+%2F%2F+engineer%3Bbuilding+tools+for+exploit+dev%3Bsecure+golang+enjoyer%3Bstatus%3A+analyzing+packets%2C+not+scrolling+feeds">
</picture>

</div>

<br>

### `$ cat about.txt`

```bash
$ whoami
nightraven-x — Balamurali Krishna S

$ cat role.txt
Cybersecurity Engineer — FISST (Forensics, Intelligence, Surveillance & Security Technologies)
Chennai, IN | Feb 2025 – Present

$ cat currently_learning.txt
secure programming in Go
tool scripting & exploit development

$ cat fun_fact.txt
spent more late nights on packet captures and log files
than scrolling social media
```

### `$ which -a core-stack`

<!-- badges use single-color chips matched exactly to GitHub's own page background (#0D1117 dark / #FFFFFF light),
     so the "chip" is invisible and only the icon+label float. Each badge is a <picture> with an explicit
     dark source + light fallback (not the #gh-*-mode-only URL-fragment hack, which only GitHub's own CSS
     honors — every other renderer shows both images stacked). -->

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Go-0D1117?style=flat-square&logo=go&logoColor=00ADD8&labelColor=0D1117"><img alt="Go" src="https://img.shields.io/badge/Go-FFFFFF?style=flat-square&logo=go&logoColor=00ADD8&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=FFDD54&labelColor=0D1117"><img alt="Python" src="https://img.shields.io/badge/Python-FFFFFF?style=flat-square&logo=python&logoColor=3776AB&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C%2B%2B-0D1117?style=flat-square&logo=cplusplus&logoColor=00599C&labelColor=0D1117"><img alt="C++" src="https://img.shields.io/badge/C%2B%2B-FFFFFF?style=flat-square&logo=cplusplus&logoColor=00599C&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Bash-0D1117?style=flat-square&logo=gnu-bash&logoColor=4EAA25&labelColor=0D1117"><img alt="Bash" src="https://img.shields.io/badge/Bash-FFFFFF?style=flat-square&logo=gnu-bash&logoColor=4EAA25&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F7DF1E&labelColor=0D1117"><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-FFFFFF?style=flat-square&logo=javascript&logoColor=323330&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED&labelColor=0D1117"><img alt="Docker" src="https://img.shields.io/badge/Docker-FFFFFF?style=flat-square&logo=docker&logoColor=2496ED&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Linux-0D1117?style=flat-square&logo=linux&logoColor=FCC624&labelColor=0D1117"><img alt="Linux" src="https://img.shields.io/badge/Linux-FFFFFF?style=flat-square&logo=linux&logoColor=000000&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Splunk-0D1117?style=flat-square&logo=splunk&logoColor=F1563F&labelColor=0D1117"><img alt="Splunk" src="https://img.shields.io/badge/Splunk-FFFFFF?style=flat-square&logo=splunk&logoColor=F1563F&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=F05033&labelColor=0D1117"><img alt="Git" src="https://img.shields.io/badge/Git-FFFFFF?style=flat-square&logo=git&logoColor=F05033&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/GitHub%20Actions-0D1117?style=flat-square&logo=githubactions&logoColor=2088FF&labelColor=0D1117"><img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-FFFFFF?style=flat-square&logo=githubactions&logoColor=2088FF&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1&labelColor=0D1117"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-FFFFFF?style=flat-square&logo=postgresql&logoColor=4169E1&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Redis-0D1117?style=flat-square&logo=redis&logoColor=DC382D&labelColor=0D1117"><img alt="Redis" src="https://img.shields.io/badge/Redis-FFFFFF?style=flat-square&logo=redis&logoColor=DC382D&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Nginx-0D1117?style=flat-square&logo=nginx&logoColor=009639&labelColor=0D1117"><img alt="Nginx" src="https://img.shields.io/badge/Nginx-FFFFFF?style=flat-square&logo=nginx&logoColor=009639&labelColor=FFFFFF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Raspberry%20Pi-0D1117?style=flat-square&logo=raspberry-pi&logoColor=A22846&labelColor=0D1117"><img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-FFFFFF?style=flat-square&logo=raspberry-pi&logoColor=A22846&labelColor=FFFFFF"></picture>
</p>

### `$ cat skills.yaml`

```yaml
languages:
  - go
  - python
  - c++
  - bash
  - javascript

security_domains:
  - cyberthreat hunting
  - web app pentesting (wapt)
  - risk analysis
  - intrusion detection
  - threat intelligence
  - incident response
  - osint
  - nist csf
  - rf testing

platforms:
  - linux
  - windows
  - splunk
  - network protocols
  - tor

infrastructure:
  - docker
  - nginx
  - postgres / redis
  - git / github_actions
  - raspberry_pi (pi-hole)
```

### `$ cat experience.log`

```bash
$ cat experience.log
FISST — Chennai, IN
Cybersecurity Engineer | Feb 2025 – Present

HackersForYou — Delhi, IN
Penetration Tester Intern | Aug 2023 – Oct 2023
> ran security assessments + controlled pentests across client network/app infra

Virtually Testing Foundation — California, US
Information Security Administrator Intern | Sep 2022 – Nov 2022
> monitored & analyzed security logs, incident response, compliance
```

### `$ cat projects.log`

<!-- TODO: if any of these live in a public repo, send the links and I'll turn the entries below into clickable pins like the old REPO_ONE/REPO_TWO slots -->

```bash
$ cat projects.log
[1] Simulated DDoS Incident Report (NIST CSF)
    incident report + prevention strategy for a fictional DDoS attack, built on the NIST CSF

[2] Secure Corporate Network Design
    hardened network infra in Cisco Packet Tracer — VLANs, subnetting, firewall rules, DMZ

[3] IP Allow-List Manager (Python)
    script that reconciles + prunes an IP allow list; secure coding practices throughout

[4] TCP Dump Analysis — Insider Incident
    investigated tcpdump logs from a simulated insider attack, produced a response + patch plan

[5] File Integrity Verifier (Python)
    MD5 / SHA-256 hashing tool to verify file authenticity against a stored hash
```

### `$ cat contact.txt`

<!-- Deliberately left your phone number off a public README to avoid spam/robocalls; add it yourself if you disagree.
     No X/blog — not maintaining either, so no placeholder rows for them. -->

`email   ` [balamurali.k.18@gmail.com](mailto:balamurali.k.18@gmail.com)
`linkedin` [balamurali-krishnaa](https://www.linkedin.com/in/balamurali-krishnaa/)

<br>

```bash
nightraven-x@fisst:~$ exit
logout

Connection to nightraven-x closed.
```
