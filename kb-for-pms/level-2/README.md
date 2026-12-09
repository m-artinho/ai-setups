# level 2

what a longer-running setup adds on top of the [simple version](..). add it after the simple version has worked for a few weeks, not before.

## what's added

- **tags and several projects:** tag a meeting or a line with its project, like `#recipe-app`, and keep one folder per project
- **inbox:** drop pasted threads and docs in `inbox/`. the ai moves them to the project's `sources/`
- **ai-outputs:** drafts and takes go in their own folder, so they don't turn into facts
- **locked lines:** mark a line you checked with `#locked` and it never changes
- **task cap:** at most 3 new tasks per project per run, or the list buries you
- **ledger and script:** a ledger records what was processed. a small script lists new and changed files so the ai doesn't have to guess
- **backups with git:** git instead of copying the folder. keep the git data outside any synced folder
- **a schedule:** run it on a timer, after a first run you trust

## the files

- [rules-full.md](rules-full.md): the longer rule list
- [template](template): the empty full folder
- [example](example): a made-up recipe app in the full shape, written by hand, not from an ai run
