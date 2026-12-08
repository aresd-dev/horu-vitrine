# Horu architecture

<sub><a href="README.en.md">← back</a> · <a href="ARQUITETURA.md">Português</a></sub>

How Horu is built inside: the pieces, the path an hour takes to reach the balance, what happens
when something goes wrong along the way, and the choices (and trade-offs) behind each decision.

---

## 1. The pieces, and one rule

```mermaid
flowchart LR
    subgraph Nav["Browser (mobile or desktop)"]
        Puro["Pure logic<br/>clock · routine<br/>recovery · CSV"]
        Local[("Draft<br/>on this device")]
        UI["Interface<br/>React · TypeScript"]
    end
    subgraph Nuvem["Supabase"]
        Auth["Auth<br/>email · Google"]
        Fn["Database functions<br/>rules · unique key"]
        Fotos[("Storage<br/>profile photos")]
        Aviso["Scheduled function<br/>reminders"]
        PG[("Postgres<br/>with RLS")]
    end

    Puro <-- "1 · computes" --> UI
    Local <-- "2 · every 15 s" --> UI
    UI -. "sign in" .-> Auth
    UI <-- "3 · session + key" --> Fn
    UI -. "photo" .-> Fotos
    UI -. "notification" .- Aviso
    Fn <-- "4 · writes" --> PG
```

**The project's rule:** no hour gets lost and no hour counts twice. Almost everything on this
page exists to keep that promise when the network drops, the tab closes or two devices try to
save the same session.

| Piece | Responsibility |
|---|---|
| **Interface (React)** | screens, clock, sounds, themes and languages: shows, asks and sends |
| **Pure logic (TypeScript)** | clock, Routine, recovery and CSV parsing, in functions with no screen, no network and no global clock |
| **Database (Postgres)** | business rules in functions, row-by-row permissions, achievements and statistics |
| **Supabase** | accounts, photos and the reminder function |
| **Vercel** | hosts the site; there's no server of my own |

---

## 2. The data

```mermaid
erDiagram
    PERSON ||--o{ SKILL : "creates"
    SKILL ||--o{ SESSION : "receives time"
    PERSON ||--o{ ACHIEVEMENT : "unlocks"
    PERSON ||--o{ ROUTINE : "builds"
    ROUTINE ||--|{ BLOCK : "in order"
    SKILL ||--o{ BLOCK : "is practiced in"
    PERSON ||--o| OPEN_SESSION : "at most one"
    SKILL {
        text name
        list sub_skills
        list attributes
        number balance_in_minutes
    }
    SESSION {
        key unique_key
        number duration
        type origin
        number balance_before
        number balance_after
    }
    BLOCK {
        number duration
        type at_zero
        number rest
    }
```

- **The balance is a bank statement.** A skill's total is kept ready, so the screen opens fast,
  and each timed session stores the balance before and after. That's what the receipt shows.
- **The origin is never lost.** Pomodoro, free, routine, manual or imported: the history says
  where each minute came from, and practice achievements only count what was timed.

---

## 3. The clock

Browsers save battery by throttling timers in hidden tabs. A clock that adds "one more" every
second falls behind as soon as someone switches tabs, which is precisely how a Pomodoro is
normally used.

Horu's clock counts nothing: it stores **when it started** and, at every glance, computes the
difference. The function that does this is pure, receives the time from outside, and settles
at once everything that happened since the last glance:

```ts
// State never depends on how many "ticks" happened, only on how much time went by.
function tick(state, now) {
  while (state.phase === 'running') {
    const block = state.blocks[state.index];
    const left = block.duration - (now - state.start);
    if (left > 0) return state;           // still counting
    const zeroedAt = now + left;          // the exact instant, even if it's already past
    state = next(state, zeroedAt);        // pauses, moves on or rests from there
  }
  return state;
}
```

<sub>Simplified excerpt to illustrate the idea.</sub>

If three blocks hit zero with the tab hidden, coming back finds all three done, each at the
instant it actually ended. And since time comes in as a parameter, the tests go through hours
of practice in milliseconds.

---

## 4. An hour reaches the bank

```mermaid
sequenceDiagram
    participant A as App
    participant R as Local draft
    participant B as Database
    A->>A: started: notes the time and creates the session key
    loop every 15 s
        A->>R: stores the counted time and the key
    end
    A->>B: record (key, skill, time)
    B->>B: locks the skill's row
    alt new key
        B->>B: adds to the balance and writes the session
        B->>B: trigger recalculates achievements
    else key already used
        B->>B: adds nothing
    end
    B-->>A: receipt (balance before and after)
    Note over A,B: no answer, the app resends with the same key
    A->>R: deletes the draft
```

- **The key is born with the session**, not with the click on save. So every path (saving,
  resending, recovering later, recovering from another device) reaches the database with the
  same identity, and the second time returns the first one's receipt.
- **The skill's row stays locked during the math.** Two devices saving at once wait in line
  instead of one erasing the other's sum.
- **If another device already recorded the session, the app says so.** Otherwise the time would
  seem to have vanished, when it was already in the balance.
- **A refusal and an outage are different things.** A broken rule isn't worth retrying: the app
  explains it. A network failure is: the app keeps the data and tries again.

---

## 5. When a session is interrupted

The battery died, the browser crashed, the tab was closed by accident.

```mermaid
flowchart TD
    A["The app opened"] --> B{"Is there a draft<br/>on this device?"}
    B -- "yes" --> S["Split the time"]
    B -- "no" --> D{"Is there an open session<br/>on another device?"}
    S -- "with the tab closed" --> G["Manual entry only,<br/>with limits"]
    S -- "counted by the clock" --> E["Recorded with one tap<br/>(can only be reduced)"]
    D -- "yes, stalled for 5 min" --> E
    D -- "yes, with a recent signal" --> Y["Leave it alone:<br/>it's still alive"]
    D -- "no" --> Z["Carry on"]
```

The step that matters is **splitting the time**. What the clock **counted** is reliable and
goes in with one tap, at most adjusted down. The time with the **tab closed** nobody saw: the
person may have kept studying or gone to lunch. That only gets in through manual entry, which
has rules of its own.

The five minutes before a session counts as stalled are also on purpose. With the screen off the
phone suspends the app, and a short limit would make a live session look abandoned, ready to be
"recovered" by another device.

---

## 6. Routine: a state machine

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Running: start
    Running --> Paused: pause
    Paused --> Running: resume
    Running --> Resting: hit zero, rests
    Resting --> Running: rest is over
    Running --> Waiting: hit zero, pauses
    Waiting --> Running: begin
    Resting --> Waiting: the page reloaded
    Running --> Done: last block
```

A Routine is a sequence of up to 30 blocks, each with a skill, a duration and what to do at zero.
There are five phases and no "on/off" combinations scattered across the screen: every change goes
through pure functions that take one state and return another. A block set to "move on" never
leaves *Running*: it hits zero and is already on the next one.

- **Each block is saved on its own, with its own key.** If the network drops on the third, the
  first two are already in the balance and the third is resent without duplicating.
- **Skipping credits only what was done.** So does ending midway, which asks for confirmation.
- **Rest doesn't become practice.** If the page reloads during one, the Routine waits for the
  person to come back instead of counting the time away.

---

## 7. Achievements and progress: the database does the math

There are 19 achievements, and some ask hard questions: three days a week, four weeks in a row, in
the same skill; coming back after a week away; a whole year without skipping a month. They all
come from **a single query**, using window functions. "Seven days in a row", for instance, needs
no loop and no counter:

```sql
-- If the 6th row back is exactly 6 days earlier, none is missing.
select day
from (select day, lag(day, 6) over (order by day) as earlier
      from practiced_days) d
where day - earlier = 6;
```

<sub>Simplified excerpt to illustrate the idea.</sub>

- **Retroactive.** Since everything is computed from the sessions, an achievement created today
  counts practice from months ago, with the right date.
- **Announced only once.** Marking as announced and returning the announcement are the same
  operation. With the app open on two devices, only one celebrates.
- **Progress in two small answers.** The streak and the year map are computed in the database, in
  the user's time zone. Before, the app downloaded the whole history to do that math on screen.

---

## 8. Importing a spreadsheet

| The file has | What Horu does |
|---|---|
| `;`, `,` or tabs | finds the separator from the first row |
| Excel accents (Windows-1252) | recognizes and converts them |
| `90`, `1:30`, `1h30`, `45 min` | reads them all as minutes |
| `0,5` | refuses: half an hour or half a minute? |
| `31/11/2026` | refuses: that date doesn't exist |
| a skill that isn't in the account | refuses the row and says which |
| a row that's already in | recognizes it and doesn't duplicate |

One bad row doesn't bring the others down: the preview shows what goes in and the reason for each
refusal, before writing. The database checks everything again and answers row by row. Large files
go in batches; if the connection drops midway, what got in stays, and importing again is enough.

---

## 9. Security

- **Everyone sees what's theirs.** RLS policies filter inside Postgres itself: a wrong query on
  the screen won't show another person's data.
- **Permissions granted one by one.** Operations are functions with explicitly granted access.
  Without signing in, the only one allowed is the one that tells how many beta seats are left.
- **Admin isn't a profile field.** It lives apart, out of the browser's reach, so nobody gets
  promoted by editing their own account.
- **The beta limit belongs to the server.** Seats are checked when the account is born, including
  through Google. The number on screen is informative only.
- **The photo is shrunk before upload.** The browser crops it to 256 px, and each person only
  writes to their own folder.

---

## 10. Network and performance

Every call to the database uses traffic, so the app talks little. These are the rhythms:

| What | When | Why |
|---|---|---|
| session draft | every 15 s, on the device only | loses 15 s at most if the browser crashes, with no network cost |
| live session signal | every 60 s | leaves slack before the session counts as stalled |
| presence | every 5 min | opening the app and coming back right after is a single visit |
| hidden screen | never | what isn't in view doesn't fetch data |

The initial bundle dropped from **805 to 484 kB** when Progress, Profile and Routine started
loading on demand. If one of those pieces doesn't arrive (no network, or an old tab after a new
version), only that part shows "Reload": an ongoing practice session carries on.

---

## 11. Two languages

Each translation's key is the Portuguese sentence itself. The code reads in Portuguese, and a
missing translation shows up in Portuguese, never as a broken code on screen. A test reads the
source code, gathers every sentence and fails if any has no English. Even the messages that come
from the database go through translation.

---

## 12. Design: the ring

<p align="center">
  <img src="imagens/en/temas.png" width="640" alt="The Today screen split diagonally: half light theme, half dark">
</p>

The ring is the logo, the daily goal, the clock and each skill's level. It closes slowly and
doesn't break when someone misses a day, and the copy agrees: *"Missing a day is not failing. The
ring waits."*

| Element | Choice |
|---|---|
| Color | indigo `#2a3aa8` on an almost white gray; at night, lavender `#8e9bff` on deep blue |
| Type | Zen Maru Gothic for the interface, DM Mono for numbers, so the clock doesn't wobble |
| Volume | rounded cards with a darker bottom edge, like buttons you feel like pressing |
| Sound | bells and melodies synthesized on the fly by the browser, with no audio files |

---

## 13. How quality is verified

| Level | Tests | What it covers |
|---|:---:|---|
| Pure logic | 132 | clock, Routine, recovery, CSV, dates, languages, notifications |
| Database | 115 | the migrations on a real Postgres (PGlite, in WebAssembly), with attempts to break each rule |
| Real browser | 58 | the whole app in a browser driven by code, with a simulated server: network loss, reloading midway, another device, language, signing up with no seats |

The problems that taught the most didn't show up in function tests:

| Symptom | Cause | What changed |
|---|---|---|
| new database functions were born open to visitors | it's hosted Supabase's default, and the test Postgres was stricter than the real one | the test database mimics production, and a test checks function by function |
| mangled accents on import | Excel saves CSV in Windows-1252, and the tests used ready-made text instead of the file's bytes | the file is read as bytes, and so is the test's |
| returning to the tab reloaded everything | the sign-in library announces "signed in" again every time the tab gains focus | only an actual account change reloads |
| reminders impossible on iPhone | iOS only delivers notifications with the app on the Home Screen | the Settings screen detects it and explains how to install |

---

## 14. Conscious trade-offs

| Choice | Gain | Price |
|---|---|---|
| No server of my own: rules in SQL | nothing to keep running, and the rule lives next to the data | SQL is harder to test, which is why the suite runs on a real Postgres |
| Balance in the cloud, not on the device | the same hour bank on phone and computer | without internet the clock counts, but recording waits for the network |
| Time with the tab closed doesn't go straight in | the balance stays trustworthy | anyone who forgot to open the app has to enter it by hand |
| Portuguese as the translation key | the code reads in the language I think in | changing a sentence means updating the translation (the test insists) |
| Routine for admins only | a big feature tested in real use before opening up | beta users don't see it yet |
| Migrations applied by hand | each step checked before touching real data | takes discipline with the order |

---

<sub>© 2026 Ares. Text and images on this page: all rights reserved.
Horu's source code is not public.</sub>
