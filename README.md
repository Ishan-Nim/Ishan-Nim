<!-- ╔══════════════════════════════════════════════════════════════════════╗ -->
<!-- ║   Ishan-Nim (D4rkElves) — GitHub profile README                      ║ -->
<!-- ╚══════════════════════════════════════════════════════════════════════╝ -->

<div align="center">

```
 ██████╗ ██╗  ██╗██████╗ ██╗  ██╗███████╗██╗    ██╗   ██╗███████╗███████╗
 ██╔══██╗██║  ██║██╔══██╗██║ ██╔╝██╔════╝██║    ██║   ██║██╔════╝██╔════╝
 ██║  ██║███████║██████╔╝█████╔╝ █████╗  ██║    ██║   ██║█████╗  ███████╗
 ██║  ██║╚════██║██╔══██╗██╔═██╗ ██╔══╝  ██║    ╚██╗ ██╔╝██╔══╝  ╚════██║
 ██████╔╝     ██║██║  ██║██║  ██╗███████╗███████╗╚████╔╝ ███████╗███████║
 ╚═════╝      ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚══════╝ ╚═══╝  ╚══════╝╚══════╝
```

**ISHAN NIM** &nbsp;·&nbsp; Offensive Security Engineer &nbsp;·&nbsp; Tokyo, Japan

`red team` &nbsp; `vulnerability research` &nbsp; `LLM security` &nbsp; `reverse engineering`

[![CyberCrew](https://img.shields.io/badge/cybercrew.co.jp-8A2BE2?style=flat-square&logo=firefoxbrowser&logoColor=white)](http://cybercrew.co.jp)
[![X](https://img.shields.io/badge/@D4rkelves-0b0b0b?style=flat-square&logo=x&logoColor=white)](https://x.com/D4rkelves)
[![LinkedIn](https://img.shields.io/badge/ishannim-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ishannim)
![Views](https://komarev.com/ghpvc/?username=Ishan-Nim&label=recon&color=8a2be2&style=flat-square)

</div>

---

```console
d4rkelves@tokyo:~$ whoami --verbose

  handle    D4rkElves
  role      Offensive Security Engineer @ S-Pool, Inc.
  org       CyberCrew  ·  cybercrew.co.jp
  based     Tokyo, Japan   (JST / UTC+9)
  langs     English · 日本語 · සිංහල

  focus     [########################--]  red team & adversary simulation
            [######################----]  web & API exploitation
            [####################------]  vulnerability research (CVE)
            [##################--------]  LLM / AI attack surface
            [################----------]  malware analysis & DFIR

d4rkelves@tokyo:~$ cat principles.txt

  Findings are claims until they are reproduced.
  A report nobody acts on is a report nobody read.
  Automate the second time you do anything.
  The interesting bug is the one nobody thought to look for.

d4rkelves@tokyo:~$ _
```

---

## `// selected work`

<table>
<tr>
<td width="55%" valign="top">

### ⚡ [ai-intruder-pro](https://github.com/Ishan-Nim/ai-intruder-pro)

An AI-augmented interception proxy that lives **inside the browser** — no CA certificate, no proxy configuration, no Burp.

```
▸ intercept & rewrite live traffic in-page
▸ AI-driven scanning and fuzzing
▸ agent-style automated web app testing
▸ Chrome / Edge extension
```

[![Stars](https://img.shields.io/github/stars/Ishan-Nim/ai-intruder-pro?style=flat-square&color=8a2be2&logo=github&label=stars)](https://github.com/Ishan-Nim/ai-intruder-pro/stargazers)
![Scope](https://img.shields.io/badge/scope-authorized_testing_only-critical?style=flat-square)

</td>
<td width="45%" valign="top">

### 🧬 [CVE-2026-85769](https://github.com/Ishan-Nim/CVE-2026-85769)

Heap out-of-bounds read in **libtpms** TPM 2.0 state handling.

```
▸ target   libtpms (software TPM)
▸ class    CWE-125 — OOB read
▸ surface  virtual TPM state parsing
```

Memory-safety research on the virtualisation stack that guest attestation depends on.

</td>
</tr>
</table>

> Most of my work ships under NDA or inside private product repositories — phishing-simulation
> infrastructure, external attack-surface management, endpoint agents and incident response.
> What is published here is the part I can publish.

---

## `// arsenal`

```
recon      nmap · amass · subfinder · httpx · shodan · custom OSINT tooling
web/api    burp suite · ffuf · sqlmap · ai-intruder-pro
exploit    metasploit · impacket · bloodhound · sliver · custom loaders
reverse    ghidra · x64dbg · frida · radare2
blue       wireshark · zeek · sigma · velociraptor · YARA
build      python · go · javascript/typescript · bash · php
infra      linux · docker · kubernetes · caddy/nginx · powerdns · terraform · ansible
```

---

## `// live`

<div align="center">

<a href="https://github.com/Ishan-Nim/ai-intruder-pro">
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=21&pause=900&duration=3200&color=00FF41&background=0D111700&center=true&vCenter=true&width=820&height=120&repeat=true&lines=%24+nmap+-sS+-Pn+--open+scope.authorized;%5B%2B%5D+attack+surface+mapped+%E2%80%94+7+hosts+live;%24+.%2Ffuzz+--target+api+--depth+deep;%5B%21%5D+anomaly+at+%2Fv1%2Fsession+%E2%80%94+digging;%5B%2B%5D+reproduced.+writing+it+up.;%24+whoami+%3E%3E+report.md+%26%26+patch+%26%26+verify" alt="terminal"/>
</a>

<br/>

<img src="https://raw.githubusercontent.com/Ishan-Nim/Ishan-Nim/output/snake.svg" alt="contribution snake" width="100%"/>

</div>

---

<div align="center">

### `reproduce → understand → report → fix`

**Open to:** red team engagements · security research collaboration · responsible disclosure

[![Contact](https://img.shields.io/badge/get_in_touch-cybercrew.co.jp-8A2BE2?style=for-the-badge&logo=maildotru&logoColor=white)](http://cybercrew.co.jp)

<sub>All tooling published here is for authorized security testing only.</sub>

</div>
