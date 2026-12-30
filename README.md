<p align="center">
  <img src="docs/images/banner.webp" alt="Strings. Learn guitar with your webcam. A fretboard shows fingers 2 and 3 on the second fret, and the app reads the chord as E minor." width="100%">
</p>

Strings is a guitar teacher that can see and hear you. Your webcam shows where your fingers should go, your microphone listens to the chord, and a lesson plan takes you from your first E minor to advanced harmony.

The camera and sound are handled inside your browser. Neither is uploaded.

## What it does

| | |
|---|---|
| **Finger guide** | Draws where your fingers are and where they should be, over your webcam picture |
| **Chord check** | Listens as you strum and names the chord |
| **Tuner** | Shows how far each string is from the right note |
| **Lessons** | 27 chapters across beginner, intermediate and advanced, with 109 lessons written so far |
| **Songs** | 12 traditional and classical pieces, with tabs and chords |
| **Tutor** | A short AI tip when you're stuck on a lesson |
| **Leaderboard** | Your practice next to everyone else's |

## How it listens and looks

```mermaid
flowchart LR
  C["Webcam"] --> H["Finds 21 points<br/>on your hand"] --> F["Places them on<br/>the fretboard"] --> R["Your score<br/>for the lesson"]
  M["Microphone"] --> P["Pitch<br/>one note"] --> R
  M --> K["Chord<br/>many notes"] --> R
```

| Part | File |
|---|---|
| Hand tracking | [`src/lib/mediapipe/hand-tracker.ts`](src/lib/mediapipe/hand-tracker.ts) |
| Pitch | [`src/lib/audio/pitch-detector.ts`](src/lib/audio/pitch-detector.ts) |
| Chords | [`src/lib/audio/chord-recognizer.ts`](src/lib/audio/chord-recognizer.ts) |
| The lesson screen | [`src/components/lessons/LessonPlayer.tsx`](src/components/lessons/LessonPlayer.tsx) |

Made with Next.js 16, React 19, TypeScript, Tailwind CSS, Supabase, MediaPipe and Pitchy.

## Run it

You need Node.js 20 or newer and a [Supabase](https://supabase.com) project. An [OpenRouter](https://openrouter.ai) key turns on the tutor.

**1. Set up the database.** In Supabase, open the SQL Editor and run these files in order:

1. `supabase/schema.sql`
2. `supabase/seed.sql`
3. `supabase/seed-intermediate-lessons.sql`
4. `supabase/seed-advanced-lessons.sql`

**2. Start the app.**

```bash
git clone https://github.com/francisreubenr-rvu/strings-guitar.git
cd strings-guitar
npm install
npm install next-themes      # the app uses it, but package.json leaves it out
cp .env.example .env.local     # then fill in your keys
npm run dev
```

Open `http://localhost:3000` and allow the camera and microphone.

## Free and Pro

Free covers the first two beginner chapters, the tuner and most of the songs. Pro opens the rest. There is no payment step yet: set `is_premium` to `true` on a profile in Supabase to turn it on.

## Files

```text
src/app/          pages and API routes
src/components/   lessons, webcam, tuner and landing page
src/lib/          hand tracking, sound and data access
supabase/         the database and its lessons
docs/             a code review with known issues
```

Five beginner chapters don't have lessons in the database yet, and [the code review](docs/code-review-2026-06-07.md) lists what else is left to fix.
