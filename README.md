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
  in experience.log) to match how profile READMEs are typically scoped. Real gaps still open:
  LinkedIn/X/blog URLs, and whether the 5 resume projects have public repos to link to (see
  TODOs below).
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

![status dark](https://readme-typing-svg.demolab.com/?size=18&duration=3000&pause=1000&color=88C0D0&background=00000000&center=true&vCenter=true&width=560&height=40&lines=cybersecurity+analyst+%2F%2F+engineer%3Bbuilding+tools+for+exploit+dev%3Bsecure+golang+enjoyer%3Bstatus%3A+analyzing+packets%2C+not+scrolling+feeds#gh-dark-mode-only)
![status light](https://readme-typing-svg.demolab.com/?size=18&duration=3000&pause=1000&color=5E81AC&background=00000000&center=true&vCenter=true&width=560&height=40&lines=cybersecurity+analyst+%2F%2F+engineer%3Bbuilding+tools+for+exploit+dev%3Bsecure+golang+enjoyer%3Bstatus%3A+analyzing+packets%2C+not+scrolling+feeds#gh-light-mode-only)

</div>

<br>

### `$ cat about.txt`

```bash
$ whoami
nightraven-x — Balamurali Krishna S

$ cat role.txt
Cybersecurity Intern — FISST (Forensics, Intelligence, Surveillance & Security Technologies)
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
     so the "chip" is invisible and only the icon+label float — same trick as the status line above, no seam. -->

<div align="center">

![Go](https://img.shields.io/badge/Go-0D1117?style=flat-square&logo=go&logoColor=00ADD8&labelColor=0D1117#gh-dark-mode-only) ![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=FFDD54&labelColor=0D1117#gh-dark-mode-only) ![C++](https://img.shields.io/badge/C%2B%2B-0D1117?style=flat-square&logo=cplusplus&logoColor=00599C&labelColor=0D1117#gh-dark-mode-only) ![Bash](https://img.shields.io/badge/Bash-0D1117?style=flat-square&logo=gnu-bash&logoColor=4EAA25&labelColor=0D1117#gh-dark-mode-only) ![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F7DF1E&labelColor=0D1117#gh-dark-mode-only) ![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED&labelColor=0D1117#gh-dark-mode-only) ![Linux](https://img.shields.io/badge/Linux-0D1117?style=flat-square&logo=linux&logoColor=FCC624&labelColor=0D1117#gh-dark-mode-only) ![Splunk](https://img.shields.io/badge/Splunk-0D1117?style=flat-square&logo=splunk&logoColor=F1563F&labelColor=0D1117#gh-dark-mode-only) ![Git](https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=F05033&labelColor=0D1117#gh-dark-mode-only) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0D1117?style=flat-square&logo=githubactions&logoColor=2088FF&labelColor=0D1117#gh-dark-mode-only) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1&labelColor=0D1117#gh-dark-mode-only) ![Redis](https://img.shields.io/badge/Redis-0D1117?style=flat-square&logo=redis&logoColor=DC382D&labelColor=0D1117#gh-dark-mode-only) ![Nginx](https://img.shields.io/badge/Nginx-0D1117?style=flat-square&logo=nginx&logoColor=009639&labelColor=0D1117#gh-dark-mode-only) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-0D1117?style=flat-square&logo=raspberry-pi&logoColor=A22846&labelColor=0D1117#gh-dark-mode-only)

![Go](https://img.shields.io/badge/Go-FFFFFF?style=flat-square&logo=go&logoColor=00ADD8&labelColor=FFFFFF#gh-light-mode-only) ![Python](https://img.shields.io/badge/Python-FFFFFF?style=flat-square&logo=python&logoColor=3776AB&labelColor=FFFFFF#gh-light-mode-only) ![C++](https://img.shields.io/badge/C%2B%2B-FFFFFF?style=flat-square&logo=cplusplus&logoColor=00599C&labelColor=FFFFFF#gh-light-mode-only) ![Bash](https://img.shields.io/badge/Bash-FFFFFF?style=flat-square&logo=gnu-bash&logoColor=4EAA25&labelColor=FFFFFF#gh-light-mode-only) ![JavaScript](https://img.shields.io/badge/JavaScript-FFFFFF?style=flat-square&logo=javascript&logoColor=323330&labelColor=FFFFFF#gh-light-mode-only) ![Docker](https://img.shields.io/badge/Docker-FFFFFF?style=flat-square&logo=docker&logoColor=2496ED&labelColor=FFFFFF#gh-light-mode-only) ![Linux](https://img.shields.io/badge/Linux-FFFFFF?style=flat-square&logo=linux&logoColor=000000&labelColor=FFFFFF#gh-light-mode-only) ![Splunk](https://img.shields.io/badge/Splunk-FFFFFF?style=flat-square&logo=splunk&logoColor=F1563F&labelColor=FFFFFF#gh-light-mode-only) ![Git](https://img.shields.io/badge/Git-FFFFFF?style=flat-square&logo=git&logoColor=F05033&labelColor=FFFFFF#gh-light-mode-only) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-FFFFFF?style=flat-square&logo=githubactions&logoColor=2088FF&labelColor=FFFFFF#gh-light-mode-only) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-FFFFFF?style=flat-square&logo=postgresql&logoColor=4169E1&labelColor=FFFFFF#gh-light-mode-only) ![Redis](https://img.shields.io/badge/Redis-FFFFFF?style=flat-square&logo=redis&logoColor=DC382D&labelColor=FFFFFF#gh-light-mode-only) ![Nginx](https://img.shields.io/badge/Nginx-FFFFFF?style=flat-square&logo=nginx&logoColor=009639&labelColor=FFFFFF#gh-light-mode-only) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-FFFFFF?style=flat-square&logo=raspberry-pi&logoColor=A22846&labelColor=FFFFFF#gh-light-mode-only)

</div>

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
Cybersecurity Intern | Feb 2025 – Present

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

<!-- TODO: LinkedIn/X/blog URLs still need filling in — resume only showed link text, not the actual hrefs.
     Deliberately left your phone number off a public README to avoid spam/robocalls; add it yourself if you disagree. -->

`email   ` [balamurali.k.18@gmail.com](mailto:balamurali.k.18@gmail.com)
`linkedin` [REPLACE_WITH_LINKEDIN_URL](https://REPLACE_WITH_LINKEDIN_URL)
`x       ` [REPLACE_WITH_X_URL](https://REPLACE_WITH_X_URL)
`blog    ` [REPLACE_WITH_BLOG_URL](https://REPLACE_WITH_BLOG_URL)

<br>

```bash
nightraven-x@fisst:~$ exit
logout

Connection to nightraven-x closed.
```
