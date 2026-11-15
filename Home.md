# AI Web Hunter

**Build a website with AI. Host it ourselves. Then hack it.**

![Phase](https://img.shields.io/badge/phase-1%20Environment%20Setup-blue)
![AI tool](https://img.shields.io/badge/AI%20tool-Claude%20Code-8A2BE2)
![Lab](https://img.shields.io/badge/lab-R740%20online-brightgreen)
![Proxmox](https://img.shields.io/badge/Proxmox%20VE-9.2.2-orange)
![Network](https://img.shields.io/badge/network-offline-lightgrey)

Capstone project by **CJ Batista** and **Connor Clune** · Champlain College, Cybersecurity and Digital Forensics

---

## The idea in 30 seconds

More and more websites are built by people with no security background, using AI tools that write the code for them. We want to know **what that code leaves behind**.

So we use Claude Code to build a website from one plain-language prompt, deploy it on our own **Dell PowerEdge R740** lab server running Proxmox, and attack it: vulnerability scans plus a hands-on penetration test. Then we document what we found and harden it.

```mermaid
flowchart LR
    A[Build<br/>AI writes the site] --> B[Deploy<br/>our R740 lab]
    B --> C[Break<br/>scan and pentest]
    C --> D[Document<br/>score every finding]
    D --> E[Harden<br/>fix and re-test]
```

---

## Where we are

```mermaid
flowchart LR
    P0["Planning<br/>mostly done"]:::partial --> P1["1. Environment Setup<br/>in progress"]:::active
    P1 --> P2["2. Site Generation<br/>and Deployment<br/>hypervisor installed"]:::todo
    P2 --> P3["3. Site Reconnaissance<br/>not started"]:::todo
    P3 --> P4["4. Attack and<br/>Vulnerability Analysis<br/>not started"]:::todo
    P4 --> P5["5. Presentation<br/>of Findings<br/>not started"]:::todo
    classDef active fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#111
    classDef partial fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#111
    classDef todo fill:#f3f4f6,stroke:#9ca3af,color:#111
```

The five phases come from our Methodology paper and match the [milestones](https://github.com/cjbatista/Capstone-project/milestones) in the repo.

**Latest (11/14/26):** the R740 is up, Proxmox VE 9.2.2 is installed, and we can log in from the MacBook over a direct cable with no internet on the server. See [Lab Server](Lab-Server).

| Area | Status |
|---|---|
| Lab server | R740 running Proxmox VE 9.2.2, reachable offline from the MacBook (11/14/26) |
| Professor approval of new direction | Done ([#52](https://github.com/cjbatista/Capstone-project/issues/52)) |
| AI tool | Claude Code, one plain-language small business prompt ([#53](https://github.com/cjbatista/Capstone-project/issues/53)) |
| Attack device | The secondary device that manages the R740. Which one is still to be recorded ([#81](https://github.com/cjbatista/Capstone-project/issues/81)) |

<details>
<summary><b>Coursework status</b> (last updated 9/29/26)</summary>

| Item | Status |
|---|---|
| Topic selection | Posted 9/3/26 |
| One page proposal | Revised with the professor's feedback, draft due to the professor Thu 10/1 ([draft](Proposal-and-Background-Draft)) |
| Background chapter | Drafted, due Sun 10/4 ([draft](Proposal-and-Background-Draft)) |
| Literature research (CR3) | Starter ready, writing next ([CR3 page](CR3-Literature-Research)) |
| Peer replies (3 needed) | Not started |

</details>

---

## Find your way

| If you want to... | Go to |
|---|---|
| See what we're doing next | [To-do List](To‐do-List) |
| Understand how we'll test | [Methodology](Methodology) |
| See what we decided and why | [Project Decisions](Project-Decisions) |
| Connect to or learn about the server | [Lab Server](Lab-Server) |
| Read the proposal and Background chapter | [Proposal and Background](Proposal-and-Background-Draft) |
| Work on the literature review | [CR3 Literature Research](CR3-Literature-Research) |
| Catch up on meetings | [Meeting Log](Meeting-Log) |

---

## Project docs (in the repo)

All on the `main` branch.

| Doc | What it covers |
|---|---|
| [Lab setup](https://github.com/cjbatista/Capstone-project/blob/main/docs/lab-setup.md) | The R740, Proxmox install, network, how to connect |
| [Network troubleshooting](https://github.com/cjbatista/Capstone-project/blob/main/docs/network-troubleshooting.md) | How we found and fixed the disabled network ports |
| [Scope](https://github.com/cjbatista/Capstone-project/blob/main/docs/scope.md) | Description, success criteria, who does what, timeline |
| [Phase 1: Research and Planning](https://github.com/cjbatista/Capstone-project/blob/main/docs/phase-1-research-and-planning.md) | Scope, boundaries, tool options, benchmark questions, features, test method |
| [AI tool options](https://github.com/cjbatista/Capstone-project/blob/main/docs/ai-tool-options.md) | Free AI builders compared, ups and downs |
| [Research sources](https://github.com/cjbatista/Capstone-project/blob/main/docs/research-sources.md) | Checked sources in MLA 9 |
| [Proposal (revised draft)](https://github.com/cjbatista/Capstone-project/blob/main/docs/proposal-draft.md) | Proposal with suggested edits and open questions |

## Google Docs

* [Clune&Batista - AI Web Hunter Proposal draft](https://docs.google.com/document/d/1-o6OLZAwB9Uwi4ev_z1EKLG-kI7cDZJmoGmVbBAHJEs/edit?usp=sharing) : our original proposal. Suggested edits are in the revised draft above.
* [Proposal and Background Draft (Oct 1)](https://docs.google.com/document/d/1u1X5u9xFBmPIop3tKSteiu9YZMpGgVa8AshMnf8XpnM/edit) : CJ's copy (ask CJ for access). Same content as the [draft page](Proposal-and-Background-Draft).
* [CR3 Literature Research Starter](https://docs.google.com/document/d/1g_pvAcs914J5QbR_GB8lQkoaEMM_cgThKDXJ1J89FiQ/edit) : CJ's copy (ask CJ for access). Same content as the [CR3 page](CR3-Literature-Research).

Task tracking lives in the repo [Issues](https://github.com/cjbatista/Capstone-project/issues), grouped into the five phases above.
