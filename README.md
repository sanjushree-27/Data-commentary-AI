 Data Commentary AI

**The spreadsheet you talk to.**

A voice-controlled spreadsheet that lets anyone create tables, enter data, and generate charts — just by speaking. Built for people who struggle with typing speed but need to work with data.

🔗 **Live Demo:** [sanjushree-27.github.io/Data-commentary-AI](https://sanjushree-27.github.io/Data-commentary-AI)

 The Problem

Data entry jobs are one of the easiest ways for students to earn — but almost every listing demands high typing speed, which takes years to build. This locks out beginners who are otherwise fully capable of the job. Voice search exists everywhere (Google, Alexa) — so why not voice-powered data entry?

 Features

- **Voice commands** — say "create table 5 rows 3 columns" and it builds instantly
- **Auto-fill titles** — say "start titles," speak each column name, it fills and moves on
- **Auto-fill data** — say "start filling," speak values one by one, no typing needed
- **Voice charts** — say "compare profit and sales" and it generates a live chart with spoken insights
- **Talks back** — confirms every action out loud, so you always know what happened
- **Full manual fallback** — every voice feature also works with clicks/typing, like a real spreadsheet

Tech Stack

- HTML, CSS, JavaScript
- Web Speech API (speech recognition + text-to-speech)
- Chart.js for visualizations

How to Run

1. Clone/download this repo
2. Open `index.html` in **Google Chrome** (voice needs Chrome + HTTPS/localhost)
3. Allow microphone access
4. Tap the mic and say: *"create table 5 rows 3 columns"*

Future Scope

- Replace browser speech API with **Whisper / Google Cloud Speech-to-Text** for better accuracy across accents
- Add pivot tables and formula support (SUM, AVG) via voice
- Multi-language voice support (Tamil, Hindi, etc.)



---

*Inspired by cricket commentary — because if commentators can narrate a live match in real time, an AI should be able to narrate your spreadsheet too.*
