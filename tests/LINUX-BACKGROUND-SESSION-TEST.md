# Linux test brief: background sessions and orphan adoption

For the ClaudeCM instance on a Linux box, written 2026-11-27 by the instance
that made the changes on Windows. The operator will ask you to test
everything here. Work through it in order, report what you ran and what it
showed, and leave nothing behind.

## What changed and why

Claude Code 2.1.33x added background sessions. Sending a running session to
the background (a slash command, or `claude --bg`) makes Claude's daemon fork
the conversation into a NEW session id, outside ClaudeCM, and keep a worker
process that owns it. While that worker runs, `claude --resume <id>` fails;
`claude --help` says `claude --resume` "works once it is stopped".

On the Windows desktop this left a project's five days of work in an
unregistered fork. Resuming it from the orphan picker failed, and ClaudeCM
blamed the wrong cause. Three commits fix this:

| Commit | What |
|---|---|
| 59bbf80 | PowerShell: before a resume, detect a live background owner, say so, offer `claude stop`, then resume. Orphan picker labels it. |
| ecd6fb2 | Both modules: picking an orphan in the picker now repoints the project's own row to it and archives the replaced conversation, instead of adding a second row with a name prompt. |
| b3c4789 | bash: the same background-owner check (`__cm_get_background_owner`), in `__cm_invoke_resume_with_fork_detection` and the orphan picker. |

Spec: `claudecm-project-spec.md` sections 11.6.1 step 2a and 11.9 step 3.

How the check works: every live Claude Code session writes
`~/.claude/sessions/<pid>.json`. A background one has `"kind":"bg"`, plus
`sessionId` and `jobId`. The bash helper parses those with node and treats
the owner as running if `kill -0 <pid>` succeeds or `/proc/<pid>` exists.

**The one assumption nobody has checked on Linux:** that Claude Code on
Linux writes that manifest with those field names for a background session.
It was observed on Windows only. Step 3 below checks it; everything else
has passed already.

## What has already passed

- bash suite `tests/run-tests.sh`: 50/50 under Git Bash on Windows, and 50/50
  on this Linux box with real `flock`, run from a throwaway copy in /tmp.
- PowerShell suite: 83/83.

## Steps

1. **Get the code.** `git pull` in the claudecm-stack working tree. Confirm
   `git log --oneline -5` includes b3c4789, ecd6fb2 and 59bbf80. Deploy the
   bash module the way this box normally does (`./deploy.sh`), and confirm
   the deployed copy matches the repo by sha256.

2. **Run the suite.** `bash tests/run-tests.sh`. Expect 50 pass, 0 fail, 0
   error, 0 hollow, 0 stale, 0 inconclusive. Any other result: stop and
   report it with the failure detail.

3. **A real background session (the untested part).** Check
   `claude --version` and that `claude --help` lists `--bg`, `agents`,
   `stop` and `rm`. If it does not, report the version and skip to step 5.
   - Make a throwaway folder, for example `~/bgtest-<yyyymmdd>`, and start a
     background session in it: `cd` there, `claude --bg "reply with OK and
     stop"`. It prints an id. This spends a few cents.
   - `claude agents --json` must list it. Find its manifest in
     `~/.claude/sessions/`. **Record the manifest's keys verbatim** (not
     values that are secrets). Confirm `kind` is `bg` and that `sessionId`,
     `pid` and `jobId` exist.
   - Source the deployed module in a subshell and call
     `__cm_get_background_owner <full session id>`. Expect exit 0 and
     `__cm_bg_pid` equal to the manifest's pid.
   - Add a throwaway row for it to sessions.txt through ClaudeCM (or by hand,
     under the lock, newest first): `<session id>|<throwaway folder>|BG Test|`.
     Launch ClaudeCM, pick BG Test. Expect: `This conversation is running as
     a Claude Code background session (process <pid>).` and the stop prompt.
     Answer **n** first: nothing must launch and the worker must still run.
     Pick it again and answer **Y**: `claude stop` runs, the worker exits,
     and the conversation opens. Type `/exit`.

4. **Orphan adoption, for real.** In the same throwaway folder, start two
   ordinary sessions one after the other (`claude "say A"`, `/exit`, then
   `claude "say B"`, `/exit`) so its project folder holds two transcripts.
   Make the BG Test row point at the older one, so the newer is an orphan.
   Launch ClaudeCM, pick BG Test, and in the orphan picker choose the
   orphan's number. After it opens and you `/exit`, expect:
   - no "Describe this session" prompt;
   - still exactly one BG Test row, now with the orphan's id;
   - the replaced conversation under `[archived]` as `BG Test (replaced
     <date>)`;
   - the line `BG Test now opens the conversation you picked; the one it
     replaced is under archived.`

5. **Clean up everything.** `claude stop` and `claude rm` any background
   session you started; delete the throwaway folder and its
   `~/.claude/projects/<key>` folder; remove the BG Test rows (live and
   archived) from sessions.txt under the lock; confirm `claude agents
   --json` no longer lists them.

## Report back

First line, exactly one of:

    NOT GOOD TO GO. <the one thing that blocks>
    GOOD TO GO, TESTED. <what was run>
    GOOD TO GO, UNTESTED. <what was not tested, and why>

Then: the commit you tested, the suite totals, the manifest keys from step 3,
what each prompt printed in steps 3 and 4, and confirmation of step 5.
Do not push, and do not change anything outside the throwaway folder and the
BG Test rows. If something fails, report it; do not fix it in place.
