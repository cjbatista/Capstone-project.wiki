> **At a glance:** our revised proposal (Part 1) and Background chapter (Part 2), written from the professor's 9/29 feedback. This is the October draft, kept as it was. For the current lab setup see [Lab Server](Lab-Server). Since then our Methodology paper changed two things: the Alienware is replaced by the R740, and the attacks come from a secondary device that manages the server instead of a Kali VM. See [Methodology](Methodology).

CJ Batista and Connor Clune. Draft for the professor by **Thu, Oct 1**. Final due **Sun, Oct 4**.

This draft is built from the professor's feedback and our 9/29 decisions. Rewrite anything in your own words. References are numbered [1], [2] as the professor asked; the list is at the end.

## Our decisions (9/29)

| Topic | Decision |
|---|---|
| AI tool | Claude Code (school plan), most likely |
| Attack areas | 3 only: broken access control, exposed API keys and secrets, weak login and sessions |
| Evidence per finding | Captured requests (Burp or ZAP), server logs, Wireshark captures, screenshots, Proxmox snapshots |
| Objective 3 | Fix the worst findings, re-test, write a short checklist |
| Dummy data | Fake users and posts only |
| Lab | Site VM and Kali VM on the isolated lab network (vmbr1) |
| Timeline | One academic year |
| Impact questions | Ethical and social |
| Standards | OWASP Top 10:2025 for test categories, CVSS v4.0 for scoring |

---

# Part 1: Proposal (revised)

## Motivation

CJ and I have noticed the increase in popularity of services that offer website creation via AI model. For most of the sites we have seen firsthand, they have been remarkably similar in wording, content, and structure. Their services are often found online through sponsored media or paid advertising on browser result pages.

These sites have already leaked real people's data. In 2025, researchers checked 1,645 websites built with Lovable, a popular AI website builder, and found 170 of them exposing users' names, emails, payment details, and API keys [1], [2]. The flaw was rated 9.3 out of 10, or Critical [1]. The people who built those sites most likely had no idea.

## Problem Statement

AI website builders make it easy for anyone to publish a working site, even with no coding background. However easy they are to use, the security of the sites they produce is still a big problem. Research on AI-written code mostly tests small pieces of code, and much less is known about complete sites built this way [3]. People who use AI to write code also tend to trust it too much [4]. OWASP now lists this kind of trust as an emerging risk [5]. Our research studies these problems in a real, complete site.

**Research question:** What security weaknesses does a website built by an AI tool have by default, and can they be used to reach the data the site is supposed to protect?

## Objectives of Work

1. **Build.** Use an AI tool (most likely Claude Code) to build a small website with user accounts, a login, and a page that saves and shows user posts. Fill it with fake data and host it on our own server.
2. **Test.** Run a penetration test on the site, focused on three areas that research on AI-built sites finds most often [6]: broken access control, exposed API keys and secrets, and weak login and session handling. Document each finding with evidence and score it with CVSS v4.0.
3. **Secure.** Fix the most serious findings, re-test to confirm the fixes work, and write a short security checklist for people who build sites with AI.

## Scope and Limitations

- **One website.** Because we have one academic year, we will build and test one site. If there is time left, we may test a second AI tool.
- **Three attack areas.** We will test only the three areas in Objective 2 and add more only if we finish early.
- **Every finding gets evidence** to prove it happened and show what it affected. That means captured requests, server logs, network captures, screenshots, and snapshots taken before and after.
- **Isolated lab.** All testing happens on our own server, on a lab network with no internet access, using fake data only.
- **What one site can show.** Our results show what one tool built for one prompt. They do not prove every AI-built site has the same problems.

---

# Part 2: Background chapter

## 2.1 The basics (for a first-year student)

When you visit a website, your browser asks a **web server** for the pages. The web server is a computer that stores the site and sends it to you. Most sites also have a **database**, where they save things like accounts and posts.

An **AI website builder** lets you describe the site you want in plain words, and the AI writes the code. Building software this way, mostly by prompting an AI and accepting what it writes, is called **vibe coding** [5].

Our project builds a site this way and then checks how safe it is.

**Key terms**

| Term | Plain meaning |
|---|---|
| Web server | A computer that stores a website and sends its pages to your browser |
| Database | Where a site saves information like accounts and posts |
| AI website builder | A tool that writes a site's code from a plain-language description |
| Vibe coding | Building software mostly by prompting an AI and accepting its code |
| Virtual machine (VM) | A computer that runs as software inside another computer. You can make several, and reset them. |
| Proxmox | The software on our server that runs our VMs |
| Penetration test | An approved, simulated attack on your own system to find weaknesses first |
| Vulnerability | A weakness that lets someone do something they shouldn't |
| Access control | The rules for who can see or change what |
| Session | How a site remembers that you're logged in |
| API key | A secret code that lets an app use another service. It should never be visible to visitors. |

## 2.2 Related work

**Tóth et al. [7]**
- **What they did:** built 2,500 websites with GPT-4, hosted them in a lab, and tested them with Burp Suite, code review, and manual checks.
- **What they found:** 26% had at least one vulnerability that could be exploited through the web page, and 11.56% could be fully taken over.
- **How we differ:** they tested simple PHP sites in bulk. We build one complete app with a modern AI coding tool and study each finding in depth.

**Deng et al. [8]** (2026 preprint)
- **What they did:** audited 200 live apps built with Claude Code and Lovable.
- **What they found:** 91% had at least one vulnerability, and most of the vulnerabilities were rated Critical or High. Broken access control, injection, and weak authentication were the most common.
- **How we differ:** they scanned many public apps. We build our own, so we can test deeper and legally, and fix what we find.

**Andročec [9]** (accepted at CECIIS 2026)
- **What they did:** built six web apps with AI twice, once with a normal prompt and once asking for security, then tested both.
- **What they found:** the normal versions had 51 confirmed issues and the security-prompted versions had 24.
- **How we differ:** we focus on one app and three attack areas. We also fix and re-test, and write guidance.

**Optional 4th:** Heidaripour et al. [3], if the interlibrary loan arrives in time.

## 2.3 Feasibility and requirements

- **Time:** one academic year, split into five phases (research, build, deploy, test, report). Only three attack areas keeps the testing phase realistic.
- **People:** two. CJ leads the build and code review. Connor leads the lab setup and testing. Both of us write.

**Hardware**

> **Update 11/15/26:** the Alienware below is scrapped. We now use a Dell PowerEdge R740 running Proxmox VE 9.2.2. See [Lab Server](Lab-Server). The table is kept as it was in the October draft.

| Item | What we have |
|---|---|
| Server | Alienware desktop running Proxmox VE 9.2 |
| Storage | 1 TB SSD |
| RAM and CPU | **[fill in from the spec doc]** |
| Network | Isolated lab network (vmbr1, 10.10.10.0/24) with no internet access |

**Software (all free for us)**

| Item | Use |
|---|---|
| Claude Code | Builds the site. Free for us through Champlain's school plan. |
| Ubuntu Server | VM that hosts the site |
| Kali Linux | Our testing VM |
| Burp Suite Community, OWASP ZAP, Nmap, Nikto | Testing tools |
| Wireshark | Capturing network traffic as evidence |
| DVWA [10] | Practice target before we test our own site |

**Risks and backups**
- **Lost work:** Proxmox snapshots before each test, and all code and notes in GitHub.
- **AI usage limits:** plan build sessions ahead.
- **Running out of time:** stick to the three attack areas.

## 2.4 Impacts (we answer 2 of the 4)

**Ethical**
- **Only what we own.** We test only our own site, on our own server, on a lab network with no internet access.
- **No real personal data.** Only fake users and posts.
- **We don't test the AI companies.** We don't test any vendor's platform, including Anthropic or Lovable. If we ever find a flaw in the tool itself, we report it to the vendor privately.
- **Fair about the results.** One site doesn't prove every AI-built site is unsafe.
- **Honest about AI use.** We say where we used AI, in the build and in our research.

**Social**
- **Who's building sites now.** People with no coding background can now publish sites that real users trust with their data.
- **Real people get hurt.** When those sites leak, the people harmed are the visitors, not the builders [1].
- **A gap in responsibility.** In the Lovable case, the company said securing the data was the customer's job [1], [2]. That leaves the builder, who may not know better, responsible.
- **Our checklist** is meant to help students, small businesses, and anyone else building with AI.

---

## References

[1] National Institute of Standards and Technology, "CVE-2025-48757 Detail," National Vulnerability Database, May 30, 2025. [Online]. Available: https://nvd.nist.gov/vuln/detail/CVE-2025-48757

[2] M. Palmer, "Statement on CVE-2025-48757," May 29, 2025. [Online]. Available: https://mattpalmer.io/posts/statement-on-CVE-2025-48757/

[3] M. Heidaripour, H. Maleki, P. Patel, A. Dal, N. Mitchell, and A. Sanders, "How secure are full-stack web applications generated by large language models? A multi-language security study," in *Availability, Reliability and Security: ARES 2026 International Workshops*, Springer, 2026, pp. 58-75, doi: 10.1007/978-3-032-35576-8_4.

[4] N. Perry, M. Srivastava, D. Kumar, and D. Boneh, "Do users write more insecure code with AI assistants?" in *Proc. 2023 ACM SIGSAC Conf. Computer and Communications Security*, 2023, pp. 2785-2799, doi: 10.1145/3576915.3623157.

[5] OWASP Foundation, "X03:2025 Inappropriate Trust in AI Generated Code ('Vibe Coding')," *OWASP Top 10:2025*, 2025. [Online]. Available: https://top10.owasp.org/2025/X01_2025-Next_Steps/

[6] G. Nagli and A. Schindel, "Wiz Research discovers one in five organizations exposed to systemic risks in vibe-coded applications: Here's how to secure them," *Wiz Blog*, Sept. 18, 2025. [Online]. Available: https://www.wiz.io/blog/common-security-risks-in-vibe-coded-apps

[7] R. Tóth, T. Bisztray, and L. Erdődi, "LLMs in web development: Evaluating LLM-generated PHP code unveiling vulnerabilities and limitations," in *Computer Safety, Reliability, and Security: SAFECOMP 2024 Workshops*, Springer, 2024, pp. 425-437, doi: 10.1007/978-3-031-68738-9_34.

[8] J. Deng, Z. Fan, and R. Meng, "Understanding the (in)security of vibe-coded applications," arXiv preprint arXiv:2606.23130v4, Sept. 2026.

[9] D. Andročec, "Vibe coding and web application security: A twin-prompt study," arXiv preprint arXiv:2608.20963, Aug. 2026. Accepted to CECIIS 2026.

[10] R. Wood, "Damn Vulnerable Web Application (DVWA)," version 2.5, GitHub, Jan. 29, 2025. [Online]. Available: https://github.com/digininja/DVWA

---

## Fix in our other docs to match

- **Phase 1 doc, section 1.5:** change "a single academic term" to "one academic year".
- **Scope doc, success criterion 2:** DVWA is now a practice target, not "a reference benchmark".
- **Phase 1 doc, sections 1.4 and 5.2:** already say a Kali VM on Proxmox, so they match. Issue #19 (Kali on the laptop) is the old setup.
- **Heidaripour [3]:** we only have the abstract. Get the full paper through interlibrary loan before Sunday, or cut it.
