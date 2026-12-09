# the prompts

paste these into your ai, in the folder that holds your project. swap `my-project` for your folder's name.

## first run

shows you the changes before it saves anything.

```
read my-project/rules.md.
first, copy my-project to my-project-backup-YYYY-MM-DD-HHMM, with today's date and the time.
then read the oldest meeting file in my-project/sources/ that isn't in log.md yet (ignore any file that isn't a meeting or a pasted message), and update brief.md, decisions.md and review.md following the rules.
don't save yet. show me every line you'd add or change, what you'd put in review.md, and anything you skipped or weren't sure about. wait for my ok. after i say ok, save the changes and add the file to log.md.
```

## every run after that

```
read my-project/rules.md.
first, copy my-project to my-project-backup-YYYY-MM-DD-HHMM, with today's date and the time.
then read every meeting file in my-project/sources/ that isn't in log.md yet (ignore any file that isn't a meeting or a pasted message), and update brief.md, decisions.md and review.md following the rules.
add each file you read to log.md, with today's date.
then tell me: what changed, what needs my answer in review.md, and what you skipped or weren't sure about.
if you're unsure about something, put it in review.md. don't guess.
```

## when you've answered review.md

```
read my-project/review.md. apply my answers to brief.md and decisions.md, following my-project/rules.md. mark each item resolved. tell me what changed.
```

## weekly check

```
1. pick 3 lines from the most recently read meeting (the last row in log.md), plus 1 line at random, from brief.md and decisions.md. for each one, open the source file it names and quote the part that backs it up. say if it matches, partly matches, or doesn't.
2. then pick one file in my-project/sources/ at random and list every decision, promise and date in it that is not in brief.md or decisions.md. ignore anything about a different project and chit-chat. if the folder covers one project of several, say that you ignored the others.
3. then list what's open in review.md.
```

the ai checking itself is a weak check. open at least one source yourself. in my first test round it found nothing. in the second it found two small things. it's a helper, not a guarantee.
