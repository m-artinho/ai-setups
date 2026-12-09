# example: one messy meeting, two projects

everything here is made up. [one long weekly meeting](sources/2026-04-14_weekly.md) covers two projects, a misheard word, a "maybe" said like a decision, a correction 40 minutes in, an unclear number and some chit-chat.

the same file went through the setup twice, into two separate folders: [recipe-app](recipe-app) and [meal-kit](meal-kit). the ai got the first-run prompt from [run.md](../run.md), plus one line saying which project the folder is about. i didn't answer `review.md` in either one. same method and same caveats as the [other example](../example): claude (sonnet 5.5), one run per step, nothing tidied.

## what it did well

- kept only its own project in each folder, and skipped the chit-chat
- used 15 users, not 50, after the correction
- wrote no number for the budget it couldn't hear, and asked
- kept "move to a new search provider" and "ship to everyone" as open questions, not decisions
- tied sharing the api to legal being cleared
- flagged the misheard "sandwich api" in `review.md` as an unusual word

## what to watch

- it still copied "sandwich api" into three lines "as heard". that's what the rules say, and it means the note repeats a possible mistake until you answer
- it turned "the 20th" into 2026-04-20 by guessing the month from the meeting date. check dates
- the meal kit demo date is both an open question and a review item
- "separate from the other project" is vague, and the weekly check called it a partial match
