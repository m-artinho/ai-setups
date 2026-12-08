# project notes your ai keeps up to date

it reads your meetings and docs. every fact says when it was said and where it came from.

## what goes in, what comes out

said in a [made-up planning meeting](example/transcripts/2026-03-02_planning.md):

> them: can you write the list spec by friday?\
> me: yes, friday. actually no, make it monday the 9th.

what lands in the [kb](example/kb/recipe-app/action-items.md):

> - [ ] write the shopping list spec, due 2026-03-09 (2026-03-02, [planning](example/transcripts/2026-03-02_planning.md))

and when sources don't clearly agree, it asks:

> **offline mode: v1 or v2?**
> - the planning meeting said v1
> - a later message says design has it planned for v2

see the [whole example](example) and its [review queue](example/kb/_system/review-queue.md).

## try it

paste this into your ai:

```
read README.md, rules.md and AGENTS.md in the kb-for-pms folder of the github repo m-artinho/ai-setups. if you can't open them, say so instead of guessing.
don't build anything yet. tell me what it does, ask how i work today, then suggest a setup for me.
```

you need an ai that can open web pages, and read and write files on your computer.

## the folders

| folder | what's in it |
| --- | --- |
| `transcripts/` | your meetings, read only |
| `notes/` | your own notes, only tagged lines are used |
| `inbox/` | pasted threads and docs, moved to the project's `sources/` after |
| `ai-outputs/` | drafts and takes, kept out of the kb |
| `kb/_system/` | projects and tags, what was processed, review queue |
| `kb/<project>/` | brief, decisions, open questions, action items, changelog, sources |

it's all plain markdown. open it in [obsidian](https://obsidian.md), or any tool that links notes, to click from a line to its source.

## more

- [rules.md](rules.md): the rules, mostly with the reason why
- [template](template): empty folders and files to start from
- [AGENTS.md](AGENTS.md): notes for the ai that helps you set it up

## before you start

- check your company and client rules on ai tools, and get consent before recording meetings
- keep your real notes private
- every line is still an ai's reading of a source. it can misread, so check what matters
