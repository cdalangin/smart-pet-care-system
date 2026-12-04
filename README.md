# PawPal+ 🐾

This project came from the PawPal+ Starter, which is a Streamlit app that helps a pet owner plan care tasks for their pet. The original app lets users input their pets and the tasks they need for each pet, then the app will generate a schedule ordered by the time the user inputted and priorities.

## Summary

PawPal+ is a pet-care planning assistant for pet owners on the go. They can often forget things, double-book themselves, and rarely know what *else* their pet could use. PawPal+ helps with all three:

- **Plans the day.** The owner enters pets, tasks (duration, priority, optional start time) and the minutes they have available. PawPal+ picks tasks by priority, organizes them them by start time, and ensures tasks don't that overlap.
- **Suggests more.** If there is time left over, it proposes extra care tasks for each pet's species and places each one in a free slot. The owner can pick a time to schedule this, and any conflicting times will get blocked.
- **Explains itself.** The schedule builder explains the suggested plan to show what was chosen, what was left out, and why each suggestion was offered.

Suggestions and the explanation can come from **Gemini**, but the app works fully without it by using a built-in rule-based fallback.

## Architecture Overview

Full diagram is in [diagrams/architecture.mmd](diagrams/architecture.mmd).

Original functionality stays the same, which is that user gets to add information about themselves and their pet(s), and tasks they need to fulfill for each pet. 

The UI builds the plan with `Scheduler.generate_plan()`. With the Gemini toggle **off** (default) it calls `suggest_tasks()` and `explain_conversational()`. With the toggle **on** it asks Gemini via `llm_suggester`, then passes Gemini's raw ideas through `Scheduler.build_suggestions()`, which checks them in code before anything is shown. If Gemini fails or times out, the UI shows a warning and falls back to the rule-based path. Accepting a suggestion adds it to the `Pet` and re-plans.

## Setup Instructions

1. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **(Optional) Enable Gemini.** Get an API key from [Google AI Studio](https://aistudio.google.com/), then create a file named `.env` in this folder:
   ```
   GEMINI_API_KEY=your-key-here
   # Optional, defaults to gemini-3.8-flash (falls back to other Gemini models if it is busy):
   # GEMINI_MODEL=gemini-3.8-flash
   ```
   `.env` is git-ignored. Without a key, the Gemini toggle is disabled and the app uses the built-in rules.
4. **Run the app**
   ```bash
   streamlit run app.py
   ```
5. **Use it:** add an owner and a pet, add tasks, click **Generate schedule**. Turn on **Use Gemini for suggestions** if you configured a key.
6. **Run the tests**
   ```bash
   python -m pytest
   ```
7. **Command-line demo (no UI):** `python main.py`

## Sample Interactions

These outputs show the rule-based path that Gemini falls back to. The Gemini path is verified against the live API (see example 5).

### 1. Overlapping tasks: the lower-priority one is skipped

**Input:** Jordan has 90 minutes. Biscuit the dog has *Morning walk* (30 min, high, 08:00), *Flea treatment* (5 min, medium, 08:15) and *Brush teeth* (5 min, low, 09:00).

**Output:**
```
08:00 Morning walk (30 min, high)
09:00 Brush teeth (5 min, low)

Scheduled 35 of 90 minutes (55 left).
  + Morning walk for Biscuit at 08:00: high priority, fits in 30 min.
  + Brush teeth for Biscuit at 09:00: low priority, fits in 5 min.
  - Flea treatment for Biscuit skipped: needs 5 min (medium priority) but its
    time slot at 08:15 overlaps a higher-priority task.
```

### 2. Suggestions for the leftover 55 minutes, with reasons

**Output (first three suggestions, reasons abridged):**
```
07:00 Fresh water check (5 min)       Biscuit has no pending task for it, it fits in the 55 unused minutes, 07:00 is a free slot
07:05 Feeding (10 min)                same reasoning, 50 unused minutes, 07:05 free
07:15 Cuddle or bonding time (15 min) same reasoning, 40 unused minutes, 07:15 free
```
Each appears as a card with an editable start time, an **Accept** button and a **Decline** button.

**"Why this plan?" text (template fallback, 4 sentences):**
> You have 90 minutes today, and I scheduled 2 tasks using 35 of them, choosing the highest-priority tasks first and then ordering them by time. I had to leave out Flea treatment for Biscuit because it either overlapped a more important task or didn't fit in your time. Since you still have 55 minutes free, I'm suggesting Fresh water check for Biscuit and 2 more. For example, fresh water check is a routine care task for any pet that Biscuit has no pending task for, it fits in the 55 unused minutes, and 07:00 is a free slot that overlaps nothing else.

### 3. Editing a suggestion's start time

**Input:** the owner moves the first suggestion from 07:00 to 08:10.

**Output:**
```
08:10 -> BLOCKED: overlaps Morning walk (08:00)     (Accept is disabled, red message shown)
07:00 -> accepted
```

### 4. Gemini unavailable

If the key is missing, or every Gemini model in the fallback chain times out or returns a busy error, the app shows
`⚠️ Gemini unavailable, showing built-in suggestions instead. (<reason>)` with a **Retry Gemini** button, and Examples 2 and 3 above still work.

### 5. Live Gemini output

The Gemini integration works against the real API. With a key set, the suggestion cards show "✨ Gemini" and a model-written reason, and the explanation shows "✨ Written by Gemini". A live run for a cat named Luna (60 free minutes) returned ideas such as *Feather Wand Play* (15 min, 09:00) and *Window Perch Observation* (30 min, 10:00), and every one passed `Scheduler.build_suggestions`. If a model is busy (503) or slow (504), the app tries the next model in the fallback chain before giving up.

## Design Decisions

- **Greedy scheduling, not an optimizer.** Tasks are taken in priority order to fit as much as it can, though it's not guaranteed to pack the day perfectly.
- **Overlaps are prevented, not just warned about.** `generate_plan` skips a task whose time window overlaps a higher-priority one already chosen. The trade-off is that a lower-priority task can silently drop out, so the skip is shown in the plan and the explanation. `detect_conflicts` stays as a lightweight check.
- **Every AI feature has a non-AI fallback.** Both suggestions and the explanation fall back to rule-based versions. The cost is two code paths to maintain.
- **Gemini is off by default and time-boxed.** A call has a 30-second total budget, with each request capped at 10 seconds and busy or slow models skipped in favour of fallback models, so a slow API can't freeze the page. The trade-off is that a slow but working response may be abandoned.
- **Suggested tasks are always low priority and one-time.** Taken from `pet_tasks.py`, so they never push out the owner's own tasks. Suggestions only appear between 07:00 and 21:00 (a constant in `pawpal_system.py`).
- **Start times are plain `HH:MM` text.** Easy to sort and compare, but there are no dates or multi-day schedules.

## Testing Summary

**What worked:** testing the AI layer with a stubbed client, so tests are fast, free and don't need a key.

**What didn't:**
- Making `generate_plan` overlap-free broke an existing test that expected conflicting tasks to stay in the plan. I rewrote it to test `detect_conflicts` on a hand-built plan.

**What I learned:** stubs prove your code's handling of a failure, not that the real service behaves that way. Anything that calls an external service needs a timeout, a retry limit and a visible fallback from the start.

## Reflection

This project taught me how to integrate AI into a project, and that code around it is just as important as the AI functionality. I still needed to make further updates to validate its output, put limits on time and retries, and made sure a failure is visible and the app still works. Building the rule-based version made sure the app still fulfills smart features in case the API fails. I also learned that a feature that "works" in a happy-path demo can still hang, break old tests, or quietly re-spend API calls, and that bugs like these only surface when you run the real thing.

## Reliability and Evaluation

Run with `python -m pytest`. **44 tests, all passing.**

**What the tests covered**

- **Core scheduling:** marking tasks complete, adding tasks to a pet, rejecting duplicate names and invalid durations or priorities, sorting by time (untimed tasks last), filtering by pet and status, recurring daily and weekly tasks, conflict warnings, and plans that come out in time order.
- **Overlap-free planning:** lower-priority tasks that overlap a higher-priority one are skipped, back-to-back tasks are allowed, and untimed tasks never conflict.
- **Overlap checking:** `find_overlaps` on tasks inside, straddling, adjacent to and swallowing another, plus rejection of malformed times.
- **Suggestions:** they fit the free minutes, don't overlap the plan or each other, skip tasks the pet already has or the owner declined, appear only when there is spare time, and an accepted one is planned without conflict.
- **Pet task list:** each species has 5 common and 3 unique tasks, all low priority.
- **Gemini idea validation:** invalid ideas are dropped, bad or overlapping times are moved to a free slot, and the total never exceeds the free minutes.
- **Failure handling:** a missing API key, temporary errors retried until they succeed, permanent errors not retried, and a long explanation cut to 4 sentences.
- **Explanation fallback:** the template explanation is 3 to 4 sentences, with or without left-out and suggested tasks.

## Reproducible Execution Evidence

| Case | Input | What it demonstrates |
|---|---|---|
| 1 | Jordan, 90 min, dog with an overlapping task | End-to-end run with the rule-based path |
| 2 | Maya, 60 min, cat, 5 messy Gemini ideas | AI feature behavior, and how its output is checked before the owner sees it |
| 3 | Sam, 60 min, Gemini unavailable | Reliability: missing key, busy API, hard errors, fallback |

### Case 1: End-to-end run (rule-based, no AI)

**Input:** Jordan has 90 minutes. Biscuit (dog): *Morning walk* 08:00 (30 min, high), *Flea treatment* 08:15 (5 min, medium), *Brush teeth* 09:00 (5 min, low).

**Output** (suggestion reasons abridged):
```
PLAN:
  08:00 Morning walk for Biscuit (30 min, high)
  09:00 Brush teeth for Biscuit (5 min, low)

SUGGESTIONS (first 3):
  07:00 Fresh water check for Biscuit (5 min, low)
  07:05 Feeding for Biscuit (10 min, low)
  07:15 Cuddle or bonding time for Biscuit (15 min, low)

EXPLANATION:
  You have 90 minutes today, and I scheduled 2 tasks using 35 of them, choosing the highest-priority tasks first and then ordering them by time. I had to leave out Flea treatment for Biscuit because it either overlapped a more important task or didn't fit in your time. Since you still have 55 minutes free, I'm suggesting Fresh water check for Biscuit and 2 more. 
```

**Checks:** all pass.
- The overlapping lower-priority task (Flea treatment) was skipped and the plan has no overlaps.
- Suggestions fit in the 55 free minutes, do not overlap the plan or each other, and each has a reason.
- Editing a suggestion to 08:10 is detected as overlapping *Morning walk*, which is what blocks the **Accept** button in the app.

### Case 2: AI feature behavior (Gemini ideas, validated in code)

**Input:** Maya has 60 minutes. Luna (cat): *Feeding* 07:30 (10 min, high), leaving 50 free minutes. A stubbed Gemini reply (hand-written, in the JSON shape the model returns) proposes five ideas, four of them deliberately bad:

```
RAW GEMINI IDEAS (stub):
  Luna  Wand toy play   15m at 08:00   <- fine
  Rex   Walk            20m at 09:00   <- pet doesn't exist
  Luna  Grooming        15m at 07:35   <- overlaps Feeding at 07:30
  Luna  Feeding         10m at 10:00   <- already pending
  Luna  Long training   90m at 11:00   <- longer than the free minutes
```

**Suggestion cards shown to the owner** (each reason is the model's own text, passed through unchanged):
```
  08:00 Wand toy play for Luna (15 min, low)  [source: gemini]
      why: Daily play burns off energy and keeps an indoor cat healthy and happy.
  07:00 Grooming for Luna (15 min, low)       [source: gemini]   <- moved from 07:35
      why: Brushing cuts down on hairballs and keeps her coat in good shape.
```

**"Why this plan?" explanation.** 

```
Shown to the owner (labelled "Written by Gemini"):
  You have 60 minutes today, and your one planned task, Luna's feeding at 07:30, takes just 10 of them.
  Nothing had to be left out, which leaves you 50 free minutes to use. Since cats do best with regular
  play, I suggested a 15-minute wand toy session for Luna at 08:00, right after her breakfast. I also
  suggested 15 minutes of grooming at 07:00, a calm way to start the morning before she eats, which
  helps with hairballs.
```

**Checks:** all pass.
- The unknown pet, the duplicate of a pending task and the too-long idea were dropped.
- The overlapping idea was moved to a free slot (07:35 became 07:00) instead of being scheduled on top of Feeding.
- All suggestions fall inside the 07:00-21:00 window, and total suggested minutes stay within the free minutes.
- An over-long explanation is cut to 4 sentences.

This is the guardrail: Gemini only *proposes* ideas, and `Scheduler.build_suggestions` decides what gets shown, so a wrong answer from the model can't put an invalid task in the schedule.

### Case 3: Reliability and fallback

**Input:** Sam has 60 minutes. Rex (dog): *Walk* 08:00 (30 min, high). Gemini fails in three different ways:

```
A. No API key        -> LLMUnavailable: No GEMINI_API_KEY found in .env.
B. 503, 503, then OK -> returned 'ok' after 3 calls (retried)
C. 400 (bad request) -> LLMUnavailable after 1 call (not retried)

FALLBACK (what the app shows instead):
  07:00 Fresh water check for Rex (5 min, low)  [source: rules]
  07:05 Feeding for Rex (10 min, low)           [source: rules]
  07:15 Cuddle or bonding time for Rex (15 min, low)  [source: rules]
```

**Checks:** all pass.
- A missing key raises a clear `LLMUnavailable` error instead of crashing.
- Temporary errors (503) are retried until they succeed, and permanent errors (400) are not retried.
- The rule-based suggestions are still valid and overlap-free, so the app keeps working. The app also shows the warning and **Retry Gemini** button.