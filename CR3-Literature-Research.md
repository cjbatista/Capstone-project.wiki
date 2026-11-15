> **At a glance:** everything for the CR3 literature research assignment: what it asks for, the rubric, our recommended 10 sources, an outline, and APA references. Open tasks are on the [To-do List](To‐do-List).

AI Web Hunter, CJ Batista and Connor Clune

## What the assignment wants

- **The goal:** show what other people have already found about your topic, before you do your own testing. It becomes the "related work" part of Chapter 2 in the project template, so you'll reuse it in the final paper.
- **What you hand in:**
  - 1 to 2 pages of writing, in two parts. **Background** explains the topic simply. **Literature Review** covers what the research found, grouped by area, and ends with the gap your project fills.
  - A reference list of **at least 10 sources**, each with a short annotation.
  - Everything in **APA 7**. Our project docs use MLA, so use the APA versions below, not the ones in [research-sources.md](https://github.com/cjbatista/Capstone-project/blob/docs/phase-1-research/docs/research-sources.md).

## Rubric checklist (10 points)

| Criterion | Points | What gets full marks |
|---|---|---|
| 10+ references | 2 | At least 10. Use 12 to 14 so one weak source doesn't cost you. |
| Annotated | 1 | Each reference gets 2 to 3 sentences: what it is, what it found, why it matters to our project. |
| APA style | 1 | APA 7 reference list, plus in-text citations like (Pearce et al., 2022). Double-check each one with the "APA Style Reference Generator" on Canvas. |
| Background | 3 | Simple, clear language. |
| Literature review | 3 | Simple, clear language, organized by research area. |

## How to start (in this order)

1. **Start with the recommended 10** below. Add 1 or 2 extras from the full list so a weak source doesn't cost you.
2. **Write the annotations first.** They're the easiest part, and they become your raw material. Use your own words; the notes below are just reminders.
3. **Group the sources into research areas.** The assignment asks you to "list out the specific areas of research", so name each area as a heading. There are 3 or 4 suggested below.
4. **Write the Background**, about half a page.
5. **Write the Literature Review**, about 1 page: one paragraph per area, ending with the gap.
6. **Split the work.** For example, one of you writes Background plus areas 1 and 2, the other writes areas 3 and 4, then you swap and edit.

## Our recommended 10

These are the ones to build the paper around. All 10 are in the APA reference list at the bottom, marked **[Top 10]**.

| # | Source | Job in the paper | Get it from |
|---|---|---|---|
| 1 | Tóth et al. (2024) | Closest match to our method: AI-built sites deployed in a lab and attacked | Free on arXiv |
| 2 | Pearce et al. (2022) | The foundational study, from a top security venue (IEEE S&P) | Champlain, IEEE Xplore |
| 3 | Perry et al. (2023) | The human side: people trust AI code more than they should | Champlain, ACM Digital Library |
| 4 | Hamer et al. (2024) | Counterpoint: AI code had fewer flaws than human code, which keeps us balanced | Champlain, IEEE Xplore |
| 5 | OWASP Foundation (2025) | OWASP naming vibe coding as a risk. It cites no studies, so pair it with #2 and #4. | Free |
| 6 | Deng et al. (2026) | Apps built with Lovable and Claude Code, our likely tools. A preprint, so say so. | Free on arXiv |
| 7 | Aydın and Bahtiyar (2025) | JavaScript match for our site. Smaller venue, so read it before leaning on it. | Champlain, IEEE Xplore (only way in) |
| 8 | Garfinkel et al. (2026) | Background: the ACM's view of vibe coding risks | Free |
| 9 | NIST (2025), CVE-2025-48757 | Background: official proof that a real AI builder leaked real data | Free |
| 10 | Zhao et al. (2026) | "It works" is not the same as "it's secure". Accepted at ICML. | Free on arXiv |

**Alternates:**
- **Vero et al. (2025), BaxBench:** a top venue (ICML), free, and about backends.
- **Heidaripour et al. (2026):** swap it in if the interlibrary loan arrives. It has the best statement of our research gap.

Both are in the list at the bottom.

## Outline

### Background (about half a page)

**Paragraph 1: what AI website builders and vibe coding are.**
- You describe the app you want, and the AI writes the code (Garfinkel et al., 2026).
- People with no coding background can now publish real sites.
- AI-written content is already all over the web (Bestvater et al., 2026). *(optional extra)*

Example opening sentence, to show the tone:
> AI website builders let someone describe the site they want in plain English and get working code back, with no programming needed (Garfinkel et al., 2026).

**Paragraph 2: why it's a security problem.**
- Real sites built this way have leaked user data (National Institute of Standards and Technology [NIST], 2025). Nagli (2026) is an optional second example.
- OWASP now lists trusting AI-generated code ("vibe coding") as an emerging risk (OWASP Foundation, 2025).

**Paragraph 3: one or two sentences on what our project does.**
- Build a site with an AI tool, host it in our lab, pentest it, and document what we find.

### Literature Review (about 1 page)

**Area 1: How secure is AI-written code?**
- Pearce et al. (2022): about 40% of Copilot programs were vulnerable.
- Khoury et al. (2023): 5 of 21 ChatGPT programs were secure. *(optional extra)*
- Aydın and Bahtiyar (2025): 275 of 600 JavaScript snippets were vulnerable.
- **Pattern:** a large share is vulnerable, across models and languages.

**Area 2: Do people trust AI code too much?**
- Perry et al. (2023): people using AI wrote less secure code and felt more confident about it.
- Hamer et al. (2024): ChatGPT's code had fewer vulnerabilities than human StackOverflow answers.
- **Pattern:** the evidence is mixed. AI isn't always worse, but people trust it too easily.
- **Tip:** pointing out where sources disagree shows real reading, and it scores well in a literature review.

**Area 3: Whole AI-built apps and vibe coding.**
- Tóth et al. (2024): 2,500 AI-generated PHP sites deployed in a lab and attacked. This is the closest match to our method.
- Heidaripour et al. (2026): 10 full-stack AI apps with 275 findings, mostly misconfiguration and weak login and session handling. *(alternate, if the interlibrary loan arrives)*
- Deng et al. (2026): apps built with Lovable and Claude Code; 91% had at least one vulnerability. This is a preprint, so say so.
- Zhao et al. (2026): AI agents' code was 57% correct but only 11.8% secure.

**Area 4 (optional): How sites like ours get tested.**
- OWASP Top 10:2025, the OWASP testing guide, and NIST SP 800-115 are in [research-sources.md](https://github.com/cjbatista/Capstone-project/blob/docs/phase-1-research/docs/research-sources.md) if you want this area. Convert them to APA the same way.

**Closing: the gap.**
- Most studies test small code snippets (Pearce et al., 2022; Aydın & Bahtiyar, 2025). Few deploy a complete AI-built site and pentest it end to end, which Tóth et al. (2024) and Deng et al. (2026) come closest to. Heidaripour et al. (2026) state this gap directly if you get the full paper. That's what our project does.

## References (APA 7)

These are in alphabetical order, the way APA wants them. Each one has short notes to help you write the annotation.

**Tags:** **[Top 10]** is the recommended 10, **[Alternate]** is the first swap-in, and **[Extra]** is optional. Delete the tags before you submit.

**Formatting notes:**
- Page ranges use a hyphen here. APA technically uses an en dash, so let the Canvas generator fix that.
- Give the list a hanging indent in Google Docs.

---

**[Top 10]** Aydın, D., & Bahtiyar, Ş. (2025). Security vulnerabilities in AI-generated JavaScript: A comparative study of large language models. In *2025 IEEE International Conference on Cyber Security and Resilience (CSR)* (pp. 200-205). IEEE. https://doi.org/10.1109/CSR64739.2025.11130176

- **Notes:** six models, 600 JavaScript snippets, 275 vulnerable, 602 vulnerabilities across 28 CWE types. Our site will likely be JavaScript.
- **Access:** Champlain library (IEEE Xplore). Read the full paper before quoting numbers.

**[Extra]** Bestvater, S., Smith, A., TerBush, C., Baronavski, C., & Chavda, J. (2026, August 20). *How much of the internet is written with AI?* Pew Research Center. https://www.pewresearch.org/data-labs/2026/08/20/how-much-of-the-internet-is-written-with-ai/

- **Notes:** about 490,000 pages checked. More than a third of pages published since ChatGPT launched show signs of AI writing. It's about AI text, not AI-built sites, so use it in Background only.
- **Access:** free.

**[Top 10]** Deng, J., Fan, Z., & Meng, R. (2026). *Understanding the (in)security of vibe-coded applications* (Version 4) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2606.23130

- **Notes:** 200 live apps built with Lovable and Claude Code were audited. 91.0% had at least one vulnerability, and 65.77% of the vulnerabilities were Critical or High. Not peer reviewed yet.
- **Access:** free.

**[Top 10]** Garfinkel, S., Sankaran, M., Sharma, R., Shrinivass, A. B., Pandey, A., & Kumar, A. (2026). *ACM TechBrief: AI-assisted software development, or vibe coding: Benefits and risks of AI-driven software development* (Issue 17). Association for Computing Machinery. https://doi.org/10.1145/3807518

- **Notes:** a 5-page ACM policy brief. Vibe coding lets non-coders build apps, but the platforms skip normal engineering practices, can repeat flaws they learned from, and rarely test their output.
- **Access:** free.

**[Top 10]** Hamer, S., d'Amorim, M., & Williams, L. (2024). Just another copy and paste? Comparing the security vulnerabilities of ChatGPT generated code and StackOverflow answers. In *2024 IEEE Security and Privacy Workshops (SPW)* (pp. 87-94). IEEE. https://doi.org/10.1109/SPW63631.2024.00014

- **Notes:** ChatGPT had 248 vulnerabilities against 302 in human StackOverflow answers, about 20% fewer. No copied code should be trusted blindly. This is our counterpoint source.
- **Access:** Champlain library (IEEE Xplore), or free on arXiv.

**[Alternate]** Heidaripour, M., Maleki, H., Patel, P., Dal, A., Mitchell, N., & Sanders, A. (2026). How secure are full-stack web applications generated by large language models? A multi-language security study. In *Availability, Reliability and Security: ARES 2026 International Workshops* (pp. 58-75). Springer. https://doi.org/10.1007/978-3-032-35576-8_4

- **Notes:** 10 full-stack apps built with GPT-4o and Claude across five stacks, with 275 findings. The abstract names the gap our project fills.
- **Access:** not in Champlain's databases. Request it with interlibrary loan. Until then we only have the abstract.

**[Extra]** Khoury, R., Avila, A. R., Brunelle, J., & Camara, B. M. (2023). How secure is code generated by ChatGPT? In *2023 IEEE International Conference on Systems, Man, and Cybernetics (SMC)* (pp. 2445-2451). IEEE. https://doi.org/10.1109/SMC53992.2023.10394237

- **Notes:** only 5 of 21 ChatGPT programs were secure on the first try. When told about the problems, it fixed some of them.
- **Access:** Champlain library (IEEE Xplore), or free on arXiv.

**[Extra]** Nagli, G. (2026, February 2). *Hacking Moltbook: The AI social network any human can control*. Wiz. https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys

- **Notes:** the founder said AI wrote all of the code. A database key in the site's JavaScript plus missing access rules exposed 1.5 million API tokens and 35,000 emails.
- **Access:** free.

**[Top 10]** National Institute of Standards and Technology. (2025, May 30). *CVE-2025-48757 detail*. National Vulnerability Database. https://nvd.nist.gov/vuln/detail/CVE-2025-48757

- **Notes:** the official record for the Lovable data exposure. Missing database access rules let anyone read or write data. Rated 9.3 Critical. Lovable disputes it, saying app security is the customer's job.
- **Access:** free.

**[Top 10]** OWASP Foundation. (2025). *X03:2025 Inappropriate trust in AI generated code ('vibe coding')*. OWASP Top 10:2025. https://top10.owasp.org/2025/X01_2025-Next_Steps/

- **Notes:** OWASP names vibe coding as an emerging risk and says to review all AI code by eye and with tools. It claims AI code has more flaws than human code but cites no study for that, so pair it with Pearce et al. and Hamer et al.
- **Access:** free.

**[Top 10]** Pearce, H., Ahmad, B., Tan, B., Dolan-Gavitt, B., & Karri, R. (2022). Asleep at the keyboard? Assessing the security of GitHub Copilot's code contributions. In *2022 IEEE Symposium on Security and Privacy (SP)* (pp. 754-768). IEEE. https://doi.org/10.1109/SP46214.2022.9833571

- **Notes:** the classic early study. About 40% of 1,689 Copilot programs were vulnerable.
- **Access:** Champlain library (IEEE Xplore), or free on arXiv.

**[Top 10]** Perry, N., Srivastava, M., Kumar, D., & Boneh, D. (2023). Do users write more insecure code with AI assistants? In *Proceedings of the 2023 ACM SIGSAC Conference on Computer and Communications Security* (pp. 2785-2799). ACM. https://doi.org/10.1145/3576915.3623157

- **Notes:** a user study. People with an AI assistant wrote less secure code but felt more confident it was secure.
- **Access:** Champlain library (ACM Digital Library), or free on arXiv.

**[Top 10]** Tóth, R., Bisztray, T., & Erdődi, L. (2024). LLMs in web development: Evaluating LLM-generated PHP code unveiling vulnerabilities and limitations. In *Computer Safety, Reliability, and Security: SAFECOMP 2024 Workshops* (pp. 425-437). Springer. https://doi.org/10.1007/978-3-031-68738-9_34

- **Notes:** 2,500 GPT-4 PHP sites deployed and tested with Burp Suite. 11.56% could be fully compromised, and file upload was insecure 78% of the time. Same method as ours.
- **Access:** free on arXiv (2404.14459). If you read the arXiv copy, cite the arXiv copy instead.

**[Alternate]** Vero, M., Mündler, N., Chibotaru, V., Raychev, V., Baader, M., Jovanović, N., He, J., & Vechev, M. (2025). BaxBench: Can LLMs generate correct and secure backends? In *Proceedings of the 42nd International Conference on Machine Learning* (Proceedings of Machine Learning Research, Vol. 267, pp. 61344-61390). PMLR. https://proceedings.mlr.press/v267/vero25a.html

- **Notes:** 392 backend tasks. The best model got 62% correct, and about half of the correct programs could still be exploited.
- **Access:** free (open proceedings, and arXiv 2502.11844).

**[Top 10]** Zhao, S., Wang, D., Zhang, K., Luo, J., Li, Z., & Li, L. (2026). *Is vibe coding safe? Benchmarking vulnerability of agent-generated code in real-world tasks* (Version 4) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2512.03262

- **Notes:** 186 real tasks. The AI agent's code was 57% correct but only 11.8% secure. Accepted to ICML 2026.
- **Access:** free.

---

## In-text citation cheat sheet (APA 7)

| Authors | How to cite in the text |
|---|---|
| One author | (Nagli, 2026) |
| Two authors | (Aydın & Bahtiyar, 2025) |
| Three or more authors | (Pearce et al., 2022) |
| An organization | (OWASP Foundation, 2025) |
| An organization with an abbreviation | First time: (National Institute of Standards and Technology [NIST], 2025). After that: (NIST, 2025). |

## Before you submit

- [ ] 10 or more references, each with its own 2 to 3 sentence annotation
- [ ] Every source in the reference list is cited at least once in the text
- [ ] Every reference checked with the Canvas APA generator
- [ ] Research areas named as headings
- [ ] The Literature Review ends with the gap our project fills
- [ ] Check the course policy on AI use. Our [research-sources.md](https://github.com/cjbatista/Capstone-project/blob/docs/phase-1-research/docs/research-sources.md) already notes the sources were found with an AI research assistant.
