# RJ's study room

**[Live site](https://psychebear.github.io/study-room/)** — a small, warm study app for one learner: flashcards, quizzes, a five-day plan, pep talks, and hand-picked video links. Mobile-first (390px), no backend, progress in `localStorage`.

Stack: Vite, React 18, TypeScript, Tailwind, Framer Motion.

## What's inside

| Section | What it does |
| --- | --- |
| **Hero** | Greeting, quiz history, jump-in CTAs |
| **Letter** | Welcome note — edit in `src/data/letter.ts` |
| **Topics** | Four syllabus briefs, tap to expand |
| **Videos** | Four YouTube embeds + rabbit-hole search shelf |
| **Quiz** | 52-question pool, seven per round, optional topic focus, history persisted |
| **Flashcards** | 51 cards — swipe, flip, mastery filter |
| **Plan** | Five-day checklist; task **Start** deep-links into sections |
| **Pep** | Quote modal for the afternoon slump |
| **Book** | Prometric + Florida Electrolysis Council links |

Touch targets ≥ 44px, safe-area padding on primary rows. Synthesized UI sounds (Web Audio) with a mute toggle. `prefers-reduced-motion` turns most animation off.

## Edit content

All copy lives under [`src/data/`](./src/data). Push to `main` and GitHub Pages redeploys.

| Change | File |
| --- | --- |
| Top note | [`letter.ts`](./src/data/letter.ts) |
| Topics | [`topics.ts`](./src/data/topics.ts) |
| Videos | [`videos.ts`](./src/data/videos.ts) |
| Quiz | [`questions.ts`](./src/data/questions.ts) |
| Flashcards | [`flashcards.ts`](./src/data/flashcards.ts) |
| Plan | [`plan.ts`](./src/data/plan.ts) |
| Pep quotes | [`pep.ts`](./src/data/pep.ts) |

## Persistence (`studyroom:` keys)

| Key | Holds |
| --- | --- |
| `studyroom:quiz-history` | Completed rounds |
| `studyroom:flashcards-known` | Mastered card ids |
| `studyroom:plan-done` | Checked tasks this week |
| `studyroom:plan-week-start` | Week anchor timestamp |
| `studyroom:muted` | Sound preference |
| `studyroom:last-visit` | Last load time |

Clear site data to reset.

## Run locally

```bash
npm install
npm run dev       # http://localhost:5173/study-room/
npm run build
npm run preview
```

Deploy: `.github/workflows/deploy.yml` on push to `main` (base path `/study-room/` in `vite.config.ts`).

Fonts: Fraunces, Familjen Grotesk, Caveat (handwritten “RJ” accent).

_Made with care · for round two._