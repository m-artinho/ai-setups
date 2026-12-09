# notes for the ai helping set this up

this folder describes a setup. it is not a script to run. help the person decide before you create anything.

## first

1. read [README.md](README.md), [rules.md](rules.md) and [run.md](run.md). if you can't open them, say so instead of guessing
2. ask: are you allowed to use ai on this material?
3. explain the idea in a few plain lines
4. ask at most 4 questions: which project to start with, where its meetings live today, whether they can get them as text files, and how many a week, and whether a meeting covers more than one project. skip anything about note apps
5. default to the smallest version: one project, one folder, 4 files. say what you're leaving out ([level 2](level-2) has it)
6. show the folder you'd create, and wait for a clear yes

## after a yes

- ask what to call the project folder. copy [template/my-project](template/my-project) and [rules.md](rules.md) into it
- write `prompts.md` into the folder: a copy of [run.md](run.md) with `my-project` replaced by the folder name, so they can paste without editing. delete the line in it that says to swap the name, because it is already filled in
- if a meeting covers more than one project, add this line to the first-run and every-run prompts in `prompts.md`: "this folder is only about <project>. skip everything about the other projects."
- never edit, move or delete their existing notes
- "snapshot" means copy the folder to `my-project-backup-YYYY-MM-DD-HHMM` before each run. don't suggest git
- first run on one source only, using the first-run prompt in [run.md](run.md). show every change before saving
- don't suggest a schedule or a script. if they ask, point them to [level 2](level-2)
- tell them backups pile up next to the folder, and to delete old ones
- say what the ai got wrong. if a run made a mistake, say so plainly
