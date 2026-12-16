# Ai Evaluation Google Gemini

## Prompt

You are a college instructor evaluating a student group project for a basic 
computer science course about AI hiring bias and lawsuits.

### Context
- Course / Subject & Level: Tooling for Programmers 
- Assignment Type & Goal: 3 minute presentation on current events or a topic relating to AI(within the last 6 months)

Please review the project at the link below and suggest a grade using the 
rubric I have provided. Give me a score for each category, an overall 
suggested grade, specific strengths, and areas to improve.

**GitHub Repository:** [Project Repo](https://github.com/JustinYu092/ai-current-event-project-2)

### Evaluation Rules:
1. Judge my work strictly against the rubric criteria and level descriptors provided below—do not invent extra requirements or grade on a different scale.
2. If a rubric criterion depends on something not visible in what I pasted (e.g., visual design, live demo, formatting outside plain text, or external sources you cannot verify), explicitly mark it as [Needs manual check] rather than guessing.
3. Do not rewrite my project for me unless I ask; first show me where the gaps are and how to fix them myself.
4. Keep your tone honest, objective, and practical—avoid empty praise.

### Output Format

Please provide:
- A score out of 25 for each of the 4 categories above
- A total score out of 50
- 2–3 specific strengths of this project
- 2–3 specific areas that could be improved
- Any other comments you think are useful

### Rubric

Grading Rubric (each category is worth 25 points, total out of 50):

1. Content & Presentation (25 points)
   - Is the AI topic recent (within the last 6–12 months)?
   - Is the information accurate and well-explained in simple, clear language?
   - Is the video organized and within the 2:30–3:00 minute time limit?
   - Does the group explain why this AI topic matters to society?
   - Does the video end with a thoughtful discussion question?
   - Do all team members participate in the video?

2. GitHub Collaboration (25 points)
   - Is the repository organized and easy to navigate?
   - Did all team members make commits?
   - Are GitHub Issues, branches, and pull requests used?
   - Does the README contain all required information (team names, topic 
     summary, YouTube link, discussion question, sources)?
   - Is the Discussion board used for team communication or peer responses?



## Evaluation Response

## Rubric Evaluation (Out of 50)

### Notes about the AI evaluation:
- All files were handed over manually as well as git logs because Gemini could not acsess the github repo
- The video is `[Needs manual check]` because gemini could not view the video via youtube
- Model used: Gemini Hydrogen 4

* **1. Content & Presentation: 23 / 25** (`[Needs manual check]` on final video runtime, vocal delivery, and all three teammates appearing in the rendered video)
  * **Topic recency & accuracy:** Covers 2025–2026 developments in *Mobley v. Workday* and *Kistler v. Eightfold AI*, contrasts them with the September 30, 2026 *Harper v. Sirius XM* dismissal, and explains EU AI Act high-risk hiring provisions (Annex III, point 4(a)) and the December 2, 2027 compliance date clearly and accurately.
  * **Organization, societal stakes & participation:** Uses a 9-slide deck, slide outline, and ~420-word script split across all three members (`Kyeongjun`, `Ryan`, and `ByeongHak`), explains why algorithmic screening matters to society ("Who is responsible?" and "Can you see your score?"), and ends with a clear discussion question. Two points are held back solely because the rendered video cannot be watched directly to confirm the `2:30–3:00` runtime and all-member participation.
* **2. GitHub Collaboration: 25 / 25** (`[Needs manual check]` on live GitHub Issues/Discussions page contents)
  * **Repository organization & README completeness:** Clean folder and file structure (`README.md`, `SOURCES.md`, `presentation-materials/`, `ai-evaluation/`, `reflection.md`), and with the YouTube link treated as posted, `README.md` includes every required element: team names, topic summary, YouTube link, discussion question, and sources.
  * **Team workflow:** Git history confirms commits and merged pull requests (`#8`, `#10`, `#11`, `#12`) from all three contributors (`JustinYu092`, `chickcc22`, and `rklusa`), alongside confirmation of 2 Discussions and an Issue linked to every PR.
* **Total Suggested Grade: 48 / 50 (96%)**

---

## Specific Strengths

* **Strong Analytical Framing and Contrast:** Pairing active litigation (*Mobley v. Workday* and *Kistler v. Eightfold AI*) with a dismissed claim (*Harper v. Sirius XM*) and EU AI Act rules clearly illustrates both legal accountability and the practical difficulty applicants face when trying to prove bias inside opaque tools.
* **Tight Alignment Across Deck, Script, and Sources:** The 9-slide deck (`slides.pdf`), `slides-outline.md`, `script.md`, and `SOURCES.md` map cleanly to one another across three balanced speaker blocks and end on a focused discussion question.
* **Consistent Multi-Member Git Workflow:** Commit history and pull requests show active participation from all three team members across research, script revisions, and slide preparation rather than a single-author upload.

---

## Specific Areas to Improve (and How to Fix Them Yourself)

1. **Confirm Final Video Pacing Within the `2:30–3:00` Window:**
   * **Where the gap is:** `script.md` is roughly 420 words (~145–150 wpm), which sits close to the 3:00 ceiling if speakers pause between slides or speak slightly slower.
   * **How to fix it yourself:** Once you stitch in the final clip, check the exact total runtime of the exported video and trim any dead air or transitions if it edges past 3:00.
2. **Verify All-Member Participation in the Final Cut:**
   * **Where the gap is:** The script divides speaking blocks among all three members, which still needs verification in the rendered video once your last teammate's clip is added.
   * **How to fix it yourself:** Watch the full assembled video from start to finish before publishing to ensure all three voices/segments are present and audio levels match across clips.
3. **Keep Branch Attribution Transparent Across PRs:**
   * **Where the gap is:** In the git log, `origin/Ryan-Research` points to a merge commit authored by `chickcc22` (`ed40a537...`), while `rklusa`'s commit appears on `script-edits` (`c6a1fc21...`).
   * **How to fix it yourself:** No rewrite is needed now, but verify on GitHub's PR and Issue views that each teammate's role and contributions are easy for an instructor to trace.

---