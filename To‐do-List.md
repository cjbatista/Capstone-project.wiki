> **At a glance:** what's next at the top, older items to check in the middle, finished work at the bottom. Big tasks are tracked as [Issues](https://github.com/cjbatista/Capstone-project/issues).

## Up next

### Phase 1: Environment Setup ([Lab Server](Lab-Server))
- [ ] Record the R740 specs (CPU, memory, disks, RAID mode) and the Proxmox install choices ([#80](https://github.com/cjbatista/Capstone-project/issues/80))
- [ ] Write down where the ports were disabled and the setting we changed ([#80](https://github.com/cjbatista/Capstone-project/issues/80))
- [ ] Decide which device is the attack device, install its tools, and confirm it sits on the isolated segment ([#81](https://github.com/cjbatista/Capstone-project/issues/81))
- [ ] Decide on iDRAC: fix the login and give it a fixed address, or leave it unplugged
- [ ] Add an internal-only Proxmox bridge for the website VM
- [ ] Plan how to copy ISOs and packages onto the offline server

### Finish planning
- [ ] Decide on Juice Shop as a comparison baseline ([#54](https://github.com/cjbatista/Capstone-project/issues/54))
- [ ] Finalize the website's feature set ([#55](https://github.com/cjbatista/Capstone-project/issues/55))
- [ ] Confirm the test method ([#56](https://github.com/cjbatista/Capstone-project/issues/56))
- [ ] Commit the authorization statement for our own lab (Phase 1 section 1.4)

---

## Older items (check if still open)

These came from earlier lists and were never marked done. Tick or delete them as we confirm.

**For the proposal and Background (professor feedback, 9/29)** ([draft](Proposal-and-Background-Draft))
- [ ] Reword the draft in our own words and move it into our Google Doc
- [ ] Send the draft to the professor by Thu 10/1. Final due Sun 10/4.

**For CR3 (literature research)** ([CR3 page](CR3-Literature-Research))
- [ ] Split the recommended 10 sources between us
- [ ] Each write 2 to 3 sentence annotations, in our own words
- [ ] Write the Background (about half a page) and the Literature Review (about 1 page)
- [ ] References in APA, not MLA. Check each one with the Canvas APA generator
- [ ] Request Heidaripour et al. through interlibrary loan

**From 9/28/26 (for next meeting)**
- [ ] Connor: review [PR #76](https://github.com/cjbatista/Capstone-project/pull/76), mainly the proposal draft and the tool shortlist
- [ ] Reply to 3 other project posts (still open from 9/3/26)

**Carried over from 9/3/26**
- [ ] Determine which AI service we will use to construct the website
- [ ] Choose an attack for testing security of the website
- [ ] Conduct research on website forensics, + deploying web site

**For 9/28/26 (from 9/3/26)**
- [ ] Write out the full one page project proposal
- [ ] Find at least 2 to 3 references to cite in the proposal
- [ ] Reply to 3 other project posts now that others have posted

---

## Done

**11/14/26 and 11/15/26**
- [x] Matched the repo, milestones, and wiki to our Methodology paper: Claude Code as the tool ([#53](https://github.com/cjbatista/Capstone-project/issues/53) closed), the secondary device for attacks, destructive testing in scope, and the paper's five phases ([PR #83](https://github.com/cjbatista/Capstone-project/pull/83))
- [x] Got the Dell PowerEdge R740, powered it on, and did the initial physical setup
- [x] Installed Proxmox VE 9.2.2 (node `aiwebhuntsrv`)
- [x] Found the server's physical network ports were disabled, enabled them
- [x] Cabled NIC 4 straight to the MacBook and logged in to Proxmox with no internet on the server
- [x] The Alienware is scrapped. Repo docs, milestone, and issues now say R740 ([PR #77](https://github.com/cjbatista/Capstone-project/pull/77), [PR #78](https://github.com/cjbatista/Capstone-project/pull/78))
- [x] ~~Fill in the Alienware RAM and CPU in Feasibility (from the spec doc)~~ Dropped 11/15/26: the Alienware is scrapped. Record the R740 specs instead.

**9/29/26**
- [x] Settled the 4 open questions: one academic year, DVWA as a practice target, OWASP Top 10:2025 and CVSS v4.0, and Claude Code as the likely tool
- [x] Fixed the Phase 1 doc (one academic year) and the scope doc (DVWA is for practice)

**9/28/26**
- [x] Found and checked sources for the proposal ([research sources](https://github.com/cjbatista/Capstone-project/blob/main/docs/research-sources.md))
- [x] Compared free AI tools and shortlisted Lovable and Claude Code, with Dyad as backup ([AI tool options](https://github.com/cjbatista/Capstone-project/blob/main/docs/ai-tool-options.md))
- [x] Put the Phase 1 plan and scope doc in the repo ([PR #76](https://github.com/cjbatista/Capstone-project/pull/76))
- [x] Professor meeting marked complete, closed #52
- [x] Added 3 sources from the Champlain library and OWASP's Top 10:2025 vibe coding entry to the research sources

**9/3/26**
- [x] Met up and talked through the project scope in more detail
- [x] Wrote out the project topic selection and posted it for peer review
- [x] Could not review any other projects yet, we were the first to post
