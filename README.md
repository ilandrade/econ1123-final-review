# Econ 1123 Final Review

A study app for the Econ 1123 (Harvard econometrics) final. It's a single web page with no install or account needed.

**What's in it**

- **My files.** The first page. Drop in your graded midterm, PSETs and notes, or paste links. Each file is sorted into a topic, and you can write where you lost points on the midterm. All of it shows up on the matching review sheet.
- **Daily check.** 10 multiple-choice questions a day, in lecture order. The questions you miss come back the next day. You can click any past date to review that day's check.
- **Flashcards.** Every definition and formula, by topic.
- **Review sheets.** One per topic, in lecture order. Each one has step-by-step instructions for every test, as the graders want them written.
- **Cue words.** The phrase in a question tells you which procedure to use.
- **Today.** A 7-day plan that counts back from your exam date. Every box starts unchecked; tick each one as you finish it.

## Make your own copy

**Option 1: clone it**

```sh
git clone https://github.com/ilandrade/econ1123-final-review.git
cd econ1123-final-review
open index.html        # macOS; on Windows: start index.html
```

**Option 2: download it.** Click **Code → Download ZIP**, unzip, and open `index.html` in Chrome, Safari, Edge or Firefox.

**Option 3: fork it** on GitHub so you can change the questions or the plan and keep your own version.

Then set your exam date on the **My files** page. The countdown and the Today plan update to match.

## Your data stays on your device

Progress, notes, checkmarks, files and links are saved in your browser on your computer. Nothing is uploaded. Clearing your browser data, or opening the app in a different browser, starts you fresh.

An internet connection is needed for the math rendering (KaTeX loads from a CDN).

## Changing the content

Everything is in `index.html`:

- Daily check questions: the `<script type="text/plain" id="mcq">` block, one per line:
  `topic | source | question | A;;B;;C;;D | correct letter | explanation`
- Flashcards: the `<script type="text/plain" id="cards">` block, one per line:
  `topic | term | definition | exam note`
- The 7-day plan: `PLAN0` in the main script.

## Notes

Practice only. This is not official course material. The flashcards, review sheets and step-by-step tests are study notes written from the course topics. The daily check questions are original practice questions; they are not from the course or the textbook. Generative AI and outside materials are not allowed during the exam, so use this to study, never during one.
