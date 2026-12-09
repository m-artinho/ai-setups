# project notes your ai keeps up to date

"what did we decide on this, and when?" "what did i promise?" a month later you can't answer from memory, and an ai summary won't tell you if you can believe it.

this is a small setup: a few plain files per project, filled in by your ai from your meetings. every line says when it was said and which file it came from, so you can check it.

## what it looks like

said in a [made-up planning meeting](example/sources/2026-03-02_planning.md):

> them: can you write the list spec by friday?\
> me: yes, friday. actually no, make it monday the 9th.

what lands in [brief.md](example/notes/brief.md):

> - i write the shopping list spec, due 2026-03-09 (2026-03-02, 2026-03-02_planning.md)

and when two sources don't clearly agree, it doesn't pick one. it writes it in [review.md](example/notes/review.md) and asks you:

> **offline mode: v1 or v2?**
> - the planning meeting said v1
> - a later message says design has it planned for v2

the example is a [real run](example), mistakes included. there's also a [messier one](example-messy).

## who it's for

- for: pms in a few meetings a week who are allowed to use ai on their meeting notes
- not for: anyone whose company doesn't allow it, anyone who wants it fully automatic (it takes about 10 minutes a week from you), or anyone who needs a legal record

## what you need

- an ai app that can **read and write files in a folder on your computer**, like claude code, codex or cursor. i tested it with claude (sonnet 5.5) running as a file-editing assistant, one run per step. not with codex, cursor or a chat-only app
- a chat-only app (the website) can't touch your folders. you could paste the files in and copy the results back yourself. that's slower, and i haven't tested it
- your meetings as text, one file per meeting. zoom, meet and teams can save a transcript if the host turns it on. get consent before recording. no transcript? write 5 lines of notes right after the meeting
- the files are plain markdown. [obsidian](https://obsidian.md) works well for browsing them, or any tool that links notes, so you can click from a line to its source

## set it up

about 50 minutes. that's my estimate, nobody has timed it.

1. **~10 min:** paste the prompt below into your ai. it explains the idea, asks how you work, then offers to create one project folder with 4 files. say yes
2. **~15 min:** put 2 recent meetings into the `sources` folder as text files, named like `2026-03-02_planning.md`. that folder is only for meetings
3. **~10 min:** paste the first-run prompt from [run.md](run.md). it reads one meeting and shows you the changes before saving
4. **~10 min:** check 5 lines. open the source each line names and see if it really says that
5. **~5 min:** answer what's in `review.md`, then tell the ai to apply your answers

paste this into your ai:

```
read README.md, rules.md, run.md and AGENTS.md in the kb-for-pms folder of the github repo m-artinho/ai-setups. if you can't open them, say so instead of guessing.
don't build anything yet. tell me what it does, ask how i work today, then suggest a setup for me.
```

## every week

10 minutes, prompt in [run.md](run.md):

- check 3 lines against their sources
- clear `review.md`
- reread `brief.md`. does it match what you remember?
- delete backup folders older than a month

## where it breaks

the first group happened in my first test round (see [example](example) and [example-messy](example-messy) for the second round). most of it didn't happen again in round two, but that was one run per step, so don't count on it. the second group is what to expect.

seen:

- it called "we move the launch to may" a target, not a decision, and asked me instead of writing it down
- after i answered a question, the line pointed to my answer instead of the original source
- it overwrote an old decision, so the old wording only survived in the log
- `review.md` filled up with small questions, and the ones that mattered got buried
- it read the folder's own readme as if it were a meeting
- it took a misheard word ("sandwich api") as fact and repeated it
- the weekly check of 3 lines found none of the big ones in round one, and two small ones in round two

expect:

- exact dates written from "the 20th" by guessing the month. check dates
- after you answer a question, the question text can stay out of date
- a spoken correction ("actually, monday") can slip past. the rules say to reread the source before writing a task. that helps, and it isn't proven
- decisions made in a hallway or a chat never reach a transcript, so never reach the notes
- a bad transcript gives bad notes. names and numbers get repeated wrong
- `review.md` grows. keep up with it, or it stops being useful

a link shows where the ai looked, not that it read it right. that's why the weekly check exists, and why you open at least one source yourself.

## when you outgrow it

[level 2](level-2) has what a longer-running setup adds: tags for several projects, an inbox, a script, backups. add it after the simple version works for a few weeks, not before.

## more

- [run.md](run.md): the prompts you paste after a meeting and for the weekly check
- [rules.md](rules.md): 10 rules, each with its reason
- [template](template): the empty folder to start from
- [AGENTS.md](AGENTS.md): notes for the ai that helps you set it up

## before you start

- check your company's rules on ai tools, and get consent before recording meetings
- keep your real notes private
- every line is still an ai's reading of a source. check what matters
