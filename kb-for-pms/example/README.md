# example: a recipe app, from a real run

everything here is made up. the files in [notes](notes) are what an ai wrote from the three files in [sources](sources), using the prompts in [run.md](../run.md). i didn't tidy them.

## how it was made

- the ai: claude (sonnet 5.5), run as a file-editing assistant. not claude code, codex or cursor
- a person played the user and said "ok, save it" after each first run
- steps: setup, first run on one meeting, every run for the other two, answering `review.md` with "v2, design is right", apply answers, weekly check
- one run per step, one model. it may go differently for you

## what to look at

- [brief.md](notes/brief.md): the launch moved to may, with the reason. the offline line shows where it came from and "confirmed by you"
- [decisions.md](notes/decisions.md): old decisions stay, crossed out, and the new line says what it replaces
- [review.md](notes/review.md): one question, about offline mode, because two sources disagreed
- [log.md](notes/log.md): what was read, and when

## what it got wrong

- `review.md` still says "i left the v1 line as it is" after the answer was applied. the weekly check caught that
- "aim to launch in april" was written as a decision, then crossed out when the launch moved
- the weekly check also noted that "confirmed by you" isn't in any source file. that's by design, and worth knowing

an earlier round, before the rules had these fixes, went worse: the launch move was never written as a decision, and the offline line pointed to my answer instead of the original message. the [readme](../README.md) lists those.
