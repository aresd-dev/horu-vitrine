<p align="center">
  <img src="imagens/icone.png" width="96" alt="Horu">
</p>

<h1 align="center">Horu</h1>

<p align="center">
  <b>The hour bank for your skills</b>: every practice session becomes balance, balance
  becomes levels, and the path runs from Beginner to <i>Takumi</i> 匠, at 60,000 hours.
</p>

<p align="center">
  <a href="README.md">Português</a> ·
  <a href="ARCHITECTURE.en.md"><b>Architecture</b></a> ·
  <a href="https://www.axisforge.com.br"><b>Live</b></a> (closed beta) ·
  Personal project · Source in a private repository
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/en/capa-escura.png">
    <img src="imagens/en/capa-clara.png" width="100%" alt="Horu on desktop, with the year map and weekly hours, and on mobile, with the daily ring">
  </picture>
</p>

<table align="center">
  <tr>
    <td align="center"><b>305</b><br><sub>automated<br>tests</sub></td>
    <td align="center"><b>15</b><br><sub>migrations tested on<br>a real Postgres</sub></td>
    <td align="center"><b>805 → 484 kB</b><br><sub>of JavaScript on<br>first load</sub></td>
    <td align="center"><b>EN · PT</b><br><sub>light and dark,<br>mobile and desktop</sub></td>
  </tr>
</table>

## Why

Habit apps ask whether you practiced today. I wanted to know something else: **how much I've
practiced in my life**, and to watch that number grow.

Horu treats practice like money in the bank. You pick a skill, start the clock, and the time
goes into that skill's balance. Missing a day erases nothing: they say 10,000 hours make an
expert, and Japan's master craftspeople, the *takumi*, reach 60,000. On a scale like that,
what matters is coming back.

> *Missing a day is not failing. The ring waits.*

## What it does

<p align="center">
  <img src="imagens/en/pratica.gif" width="250" alt="A full session: picking a skill, 25 minutes in fast motion, the break and zen mode">
  &nbsp;
  <img src="imagens/en/pausa.png" width="250" alt="The break between two cycles: stand up, stretch, drink some water, the ring will wait">
  &nbsp;
  <img src="imagens/en/zen.png" width="250" alt="Zen mode in the dark theme: just the clock and the skill">
</p>

<p align="center"><sub>A session in fast motion · the break between cycles · zen mode, in the dark theme</sub></p>

| | |
|---|---|
| **Practice** | Pomodoro of 15, 25, 45 minutes or any length, with breaks, or a free stopwatch; time keeps counting with the tab in the background |
| **Today** | a ring that fills toward the daily goal, and the streak of days practiced |
| **Skills** | one level every 30 minutes, sub-skills, attributes and a history showing where each session came from |
| **Progress** | year map, hours per week, attribute radar and the total across all skills |
| **Routine** | a sequence of blocks the clock runs by itself (in testing, admins only) |
| **Recovery** | the tab closed midway? The time already counted can be recorded when you return, even from another device |
| **Import** | brings hours from a CSV spreadsheet, with a preview and the reason for each rejected row |
| **Achievements** | 19 badges, from the first session to 60,000 hours |
| **Your way** | English and Portuguese, light and dark, installable on your phone as an app |

### Every 30 minutes, a level

<p align="center">
  <img src="imagens/en/skills.png" width="100%" alt="A skill's page in the dark theme: level ring, the path to Takumi, sub-skills and session history">
</p>

The ring closes every half hour and the skill levels up. Anyone arriving with experience
estimates their previous practice when creating the skill, and doesn't start from zero.

### No hour gets lost

| The tab closed mid-session | The hours are in a spreadsheet |
|:---:|:---:|
| <img src="imagens/en/recuperacao.png" width="360" alt="Recovery card: you were practicing Japanese, record 42 minutes, enter hours manually or discard"> | <img src="imagens/en/importacao.png" width="440" alt="CSV import preview: 6 rows ready and 4 ignored, each with its reason"> |
| What the clock had already counted goes in with one tap. The rest, which nobody verified, only through manual entry. | The preview shows what goes in and why the rest stays out. Importing the same file again duplicates nothing. |

### Routine: the whole session, block by block

<p align="center">
  <img src="imagens/en/roteiro-editor.png" width="250" alt="Routine editor: skill, duration, sub-skill and what to do when the block hits zero">
  &nbsp;
  <img src="imagens/en/roteiro-tocando.png" width="250" alt="A routine running: block 2 of 4, with the list of what's next">
  &nbsp;
  <img src="imagens/en/roteiro-resumo.png" width="250" alt="Routine summary: one more hour, split by skill and sub-skill">
</p>

Twenty minutes of listening, five of rest, fifteen of speaking. The sequence is built once and
the clock runs it: at zero, each block **pauses**, **moves on** to the next or opens a **rest**,
which doesn't count as practice. By the end, every block has been saved to the right skill.

### Nineteen achievements, two themes

<table align="center">
  <tr>
    <td align="center"><img src="imagens/en/conquistas.png" width="400" alt="Achievements: 9 of 19 unlocked"></td>
    <td align="center"><img src="imagens/en/temas.png" width="480" alt="The Today screen split diagonally: half light theme, half dark"></td>
  </tr>
</table>

## Engineering decisions

- **The clock doesn't count seconds, it compares times.** Browsers throttle timers in hidden
  tabs, so adding "one more" every second falls behind. Horu stores when the session started
  and computes the rest, and stays right even after half an hour in the background.
- **Saving twice doesn't add twice.** Every session is born with a unique key. If the network
  drops and the app resends, the database recognizes the key and returns the same receipt.
- **Verified time and claimed time don't mix.** If the tab closes, what the clock had already
  counted can be recorded right away. What went by while it was closed nobody saw, so it only
  gets in through manual entry, with limits.
- **Rules live in the database, not on the screen.** Recording time, importing, unlocking and
  joining the beta are Postgres functions that check everything again. Each person only sees
  what's theirs (RLS).
- **A rule error isn't a network error.** If the database refuses, the app explains and stops.
  If the connection dropped, it keeps what was done and retries with the same key.
- **The database does the math, the screen just draws.** All 19 achievements come from a single
  query, which even counts practice from before they existed. The streak and the year map
  arrive ready, in the user's time zone, without downloading the whole history.
- **Loads only what it needs.** Progress, Profile and Routine come on demand. If one piece fails
  to download, only that screen says so, and the clock keeps running.
- **Two languages, no gaps.** The Portuguese sentence is itself the translation key, and a test
  fails if any of them lacks an English version.

```mermaid
flowchart LR
    subgraph Nav["Browser"]
        Puro["Pure logic<br/>clock · routine<br/>recovery · CSV"]
        Local[("Session<br/>draft")]
        UI["Interface<br/>React · TypeScript"]
    end
    subgraph Nuvem["Supabase"]
        Auth["Auth<br/>email · Google"]
        Fn["Database functions<br/>rules + unique key"]
        PG[("Postgres<br/>with RLS")]
    end

    Puro <--> UI
    Local <-- "every 15 s" --> UI
    UI -. "sign in" .-> Auth
    UI <-- "session + key" --> Fn
    Fn <--> PG
```

➡️ **[Architecture in detail](ARCHITECTURE.en.md)**: how an hour reaches the bank step by step,
session recovery, the Routine's state machine, achievements in SQL, security, saving network
traffic and the trade-offs behind each choice.

## Quality

| Layer | Tests | How it's verified |
|---|:---:|---|
| Pure logic | 132 | clock, Routine, recovery, CSV, dates, languages and notifications, with no screen and no network |
| **Database** | 115 | the migrations run on a **real Postgres (PGlite/WASM)**, and the tests try to break the rules: using an admin feature, touching someone else's photo, importing the same row twice |
| **Real browser** | 58 | a browser driven by code uses the app like a person: practices, reloads midway, loses the connection, switches languages, tries to sign up with no seats left |

Every real problem became a test. The CSV that Excel saves in Brazil isn't UTF-8 and mangled the
accents. Returning to the tab reloaded the whole app. And every new function on Supabase is born
open to visitors who aren't signed in: today a test checks them one by one.

## Tech

**TypeScript** · React 19 · Vite · Tailwind CSS · Recharts · **PostgreSQL** (PL/pgSQL, RLS) ·
**Supabase** (Auth, Storage, Edge Functions) · Web Push · Web Audio · Vercel ·
node:test · PGlite · Puppeteer

## Status

<p align="center">
  <a href="https://www.axisforge.com.br"><img src="imagens/en/entrada.png" width="100%" alt="Landing screen: 10,000 hours make an expert, 60,000 make a takumi"></a>
</p>

Live in **closed beta** since December 2026, with limited seats:
**[www.axisforge.com.br](https://www.axisforge.com.br)**.

It was born in February as SkillForge, a personal dashboard with a cyberpunk look, and was
redesigned in late October, now as Horu. Notification reminders are implemented and tested, but
sending hasn't been switched on yet. After that come the integrations, to bring in hours from
other apps.

## Access to the code

The source code lives in a **private repository**. If you're a recruiter or evaluating
my work, I can grant read access:

1. email me with the subject **"Horu access"**;
2. mention the company or hiring process and your **GitHub username**.

Happy to walk through the code in an interview as well.

## Contact

**Ares** · [LinkedIn](https://www.linkedin.com/in/aresd-dev) · [aresd.dev@gmail.com](mailto:aresd.dev@gmail.com?subject=Horu%20access)

<sub>© 2026 Ares. Images and text on this page: all rights reserved. Horu's source code is not public.
Data in the screenshots is fictional.</sub>
