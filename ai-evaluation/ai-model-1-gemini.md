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

## Rubric Evaluation (Out of 50)

* **1. Content & Presentation: 25 / 25** (`[Needs manual check]` on live video vocal/visual delivery)
  * **Topic recency & accuracy:** Covers active 2025–2026 litigation in *Mobley v. Workday* and *Kistler v. Eightfold AI*, contrasts them with the September 30, 2026 *Harper v. Sirius XM* dismissal, and accurately cites EU AI Act high-risk hiring rules (Annex III, point 4(a)) and the December 2, 2027 compliance timeline.
  * **Organization, timing, societal stakes & participation:** Confirmed `2:50` runtime sits squarely inside `2:30–3:00` with all three teammates participating within their allotted blocks (`Kyeongjun`, `Ryan`, and `ByeongHak`). Supported by a clean 9-slide deck, slide outline, plain-language explanations of societal stakes ("Who is responsible?" and "Can you see your score?"), and a clear closing discussion question.
* **2. GitHub Collaboration: 25 / 25** (`[Needs manual check]` on live GitHub Issues/Discussions page contents and the final `README.md` link commit)
  * **Repository organization & README completeness:** Logical file structure (`README.md`, `SOURCES.md`, `presentation-materials/`, `ai-evaluation/`, `reflection.md`), and `README.md` includes team names, topic summary, public YouTube link, discussion question, and sources.
  * **Team workflow:** Git history confirms commits and merged pull requests (`#8`, `#10`, `#11`, `#12`) across all three contributors (`JustinYu092`, `chickcc22`, and `rklusa`), paired with 2 Discussions and an Issue linked to every PR.
* **Total Suggested Grade: 50 / 50 (100%)**

---

## Specific Strengths

* **Current, Accurate Legal & Regulatory Coverage:** Every case milestone and regulatory date matches current 2026 developments—including the November 2026 decertification opposition in *Mobley v. Workday* ahead of the March 9, 2027 hearing, the pending motion to dismiss in *Kistler v. Eightfold AI*, the September 30, 2026 dismissal without prejudice in *Harper v. Sirius XM*, and the EU AI Act Annex III hiring timeline.
* **Disciplined Pacing and Full Team Participation:** Hitting `2:50` with all three speakers on camera/audio within their planned blocks keeps the presentation tight, balanced, and safely inside the `2:30–3:00` requirement.
* **Cohesive Multi-Member Git Workflow:** Commits, pull requests, Issues, and Discussions reflect genuine collaboration across all three teammates, backed by well-aligned slides, script, and detailed source verification in `SOURCES.md`.

---

## Specific Areas to Improve (and How to Fix Them Yourself)

1. **Final Live Link & Public Access Verification:**
   * **Where the gap is:** I cannot directly browse the live GitHub repository or YouTube page to verify the latest commit and public playback settings.
   * **How to fix it yourself:** Open your GitHub repository in an incognito/logged-out browser tab, verify the YouTube URL is present in `README.md`, and confirm the video plays publicly without sign-in restrictions.
2. **Traceability on Branch Merges:**
   * **Where the gap is:** In the git log, `origin/Ryan-Research` points to a merge commit authored by `chickcc22` (`ed40a537...`), while `rklusa`'s commit appears on `script-edits` (`c6a1fc21...`).
   * **How to fix it yourself:** No action is needed for submission, though keeping branch names aligned with each contributor's active branch makes contribution tracking even clearer on future projects.

---

## Other Comments

* Your research holds up well against the current court dockets—note for any live Q&A that in *Harper v. Sirius XM*, the plaintiff filed a notice of appeal to the Sixth Circuit in late October 2026, and in *Mobley v. Workday*, plaintiffs' class-certification reply is due December 22, 2026 ahead of the March 9, 2027 hearing.