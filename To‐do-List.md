**From 11/14/26 and 11/15/26** ([Lab Server](Lab-Server))
* Done: got the Dell PowerEdge R740, powered it on, and did the initial physical setup
* Done: installed Proxmox VE 9.2.2 (node `aiwebhuntsrv`)
* Done: found the server's physical network ports were disabled, enabled them
* Done: cabled NIC 4 straight to the MacBook and logged in to Proxmox with no internet on the server
* Done: the Alienware is scrapped. Repo docs, milestone, and issues now say R740 ([PR #77](https://github.com/cjbatista/Capstone-project/pull/77), [PR #78](https://github.com/cjbatista/Capstone-project/pull/78))
* Record the R740 specs (CPU, memory, disks, RAID mode) and the Proxmox install choices
* Write down where the ports were disabled and the setting we changed
* Decide on iDRAC: fix the login and give it a fixed address, or leave it unplugged
* Add an internal-only Proxmox bridge for the website VM and the Kali VM
* Plan how to copy ISOs and packages onto the offline server

**From 9/28/26**
* Done: found and checked sources for the proposal ([research sources](https://github.com/cjbatista/Capstone-project/blob/main/docs/research-sources.md))
* Done: compared free AI tools and shortlisted Lovable and Claude Code, with Dyad as backup ([AI tool options](https://github.com/cjbatista/Capstone-project/blob/main/docs/ai-tool-options.md))
* Done: put the Phase 1 plan and scope doc in the repo ([PR #76](https://github.com/cjbatista/Capstone-project/pull/76))
* Done: professor meeting marked complete, closed #52
* Done: added 3 sources from the Champlain library and OWASP's Top 10:2025 vibe coding entry to the research sources

**For next meeting**
* Connor: review [PR #76](https://github.com/cjbatista/Capstone-project/pull/76), mainly the proposal draft and the tool shortlist
* Done: settled the 4 open questions: one academic year, DVWA as a practice target, OWASP Top 10:2025 and CVSS v4.0, and Claude Code as the likely tool
* Both try Lovable and Claude Code with the same prompt, then write the pick into Phase 1 section 2.4 ([#53](https://github.com/cjbatista/Capstone-project/issues/53))
* Reply to 3 other project posts (still open from 9/3/26)

**For the proposal and Background (professor feedback, 9/29)** ([draft](Proposal-and-Background-Draft))
* Reword the draft in our own words and move it into our Google Doc
* ~~Fill in the Alienware RAM and CPU in Feasibility (from the spec doc)~~ Dropped 11/15/26: the Alienware is scrapped. Record the R740 specs instead.
* Send the draft to the professor by Thu 10/1. Final due Sun 10/4.
* Done: fixed the Phase 1 doc (one academic year) and the scope doc (DVWA is for practice)

**For CR3 (literature research)** ([CR3 page](CR3-Literature-Research))
* Split the recommended 10 sources between us
* Each write 2 to 3 sentence annotations, in our own words
* Write the Background (about half a page) and the Literature Review (about 1 page)
* References in APA, not MLA. Check each one with the Canvas APA generator
* Request Heidaripour et al. through interlibrary loan

**For 9/3/26** (done)
* Met up and talked through the project scope in more detail
* Wrote out the project topic selection and posted it for peer review
* Could not review any other projects yet, we were the first to post

**Carried over from 9/3/26**
* Determine which AI service we will use to construct the website
* Choose an attack for testing security of the website
* Conduct research on website forensics, + deploying web site

**For 9/28/26** (from 9/3/26)
* Write out the full one page project proposal
* Find at least 2 to 3 references to cite in the proposal
* Reply to 3 other project posts now that others have posted
