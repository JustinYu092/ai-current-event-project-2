# Group Reflection

## Part A: AI Grading Reflection

### A1. AI Model 1 - Summary
> Which AI model did you use (name and version if known)?

Gemini Hydrogen 4

> What score did it suggest for each category?

- Content & Presentation: **25 / 25** (`[Needs manual check]` on live video delivery)
- GitHub Collaboration: **25 / 25** (`[Needs manual check]` on live Issues/Discussions pages)
- Total: **50 / 50 (100%)**

> What were its main strengths comments?

- Up-to-date 2026 case coverage (*Mobley v. Workday*, *Kistler v. Eightfold AI*, *Harper v. Sirius XM*) and EU AI Act Annex III timelines.
- Disciplined `2:50` video pacing inside the `2:30–3:00` limit with all three teammates participating.
- Multi-member Git workflow (commits, PRs, Issues, Discussions) aligned with the script, slides, and `SOURCES.md`.

> What did it say you should improve?

- Manually verify in an incognito browser that the `README.md` YouTube link is live and publicly playable.
- Keep branch naming aligned with contributor names on future projects (e.g., `origin/Ryan-Research` showed a merge commit authored by `chickcc22`).


### A2. AI Model 2 - Summary
> Which AI model did you use (name and version if known)?

Claude Opus 5.5

> What score did it suggest for each category?

- Content & Presentation: **24 / 25** (`[Needs manual check]` on live video delivery)
- GitHub Collaboration: **21 / 25** (Repository organization `4/5`, Commits & README `10/10`, Issues/branches/PRs `4/5`, Discussion board `3/5`)
- Total: **45 / 50 (90%)**

> What were its main strengths comments?

- All dated claims match `SOURCES.md` and accurately cover 2026 legal and EU AI Act developments.
- Clear three-speaker time split (`2:50` runtime), strong societal stakes framing, and a solid closing discussion question.
- All three teammates have commits on `main`, and the `README.md` includes all required items.

> What did it say you should improve?

- Define "collective action" and "credit reporting agency" for a beginner audience, and add the year to a standalone "November" reference in `script.md`.
- Remove or create the `research-notes/` folder referenced in `README.md` (which did not exist in the repo).
- Avoid merge-back PRs without linked Issues or descriptions (PRs `#11` and `#12`), and use GitHub Discussions beyond a single topic-vote poll.

### A3. Comparison - What Was Similar? What Was Different?
> Where did the two AI models agree?

- Both models marked live YouTube playback as `[Needs manual check]` because neither could watch the video directly.
- Both praised our 2026 legal/regulatory accuracy, the *Harper v. Sirius XM* contrast case, our `2:50` runtime, and multi-member participation across `main`.

> Where did they disagree?

- **Score and strictness:** Gemini gave **50/50** after we confirmed our video runtime, speaker split, and Issue/Discussion counts, while Claude gave **45/50** by deducting points for missing folders (`research-notes/`), unlinked merge-back PRs (`#11`, `#12`), low Discussion activity, and undefined legal terms.
- **Output format:** Gemini followed every section of the requested output format, whereas Claude stopped after the grade breakdown and omitted the Strengths, Areas to Improve, and Other Comments sections.

> Did one AI give more useful or detailed feedback than the > > other? Why do you think that is?

- Claude gave more detailed, actionable feedback on our GitHub repository because it accessed the live repo directly and inspected individual PRs, Issues, Discussions, and the file tree. Gemini could not access the GitHub URL directly and had to rely on the ZIP files, `git log`, and our self-reported confirmations.

### A4. Do You Agree With the AI's Grade?
> Do you think the AI's suggested grade is fair? Why or why not?

- Claude's **45/50** is closer to what a strict instructor would give because it caught real repository issues (a broken folder reference in `README.md` and unlinked merge-back PRs), while Gemini's **50/50** reflects our core deliverables once manual checks are assumed complete.

> Was there anything the AI said that surprised you?

- It was surprising how closely Claude audited our PR history—catching that PRs `#11` and `#12` were branch-sync PRs without Issues—and that it caught `research-notes/` being mentioned in `README.md` without existing in the repository.

> Was there anything the AI got wrong, missed, or misunderstood about your project?

- Claude stated `SOURCES.md` had **14** sources, when it actually had **16** (sources 15 and 16 were added in the final EU AI Act commit).
- Gemini initially needed manual inputs because it could not open the public GitHub repository URL directly.


### A5. What Would You Do Differently?
> Based on what the AI told you, is there anything you would change if you could redo the project?

- Clean up `README.md` so it only lists folders that actually exist in the repository (`research-notes/`), link an Issue to every PR (including branch-sync PRs), and use GitHub Discussions for script/slide feedback instead of only one poll.

> Is there anything the AI suggested that you think is NOT worth changing? Explain why.

- Defining legal terms like "collective action" or "credit reporting agency" in `script.md` is not worth adding because we only have a strict `2:30–3:00` time window (currently `2:50`), and extra definitions would push us over 3 minutes.


## Part B: AI Research Assistance Reflection

### B1. How You Used AI During Research
> Which AI tools did you use during the research phase?
- Our group used the AI tool Claude Opus 5.5. We also used Bouncer, a small tool built by a member of our team. It checks a fetched web page and tells us whether it is the real article or a block page, CAPTCHA, login wall or paywall. Our sources table records the Bouncer result for every source.
> What specific tasks did you use AI for?
- We used Claude for three tasks. First, we tracked the latest developments in each case. Mobley v. Workday and Kistler v. Eightfold were still moving during our project, so we needed to know what had happened most recently. Second, we summarized long sources such as law-firm blog posts and court updates into short claims for our sources table. Third, we polished the wording of our research notes and presentation text.

### B2. What Worked Well
> What was the most useful thing an AI did for your group?
- The most useful thing was tracking the latest status of the cases. Our topic changes month to month, and a general search often returned older articles. Without Claude, our presentation would have described the cases as they were months earlier. Summarizing also saved time, because we could turn a long article into a one-sentence claim and then check that sentence against the source.
> Can you give a specific example?
- Claude helped us find that the plaintiffs in Mobley v. Workday filed for class certification on September 14, 2026 (ECF 418) with four subclasses, that Workday opposed it on November 10, 2026, and that the hearing is set for March 9, 2027. For Eightfold, it found that the court had vacated the August 4, 2026 hearing on the motion to dismiss.


### B3. What Did Not Work Well
> Were there any times the AI gave you incorrect, outdated, or unhelpful information?
- Yes. Claude sometimes gave us incorrect details, sometimes suggested sources that were too old for our topic, and could not read some sites at all. Some of the sources it found also disagreed with each other or described things that were not in the original documents.
> What did you have to double-check, correct, or do yourself instead?
- We compared every claim to the source ourselves. Bouncer could not do this for us, because it only tells us that a page is real, not whether the page supports our claim. When sources disagreed, we had to decide which one to trust. When a site blocked automated access, a team member had to open the page in a browser and paste the text in by hand.
> Give at least one specific example.
- Claude first said Workday's class certification motion asked for "3 nationwide classes." When we read the source, it was 1 class with 4 subclasses.
- It first suggested an older case, EEOC v. iTutorGroup (2023), even though our topic had to be recent.
- A law-firm summary described the screening labels "team player" and "introvert," but those words were not in the complaint itself, so we could not present them as facts from the case.
- Sources disagreed on the date of Eightfold's motion to dismiss (April 20 vs. April 30).
- Some sites (Forbes, Akin, CourtListener) blocked automated access with a 403 error.



### B4. Overall Reflection
> How did using AI change the way your group worked on this project?
- AI made our research faster, especially for following cases that changed during the project. It also changed our work: we spent less time searching and more time checking. Every claim in our table has a source, a URL, an access date and a Bouncer result, because we learned that the AI's first answer could be wrong in ways that sound believable.
> If you did a similar project next time, would you use AI the same way? Would you do anything differently?
- We would make two changes. First, we would ask the AI for the source and the exact quote at the same time as the claim, so checking is faster. Second, we would check the date of every fact before writing it down, because outdated information was our biggest risk.
> What is the most important thing this experience taught you about AI as a tool?
- AI is a good research assistant but not a source. It can find and summarize information quickly, but a person still has to open the source and confirm it.
