# StudyParadise

An AI study platform built for the hackathon prompt: *help learners move beyond memorization to understand concepts, make connections, and apply what they learn.*

Plain HTML, CSS and JavaScript. No build step, no framework, no API key.

## Try it in 10 seconds

Open `index.html` in a browser (or enable GitHub Pages: **Settings → Pages → Deploy from branch → main / root**).

With no Claude connection available, the app starts in **Sample Mode** automatically, so every feature works immediately. A chip in the top bar shows the current mode:

- **Sample Mode** – built-in demo AI that runs entirely in your browser.
- **Live AI** – real Claude. Only available when the app runs inside Claude (see below).

Click the chip to switch. If Claude access is declined or fails, the app falls back to Sample Mode on its own.

## What works in Sample Mode

| Feature | How it behaves in Sample Mode |
|---|---|
| Chat (4 teachers) | Answers from your flashcards, streamed. If no card matches, it says so and suggests questions to ask. |
| Guided Tutor | Socratic turns built from the topic's cards: asks, gives feedback or a hint, asks the next question, recaps after five exchanges. |
| Quiz Lab | Uses the set's real questions plus questions generated from its cards. Easy, Medium and Hard change the question order, not the difficulty. |
| New study set | **Paste notes:** cards, plan and quiz are derived from your text, so this works for any subject. **Type a topic:** returns the built-in Cell Biology demo set (the app tells you). |
| More flashcards, Study Notes, Mini Lessons, Audio Brief | Built from the current set's cards. |
| Writing Coach | Rule-based feedback on structure, evidence and clarity. Not a real critique, and it says so. |
| Calendar study plans | Day-by-day sessions before the exam date, rotating flashcards, quiz, notes, tutor and games. |
| Games, flashcards, calendar, progress | Unchanged. They never needed AI. |

Sample Mode is a demo of the interface and flows. It is not a substitute for real AI answers.

## Live AI

Live mode uses the viewer's own Claude access through the Claude artifact runtime, so no key is stored in this repo. On GitHub Pages or any plain static host that runtime doesn't exist, so the app stays in Sample Mode there. To run it live, open it as a Claude artifact. Adding your own server-side proxy to call the Anthropic API is possible but is not included.

## Files

- `index.html` – markup
- `style.css` – styles
- `app.js` – all logic, including the Sample Mode module (search for `SAMPLE MODE`)

Progress, XP and sets are saved in the browser's `localStorage` only.
