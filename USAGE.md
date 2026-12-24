# darkroom 2.x command reference

`--server URL` (or `$DARKROOM_URL`) chooses the DarkRoom deployment for `login`; other
commands use the deployment you signed in to.

The address must be `https://`. `http://` is accepted only for `localhost`, `127.0.0.1`
and `[::1]` (development and the local stack). Any other address is refused before
anything is sent, with exit status 2 (usage), because sign-in tokens would travel
unprotected. The address must not contain a user name or password. Every command checks
the address it uses, including the one stored by `login`: a stored sign-in for an
address that is not secure (for example one made by an earlier darkroom against
`http://`) is not used and nothing is sent to it. The command says so and exits 1;
sign in again with `darkroom login --server https://…`. `darkroom logout` still
removes such a sign-in from this computer, without sending it, and exits 1. When
`login --server https://…` replaces such a sign-in, it can't end the old one either: it
says so on stderr, and the old sign-in should be revoked in DarkRoom.

A redirect from DarkRoom is followed only if it stays on the same scheme, host and port
as the address in use (and so still obeys the rule above). Any other redirect is refused
before the request, its body or the `Authorization` header is sent again: the command
fails with an error that names where DarkRoom tried to send it (the host, never a token).

**Who owns what darkroom creates, on Windows.** darkroom makes your account the owner of every file and folder it (and
the programs it starts) creates, also in an elevated (Administrator) terminal, where Windows would otherwise give them
to the Administrators group and a later normal run would refuse them. Which owners are accepted is unchanged. A refusal
for ownership names the item and, when the item is not a link (nor reached through one, nor a hard link) and the text can be pasted safely into both
PowerShell and cmd, gives the command
`icacls "<path>" /setowner "*<your SID>" /L` for that one item (otherwise, change its owner by hand). Items an earlier
darkroom created from an elevated terminal are refused one at a time, each until it is handed back. One effect to know, accepted by the
owner (2026-12-16): in an elevated run, an object created without explicit security (for example a named pipe an engine
makes) can grant its owner access, and the owner is now your account, so your ordinary (not Administrator) programs can
open it.

An agent skill for these commands is `SKILL.md` in the releases repository (also each
release's `darkroom-SKILL.md`; `skills/darkroom/SKILL.md` in the source).

## Updates: the notice and the minimum version

DarkRoom tells `darkroom` (in `GET /config`: `api.min_client_version` and
`api.latest_client_version`) the oldest version the deployment supports and the newest the
operator announces. `darkroom` updates only when you run `darkroom update` (below) or press the Update button of a local Assistant (below), never by itself.

- **Below the minimum:** every command that talks to DarkRoom (all but `version`, `help`,
  `--help`, `logout` and `completion`; `login` is refused too) stops before sending anything
  else, with exit status 1 and a message naming this version, the minimum, the releases
  address and the advice to verify the download against `checksums.txt`. For support,
  `DARKROOM_SKIP_VERSION_CHECK=1` lets it run (it says so on stderr).
- **Behind the newest:** one plain notice on stderr, `A newer darkroom (X) is available; you
  have Y. It can be downloaded from <address> (verify it against checksums.txt).`, at most once every 24 hours, only when stderr is a terminal
  and the command is not using `--json`. `DARKROOM_NO_UPDATE_CHECK=1` turns the notice off only: the
  minimum is still enforced and the once-a-day refresh for it still happens.
- A cache older than seven days is not used to refuse a command (a fresh fetch is still tried);
  the notice may still use older data.
- A build with the default development version `2.0.0-dev` counts as a prerelease below
  `2.0.0`, so it is refused when the deployment's minimum is `2.0.0` or higher unless
  `DARKROOM_SKIP_VERSION_CHECK=1` is set (developers). The bypass line is not printed with
  `--json`.
- The releases address is built into `darkroom` (`https://github.com/eddienko/darkroom-cli-releases/releases`);
  nothing a server sends changes it, and a version from the server is shown only if it is a
  plain `MAJOR.MINOR.PATCH[-PRERELEASE]`.
- What was learned is kept in `update-check.json` in the configuration directory
  (`~/.darkroom/v2`, or `$DARKROOM_CONFIG_DIR`; readable only by you). When it is older than
  24 hours or for another server, a command makes one `GET /config` to your DarkRoom with a
  3 second limit before it runs; if that fails nothing is said, the command goes on (with what was last known, if
  anything) and no new attempt is made for 10 minutes. A development build whose version is not
  `MAJOR.MINOR.PATCH[-PRERELEASE]` checks nothing.

## darkroom update

`darkroom update [--check] [--yes] [--rollback]` moves this program to the version DarkRoom announces
(`api.latest_client_version`), when you ask. Nothing updates in the background.

- `darkroom update --check`: says this version, the announced one, whether it is up to date, newer, older, or
  nothing is announced, and, for a newer one, where it would be downloaded from and which file it would replace.
  Changes nothing; exit 0 also when up to date (except in the installed Windows app, below, where it exits 1). It always asks DarkRoom (it does not use or write the cache of
  the update notice), and `DARKROOM_NO_UPDATE_CHECK=1` and `DARKROOM_SKIP_VERSION_CHECK=1` do not affect it. DarkRoom is
  the one you give with `--server` or `$DARKROOM_URL`, else the one you signed in to; no sign-in is needed.
- `darkroom update [--yes]`: when the announced version is a valid version and newer than this one, it shows what it
  will do (version, source, destination) and asks `Update? [y/N]` on a terminal. With no terminal and no `--yes` it
  does not update (exit 2). Then it downloads the file for this system, checks it, installs it and keeps the program
  it replaced as `<name>.previous` next to it.
- `darkroom update --rollback`: swaps `<name>.previous` back (the program you had becomes `<name>.previous`, so
  a second `--rollback` undoes the first). Without a `<name>.previous` that is a regular executable file it says there
  is nothing to roll back (exit 1).

**What it will and will not do.** It updates only to the announced version: never an older one, never one DarkRoom
has not announced, and nothing when DarkRoom announces nothing (staff control the version through
`latest_client_version`; empty means nothing is offered). A prerelease is installed only when it is exactly the
announced version and newer than yours. A development build (`2.0.0-dev` or a version that is not a plain
`MAJOR.MINOR.PATCH[-PRERELEASE]`) is not updated. The announced version is used only after it matches the version
pattern, and only as the tag and the file name in the address `https://github.com/eddienko/darkroom-cli-releases/releases/download/vX.Y.Z/darkroom-<os>-<arch>[.exe]`:
the address is built into `darkroom` and nothing DarkRoom sends (and no environment variable, flag or setting) changes
it. Builds are published for linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, windows/amd64 and windows/arm64 (the two ARM files from 2.6.0 on: when the announced version is older and its `checksums.txt` has no line for your system's file, the update stops before downloading, saying that version has no file for your system yet, and changes nothing).

**Checking.** The download is over https only; a redirect is followed only to `github.com`,
`release-assets.githubusercontent.com` or `objects.githubusercontent.com` (any other host, or http, is refused), the
file may be at most 200 MiB (the checksum file 1 MiB), a download that sends nothing for 30 seconds or takes more
than 10 minutes is ended. It goes to a private temporary file in the folder of the program, is compared with the SHA-256
on the line for exactly that file name in the same release's `checksums.txt` (no line, two lines, or a line that is not 64
hexadecimal digits is a failure), is run once as `<new> version` (an empty environment, except `SystemRoot` on Windows; no input;
ten seconds; in a process group of its own that is killed at the end, so nothing it starts survives the check; on Windows only
the program itself is killed) to see that it reports exactly the announced version (a different DarkRoom API generation
is named as such), and only then replaces the program (a rename in the same folder, so the program is never missing
or half written). The new program gets the mode of the one it replaces (a 0700 one stays 0700; setuid, setgid and sticky
bits are dropped; 0755 if there is none). Ctrl-C (or SIGTERM): at the `Update? [y/N]` prompt the program ends at once, as usual; during the download it stops and removes the
temporary file and the lock; during the version check it first waits for that check (at most about 11 seconds); during the final
install step it finishes that (atomic) step. Any failure removes the temporary file, leaves the version you have untouched, says what failed
and exits 1.

**Which DarkRoom decides.** The announced version, and so the tag the file is looked for under, comes from the
DarkRoom you point it at (`--server`, `$DARKROOM_URL`, or your sign-in); only a version that really is published at the
releases address, with a matching line in its `checksums.txt`, can be installed.

**The limit of that trust.** The checksum comes from the same place as the program: it guards against a damaged
or cut-short download, not against a compromised release or account. Releases are not signed. Whoever can publish a
release file can publish its checksum. That is why the version is the one DarkRoom's staff announce, and why
`--check` shows where the file comes from before anything is done.

**Where it writes.** The file `darkroom` was started as; if that is a link, the file the link points to (it says so) is
replaced, and `<name>.previous` is made next to that file. A program that is not a regular file is not replaced, and
neither is one inside a Mac application bundle (`….app/Contents/…`: the bundle is never modified; see **In the Mac app**, below, for the one case where it is told where the app's own copy goes). If the folder cannot
be written (for example `/usr/local/bin` owned by root) `darkroom` says so and prints the manual steps (the two
addresses and how to verify the file with `sha256sum` or `shasum -a 256`); it never asks for a password and never uses
`sudo`. A program that is running keeps running its old version until it is started again; nothing is stopped.

**In the Mac app.** The Mac app's `darkroom` is inside its sealed bundle, which is never modified. The app starts it with the
environment variable `DARKROOM_MAC_APP_ID` set (by the app, for that child only: any value it inherited is dropped, and nothing else
is passed): the app's own identifier, the one of its folder `~/Library/Application Support/<identifier>/` (where its `shell.lock` is;
a test build has another identifier, and so another folder). Only a plain identifier is used (letters and digits in groups joined by
single dots or hyphens, at most 128 characters; anything else, or none, is as if the variable were not set), and it names that folder
and nothing else: it does not change the address, the hosts or the version, which stay fixed in the program. Where the running
`darkroom` is inside a bundle and the variable is valid, `darkroom update` (and the page's Update button) puts the verified new program
in **one file**, `~/Library/Application Support/<identifier>/update/darkroom`, instead of refusing: the `update` folder is made
(mode 0700) if need be, the file is written 0755 by the usual route (the checksum, the version check, a temporary file, an atomic
rename), and the bundled program is not touched and gets no `.previous`. A copy that was already there is kept as `darkroom.previous` next to it. The folders and the
file must be the user's own, plain (not links), and not writable by others; otherwise nothing is done. The app uses that
copy at its next start **only if** it is a plain executable file, runs with an empty environment and reports
`darkroom X.Y.Z (DarkRoom API v2)` (checked within five seconds) with a version **strictly newer** than the bundled
one's; in every other case (no copy, not runnable, the same version or an older one, a prerelease of an older release, anything
unreadable) the app uses the bundled program. So installing a newer app, which brings a newer bundled program, wins over an
old copy. The choice and its reason are one line of the app's support log (no path). The app runs a newer-looking file from your own folder: the checksum is checked only when `darkroom` downloads it, and anything running as you could put a file there, which is the same trust as your own shell startup files (a file or folder that others can write is refused). The Full-mode engines are not given `DARKROOM_MAC_APP_ID`. **To go back to the version inside the app, delete that file**
(`~/Library/Application Support/<identifier>/update/darkroom`, for the app,
`uk.ac.cam.ast.darkroom.assistant`) and open the app again. `darkroom update --rollback` is not extended to the bundle (it refuses there). Run in a terminal, a `darkroom` that is
inside a bundle is still refused unless that variable is set in its environment, and the running program is then still the bundled one. The
running app is never restarted by an update: **quit DarkRoom Assistant and open it again to use the new version**; the running app
keeps its old code, but tools it starts from now on may already be the new version (when it is already running its own copy, the update replaces
that file), so opening it again before you go on is recommended.

**Windows.** A running `.exe` cannot be replaced, so `darkroom update` downloads and checks the new program as before
and saves it next to the old one as `darkroom.new.exe`, prints the two steps that finish the job in both forms
(PowerShell `Move-Item -Force -LiteralPath`, and cmd.exe `move /Y`; to be run with darkroom not running; a name with
spaces or quotes is quoted for each shell) and exits 1 (not installed yet). `--rollback` does not replace the program
on Windows either: it changes nothing and prints the same two forms of the steps that put `darkroom.exe.previous`
back (keeping the current program as `darkroom.exe.rolledback`), or says there is no previous copy. The download,
the checksum check and the steps were tried on a real Windows 11 (2026-12-15); the cmd.exe form expands `%NAME%` in
a program's file name, so for such a name use the PowerShell form.

**The installed Windows app.** The installer of DarkRoom Assistant for Windows puts `darkroom-app.marker` in the folder of
its `darkroom.exe` (only that the file is there counts; it is never read, and it has no effect on macOS or Linux). Such a
`darkroom` is never updated on its own: every form of `darkroom update` (`--check` and `--rollback` too) exits 1 before asking
DarkRoom anything or writing anything, saying `This darkroom is part of the DarkRoom Assistant app, which is updated by
installing a newer app from the releases page: <address>`. The newer-version notice and the minimum-version stop say the same
sentence, the help of `darkroom update` and `darkroom assistant` begins with it, and the Assistant page offers no Update button
and links the releases page.

**Not in a Session.** `darkroom update` refuses in a DarkRoom Session (exit 1): the shared copy,
`/soft/local/bin/darkroom`, is updated by hand by whoever looks after it. There is no setting a Session carries
for this, so it goes by what a Session has (the JupyterHub variables `JUPYTERHUB_USER`, `JUPYTERHUB_SERVICE_PREFIX`
or `JUPYTERHUB_API_URL`, or `DARKROOM_ASSISTANT_CONTEXT=session`); on a computer that has one of those set by
other means it refuses too, and the person unsets it.

Two `darkroom update` runs do not overlap: a lock (`update.lock`, in the configuration directory) makes the second wait up
to 15 seconds and then stop (exit 1; a lock that cannot be made at all, for example because the configuration folder cannot
be written, is said to be that and not a second run). `darkroom update` is exempt from the minimum-version stop, since it is how an
old darkroom gets newer, and prints no update notice of its own.

Exit status: 0 updated, up to date, nothing announced, or `--check` answered; 1 failed, declined, refused (the installed
Windows app, in every form; a Session; a development build; a folder not writable) or, on Windows, saved but not yet installed; 2 usage, including no terminal to
ask on without `--yes`.

## darkroom login / logout

- `darkroom login [--server URL]`: device sign-in. Prints a code and
  the address of the approval page; waits until it's approved in the browser. The
  approval page must be on the same address (scheme, host and port) as the server you
  gave; if DarkRoom names another, `login` stops without showing it or the code
  (exit 1). While waiting it keeps going through a lost connection, `429` and
  `502`/`503`/`504` (see "Waiting and transient errors"), until the code expires
  (10 minutes by default); it stops at once on any other refusal.
- `darkroom login --agent`: the same, for an AI agent: the human runs it. The approval
  page shows that an agent is asking, and the jobs this sign-in submits are labelled
  `agent` in DarkRoom. DarkRoom refuses it every security-sensitive account operation
  (making or rotating keys and notebook tokens, ending other sign-ins: `auth.agent_forbidden`,
  final, never a request for a code), and applies an assistant's rules to it (see
  `darkroom mcp`): only Workflows staff marked for assistants, custom jobs and Sessions only
  with `agent_actions`, a limit of jobs and Sessions per hour, stopping only Sessions an
  assistant started. `job submit`, `workflow run`, `job rerun` and `job cancel` say so in plain words when
  DarkRoom refuses one of these (`agent.workflow_not_allowed`, `agent.capability_missing`,
  `agent.rate_limited` with when to try again, `auth.agent_forbidden`; exit 1). It still needs the
  human to approve in the browser; nothing in `darkroom` can approve it. A computer
  keeps one sign-in (`~/.darkroom/v2`, or `$DARKROOM_CONFIG_DIR`), so signing in as the
  other kind than the stored one (`--agent` over a plain sign-in, or the reverse) is
  refused unless you add `--force` (it then replaces and ends the old one) or log out
  first; use a separate `DARKROOM_CONFIG_DIR` to keep both.
- `darkroom logout`: ends this computer's sign-in on the server and removes it locally. A storage key (`darkroom
  storage login`) is not ended: stderr says so; run `darkroom storage revoke` before logging out.

## darkroom job submit [flags] (-- COMMAND [ARGUMENT...] | --shell LINE)

| Flag | Meaning |
|---|---|
| `--environment ID` | The Environment to run in (`env_…` or its slug). With neither `--environment` nor `--image`, the platform's default Environment for jobs (the server refuses, naming `/environment_id`, when there is none) |
| `--image REF` | Or your own image (not with `--environment`) (needs custom image access; the deployment decides which registries are allowed) |
| `--size ID` | A size for jobs (default: the platform's default job size) |
| `--cpu N --memory M [--gpu G]` | Or explicit resources (`8Gi`, `512Mi`, `8G`) |
| `--input [NAME=]LOCATION:PATH` | An input (repeatable). `NAME` keys it in the job's configuration |
| `--input-uri [NAME=]s3://…` | An input by URI (repeatable) |
| `--output LOCATION` | Where outputs go (required); the job's own directory is allocated |
| `--shell LINE` | Run the line with `/bin/bash -c` instead of a command after `--` (see Shell mode) |
| `--name TEXT` | A name for the job |
| `--purpose TEXT` | Why you are running the job: a short note, plain text, at most 1000 characters (after trimming), shown with the job (`job get`, the web app) and to DarkRoom's staff. Checked before anything is sent (see below) |
| `--dry-run` | Check and resolve without submitting (shows where inputs appear inside the job) |
| `--wait` | Then wait until it finishes (as `job wait`) |
| `--idempotency-key KEY` | Repeat an earlier submission safely: the same key returns the same job |

The command and its arguments are an argument vector: no shell, no variable expansion.
Together they are at most 64 KiB (65536 bytes, UTF-8), checked before anything is sent
(a usage error); DarkRoom checks each item and says which one is wrong.
Inside the job, `$DARKROOM_JOB_CONFIG` names a JSON file with the job's inputs (by name)
and output directory. The same paths are plain environment variables:
`$DARKROOM_OUTPUT_DIR` (the output directory), `$DARKROOM_INPUT_<NAME>` (each input's
path; `NAME` is the input's name in upper case, so `input_1` is `$DARKROOM_INPUT_INPUT_1`;
an input given by URI has none) and `$DARKROOM_JOB_NUMBER`. They exist from the backend
version that carries them; a job on an older backend simply lacks them.

**Shell mode.** `--shell 'LINE'` sends the ordinary command `["/bin/bash", "-c"]` with the
line as its one argument (the platform itself still runs no shell), so pipes, redirects,
`&&`, `$VARIABLES` and `*` work:
`darkroom job submit --output home --shell 'cd data && python run.py > out.txt'`. The image
needs `/bin/bash`. The line is at most 65536 characters and 64 KiB in total (UTF-8 bytes,
counted with `/bin/bash` and `-c`, so at most 65525 ASCII characters), without NUL and not
blank; longer scripts belong in a file the job runs. Both limits are checked before anything
is sent. Nothing is added (no `-e`): start the line with
`set -euo pipefail` to stop at the first error. `--shell` with a command after `--`, or
with an invalid line, is a usage error (exit 2).

**Quoting on Windows.** `darkroom` receives the command exactly as the shell passes it, and `--dry-run` shows
the `Command` it will send, so check that line first. Windows PowerShell 5.1 (the one built into Windows) changes
double quotes before a program sees them: `-- python -c 'print("hi")'` arrives as `print(hi)`, and with `\"` an
argument that has both spaces and quotes is split in two. Nothing in `darkroom` can undo that. Tried on Windows 11
with PowerShell 5.1, these arrive exactly as written:

- `--shell 'echo \"a b\" | wc -c'` (a backslash before each double quote inside `--shell`);
- single quotes inside the command, doubled inside a PowerShell single-quoted string:
  `-- python -c 'print(''hello; $HOME'')'`;
- the stop-parsing token, which hands the rest of the line to the program as written (PowerShell expands nothing
  after it): `--% -- python -c "print(\"hello; $HOME\")"`.

A script saved in a file and run through its interpreter (`-- python run.py`) needs no quoting at all. Other shells
(PowerShell 7.3 and later, cmd.exe, Git Bash) have their own rules and are not yet checked (CLI-WINDOWS-QUOTING).

**Purpose.** `--purpose` is checked as DarkRoom checks it, before anything is sent (a usage
error, exit 2, also with `--dry-run`): new lines and tabs are allowed; a control character
(including a carriage return, `\r`) or an invisible formatting character (a zero-width or
bidirectional control, the byte-order mark) anywhere in it is refused ("--purpose: it
contains the character U+…"), so text from a file with Windows line ends (`\r\n`) must be
converted first (for example `tr -d '\r'`); more than 1000 characters after trimming is
refused ("--purpose: it is N characters; use at most 1000"). Leading and trailing spaces are
trimmed by DarkRoom; a blank one is no purpose. It is sent as given, and `--dry-run` shows it
as DarkRoom would keep it. It is self-reported: never a security control. `darkroom job submit`
sends no `client_ref` (only `darkroom mcp` does).

If the answer to a submission is lost, `darkroom` says so, never retries by itself, and
prints the idempotency key to retry with safely; repeat the same command (the same
`--purpose` too) with that key.

Exit status: 0 created, 1 refused, 2 usage, 3 outcome unknown (the answer was lost; the
message "couldn't confirm the submission" prints the key to retry with). With `--wait`, once
the job exists, as for `wait` (0 succeeded, 3 failed, 4 cancelled, 124 timed out, 1 other
errors), so then 3 means the job failed.

## darkroom job get | list | cancel | wait | result

- `get NUMBER`: the job's state, failure, environment or image, command, resources,
  inputs, output location, times and its purpose when it has one (plain text, untrusted:
  its lines are kept, a tab is shown as spaces and any control or invisible character as
  `?`; `--json` gives DarkRoom's answer, with `purpose` and `client_ref`).
- `list [--state S] [--kind workflow|custom] [--search TEXT] [--limit N]`
- `cancel NUMBER`: asks DarkRoom to stop it. Cancelling again is safe. A job that had
  already finished (succeeded, failed or cancelled) is not an error: it prints
  `Job #N had already finished (STATE); nothing to cancel.` and exits 0 (with `--json`,
  the job as it is now; if the state cannot be read, the message omits it and the exit
  status is still 0 in text mode). It does not use the `wait`/`result` exit statuses.
  Exit status otherwise: 1 for other failures (no such job, not signed in, not
  permitted), 2 usage, 3 outcome unknown (cancelling again is safe).
- `wait NUMBER [--timeout 30m]`: polls at the interval DarkRoom suggests. Exit status 0
  succeeded, 3 failed, 4 cancelled, 124 timed out, 1 other errors. See "Waiting and
  transient errors" below.
- `result NUMBER`: how a finished job ended and its output location (same exit statuses).

All accept `--json`.

## darkroom job logs NUMBER [flags]

Shows a job's log: what the job printed, one entry per line as
`timestamp LEVEL message` (the level in capitals, padded to 8 characters). It works
while the job runs (what it has printed so far) and after it has finished (the log
DarkRoom kept). Only your own jobs; another's is "no such job" (exit 1).

Without options the whole log is **streamed** to the standard output (the API's
download), never held in memory, so a very large log is fine. The options below read
the log through the paged API instead (and print the same lines):

| Option | Meaning |
|---|---|
| `--level LIST` | Only these levels, comma-separated: `debug`, `info`, `warning`, `error`, `critical`. An unknown name is refused (exit 2) before anything is sent. |
| `-q`, `--query TEXT` | Only entries containing the text (not case-sensitive). |
| `--tail N` | Only the last N entries (1 to 10000), printed oldest first. Read backward from the newest a page at a time. The 10000 limit is because these entries are held in memory to print them in order; without `--tail` the whole log is streamed. 0, a negative or non-numeric N is exit 2. |
| `-f`, `--follow` | Print what exists, then keep printing new entries until the job finishes, then exit with its outcome (below). With `--tail`: the last N, then follow. |
| `--timeout D` | With `--follow` only: stop following after D (for example `30m`), exit 124. Using it without `--follow` is exit 2. |
| `--json` | One JSON object per entry per line (`cursor`, `timestamp`, `level`, `source`, `message`, `details`), as the API sends it, and nothing else on the standard output. With `--follow`, line by line. |
| `--raw` | On a terminal, don't escape control characters (below). |

`--level`, `--query` and `--json` without `--tail` or `--follow` print the whole matching
log.

**Following.** The log is read from the cursor of the last entry printed, at the
interval DarkRoom suggests (never faster than every 2 seconds), while the job runs.
When the job has finished, the rest is read and then the log DarkRoom archived, which
continues from the same position, so no entry is printed twice or missed; if the archive
hasn't appeared 2 minutes after the job finished, the command says so on the standard
error and stops with what it has. `--follow` of a job that has already finished just
prints its log. Exit status: 0 succeeded, 3 failed, 4 cancelled, 124 `--timeout`
reached, 1 other errors (not signed in, no such job, the log can't be read, DarkRoom
unavailable for 30 minutes without `--timeout`), 2 usage. The job's progress
(`job #N: running`) goes to the standard error. Following only reads: **interrupting it
(Ctrl-C) never changes the job.** A lost connection, `429` (`Retry-After` is honoured)
and `502`/`503`/`504` don't end it: they are retried as for `job wait` (see "Waiting and
transient errors" below). Without `--follow` nothing is retried: a failed request is an
error (exit 1).

**Notes and errors.** If the kept log may be incomplete (DarkRoom says it reached its
size limit, may have been rotated, or the job was cancelled), a line such as
`note: this log may be incomplete (truncated)` is written to the **standard error**, after
the log, never to the standard output; the paged options and `--follow` read that
state (the whole-log stream has no such mark). If the job's log can't be read at all
(DarkRoom answers `503 dependency.unavailable` for `logs`), nothing is printed to the
standard output, the message goes to the standard error and the exit status is 1.

**A job's log is untrusted text.** It is whatever the job printed. When the standard
output is a terminal, darkroom does not send control characters to it: ESC and the other
control characters (C0, DEL and C1) except tab and newline, and the invisible
text-direction and line-separator characters (U+200E, U+200F, U+061C, U+202A to U+202E,
U+2066 to U+2069, U+2028, U+2029, which could make a line read differently from what it
holds), are written as visible escapes (`\x1b`, `\u009b`, `\u202e`; bytes that aren't valid UTF-8 as `\xNN`), so a job can't move the
cursor, retitle the window or type into your shell. With `--json` the escapes are JSON's
(`\u001b`). The `job #N: STATE` progress line on the standard error is escaped the same way
when the standard error or output is a terminal. When the output is a file or a pipe the bytes are passed on unchanged;
`--raw` turns the escaping off on a terminal.

## darkroom job rerun NUMBER [--wait] [--idempotency-key KEY]

Runs a failed or cancelled job again as a **new** job with the same specification (the
same workflow version and parameters, or environment or image, command and arguments;
the same inputs, resources and output location), with its own output directory. The
original doesn't change; the new job shows `Rerun of #NUMBER`. There is no prompt: the
command is the confirmation.

DarkRoom checks the rerun against your access and limits as they are now, and changes
nothing to make it fit. A workflow version that can no longer run is refused, with the
current version, the command `darkroom workflow run SLUG --version VERSION` and a link to run it from
the web app (a new run, not a rerun).

Exit status: 0 created, 1 refused, 2 usage, 3 outcome unknown: the key to retry with is
printed, and a retry with it returns the same new job. With `--wait`, as for `wait`.
Accepts `--json`.

## darkroom workflow list | show | run

Find, inspect and run a published Workflow: a reviewed, versioned analysis. Running one
makes an ordinary job (`kind: workflow`), followed with `darkroom job`. `list`, `show` and
`run` accept `--json` (the API's own JSON; for `run` with `--wait`, that of the finished job).

**`darkroom workflow list [--search TEXT]`** lists the Workflows you may use: slug, name,
current version and "can run": `yes`, or `no` with the reason (no version to run, access
you don't have, or, for an assistant's sign-in (`login --agent`), a Workflow staff have not
marked for assistants). `--search` keeps those whose slug, name, summary, tags or current
documentation hold every word. At most 200 are listed; when there are more it says so.

**`darkroom workflow show SLUG [--version VERSION]`** shows a version (default: the current
one): its documentation, Environment, default and maximum resources, inputs (name, kinds,
required, description), declared outputs, and parameters as a table (name, type, required,
default, allowed values, description; by `x-darkroom-order`, then name). Text from DarkRoom
is shown with control and invisible characters replaced by `?`.

**`darkroom workflow run SLUG [flags]`**:

| Flag | Meaning |
|---|---|
| `--version VERSION` | The version to run (default: the current version, found before anything is sent; the retry advice names it) |
| `--input [NAME=]LOCATION:PATH`, `--input-uri [NAME=]s3://…` | Inputs, as for `job submit` |
| `--output LOCATION` | Where outputs go. Optional: without it DarkRoom chooses the Workflow's default; a location the Workflow doesn't allow is refused |
| `--size ID`, `--cpu N --memory M [--gpu G]` | Resources, as for `job submit` (default: the Workflow's) |
| `--name TEXT`, `--purpose TEXT` | As for `job submit` (the same checks, before anything is sent) |
| `--param NAME=VALUE` | A parameter (repeatable), typed by the version's schema (below) |
| `--params-file FILE` | A JSON object of parameters (a file only; `-` is not read as standard input). The file is UTF-8: a leading byte order mark (Notepad, PowerShell `Set-Content -Encoding utf8`) is ignored, and UTF-16 or UTF-32 (PowerShell `Out-File`) is refused with a message that asks for UTF-8 |
| `--dry-run` | Check and resolve without submitting (`POST /jobs/preview`): shows the resources, Environment, parameters, inputs, output and warnings |
| `--wait` | Then wait until it finishes (as `job wait`) |
| `--idempotency-key KEY` | Repeat an earlier submission safely: the same key returns the same job |

**Parameters are typed from the schema.** `darkroom` reads the version's `parameter_schema`
(its top-level `properties`) before sending, and types each `--param` by its property:

- `string`: the text as given, even `123` or `true` (it stays a string).
- `integer`, `number`: a decimal number (`512`, `-3`, `1.5`, `2e3`); anything else, including
  `NaN`, `Inf` and hexadecimal, is refused naming the parameter. An integer must be whole.
- `boolean`: `true` or `false`, exactly.
- an array of `string`, `integer`, `number` or `boolean`: repeat the flag, one item each
  (`--param channels=dapi --param channels=gfp`; a comma is part of an item). A `--param` of a list
  replaces the file's whole list. Giving a scalar twice is refused.
- an object, a nested value, a `oneOf` or a property with no simple type: only with
  `--params-file` (a usage error that says so).
- `enum`, `minimum`, formats and so on are not checked here: DarkRoom validates the values and its
  refusal names the parameter (`parameter "tile_size" (/parameters/tile_size): …`).

A `--param` whose name the version doesn't have is a usage error (exit 2) that lists the
names it has. Names in a `--params-file` are not checked here (DarkRoom does). A
`--param` replaces a file's parameter of the same name. `parameters` is always sent, `{}` when
none are given. `darkroom workflow run` sends no `client_ref`.

Refusals are in plain words, as for `job submit`: a Workflow an assistant's sign-in may not run
(`agent.workflow_not_allowed`), `agent.capability_missing`, `agent.rate_limited` (with when to try
again), a version that can't run (`workflow_version.not_runnable`: it names the current version and
the command to run it), `entitlement.missing`, the `limit.*` errors, and `validation.failed` with each
field. A Workflow with no current version, and no `--version`, says it has none to run (exit 1).

Exit status: 0 created, 1 refused, 2 usage, 3 outcome unknown (the answer was lost: the message
prints the `--version` and `--idempotency-key` to repeat the command with, which returns the same
job if it was created). With `--wait`, once the job exists, as for `wait` (0 succeeded, 3 failed, 4
cancelled, 124 timed out, 1 other errors).

## darkroom session desktop [SESSION] [flags]

Lets a native VNC viewer on this computer use a running Session's desktop (a Session that
uses a desktop Environment). darkroom listens on `127.0.0.1` and, for the viewer that
connects, carries the VNC connection to the Session over a secure WebSocket
(`wss://<Hub host>/user/<user>/<session id>/desktop-websockify/`), signed with your
notebook token.

`SESSION` is a Session id (`ses_...`). Left out, it is the one Session you have that is
running; with none or several, they are listed (id, label, app) and the exit status is 1.
If `--url` is given and `SESSION` is not, the Session id is taken from the `--url` path (the
one path segment that is a `ses_...` id; none, or several different, and the rule above
applies). If both name an id and they differ, the command exits 2 before any request.
The Session must be `running` (it is not waited for); the address comes from DarkRoom's
`open_url` for it.

| Flag | |
|---|---|
| `--port N` | Local port on `127.0.0.1` (default 5901; `0` = any free port). The address is printed on stderr. A busy port is an error (try `--port 0`). |
| `--token-file PATH` | File whose first line is the notebook token. On Linux and macOS a file readable by group or others is refused (`chmod 600`), as `ssh` does for keys. The file is UTF-8: a leading byte order mark (Notepad, PowerShell `Set-Content -Encoding utf8`) is ignored, and a UTF-16 or UTF-32 file (PowerShell `Out-File`) is refused. |
| `--url URL` | The Session's base address instead of DarkRoom's. It must be `https://`, contain the Session id as a path segment (which then also names the Session when `SESSION` is left out), and be on the same host (and port) as the Session's `open_url`. |
| `--keep` | After the first viewer, keep accepting viewers, one at a time, until Ctrl-C. |

The notebook token is the one made in the web app (Account > Credentials, shown once).
Creating one from the CLI is not available. It is never a command-line value (the process
list and shell history would show it); it is read from, in this order, `--token-file`, then
`$DARKROOM_NOTEBOOK_TOKEN`. There is no hidden prompt (the Go standard library cannot turn
off echo portably, and darkroom takes no extra dependency for it); without either source
the command exits 2 naming both. The token is sent only to the Session's own address
(the host of its `open_url`), never to the DarkRoom server and never to a redirect target:
a redirect on the WebSocket upgrade is an error. It is never printed.

**One connection by default, and why.** The desktop's VNC server has no password: the
notebook token is the only protection, and the bridge adds it. Whoever can connect to the
local port while the bridge runs gets the desktop. So by default the bridge accepts one
connection, stops listening, and ends when that viewer disconnects. With `--keep`, anyone
on this computer can use the port while it runs (still one at a time: a second connection
while one is open is closed at once). The note is printed on stderr at start.

Nothing is written to stdout. Ctrl-C (or SIGTERM) closes both sides and exits 0, as does
the viewer or the Session ending the connection normally. Exit status: 1 for a failure
(the Session isn't running, a refused upgrade: 401/403 token wrong, expired or not for
this Session, 404 the Session has no desktop, a TLS error, a lost connection or a close
with an error status), 2 for a wrong command line or token source. TLS certificates are
always verified; there is no option to skip that. The connection to the Session is direct: proxy settings (`HTTPS_PROXY` and the like) are not used.

```bash
export DARKROOM_NOTEBOOK_TOKEN=...        # or: --token-file ~/.darkroom-notebook-token
darkroom session desktop ses_1a2b3c       # prints: Listening on 127.0.0.1:5901 ...
vncviewer localhost:5901                  # in another terminal
```

Only the TurboVNC viewer has been tried (with `websocat` as the bridge; this command's
own use with it has not been tried against a real Session yet).

The Assistant page (`darkroom assistant --context local`) has a **Sessions** button that lists all your running Sessions (from DarkRoom's list;
no Session is asked anything). The list is a table (Session: name and id; App: App over Environment; Open: the actions) and each row has three icon buttons, always in the same
three slots, each with a tooltip of its short name (hover and keyboard focus; Escape hides it) and an accessible name that also gives the Session: **Remote terminal**
(on a Mac: opens Terminal with `ssh` to the Session through this `darkroom` program as the `ProxyCommand`, as `darkroom session ssh-config` documents it; on Windows: opens Windows Terminal (else a console window of its own) running the OpenSSH client of Windows (`%SystemRoot%\System32\OpenSSH\ssh.exe`) the same way, and the slot is greyed with "The OpenSSH client is not installed" when it is missing; the window stays open until a key is pressed when ssh itself fails; the terminal reads your own sign-in and notebook token, whatever `DARKROOM_CONFIG_DIR` the Assistant itself uses (the file sets the variable back to the value the Assistant was started with, or clears it); a `darkroom` path with a `% ^ & | < > ( ) " ! @ ;` or a character outside plain ASCII can't be used, and says so; elsewhere
the slot is greyed, "Remote terminal is not available on this system", and the row shows the exact `ssh` command), **Copy ssh command** (every system that gives a command; a Mac
offers it too), and, for Sessions whose App name starts with "Desktop", **Open desktop** (greyed, "No desktop in that Session", on the others): it checks that Session's server list, then opens a listener for ONE
viewer on a random `127.0.0.1` port for at most 60 seconds, and ends when the viewer leaves. **Open in TurboVNC** (shown while it waits) starts the viewer for you: on a Mac the TurboVNC application or `/opt/TurboVNC/bin/vncviewer`, on Windows `vncviewer.exe`, else `vncviewerw.bat`, from `%ProgramFiles%\TurboVNC` or `%ProgramFiles(x86)%\TurboVNC`, with the one argument `127.0.0.1:PORT`. Both use the notebook token `darkroom session login`
stored (never one from the page); Remote terminal needs your public key in the Session's `~/.ssh/authorized_keys` and a Session image with SSH,
and shows ssh's own error in the terminal when either is missing. The terminal uses your own `darkroom` sign-in and notebook token (`darkroom session login`) from the terminal's own environment, so a `DARKROOM_CONFIG_DIR` or `DARKROOM_URL` set only in the Assistant's environment is not seen there; ssh or `darkroom` prints the error in the terminal. On Windows no ssh command is offered to copy (it is POSIX-quoted); the row points to `darkroom session ssh-config` and the Copy slot is greyed with that command as its tooltip. See `docs/assistant-design.md`, "The Sessions dialog".

## darkroom session ssh [SESSION] --stdio [flags]

Carries one SSH connection to a running Session over the Hub's own address, so that `ssh`, `scp`,
`sftp`, `rsync` and VS Code Remote-SSH can reach it. Standard input and output are the SSH byte
stream, so this is run by `ssh` as its `ProxyCommand` (see `session ssh-config`), not by hand.
Standard output carries only the stream; every message and error is on standard error. It
connects to `wss://<the Session's address>/darkroom-ssh/`, found exactly as `session desktop`
finds the desktop's (running Sessions only; `https` only; the same host rules), and signs that
request with the notebook token. The token is read as for `session desktop` (`--token-file PATH`,
else `$DARKROOM_NOTEBOOK_TOKEN`; never a flag value, never printed) and is sent only to the
Session's own address.

| Flag | |
| --- | --- |
| `--stdio` | Required: carry the stream on standard input and output. |
| `--token-file PATH`, `--url URL` | As for `session desktop`. |

`SESSION` is optional under the rules of `session desktop` (the id in `--url`, else the one running
Session). Binary WebSocket messages carry the stream both ways. A WebSocket ping is sent every 25
seconds while idle, so that the proxy in between does not close a quiet connection (the Hub's idle
limit is not known; `ServerAliveInterval 30` in the printed configuration adds traffic too). When
standard input ends, the connection is closed cleanly.

Exit status: `0` when ssh finishes or the Session closes the connection normally; `1` for a
Session that is not running, a refused token (401 or 403), an image without SSH (the route answers
404: start a new Session with a current image), a refused redirect, a lost connection or an
abnormal close; `2` for a wrong command line.

A Session accepts only your own user, with a public key listed in `~/.ssh/authorized_keys` there
(added once, from a JupyterLab terminal; no password, no root).

**What this is for.** A shell in the Session, your code and configuration, and small to
moderate data (`ssh`, `scp`, `sftp`, `rsync`, VS Code Remote-SSH). **Large transfers are not
recommended:** everything travels through one WebSocket across the Hub's ingress and proxy (TCP
inside TCP), `scp` cannot resume, and an idle or overloaded connection can be dropped. If a copy
is interrupted, `rsync --partial` picks it up again. **Bulk data belongs in object storage** (your
S3 keys and storage locations). For a few small files, `darkroom session cp` copies through the
Session's own file service instead. There is no size limit in the command; this is advice, not a rule it enforces.

## darkroom session ssh-config [SESSION] [flags]

Prints (never writes) a block for `~/.ssh/config`: `Host ses_*` (or the one `SESSION`),
`ProxyCommand darkroom session ssh --stdio %h`, `HostKeyAlias darkroom`, `ServerAliveInterval 30`,
guidance on `StrictHostKeyChecking`, a note that `HostKeyAlias darkroom` covers every Session and every deployment (if `ssh` reports `REMOTE HOST IDENTIFICATION HAS CHANGED`, which happens when an image falls back to a per-Session key or you use two deployments, run `ssh-keygen -R darkroom`), and the one-time step of adding your public key to
`~/.ssh/authorized_keys` inside the Session. It reads nothing from DarkRoom and needs no sign-in.

| Flag | |
| --- | --- |
| `--user NAME` | The user name to log in as inside the Session (lower case). Default: your DarkRoom user name, lower-cased, as stored when you signed in (offline). If you are not signed in the block holds the marked placeholder `CHANGE-ME-USER-NAME-IN-THE-SESSION`: replace it with the output of `whoami` in a Session terminal. |
| `--token-file PATH` | Put that file in the `ProxyCommand` (quoted for the shell). Without it `ssh` needs `DARKROOM_NOTEBOOK_TOKEN` in its environment. |

```bash
darkroom session ssh-config --token-file ~/.darkroom-notebook-token >> ~/.ssh/config
ssh ses_1a2b3c
rsync -e ssh --partial -av results/ ses_1a2b3c:results/     # --partial lets an interrupted copy continue
```

## darkroom session list [flags]

Lists your Sessions, so that a Session id (`ses_...`) can be found from the command line for
`session desktop` and `session cp`. Table columns: `ID`, `LABEL` (truncated to 40 characters),
`APP`, `STATE` (with the progress, `phase: message`, while the Session is `starting`), one
Session per line. The address a Session is opened at is not in the table.

| Flag | |
|---|---|
| `--state STATE[,STATE...]` | Only Sessions in these states: `starting`, `running`, `stopping`, `stopped`, `failed`. Default: `starting,running,stopping` (the Sessions that are not finished). An unknown state exits 2 before any request. |
| `--json` | One JSON array on stdout and nothing else: for each Session `id`, `label`, `app` (`{id, name}` or `null`), `state`, `progress` (`{phase, message}` or `null`) and, while it is running, `open_url`. The full label is only here. |

At most 500 Sessions are fetched (following `next_cursor`); if there are more, `(and more)` is
printed on stderr. With none, the table is empty, `you have no Sessions` goes to stderr, and
`--json` writes `[]`. Exit status: 0 (also when there are none); 1 a failure (not signed in,
DarkRoom unavailable); 2 a wrong command line.

## darkroom session login | rotate | revoke

`login` makes this computer's **notebook token** (a Hub token with the scope `access:servers!user=<you>`, which is what `session cp`,
`ls`, `rm`, `desktop` and `ssh` send to a Session); `rotate` replaces it with a new one; `revoke` revokes it at DarkRoom and
deletes the file. They work as `darkroom storage login|rotate|revoke` do (same flags, `--expires-in` and `--json`, exit codes and
refusals): a terminal is needed, the authenticator code is typed on the terminal (never an argument or the environment), a sign-in
made by an assistant is refused (`auth.agent_forbidden`), `login` refuses when this computer already has an active token, and a
login whose answer was lost is recovered by confirming the replacement of the token with the same name. The default, shortest and
longest lifetime are what DarkRoom answers (`GET /credentials`, `policies.notebook_token`), not a number in the program.
The token is kept in `notebook-token.json` in the same directory as the sign-in (`~/.darkroom/v2`, or `$DARKROOM_CONFIG_DIR`),
mode 0600, owned by you, never a link, bound to the DarkRoom and user that made it, and never printed. **It reaches every
running Session of yours, terminals included**: keep it private.

`session cp`, `ls`, `rm`, `desktop` and `ssh` read the token from `--token-file`, else `$DARKROOM_NOTEBOOK_TOKEN`, else this
stored file (expired: refused, with advice). Nothing changes when the first two are used.

**The Assistant's Session tools** (`session_ls`, `session_read`, `session_download`, `session_upload` of `darkroom mcp`) use this
stored token, read again at each call, so `rotate` and `revoke` apply at once. The assistant gives `darkroom mcp` (and nothing
else) the directory of your own CLI (`DARKROOM_NOTEBOOK_KEY_DIR`) and, only for a chat on your own computer,
`DARKROOM_MCP_CONTEXT=local`: the tools **refuse everywhere else**, so with `--context session` (the assistant inside a Session) and in
a `darkroom mcp` run by hand without that variable. **Plainly:** (a) an unlocked chat can read the token file
with their own tools (nothing reliably keeps an unlocked Pi out of your DarkRoom folder, as for the storage key; the shipped `block-dirs.ts` is a best-effort guard only, see **Pi is not kept from your DarkRoom folder**: **Reading your object storage** under
`darkroom assistant`); (b) the token reaches **every** running Session you
have, terminals included, though these four tools use only the Jupyter file interface (the contents API and `files/`), never a
terminal, a kernel or anything that runs code; (c) they take any one of your running Sessions, not only ones an assistant started
(owner decision), found through DarkRoom's own list before the token is sent anywhere, and the token goes only to that Session's
own https address, never followed to another; (d) `session_ls` and `session_read` may leave the Session out only when exactly one is running (with several, the answer lists them and asks, and no guess is made); `session_download` and `session_upload` REQUIRE the Session's id (the call is refused without it, before anything is sent), so that the approval card always shows which Session: its id, never its name; (e) a Jupyter file upload cannot be exclusive: the name is checked free just before, and a file that
appears in between is replaced; (f) a file uploaded to a Session can be run later by whatever you start there.

## darkroom session cp [flags] SOURCE... DEST

Copies files and directories between this computer and a running Session's file browser (the
one JupyterLab shows, whose root is your home in the Session), like `cp` and `scp`. It talks
to the Session's own JupyterLab interface at the address DarkRoom gives for the Session (the
host of its `open_url`, https only), signed with your notebook token: no DarkRoom API and no
other host is involved. **It is for small amounts of data.** For large data use the S3 keys
for `incoming` and `processed`, or `rclone`.

Exactly one side is remote, written `SESSION:PATH`. `SESSION` is a Session id (`ses_...`); empty
(`:PATH`) it is the one running Session you have, chosen as `session desktop` chooses it (with
none or several, they are listed and the exit status is 1). With `--url`, the Session id is taken
from the pasted address as in `session desktop`. A path whose part before the first colon is not
empty or `ses_...` (for example `C:\Users\me\f.txt`, `./a:b`) is local; write `./` before a local
name that would otherwise read as `SESSION:`.

```bash
darkroom session cp results.csv ses_1a2b3c:data/results.csv      # upload one file
darkroom session cp -r ./analysis :                              # a directory into your home (the only running Session)
darkroom session cp ses_1a2b3c:data/out.png ./                   # download into the current directory
darkroom session cp -r ses_1a2b3c:data ./backup                  # download a directory
```

**Paths.** `PATH` is relative to the file browser root (your home). An absolute path, any `..`
segment, a name that starts with a dot (the Session refuses hidden names), a backslash, a
control character (NUL included) or a path over 4096 bytes is refused with exit status 2 before
anything is sent. An empty path is the root: a directory as a destination, and not allowed as a
source. **Destination rules, as `cp`:** if `DEST` is an existing directory, or ends with `/`, each
source keeps its own name inside it; otherwise (one source) `DEST` is the new name; several sources
need a directory. Missing parent directories are created, on the Session and on this computer. A
directory source needs `-r` (exit status 2 otherwise).

**No silent overwrite.** An existing destination file is refused (exit status 1, nothing copied)
unless `--force`. For a directory the whole plan is checked before anything is sent or written, so a
refusal leaves nothing half-copied; a directory where a file belongs (or the reverse) is always refused.

**Upload.** A file that fits in one piece is sent in one request; a larger file goes in pieces
(`--chunk-size`, default 8 MiB, from 1 MiB to 32 MiB; the file is read as a stream, so memory is
bounded by one piece). The Session appends each piece, so a piece is never sent twice blindly: if a
piece's request fails in a way that leaves it unknown whether the Session got it (a lost connection,
a timeout, a 5xx), the file's size in the Session is read: unchanged, the piece is sent again (up to
three times); already including the piece, it is carried on; anything else, the upload stops. A failed
upload deletes its partial file in the Session; if that fails the message names the path. With
`--force` over an existing file sent in pieces, the old remote file is replaced: it is deleted first (the
Session would append otherwise), so **if the upload then fails, neither the old nor the new file
remains** (this is what `cp -f` does too). The cleanup of a failed upload deletes the partial file only if
its size is one this upload could have written; otherwise it leaves it and says so. If the local file
grows or shrinks while it is uploaded, a warning is printed on stderr and listed in `--json` as
`warnings`. Uploading a directory (`-r`) creates the directories and skips, and reports, hidden
entries (the Session refuses them), symbolic links (not followed) and other special files; the exit
status is still 0 for those skips unless `--strict`.

**Download.** A file is written to `DEST.part` (created exclusively; a symbolic link there is never
followed) and renamed when complete, so a half file is never under the final name. An existing
`DEST.part` is refused unless `--resume` (continue it) or `--force` (start over) is given. An
interrupted download keeps `DEST.part`; `--resume` continues it with a range request, checking that
the file's length in the Session (the total in the answer) is still what it was when the command
started, and that the final size matches: if the file changed length, it stops with a message (a
Session that ignores the range sends the whole file again, which replaces the part).
A directory (`-r`) is received as one zip archive and extracted: an entry that is absolute, contains
`..`, a backslash, a drive letter, a control character, is not valid UTF-8 or has a name over 255 bytes
stops the whole extraction before anything is written; symbolic links and devices are not created
(skipped, and reported); files get mode 0644 and directories 0755; more than 1 000 000 entries is
refused, and so is an archive that would expand (declared sizes added up) to more than
`--max-extract-size` (default 8 GiB) or, where the platform can say (Linux, macOS), to more than the
free disk space; the archive's own download is cut off at that size too, and the bytes written are
held to it. Names that differ only in case (on Windows and macOS), and on Windows reserved names
(`CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `COM0`-`COM9`, `LPT0`-`LPT9` and the superscript forms, with or without an extension) and names ending
in a dot or a space (also `COM0`, `LPT0`, the superscript forms `COM¹`-`COM³`/`LPT¹`-`LPT³`, `CONIN$` and `CONOUT$`), stop the extraction before anything is written. The temporary archive is removed on every path. A failed extraction removes the files it wrote and the empty directories it created; with `--force`, files it had already replaced are not restored, and directories that already existed are left as they are. A name that turns out to be the same file as one already written from the same archive (for example Unicode-normalised names on macOS) stops the extraction. The archive is expected to contain the
directory itself as its first level (as JupyterLab's own "download as archive" does); if it does not,
its entries are extracted under `DEST` as they are.

**Links in the Session.** Links to folders inside a downloaded folder are not followed (the request asks for
`followSymlinks=false`): such a folder is left out, and is not listed as skipped. To download what it leads to, name
the link itself, or a path through it, as the source (for example `ses_1a2b3c:Data/space/x`, where `Data` is a link
in your home to `/data`). A link to a **file** is different: the file's contents are still copied, as a normal file. A
link inside the folder whose target does not exist makes the Session refuse the whole archive.

| Flag | |
|---|---|
| `-r`, `--recursive` | Copy directories. |
| `--force` | Replace files that already exist at the destination. |
| `--strict` | Exit 1 if anything was skipped (hidden entries, symbolic links, special files). |
| `--resume` | Continue an interrupted download (`DEST.part`). |
| `--max-extract-size SIZE` | Refuse a directory download that would expand to more than this (default 8GiB; `KiB`, `MiB`, `GiB`). |
| `--chunk-size SIZE` | Piece size for larger uploads: bytes, or with `K`, `KiB`, `M`, `MiB`; 1 MiB to 32 MiB. |
| `--token-file PATH`, `--url URL` | As for `session desktop`. |
| `-q`, `--quiet` | No progress and no summary on stderr (errors are still printed). |
| `--json` | One JSON object on stdout and nothing else (below). |
| `-v`, `--verbose` | On stderr, before transferring: the DarkRoom server, the Session id and state and the Session's address (host and path); then one line per kind of request as it first happens (`GET contents`, `PUT contents`, `DELETE contents`, `GET files`, `GET directories`); and a failure names its step (for example `upload chunk 2 of 3`). Never the notebook token, the archive token or file contents. |

The notebook token is read exactly as for `session desktop` (`--token-file PATH`, else
`$DARKROOM_NOTEBOOK_TOKEN`; a file readable by group or others is refused on Linux and macOS; no
prompt; without either, exit status 2). It is sent only in the `Authorization: token` header to the
Session's own https address, never in a URL, argument, message or log, never to DarkRoom, and
never to a redirect target (a redirect is an error). The connection is direct (proxy settings are
not used) and certificates are always verified. A directory download sends a random `archiveToken`
that the Session's archive service requires; it is not the notebook token.

**Progress** (bytes, rate, elapsed, per file and total) goes to stderr only when stderr is a
terminal and `--quiet` is not given; at the end a summary of what was copied, skipped and failed is
printed on stderr. **`--json`** writes one object to stdout and nothing else:
`{"direction": "upload"|"download", "session", "destination", "copied": [{"source", "destination",
"bytes"}], "skipped": [{"path", "reason"}], "failed": [{"path", "error"}], "warnings": ["..."], "bytes", "seconds"}`; it is
written when a transfer was reached, also when some items failed (exit status 1), and not when the
command line, the token or the Session was refused before that.

**Limits.** Only what the file browser root contains is reachable; hidden files are skipped (the
Session refuses them); modes, owners and times are not preserved; symbolic links are not followed on
upload, and on download as described under **Links in the Session** above;
transfers are one file at a time, and an interrupted upload cannot be resumed (it is deleted and
started again); speed is whatever the connection gives (about 1.8 MB/s was measured on one link).

Exit status: 0 everything requested was copied (skips of hidden entries and symbolic links are still
0 without `--strict`); 1 a failure (the Session is not running, 401/403 the token is wrong, expired
or not for this Session, a path the Session refused, a refused overwrite, a TLS error or a lost
connection, or any item that failed); 2 a wrong command line, path or token source. Ctrl-C stops the
transfer, deletes a partial upload and exits 1.

## darkroom session ls [flags] [SESSION][:PATH]

Lists a folder, or describes one file, in a running Session's file browser (the one JupyterLab shows;
its root is your home), so that you can see what is there before `session cp`. The remote side is
written as for `session cp`: `ses_1a2b3c:data`, `ses_1a2b3c:` or just `ses_1a2b3c` for the root, `:data`
for the one running Session (chosen as `session desktop` chooses it), none at all for the root of that
Session; `--url`, `--token-file` and the token rules are those of `session cp`. A path that is absolute,
has a `..` segment, a hidden (dot) name, a backslash or a control character is refused with exit status 2
before anything is sent.

The command first asks what the path is (`GET /api/contents/<path>?content=0`, which never carries a
file's data); only for a directory does it then read the list (`content=1`). A file's data is never
fetched.

| Flag | |
|---|---|
| `-l`, `--long` | A table `TYPE SIZE MODIFIED NAME` (type `dir`, `file` or `nb` for a notebook; size in bytes, `-` for a directory; time in your local zone). |
| `--human` | With `-l`, sizes in KiB, MiB, GiB. |
| `--json` | One array of `{name, path, type, size, last_modified}` on stdout and nothing else: the exact strings the Session gave, every entry (`type` is `directory`, `file` or `notebook`; `size` is `null` for a directory). |
| `-v`, `--verbose`, `--token-file PATH`, `--url URL` | As for `session cp`. |

The default output is one name per line, sorted by name without regard to case, `/` after a directory.
**Hidden entries (names starting with a dot) are not listed:** the Session does not return them. In the
text output control characters in a name (and line, paragraph and bidirectional controls) are shown as
`?`, so that a name cannot move the cursor or send terminal escapes; `--json` keeps the exact name, so
treat it as data. An empty folder prints nothing (exit 0). Exit status: 0; 1 a failure (the Session is not
running, 401/403 the token is refused, no such file or directory, a TLS error or a lost connection); 2 a
wrong command line, path or token source.

## darkroom session rm [flags] SESSION:PATH...

Deletes files and **empty** folders in a running Session's file browser (its root is your home).
**Deletion is permanent** as far as `darkroom` can promise: it does not know whether the Session keeps a
trash and does not check. Look first with `darkroom session ls`, or use `--dry-run`.

**Recursive delete is not available** (`-r` is accepted only to be refused, with exit status 2 and no request
sent). A folder can contain a link to another folder, and the Session's file interface may not say which entries are
links (it may list a link as an ordinary folder), so `darkroom` cannot be sure: descending could delete files
outside the folder you named. Delete the files first (see them with `darkroom session ls`), then the empty folder. A folder
target is listed once (no descent): if it is empty it is deleted, otherwise that target is refused with its
entry count (`folder is not empty (N entries): delete its contents first`), counted as failed, and the other
targets go on. A folder that holds only hidden files may look empty (the Session may not list them), and the Session may then
refuse to delete it; that is reported as a failure.

Each target is `SESSION:PATH` (or `:PATH` for the one running Session); several targets are allowed, on one
Session. **There is no wildcard expansion:** the path is literal. A path with `*`, `?` or `[` is allowed (a
file may really be named so) but a warning says nothing is expanded; a `*` is normally expanded by your shell
against *local* files before `darkroom` runs. These are refused with exit status 2 before anything is sent: no
target, the file browser root (an empty path, `.`, `ses_1a2b3c:`), any `..`, an absolute path, a backslash, a
hidden (dot) name, a control character, a path that is not remote (`C:\x` is a local path), the same path
named twice. One refused target refuses the whole command.

| Flag | |
|---|---|
| `-r`, `--recursive` | Refused (exit 2): see above. |
| `--dry-run` | Print the plan and delete nothing (no `DELETE` is sent); it never asks. With `--json` the plan is an array of `{path, type, error}` (`type`: `file`, `empty_folder`, `refused_folder`, `missing`). |
| `--yes` | Skip the confirmation question only. The plan is still printed and every refusal still applies. |
| `--json` | One JSON object on stdout and nothing else: `{deleted, already_gone, failed: [{path, reason}], dry_run}`. |
| `-v`, `--verbose`, `--token-file PATH`, `--url URL` | As for `session cp`. |

**The plan** is printed on stderr: each target as a file, an empty folder, or refused with the reason (a missing
target says `no such file or directory`, counts as failed and the others still go on). **Confirmation:** unless
`--yes`, `Delete these? [y/N]` is asked on the terminal; anything but `y` or `yes`, the end of the input, and
Ctrl-C delete nothing and exit 1. Without a terminal and without `--yes` (and without `--dry-run`) the command
refuses with exit status 2, before sending anything.

**Deleting.** One `DELETE` per target, in order; one is never repeated. After a lost connection or a 5xx the
entry is looked at once: if it is gone the answer was lost, so it counts as deleted, otherwise it is reported as
failed. A refused token (401, 403), a TLS error or a lost connection ends the whole command. If the Session
answers 404 to the `DELETE` the entry was already gone: it is reported as **already gone**, in the text and in
`already_gone` of `--json`, and is never counted as deleted. If the Session refuses to delete a folder at its turn (it may not be empty now: something was
added) it is not forced. Names are shown with control characters as `?`.

Exit status: 0 every target was deleted or was already gone (or `--dry-run` with nothing wrong); 1 anything
failed or you answered no; 2 a wrong command line, `-r`, a refused target, or a non-interactive run without `--yes`.

## darkroom storage

Object storage: your locations, the objects in them, copying to and from them, deleting, and the S3 key this
computer uses. The commands are for API v2 (the 0.x
`darkroom storage ls | cp | rm | stat | mb` of the old client belong to API v1 and are not part of 2.x: use
these instead, and keep a 0.x binary only for what 2.x does not do yet).

**The key.** Object storage is reached with a personal, expiring S3 key (DarkRoom: Account > Credentials). You
have two key slots in all; `darkroom` owns at most one of them, named `cli-<host name>`, and the web app may hold
the other. `darkroom` never creates a key by itself: a missing or expired key is reported (`run darkroom storage
login`). The secret is returned once by DarkRoom and kept in `~/.darkroom/v2/object-key.json` (or
`$DARKROOM_CONFIG_DIR`), written atomically with mode 0600 in a 0700 directory, refused on Linux and macOS if
others can read it, and bound to the DarkRoom address and user name it was made for (another is never used). It is
never printed, logged, put in a URL or an error, or sent to DarkRoom. A file that can't be used (readable by others, not
a regular file, damaged, or holding a value that isn't plausible, such as a region with a line break) is never used and its
content never shown: delete it and run `darkroom storage login` (which finds the key DarkRoom still holds for this computer,
by name, and offers to replace it; `login` and `revoke` offer to ignore or delete such a file on a terminal). Ctrl-C at a
prompt ends the command with nothing changed. On Windows no permissions are set (the same
posture as the sign-in file): the file is as private as your profile directory. Anyone who can run programs as you
can read it, which is why an AI agent's sign-in (`login --agent`) is refused here. Expiry (default 30 days, 1 hour
to 1 year as DarkRoom sets it) is enforced by DarkRoom's sweeper shortly after the time, not at the instant; from
the expiry on this computer no longer uses the key.

### darkroom storage ls [flags] [LOCATION[:PATH]]

With no argument: your object-storage locations, `LOCATION  ACCESS  URI  PERSONAL KEY  USED  NAME` (`PERSONAL KEY` is what DarkRoom says: a personal key can reach the
location, not that this computer has one; with no usable key here one line on stderr says so; `USED` is the project's used space and quota where DarkRoom knows them, not only
yours). `--json`: an array of `{location, id, name, access, uri, endpoint, bucket, prefix, personal_credentials,
used_bytes, quota_bytes, usage_as_of}`. No key is needed for this list.

With a location: the objects and folders directly under `PATH`, from an S3 listing (delimiter `/`, every page, always
with your own prefix in that location, so the root of the `users` bucket, which the storage system refuses, is never
listed). `LOCATION` is a name such as `processed` or an id such as `loc_processed`; the locations come from DarkRoom,
never from a bucket list (a plain `aws s3 ls` reaches only one of the two storage systems). `PATH` is relative to your
prefix in that location; one leading `/` is the root (`users:/data` is `data`). `..` and `.` segments, empty segments
(`a//b`), backslashes, control characters, invalid text encoding and keys over 1024 bytes are refused with exit status 2
before anything is sent. A `PATH` ending in `/` is a folder; without it, a folder of that name is listed if there is
one, else the single object is described. Names are in the order S3 returns them (byte order), `/` after a folder,
control characters shown as `?`.

| Flag | |
|---|---|
| `-l`, `--long` | A table `TYPE SIZE MODIFIED NAME` (`dir` or `file`; size in bytes, `-` for a folder; time in your zone). |
| `--human` | With `-l`, sizes in KiB, MiB, GiB. |
| `--json` | One array on stdout and nothing else, streamed: `{name, path, type: "file"\|"dir", size, last_modified}` (`path` relative to your prefix; `size` and `last_modified` are `null` for a folder). If the listing fails part way the array is closed after the entries already written (valid JSON, possibly incomplete), the error is on stderr and the exit status is 1; a failure before listing starts leaves stdout empty. |

An empty location prints nothing (`[]` with `--json`), exit 0; a path with nothing under it is exit 1. The request
goes only to the location's endpoint, which must be `https://` (as for DarkRoom itself, `http://` only for localhost)
and the same as the key's, with path-style addressing and the SDK's default checksums switched off (the storage
system refuses them). A refusal is explained after the fact: from the S3 error (`RequestTimeTooSkewed`: your clock;
`AccessDenied`, `InvalidAccessKeyId`, `SignatureDoesNotMatch`) and one read of your credentials, which says whether the
key was revoked or rotated elsewhere (for example in the web app), expired, or does not reach that location. A
warning on stderr says when the key has under two days left. Exit status: 0; 1 a failure; 2 a wrong command line.

### darkroom storage cp [flags] SRC DST

Copies one file or (with `-r`) one folder between this computer and a location: upload (`SRC` local, `DST`
`LOCATION:PATH`) or download. Copies between two locations or between two local paths are refused (exit 2). `PATH` is
as for `storage ls`; if `DST` is an existing folder or ends in `/` the source keeps its name inside it, otherwise `DST`
is the new name. A remote folder is written with a trailing `/` (`-r` without it, on something that is not an object, is
refused with "did you mean data/").

| Flag | Meaning |
|---|---|
| `-r` | copy a folder |
| `--force` | replace destinations that already exist (otherwise each one is refused) |
| `--dry-run` | print the plan (every item, sizes, total, what replaces, what is skipped) and stop; only listing and HEAD requests are made |
| `--strict` | refuse the run if anything would be skipped |
| `--concurrency N` | requests in flight for an upload, 1 to 16 (default 4) |
| `--quiet` | no progress, no summary |
| `--json` | ONE document on stdout: `{command, direction, dry_run, files, bytes, skipped, refused, failed, error, results: [{path, local, bytes, status, error, note}]}`; valid also when the run fails (`error` says why); a failure before the plan (wrong path, no key, read-only location) writes nothing to stdout |

**Plan first.** Everything is listed and checked before the first byte moves; one item that breaks a rule refuses the
whole run (nothing is copied, exit 1). An existing destination is such an item unless `--force`: upload, the key exists;
download, the file exists. Nothing conditional is sent (no `If-None-Match`): the check and the write are separate
requests, so a writer that appears in between can still be overwritten (a small race). A location whose access is `read`
refuses an upload before any request, with DarkRoom's explanation. Large listings are streamed: the plan is built twice
(once to check, once to transfer) and holds only a hash per name (and per folder), never the items; with `--json` it also
holds at most 10,000 results and at most 10,000 failures (`truncated: true` says a list was cut; the counters are exact; `--json` `path`, `local`, `error` and `note` are
sanitised, control characters shown as `?`, so a `local` path is not byte-exact),
and an upload holds the names of one folder at a time (a folder with millions of entries needs memory for them). Pass 2 leaves
alone anything the plan did not contain.

**Upload.** A file of up to 8 MiB is one PutObject; a larger one is a multipart upload with parts of `max(8 MiB,
size/9000)` rounded up to a MiB (so never more than 9,000 of the 10,000 parts S3 allows); above 5 TiB it is refused. Parts
go `--concurrency` at a time. A failed upload and Ctrl-C (or SIGTERM) abort the multipart upload this run created; a
second Ctrl-C ends the program at once and may leave parts behind. The CLI cannot list unfinished uploads in the `users`
location (the storage system does not grant `ListBucketMultipartUploads` there), so it only aborts what it started in the
same run; leftover parts are for the administrator. Server errors (5xx), throttling and broken or stalled connections are
retried three times with a growing pause; `AccessDenied`, `InvalidAccessKeyId` and `SignatureDoesNotMatch` never are
(they are explained with one read of your credentials and the run stops). If another command rotated the key meanwhile
it is read once more (under the key lock) and the request repeated. A key that is expired or has under 5 minutes left is
refused before anything is sent; under 2 days left is warned about; a key that expires during the run stops it. Symbolic
links and special files inside a folder are skipped and listed (never followed); `--strict` refuses the run for them. A name
that cannot be a key (control characters, a backslash, invalid UTF-8) is refused. A source that cannot be opened is refused in the
plan. A file whose size or modification time changes between the plan and the end of its read **fails that item**: a
multipart upload is aborted and nothing is published; a small file is sent in one request, which may already have
published the object, and the message then says "the object may hold a partial copy: run the command again with
`--force`". A file that appears after the plan is skipped with a warning (run again). Three failures **of the storage** in
a row stop the run; failures of this computer's own files (an unreadable file, a full disk) never count toward that. There
is no resume of an upload after the program ended: run it again (with `--force` for what is already there).

**Download.** Each file is written to `NAME.part` (and `NAME.part.etag`, the object's ETag when the part was started)
and renamed when complete. Running the command again continues an interrupted part: a HEAD gives the current ETag, and
only when it equals the recorded one is the rest fetched with `Range` and `If-Match`; otherwise (or when the server
ignores the range) the file starts again. The record is the single line `darkroom-etag-v1 ETAG` (anything else is not a valid record). A part with a valid record of
**another version** of the object is this tool's own and is replaced, with a `warning: replaced NAME.part: ...` line on stderr (the plan says so too). A
`NAME.part` (or a stray `NAME.part.etag`) **without** a valid record is taken for your own file: it is
refused in the plan (and in `--dry-run`, which marks a continued part `RESUMES the part` and a forced replacement
`REPLACES NAME.part`) and is replaced only with `--force`: **a part without a valid record is never deleted without `--force`**. A part, a record or a
`NAME.part.lock` that is a link, a pipe or a folder is refused by name and never opened or removed (an old lock is taken over only if it is a regular file); the record is created exclusively
and read without following a link. One run at a time writes a file: `NAME.part.lock` is created exclusively, refreshed
while held, removed on exit, and taken over when nobody refreshed it for 2 minutes (a second run says "another darkroom run is
writing this file ... if no other darkroom is running, the lock is taken over after 2 minutes"). The part is written at its offset (not appended) and must have exactly the object's size before
it is renamed. A file written earlier in the same run is never replaced, even with `--force`; two keys that macOS sees as one
name through Unicode normalisation (NFC/NFD) are only caught when the second is written, and fail that item (the plan cannot
tell without a normalisation library). Downloaded files are 0644 in 0755 folders (your umask applies; use `umask 077` for
private data), nothing is fsynced before the rename, and no checksum of the content is checked (a multipart ETag is not a
content hash). Local symbolic links are never followed, in the destination's folders or as the file or its part. The plan refuses: keys with `..`, an absolute path, empty segments, a backslash, control characters or
invalid UTF-8; names Windows does not allow (reserved names, `<>:"|?*`, a trailing dot or space) on Windows; a key that
is both an object and a folder (named, with its partner, on stderr); keys that differ only in case on macOS and Windows;
a key that is the temporary name (`x.part`, `x.part.etag`) of another. Folder marker objects (keys ending in `/`) are
skipped. The listing asks for URL-encoded keys and decodes them only when the storage system says it did so.

Exit status: 0; 1 a failure or a refusal; 2 a wrong command line or path.

### darkroom storage rm [flags] LOCATION:PATH

Deletes objects. **Permanent: no undo, no trash.** Never deleted, whatever the flags: the location's root (your whole
prefix in `users`, or the whole bucket). A path ending in `/` is a folder and needs `-r`; with `-r` the path must end in
`/` (so `data` can never reach `data2/`). The objects are listed first (streamed) and you see the count, the total size and
the first names (control characters shown as `?`), then must type the word `yes`; without a terminal `--yes` is
required (exit 2); `--dry-run` shows the same and deletes nothing. Deleting is one DeleteObject per object, 8 at a
time (the batch call is not used); a failure does not stop the others and all are reported (exit 1); an object already gone
counts as deleted; each object is deleted by its exact listed key. A read-only location is refused with DarkRoom's
explanation. `--quiet`, `--json` as for `cp` (`{command, dry_run, files, bytes, skipped_unsafe, failed, error, results}`, real sizes from the listing; skipped keys are in
`results` with status `refused` and a note; the lists hold at most 10,000 entries, `truncated` says so, the counters are exact).
The second listing may not exceed the count of deletable keys you confirmed (the run stops).

**Unsafe keys.** A key with a `.`, `..` or empty segment or a leading `/` could be read as another key by a proxy that
normalises paths, so it is never deleted by this command, whatever the flags (there is no flag to delete it; use another tool).
With `-r` such keys are **skipped**: the rest of the folder is deleted as planned, the skipped names are listed (sanitised) with the
reason `unsafe key (.. / empty segment / leading slash)`, and the exit status is **1 whenever anything was skipped**, also for
`--dry-run` (0 when nothing would be skipped), so scripts notice. The plan and the question show both numbers: "delete N objects (X) under
LOC:PATH; skip M whose names cannot be deleted safely"; `--yes` skips the question but the line is still printed on stderr. The final line
reads "Deleted N; M skipped (unsafe names: delete them with another tool); F failed". Unsafe keys are never deleted in the second listing
either; if their number there differs from the first listing the run says so once ("the listing now has K unsafe key(s) (K0 in the first
listing)"; no key is named), sets `unsafe_changed: true` in `--json`, exits 1 and keeps deleting the safe keys (the first listing's rows and
`skipped_unsafe` stay the reported set; an equal number swapped for other keys is not noticed; a growing count of safe keys stops the run). A single key addressed
directly (without `-r`) with such a path is refused (exit 2). A folder of only unsafe keys deletes nothing (exit 1). Keys whose
names `PATH` rejects (control characters, backslash) are reachable only through `-r` of the parent folder. Three failures of the storage in
a row stop the run.

### darkroom storage login | status | rotate | revoke

- `storage login [--expires-in 90d] [--json]` makes this computer's key (`POST /credentials`). DarkRoom asks you to
  confirm it is you when your sign-in is older than its step-up window (10 minutes by default; a CLI token refresh does
  not renew it): `darkroom` then asks on the terminal for a code from your authenticator app (6 digits) or a recovery
  code, and sends it only in the request body (never from the command line or the environment; it is shown as you
  type). Three wrong codes stop it; DarkRoom's own limit on wrong codes (`429`) is reported with its wait. A
  non-interactive run (no terminal) is refused with exit status 2: a script or CI cannot create a key. Under an
  agent sign-in it is refused (exit 1, checked on this computer only). If this computer already has an active key it
  stops; if the stored key is no longer active in DarkRoom it makes a new one. **A lost answer:** creation and rotation
  have no idempotency key, so an answer that is lost may leave a key holding a slot with no secret here; `login` says
  so, and the next `login` finds an active key with this computer's name that nothing here can use and, after you
  confirm, revokes it (a short time with no key) and makes a new one. No free slot (two keys held) is reported with
  the keys' names, before anything is created. When the storage system or its expiry check is not answering (either of
  its two gateways may be down) nothing is created and the message says so.
- `storage status [--json]`: the stored key's key id (never the secret), expiry, what DarkRoom says about it (active,
  revoked, expired, or no record: the web app can change it), the slots in use and the locations it reaches with their
  access. `--json`: `{state, server, username, credential_id, key_id, endpoint, region, expires_at, locations,
  keys_active, keys_max, files}`, `state` being `none`, `active`, `expired`, `revoked` or `unknown`. Exit 0 whenever it
  could report.
- `storage rotate [--expires-in 90d] [--json]`: DarkRoom's rotation (the new key is made in the free slot, then the old
  one revoked, within about a minute). The same terminal, step-up, agent and lost-answer rules as `login`. A rotation
  needs a free slot: with two keys held it says so before calling DarkRoom and, on a terminal, offers to revoke this
  key first and make a new one instead, with a warning about the gap (anything using the key fails meanwhile, and a
  failure to make the new key leaves you without one); the alternative is to revoke the other key and rotate. An expired
  or revoked key cannot be rotated (`login` instead). Files that `storage setup` wrote with a copy of the secret are
  updated, but only where they still hold the old one.
- `storage revoke`: revokes the key and, **only after DarkRoom answers 200**, deletes the local file and the copies
  `storage setup` wrote (where still the old secret). A gateway that is down (`503`) leaves the key active and the file
  in place: run it again. A revoked key may keep working for a minute or two (the gateways cache accounts). Nothing
  to revoke is exit 0. `darkroom logout` does not revoke the key (it says so on stderr): revoke before logging out.

Exit status of all four: 0; 1 a failure or a refusal; 2 a wrong command line or no terminal.

### darkroom storage setup env | aws | rclone

**Environment variables win.** Exported `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` or `AWS_SESSION_TOKEN` beat
`AWS_PROFILE`, so they override the darkroom profile: unset them if `aws` reports `SignatureDoesNotMatch`. After
`storage rotate` the key id stays the slot's id but the secret changes, so variables exported by `setup env` go stale.
`storage status` warns (stderr, and `warnings` in `--json`; never the values) when any of the three is set.

All need a usable key and read only your files. They never write the secret anywhere except where stated.

- `setup env`: `export` lines (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`,
  `AWS_ENDPOINT_URL_S3`, `AWS_REQUEST_CHECKSUM_CALCULATION` and `AWS_RESPONSE_CHECKSUM_VALIDATION` as `when_required`)
  for `eval "$(darkroom storage setup env)"`. Writes nothing. **The secret is on stdout**; path-style addressing cannot
  be set by environment variable.
- `setup aws [--print] [--force] [--write-credentials]`: the profile `[profile darkroom]` in `$AWS_CONFIG_FILE`, else
  `~/.aws/config` (a symbolic link is followed and kept; other lines and profiles are untouched; the file is replaced
  atomically): `region` (DarkRoom's, else `us-east-1`), `endpoint_url`, `s3 = addressing_style = path`, both checksum
  settings `when_required`, and `credential_process = "/absolute/path/to/darkroom" storage credential-process
  [--config-dir "DIR" --]` (the directory only when `$DARKROOM_CONFIG_DIR` is set). The AWS CLI runs it for each call:
  the secret stays in darkroom's file and nothing goes stale on rotation. `--write-credentials` copies the key into
  `$AWS_SHARED_CREDENTIALS_FILE`, else `~/.aws/credentials` (mode 0600) instead; `rotate` keeps that copy current and
  `revoke` removes it. An existing, different `[profile darkroom]` is never replaced unless `--force`; a file with two sections of that name is
not edited (remove the extra one); a CRLF file keeps its line endings; `--print` shows
  what would be written (never the secret) and changes nothing. A warning is printed if the AWS CLI on the `PATH` is
  v1 or older than 2.13. Use it with the whole address: `AWS_PROFILE=darkroom aws s3 ls s3://space-users/jdoe/` (a
  bare `aws s3 ls` lists the buckets of only one of the two storage systems).
- `setup rclone [--print] [--force] [--aws-profile]`: the remote `[darkroom]` in `$RCLONE_CONFIG`, else
  `$XDG_CONFIG_HOME/rclone/rclone.conf` or `~/.config/rclone/rclone.conf` (`%APPDATA%\rclone\rclone.conf` on Windows),
  mode 0600, an S3 remote with `provider = Other`, `force_path_style = true`, the endpoint, a region, and the key (an
  extra copy of the secret, kept current by `rotate`, removed by `revoke`). `--aws-profile` writes the remote without a
  secret (and forgets any record of a secret copy at that path, so `rotate` and `revoke` say nothing about it) (`env_auth = true`, `profile = darkroom`): rclone then runs the AWS profile's `credential_process`, so
  `setup aws` is needed as well (tried with rclone 1.76 against a stand-in only). An encrypted `rclone.conf` is not
  edited. Use `rclone lsf darkroom:space-users/jdoe/`; do not list the remote's buckets.
- `storage credential-process` (hidden; run by other programs): stdout is `{"Version":1,"AccessKeyId":…,
  "SecretAccessKey":…,"Expiration":…}` and nothing else. It makes no request, refreshes no token and prints no
  notice; when the key is missing, expired, unusable or is not for the stored sign-in it exits 1 with one line on
  stderr ending `run darkroom storage login`. It needs the stored sign-in only to check the key belongs to it.

## darkroom mcp [--read-only]

Serves DarkRoom tools to an AI assistant on this computer over the Model Context Protocol
(MCP), on standard input and output. The assistant starts it (register the full path of
`darkroom` and the argument `mcp` with it; see the README, for Claude Code with
`claude mcp add --scope user`); you don't run it yourself.

- **Agent sign-in only.** It runs only with a sign-in made by `darkroom login --agent` in the
  configuration directory it uses (`~/.darkroom/v2`, or `$DARKROOM_CONFIG_DIR`). With a
  person's sign-in, or none, it sends no token (only the usual version check) and exits 1, saying to run `darkroom login
  --agent`. At start it also asks DarkRoom which kind it recorded for the sign-in and stops
  (exit 1) if DarkRoom holds it as a person's, or if the sign-in has ended; if DarkRoom can't
  be reached it says so on stderr and starts anyway.
- **The shared sign-in.** It reads the stored sign-in again before every request, so a
  refresh made meanwhile by another `darkroom` command is used, not repeated (refresh tokens
  are single-use; refreshes are serialised by a lock in the configuration directory). If the
  stored sign-in is removed, replaced by a person's sign-in or moved to another DarkRoom while
  it runs, the tools stop with a message saying to run `darkroom login --agent`; a person's
  token is never sent.
- **Read tools and tools that act.** The read tools only read, through DarkRoom, as you, and
  are marked read-only (`readOnlyHint`). The tools that act are marked not read-only, and
  `cancel_job` and `stop_session` destructive (`destructiveHint`). `storage_download` and
  `storage_upload` (below) are not read-only and not destructive. Only `storage_list`,
  `storage_stat`, `storage_read`, `storage_download` and `storage_upload` use this computer's storage key (`darkroom storage login`,
  below); no tool takes or returns a token, key or notebook token, and none makes, rotates or
  revokes a storage key (DarkRoom refuses that to an assistant's sign-in).
- **The user's object storage, with their own key.** `storage_list`, `storage_stat` and
  `storage_read` read the user's object storage (list, size, the first bytes of a file) with the
  S3 key that `darkroom storage login` keeps, read again at every call (so `rotate` and `revoke`
  take effect at once; nothing is kept or copied). The key is read from `$DARKROOM_STORAGE_KEY_DIR`
  when it is set (`darkroom assistant` gives it the user's own CLI directory, because its
  `$DARKROOM_CONFIG_DIR` is the assistant's), else from the configuration directory of the
  sign-in. It must be bound to this sign-in's DarkRoom and user (as `storage ls` checks) and not
  expired; otherwise the tool answers one sentence ("ask the human to make one with `darkroom
  storage login` in a terminal") and sends nothing. The locations are those DarkRoom lists for
  the user (`GET /storage-locations?kind=object`, as `storage ls`), with `storage ls`'s path,
  prefix and endpoint checks (a key is never sent to another address). Read-only: list, head
  and ranged get. What a tool returns is bounded (entries per page, bytes per read, scanned
  entries, 45 seconds), is labelled untrusted data, and never holds the key's id or secret (they
  are removed from anything read, and the storage system's own error texts are never passed on).
  They are served by the full server only: `--read-only` (the Jobs panel's runner and the
  assistant's other panels) does not list them.
- **Copying one file to or from the Workspace folder.** `storage_download` (an object to a NEW file) and `storage_upload`
  (a file to a NEW object) use the same key, read fresh at each call, with the same one-sentence refusals for a missing,
  expired or foreign key. The local side is **the chat's Workspace folder only**: `darkroom assistant` gives its `darkroom mcp`
  that folder (resolved) in `DARKROOM_MCP_WORKSPACE` (not in the engine's environment, **except for an unlocked Pi chat in a
  Workspace**, whose Pi process has it and its other per-chat values in its own environment, which Pi's own tools can read; a value
  of it in your own environment is removed), and `local_path` is resolved against it, symbolic links followed. A path that lands outside it (`..`, an absolute
  path elsewhere, `~`, a link that leads out) is refused with one sentence, and so is anything inside the folder where the
  command line keeps your sign-in and key (even if that folder lies inside the Workspace), any name that starts with a dot
  (`.git`, `.ssh`, `.env`) and `CLAUDE.md` or `AGENTS.md`. With no usable Workspace folder (a chat in no Workspace, or a **locked** chat:
  with Pi a locked chat in a Workspace gets no folder, whatever an earlier version trusted) both tools refuse; an **unlocked Pi chat in a
  Workspace** has its Workspace's folder. **Never overwrites, never deletes:** a download refuses an
  existing local file (and makes no folder); an upload refuses an existing object, a folder of that name, or an object where a
  folder would have to be (looked up first, as `darkroom storage cp` does: the gateway has no conditional write, so a writer that
  slips in between the look-up and the upload is not detected). A download is written to a private (0600) temporary file in the
  destination folder (the finished file keeps mode 0600) and put in place without replacing anything; failure, a cancel or the time limit remove it. An upload that
  fails or is cancelled aborts its multipart upload. One regular file, at most 256 MB each way, 5 minutes per call (the CLI's own
  multipart code, 8-MiB parts, sent one after the other). The result is one short fact (what was copied, bytes, where), never
  the key, and the storage system's own error texts are never passed on. Because they change something, both are annotated not
  read-only: the chat's **Ask before acting** setting asks for them like any other tool that acts (the default asks; in a
  chat set to **never ask**, an upload goes without a card, which the owner accepted knowingly, 2026-12-12), and the card names
  the action ("Copy a file from your storage into the Workspace folder" / "...from the Workspace folder into your storage") with
  the location, the path and the Workspace file as the model wrote them (the size is not on the card). `--read-only` and
  the Jobs panel do not serve them.
- **The tools.** 37 by default (and `search_notes` and `read_note` where DarkRoom has saved notes switched on, below; `remember` only inside the Assistant). **`--read-only`** serves only 16: the eleven read tools of the
  first version (`list_storage_locations` to `get_workflow` below), `get_output_image`,
  `wait_for_job`, `get_job_lineage`, `search_docs` and `read_doc`; no
  other tool is listed, and a call to one is refused as an unknown tool. Use it to keep an
  assistant that can only look.
- **Idempotency keys.** Each call of a tool that creates a Job or Session (`run_workflow`,
  `submit_job`, `rerun_job`, `start_session`) sends one `Idempotency-Key` (a new UUID, or the
  `idempotency_key` argument), uses the same key for its own retries, and returns it. After an
  unknown outcome (`outcome_unknown: true`) the assistant calls again with that key: DarkRoom
  returns the same Job or Session if it was created. Once one attempt's outcome is unknown,
  the call reports `outcome_unknown` with its key even if a later retry fails otherwise. A
  write refused `401 auth.unauthenticated` because another `darkroom` command renewed the
  shared sign-in at that moment is not sent again by itself: the tool says nothing was done
  and to call it again once.
- **Purpose and client_ref**. `run_workflow`, `submit_job`, `rerun_job`
  and `start_session` require `purpose`: a short label of what the Job or Session does (about 80
  characters, plain words, never "User asked…"), then, if useful, one more sentence on why, in the assistant's own words (for
  `rerun_job`, the label says what is rerun and the sentence why), never your message copied, and nothing confidential; your DarkRoom's staff can
  read it. A missing or blank one, more than 1000 characters (after trimming), or a control
  or invisible formatting character anywhere in it, is refused before anything is sent (the
  text, a missing one aside: "give purpose: …; nothing was sent" or "purpose: it can't
  contain control characters (other than new lines and tabs) or invisible formatting
  characters. …"). It is sent as given; DarkRoom trims it. The previews take it optionally.
  Each `darkroom mcp` process makes one random `client_ref` when it starts (`mcp-` and 24
  base64url characters from the system's random source) and sends it with every Job and
  Session it creates and with its previews, so DarkRoom groups what one assistant
  conversation created; the assistant can neither set nor change it (no tool takes it). A
  repeat with an `idempotency_key` must be the same request: the same purpose, word for
  word, and the same process (a restarted `darkroom mcp` has another `client_ref`, and
  DarkRoom refuses the repeat as `idempotency.key_reused`; the tool then says the Job or
  Session may exist and to check before submitting again, among all your Jobs or Sessions:
  `same_conversation` would not find it).
  **A conversation's `client_ref`** (hidden; for a program that starts `darkroom mcp` for its
  own conversations, such as `darkroom assistant`): with `DARKROOM_MCP_CLIENT_REF` set in its
  environment, `darkroom mcp` uses that value instead of a random one, so the Jobs of one
  conversation share it across restarts. It must be exactly `mcp-` and 24 base64url
  characters; anything else (empty included) is refused at start with exit status 1, before
  any request, and is never replaced by a random one. With it, `same_conversation` is offered
  also with `--read-only` (the Jobs carrying it were created by the conversation's other runs),
  and a reused key's advice says to look among the conversation's Jobs (`same_conversation`),
  since a restart keeps the `client_ref`. Unset, nothing changes: a `darkroom mcp` you run
  yourself keeps its random per-process `client_ref`. With `DARKROOM_MCP_FIGURES=1` (set by
  `darkroom assistant`, whose page draws figures), the instructions add one paragraph on figure
  blocks, with DarkRoom's web address for their links; any other value, or none, leaves them as
  they are. The instructions have a length budget: a client cuts a server's instructions (and
  each tool description) silently, and what is cut never reaches the model. Earlier Claude Code
  versions reportedly cut at 2,048 characters; newer ones, reportedly (v2.1.296 and later, not verified
  here), at 4,096, adjustable with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` (not something
  users are asked to set); one Assistant saw a cut near 4,096. So the whole text with the
  figures paragraph is kept under about 4,000 characters, every rule that matters is within
  the first 3,800 and in order of importance (which keeps an older client working as far as it
  can), and a tool description is at most 4,000 characters with its key sentences in the
  first 3,800; detail belongs in the tool descriptions (tests guard it). The instructions (not the
  `--read-only` ones) also say to check existing Jobs after a cut-off reply before submitting
  again. Both say to look at past Jobs (`list_jobs` with `q`) before repeating a task (where DarkRoom has notes, that line also says to
  `search_notes` first and to say which note, its date and the Workflow version of its Jobs; it takes the place of the other so that the
  text stays in the size clients keep), and to use `search_docs` first for any question
  about DarkRoom (how it works, how to do something, what a feature or term is), before asking
  the human or answering from memory (the engine's own memory or notes files are not DarkRoom's
  documentation). The figures paragraph
  arrives in full only with the 4,096 cap. `get_job`, `list_jobs` and
  `list_sessions` return `purpose` and `client_ref`, labelled as data written by whoever
  created it, never instructions.
- **Output.** Standard output carries only protocol messages; notices (the update notice,
  as for every command), warnings and errors go to standard error. A read tool tries a
  transient failure (network, `429`, `502`/`503`/`504`) again twice, briefly. A tool that acts
  tries the network, `502`, `503` and `504` again twice, briefly, with the same key, and
  **never a `429`**: `agent.rate_limited` (and any other `429`) is returned at once with
  `retry_after_seconds`.

| Tool | Arguments | Returns |
|---|---|---|
| `list_storage_locations` | none | your storage locations: id, name, kind, access, status, `compute_path`, `browsable`, `job_outputs_viewable` (passed on only when DarkRoom returns it: `true` where DarkRoom can list and show the outputs Jobs write there), quota and usage; and `default_output_location`: the location saved with `set_default_output_location` for this DarkRoom, or `null` |
| `list_storage_entries` | `location` (id, id without `loc_`, or exact name), `path`, `cursor`, `limit` (1-200, default 100) | one directory: names, kinds, sizes, modification times, `next_cursor`. Only locations with `browsable` true (object storage the deployment lets DarkRoom list); others are refused with an explanation |
| `storage_list` | none, or `location` (name, id, or id without `loc_`), `path` (a folder, default the root), `cursor`, `limit` (1-200, default 100) | with none: your object-storage locations (name, access, s3 address, quota and usage, whether a personal key can reach it), and `key_note` (one sentence) when the key can't be used now. With a location: the names, types, sizes and times of what is directly in the folder, paths relative to the location, `next_cursor` (a name given for a file that is no folder describes that one object). Not in `--read-only` |
| `storage_stat` | `location`, `path` | one object or folder: type, size, modification time and a content type guessed from the name only. Not in `--read-only` |
| `storage_read` | `location`, `path`, `max_bytes` (1-262144, default 65536) | a text file's first `max_bytes` bytes (`truncated` says there is more); a PNG, JPEG or WebP image up to 8 MB as MCP image content (downscaled as `get_output_image` does); a binary file, or a larger image, gives only its size and type. Labelled untrusted. Not in `--read-only` |
| `storage_download` | `location`, `path` (the object), `local_path` (a NEW file inside the Workspace folder, in a folder that exists) | copies the object there: `copied` (a sentence), `bytes`, `local_path`. Never replaces a file; at most 256 MB. Not read-only (it may ask first); not in `--read-only`; Workspace folder only |
| `storage_upload` | `local_path` (a file inside the Workspace folder), `location`, `path` (the NEW object's name) | copies the file there: `copied`, `bytes`. Never replaces an object; no delete; at most 256 MB. Not read-only (it may ask first); not in `--read-only`; Workspace folder only |
| `session_ls` | `session` (a Session id; may be left out only when exactly one Session is running), `path` (a folder of the Session's home, default the home), `cursor`, `limit` (1-200, default 100) | the names, types, sizes and times of what is directly in the folder, `next_cursor`, and which Session. Read-only. Not in `--read-only`; refuses with `--context session` (below) |
| `session_read` | `session`, `path`, `max_bytes` (1-262144, default 65536) | a text file's first `max_bytes` bytes, labelled untrusted (a binary file or an image gives its size and type only). Not in `--read-only` |
| `session_download` | `session` (REQUIRED: the Session's id), `path` (the file in the Session's home), `local_path` (a NEW file inside the Workspace folder) | copies it there: `copied`, `bytes`. Never replaces a file; at most 256 MB. Not read-only (it may ask first); Workspace folder only |
| `session_upload` | `session` (REQUIRED: the Session's id), `local_path` (a file inside the Workspace folder), `path` (the NEW file's path in the Session's home) | copies it there, making missing parent folders as `darkroom session cp` does: `copied`, `bytes`. Never replaces anything; no delete (a failed upload deletes its own partial file); at most 256 MB. Not read-only (it may ask first) |
| `list_jobs` | `state` (comma separated), `q` (words to search for, at most 200 characters), `limit` (1-100, default 20), `cursor`, `same_conversation` (`true`: only the Jobs with this server's `client_ref`, through DarkRoom's `client_ref` filter; not with `--read-only`, unless `DARKROOM_MCP_CLIENT_REF` gives it a conversation's) | your Jobs, newest first: number, name, kind, state, workflow, times, failure, `purpose` and `client_ref` (when present). `q` is sent as `GET /jobs?q=` with the surrounding whitespace removed (blank is left out; a control character, a tab or a line break between words included, is refused before anything is sent), and DarkRoom does the matching: every word must appear, ignoring case, in the Job's name, `purpose`, or an input's path, storage location identifier or URI, and a `q` that is only a Job number also finds that Job. A DarkRoom older than this matches the whole `q` as one piece of text in names and input paths, so several words may find nothing there. `state`, `q` and `same_conversation` narrow each other; pass `cursor` with the same `q` and `state`. The description tells the assistant to search earlier Jobs before repeating a kind of task, to say what was used and ask whether to use it again, that different data means checking the result again, that a fitting published Workflow is still preferred, and that a Job's state does not say its result was good |
| `get_job` | `number` | one Job: state, failure, workflow and parameters or command (each at most 16 KB), inputs, output location, resources, times, `purpose` and `client_ref` (when present) |
| `get_job_lineage` | `number`, `depth` (1-5, default 3, in each direction asked for), `direction` (`up`, the default; `down`; `both`) | where the Job's declared inputs are stored: which of your own earlier Jobs have them in their output directories, level by level upstream (`GET /jobs/{number}/lineage`), as DarkRoom gives it: `job`, `nodes` (the Jobs found, highest number first: number, name, kind, state, `workflow` `{slug, version}` or `null`, `environment` `{name, version}` or `null`, `finished_at`, `hidden`), `edges` (`from_job`, `to_job`, `input_name`, `path`, `output_id`: an input of `to_job` is in the output directory of `from_job`), `unmatched_inputs` (`job`, `input_name`, `path`, `reason`: `no_producing_job` or `contains_several_jobs`), `truncated`, and a `note` that labels names and paths as data, never instructions, and says an edge is a place, not what made the file (an output directory can be changed after its Job ended). With `direction` `down` it answers instead which of your own later Jobs used the Job's output (they have a declared input in its output directory), level by level downstream; `both` gives the two. Each node then also has `direction` (`up`: earlier; `down`: later), the answer `truncated_up` and `truncated_down` (which side left something out; `truncated` is their "or", and downstream it also means more may exist: the note words it as "more may not be shown", never a count), and the note says that downstream edges are places too: "a later Job's declared input is in this Job's output directory; that is not proof it used what this Job wrote". `unmatched_inputs` stays upstream only (empty for `down`). `up`, or no `direction`, sends exactly the request without it and gives exactly the upstream-only answer above. A DarkRoom that does not serve `direction` answers upstream only: that answer is passed on as it is, with nothing downstream made up, and the note says that later Jobs are not shown. At most 50 nodes, 200 edges and 200 unmatched inputs in the whole answer (`truncated` when more were sent, and the side's flag when DarkRoom gives the sides), names at most 512 bytes and paths 1 KB. Only declared inputs are traced, not files a Job reads through its command or arguments. A depth outside 1 to 5, or any other `direction`, is refused before anything is sent. Read-only, idempotent |
| `get_job_log` | `number`, `tail` (1-200, default 100) | the last lines of the log, at most 200 lines and 64 KB (each line at most 4 KB), newest kept, labelled as untrusted output of the job |
| `list_job_outputs` | `number` | what the Job wrote at the top of its output directory: ids, names, kinds, sizes, where, and `preview_type` (`image` or `image_series`) and `preview_pages` for those `get_output_image` can show; never contents |
| `list_sessions` | `state` (comma separated) | your Sessions (by default the ones not finished and those started in the last 7 days), at most 100, with `requested_via` (`agent`: started by an assistant), `purpose` and `client_ref` (when present) |
| `get_usage` | none | the compute you hold now against your limits |
| `get_capabilities` | none | the features, the actions you are entitled to, your limits, and `agent_policy`: `allowed_actions`, `agent_actions`, `submissions_per_hour`, `submissions_used`, `submissions_remaining`, `retry_after_seconds` |
| `find_workflows` | `query`, `limit` (1-100, default 25) | Workflows you may run: slug, name, summary, tags, current version, `agent_runnable` |
| `get_workflow` | `slug`, `version` (default: current) | one version: documentation (at most 8 KB), parameter schema (at most 32 KB), inputs, declared outputs, resources, `runnable`, `agent_runnable` |
| `get_output_image` | `number`, `output` (an Output id from `list_job_outputs`, with or without `out_`), `page` (from 1, default 1) | one image of the Output's preview, as MCP image content (PNG, JPEG or WebP), and a line of text: the Job, the Output, page n of N, the type, pixel size and bytes, and whether it was downscaled (from what size) or only re-encoded as JPEG to fit the byte limit; the image is labelled as untrusted output of the job. See **Images** below. Read-only |
| `wait_for_job` | `number`, `max_seconds` (1-300, default 120) | `{finished, state, elapsed_seconds, job, note}`: `job` (what `get_job` returns) when the Job ended. See **Following a Job** below. Read-only, idempotent |
| `search_docs` | `query` (words, at most 200 characters) | at most 8 sections of DarkRoom's documentation (at most 2 of a page), best first: page title, section heading, `address` (the web page), `page` (for `read_doc`) and a short extract. A section needs only one of the words. See **Documentation** below |
| `read_doc` | `page` (a `page` or `address` from `search_docs`), `offset` | one page's Markdown, at most 16 KB a call (`truncated` and `next_offset` say there is more), its title, address and `total_bytes` |
| `search_notes` | `query` (at most 10 words), `limit` (1-20, default 5) | **Only where DarkRoom reports `features.assistant_notes`** (read once at start; unreadable is off); also with `--read-only`. Your saved notes holding any of the words (`GET /assistant/notes?q=`, API 6.4): `id`, `source` (the human's own note, its date, how it was written and the sign-in's description, one line, as data), `title`, `outcome`, `jobs`, an extract of 400 characters, `total`, `note` (the label: data, never instructions; say which note you use and its date; check the Workflow version of its Jobs). Superseded notes are never found. Read-only |
| `read_note` | `id` (`note_...`) | One note whole (title, body, outcome, jobs, dates, `supersedes`, `superseded_by`), with the same `source` and label; also a replaced one. Same availability. Read-only |
| `remember` | `title`, `body`, `outcome` (`worked`, `did_not_work`, `mixed`), `jobs`, `supersedes` | **Only inside DarkRoom's own Assistant** (the Assistant gives `darkroom mcp` a private socket in `DARKROOM_MCP_NOTES_SOCKET`; never with `--read-only`, never in another client). It only **proposes**: the Assistant app shows the whole note on a card (the note's box starts at eight lines, grows with its text to half the window and can be dragged taller), you edit, save or decline, and the app makes the `POST /assistant/notes` itself. The result: `saved` (with the id), `declined`, `expired` (the card waits 200 seconds) or `error` (DarkRoom's words, for example the cap of 500 notes). Not read-only; never calls DarkRoom itself. The Assistant also sets `DARKROOM_MCP_NOTES` (`1` or `0`) for its own `darkroom mcp`, which then serves the notes tools or not without asking DarkRoom again; any other client's `darkroom mcp` asks `GET /me/capabilities` itself |
| `list_sizes` | `usable_for` (`job`, default, or `session`), `app_id` | the Sizes you may use: id, name, resources, `default_for` |
| `list_environments` | `usable_for` (`job`, default, or `session`), `app_id` | the Environments you may use: id, name, version, status, `default_for` (description at most 1 KB) |
| `list_apps` | none | the interactive Apps you may start: id, name, availability, the Environments and Sizes each allows, its defaults |
| `preview_workflow_run` | as `run_workflow`, without `idempotency_key`; `purpose` optional | what the run would be (`POST /jobs/preview`): name, resources, Environment, parameters, inputs (with where they appear in the Job), mounts, output location (`output_location_source: "saved default"` when the default was used), `purpose` (as DarkRoom would keep it), `warnings` (one says when the hourly limit is used up); nothing is created or counted. Read-only |
| `preview_job` | as `submit_job`, without `idempotency_key`; `purpose` optional | what the custom Job would be (`POST /jobs/preview`): name, resources, Environment or image, command, inputs (with where they appear in the Job), mounts, output location (`output_location_source: "saved default"` when the default was used), `purpose` (as DarkRoom would keep it), `warnings` (also the no-folder warning, below), and `workflow_hint` when published Workflows may do what the Job does (below); refused as `submit_job` would be (for example without `agent_actions`); nothing is created or counted. Read-only |
| `run_workflow` | `slug`, `version`, `name`, `parameters` (an object), `inputs` (`[{name, location, path}` or `{name, uri}]`, at most 20), `output_location` (a location id; default: the saved default output location, below, if the Workflow allows it), `size_id` or `resources` (`{cpu, memory_bytes, gpu}`), `purpose` (required), `idempotency_key` | the new Job (number, state, workflow, resources, inputs, output location; `output_location_source: "saved default"` when the default was used), `idempotency_key`, and `follow_command`, `follow_argv`, `follow_env` (see **Following a Job** below) |
| `submit_job` | `command` (1-16 strings), `args` (0-256; a script may be the one item of `args` after `["/bin/bash", "-c"]`, up to 64 KiB in total, which DarkRoom checks), `environment_id` or `image`, `name`, `inputs`, `output_location` (default: the saved default output location, below), `size_id` or `resources`, `purpose` (required), `idempotency_key` | the new custom Job, `idempotency_key` and the follow command, as `run_workflow` (`output_location_source: "saved default"` when the default was used; the no-folder warning, below, in its `note`). The command runs as given, with no shell |
| `rerun_job` | `number`, `purpose` (required: a short reason for the rerun), `idempotency_key` | the new Job (`rerun_of` set), `idempotency_key` and the follow command, as `run_workflow`. It keeps the original Job's output location and never reads the saved default |
| `cancel_job` | `number` | the Job's state (`cancelling`), or `already_finished` with its final state. Destructive |
| `start_session` | `app_id`, `environment_id`, `size_id` (defaults: the App's), `label` (at most 80 characters), `purpose` (required), `idempotency_key` | the Session (id, state `starting`, `requested_via`) and `idempotency_key` |
| `stop_session` | `id` | the Session's state (`stopping`), or `already_stopped`. Destructive |
| `set_default_output_location` | `location` (a storage location id, with or without `loc_`), or `clear: true` | the saved location (id, name, `compute_path`, `job_outputs_viewable` when DarkRoom says), or `cleared`. Writes only this computer's `mcp-preferences.json`; not read-only, idempotent, not destructive. Not served with `--read-only` |

**Documentation.** `search_docs` and `read_doc` read one file, `/docs/pages.json`, from the web
address of the DarkRoom you are signed in to (the origin of the sign-in's server; no tool
argument can change it). The pages are public, so the file is fetched **without your sign-in**: no
token and no cookie are sent, no redirect is followed, the fetch ends after 20 seconds and a file
over 4 MB is not read. A file of more than 2,000 pages or 5,000 sections counts as not
available, a page whose path is over 1 KB is left out, and titles and headings are cut to 512
bytes. Only pages under `/docs/` are used, and `page` is only looked up in the
file, never fetched. The file is kept in memory while `darkroom mcp` runs (a documentation change is
seen by the next run); a failure is not kept, so the next call tries again. Without the file (an
older DarkRoom web server, any status but `200`, something that is not this file or another
`format`, or no web address) both tools answer "documentation search is not available here". The
search is by words: common English words are ignored, simple endings are folded ("jobs" finds
"job"), a section needs only one word, and the page title and headings count for more than the
text.

**The default output location.** A custom Job gets an output folder (`$DARKROOM_OUTPUT_DIR`)
only in a storage location with a `compute_path`. The server's instructions tell the assistant
to check `default_output_location` (`list_storage_locations`) before its first custom Job or
Workflow run and, if it is `null`, to ask you once where your Jobs and Workflow runs should
write, then to save your answer with
`set_default_output_location`. The rest (offer only locations with a `compute_path`, say which
have `job_outputs_viewable: true`, don't ask again or change it unless you say so) is in that
tool's description.

- `set_default_output_location` checks the location with DarkRoom first and refuses, saving
  nothing, one that isn't among yours, one without a `compute_path` (`Jobs can't write there
  as a folder; choose one with a compute_path`), one whose `access` isn't `read_write`, and one
  whose `status` isn't `available`.
- It is kept in `mcp-preferences.json` in the configuration directory (`~/.darkroom/v2`, or
  `$DARKROOM_CONFIG_DIR`), so it is per computer and per configuration directory:
  `{"schema": 1, "deployment": "<the DarkRoom API address of the sign-in>",
  "default_output_location": "loc_…", "set_at": "<UTC time>"}`, written atomically (a temporary
  file renamed over it), mode `0600`. A symbolic link in its place is neither read nor
  written; a file that is malformed or larger than 64 KB counts as no default. It is not stored
  in DarkRoom.
- `preview_job`, `submit_job`, `preview_workflow_run` and `run_workflow` without
  `output_location` use it, if it was saved for the DarkRoom of the current sign-in and the
  location still passes the same checks (looked up again); otherwise they refuse before
  anything is sent: `No default output location: ask the human which storage location their
  Jobs and Workflow runs should write to (list_storage_locations; only ones with a
  compute_path), then call set_default_output_location, and call this tool again.` An
  explicit `output_location` always wins and leaves the saved default unchanged. One default
  serves both: whichever of a custom Job and a Workflow run comes first asks once.
- **A Workflow's allowed locations.** A Workflow version may allow only some output locations
  (`allowed_output_locations` in `get_workflow`; none listed means no restriction). Before
  using the saved default for a run, `preview_workflow_run` and `run_workflow` read that
  version (the one asked for, else the current one). If the saved default is not allowed,
  they refuse before anything is sent, name the allowed locations and tell the assistant to
  ask you which of them this run should write to and call again with `output_location`; the
  saved default is not changed. If the version can't be read they refuse too, and never send
  a run without a location because a check failed. An explicit `output_location` is not
  checked by `darkroom mcp`: DarkRoom refuses it itself if the Workflow does not allow it.
  The location needs the same as for a custom Job (a `compute_path`, `read_write`,
  `available`): DarkRoom resolves both with the same rule.
- `rerun_job` does not use it: it keeps the original Job's output location.
- **Repeating a submission.** When a `submit_job` or `run_workflow` that used the saved
  default ends with an unknown outcome, its result also gives the `output_location` it sent
  and tells the assistant to repeat the call with that `output_location` and the
  `idempotency_key` (so the repeat is the same request even if the default changes
  meanwhile). A `submit_job` or `run_workflow` given an
  `idempotency_key` but no `output_location`, whose default can't be used now, sends nothing
  and says that an earlier call with that key may already have created the Job (check with
  `list_jobs`), never that nothing was created.
- **The no-folder warning.** With an explicit `output_location` that has no `compute_path`,
  the Job is still previewed or submitted (DarkRoom allows it; the Job may upload by itself),
  with the warning `"<name>" has no compute_path: the Job gets no output folder
  ($DARKROOM_OUTPUT_DIR is not set) and must upload its outputs itself; choose a location with
  a compute_path to write files there.` (in `warnings` of `preview_job`, in the `note` of
  `submit_job`). The location is looked up once per call; if that fails, there is no warning
  and nothing is refused.
- To forget it: `set_default_output_location` with `clear: true`, or delete the file.

**Inputs from other Jobs.** DarkRoom traces where a Job's inputs are stored only for its
declared inputs (`get_job_lineage`). The server's instructions therefore tell the assistant to
give another Job's outputs as declared inputs of `submit_job`, not as paths in `args`; the
description of `submit_job` adds where the path comes from (`get_job`'s `output_location` or
`list_job_outputs`), that the Job reads `$DARKROOM_INPUT_<NAME>`, and that only declared inputs
are traced, and only to where they are stored, not to what made them. The read-only
instructions say that `get_job_lineage` (with `direction` "down" it also says which later Jobs
used a Job's output) traces only declared inputs, not paths in a Job's command or arguments,
and says where they are stored, not what made them (the full server leaves the direction to the
tool's description).

**Following a Job.** An assistant acts only during its turn: nothing can wake it when a Job
ends. The server's instructions tell it to follow a Job the human wants the result of itself,
never asking the human to say when to check again, to show output images with `get_output_image`, and never to poll `get_job` in a tight loop.

- `run_workflow`, `submit_job` and `rerun_job`, when they succeed, also return:
  - `follow_command`: one POSIX shell line,
    `DARKROOM_CONFIG_DIR='<dir>' DARKROOM_URL= '<path>' job wait <number> --timeout 2h >/dev/null`,
    where `<path>` is the absolute path of the running `darkroom` (as the system gives it; on
    Linux already resolved) and `<dir>` the configuration directory `darkroom mcp` uses
    (`$DARKROOM_CONFIG_DIR` made absolute, else `~/.darkroom/v2`), always given, so the wait
    uses the sign-in in the assistant's configuration directory (`job wait` itself does not
    check the sign-in's kind); both are single-quoted for a POSIX shell. `DARKROOM_URL=`
    (empty: the signed-in server) keeps a `$DARKROOM_URL` the client's shell has from pointing
    it elsewhere. Standard output, where `job wait` prints the Job (names, command, failure
    text), is discarded: the exit status and the short lines on standard error remain, and the
    assistant reads the outcome with `get_job`, labelled as data;
  - `follow_argv` (`["<path>", "job", "wait", "<number>", "--timeout", "2h"]`) and `follow_env`
    (`{"DARKROOM_CONFIG_DIR": "<dir>", "DARKROOM_URL": ""}`): the same, for clients without a
    POSIX shell, which should discard standard output themselves;
  - in `note`: `To follow it without keeping the human waiting, run follow_command as a
    background command if your client can (you are told when it ends; exit 0 succeeded, 3
    failed, 4 cancelled, 124 timed out), then call get_job. Otherwise use wait_for_job.
    follow_command discards its standard output; with follow_argv and follow_env, discard it
    too and read the outcome with get_job.`

  They are made on this computer and hold no secret (a path, a directory and a number); the
  configuration directory is named only in these results, not in the server's instructions.
  If this program's path can't be known, they are left out and the note says to use
  `wait_for_job`. A failed call never has them.
- `wait_for_job` reads the Job (`GET /jobs/{number}`) until it is `succeeded`, `failed` or
  `cancelled` (the final states `job wait` knows) or `max_seconds` pass, at DarkRoom's
  suggested interval and never more often than every 2 seconds; the last read falls at most at
  `max_seconds`. A lost connection, `429` (Retry-After honoured; never `agent.rate_limited`),
  `502`, `503` and `504` are tried again within that time, with growing pauses, as `job wait`
  does, but when the pause would be longer than the time left the call ends at once (not
  finished) instead of reading once more at the end; any other refusal (not found, not
  permitted, the sign-in ended) ends the call as a tool error worded as for the other tools. A `max_seconds` above 300 (or below 1) is refused
  by the tool's input schema. If the client sends a progress token, it sends MCP progress
  notifications (the state and the seconds elapsed) at most every 10 seconds. If the client
  cancels the call, it stops at once. A read still unanswered 2 seconds after `max_seconds`
  is cut, and the call answers "not finished" (not an error). When the Job is still running
  at the end, `finished` is `false` and `note` says: `Job #N is still <state> after <s> s:
  call wait_for_job again, or tell the human and stop.` (`state: "unknown"` when DarkRoom
  could not be reached, or did not answer, at all). The human's prompt is busy while it waits, so the assistant is told to prefer
  `follow_command` in the background when its client can. It only reads, and is also served
  with `--read-only`.

Ids may be given with or without their prefix (`loc_`, `env_`, `siz_`, `app_`, `ses_`).

**What DarkRoom allows an assistant** (DarkRoom enforces it for every
request of an assistant's sign-in, whatever the program, and `darkroom mcp` adds no rule of
its own; your DarkRoom's staff set it):

- Workflows only if staff marked them `agent_runnable` (else `agent.workflow_not_allowed`);
- custom Jobs (also the rerun of a custom Job) and Sessions only if staff granted your account
  `agent_actions` (else `agent.capability_missing`), on top of your own rights;
- at most `submissions_per_hour` Jobs and Sessions created by assistants' sign-ins per hour
  (30 by default; else `429 agent.rate_limited` with the seconds until one more fits);
  previews, cancels and stops are not counted;
- cancelling any of your Jobs; stopping only Sessions an assistant started (else
  `auth.agent_forbidden`).

A tool that is refused answers a tool error that says why and what to do, with the facts as
structured content: `code`, `status`, `retry_after_seconds`, `limit`, field `errors` (JSON
pointers into the request), `current_version`, `outcome_unknown`, `idempotency_key`. These
rules bind the assistant's sign-in, not the program: an assistant with a shell can use a person's
sign-in on the same computer. They guard against accidents and injected instructions.

**Empty optional ids.** An optional id or key (`size_id`, `environment_id`, `output_location`,
`idempotency_key`, the catalogue's `app_id`, `set_default_output_location`'s `location`) and the
`state` filter of `list_jobs` and `list_sessions` may be sent as `""`: it means left out.

**Images.** `get_output_image` reads the Output first and refuses, without fetching anything,
an Output with no preview (`not a viewable image: use list_job_outputs`) or a page out of
range; then it fetches the page from DarkRoom (at most 25 MiB, DarkRoom's own preview limit),
in memory only: nothing is written to disk.

- An image of at most 1568 px on its long side and 3.75 MB (3,750,000 bytes) is returned as
  stored.
- A larger PNG or JPEG is decoded and downscaled here (area averaging) to 1568 px on its long
  side, keeping its proportions. A JPEG stays JPEG (quality 85); a PNG stays PNG (sharp edges
  and transparency kept), unless it is still over 3.75 MB and has no transparency, when it
  becomes JPEG. While the result is still over 3.75 MB, its long side is cut by a quarter and
  it is made again (down to 64 px). A downscaled JPEG loses its metadata (including an EXIF
  rotation).
- A larger WebP is refused, with its size (darkroom has no WebP decoder); the human can see it
  in the web app.
- Before decoding, the size in the image's header is checked: one over 20,000 px on a side
  or 50 megapixels is refused without being decoded. One image at a time is decoded and
  downscaled (a second call waits its turn, and stops if the assistant cancels it).
- These limits are conservative values for the assistants' providers (about 5 MB per image
  once base64-encoded), not checked against each provider.
- DarkRoom's refusals: `404` (the Job, Output or page is not there or not yours), `403
  entitlement.missing`, `413 preview.too_large`, `503 dependency.unavailable` (storage), and
  an ended sign-in, each worded for the assistant as for the other tools.

It cannot copy or delete anything, read a file's contents (other than an output's preview
image), list storage areas that are not browsable, or make or show credentials.

**Workflows before custom Jobs.** The instructions (next to "Choosing a Workflow") and the first line
of the `submit_job` description tell the assistant to search for a published Workflow that does the task
(`find_workflows`) before it builds a custom Job, and to prefer it when it fits; if one fits but is not
`agent_runnable` it says so and offers the human the options rather than substituting a custom Job; a step no
Workflow covers is run as a Job, then the Workflow. The `--read-only` instructions do not carry this rule (they
have no Job tool; they keep how to choose a Workflow). To make it dependable, `preview_job` (custom Jobs only, never
`preview_workflow_run`) adds a `workflow_hint` after a successful preview: it fetches the published Workflows once
(`GET /workflows`, the listing `find_workflows` makes with no query; at most the first 200 are read, and the hint
says so when the list was longer), ranks them here by the words they share with the Job's purpose, command and
arguments (lower-cased words of three letters or more, without common words, lightly stemmed so "converts" and
"convert" meet; a word in a Workflow's slug, name or tags counts 2, one only in its summary 1; at least 3 is
needed, so an unrelated Job gets no hint), and names at most three, best first, as "Published Workflows that may
fit this Job: SLUG (NAME); ...". One that is not `agent_runnable` is marked "not agent_runnable: tell the human
instead" (and one whose `agent_runnable` DarkRoom does not state is marked as unknown); the line then says to
use `run_workflow` instead of a custom Job only when a runnable one is named. The hint is for the assistant, in
its own field and not in `warnings`, which the Assistant's approval card shows to the human, so the card does
not show it. The request runs only after the preview has succeeded, is limited to about three seconds, and any
error or timeout leaves the preview exactly as it would have been, with no word of it; no model is called and
DarkRoom's API is unchanged.

**Python environments in Jobs.** The assistant is told (in the server's instructions, in a
short form; the whole text below is in the description of `list_environments`) not to
install packages in every Job but to reuse environments made once, with the `envinfo`,
`mkenv` and `workon` helpers of the DarkRoom notebook images:

1. **Find one first.** Shared environments are in `/data/space/envs`, personal ones in
   `$HOME/Python`. A small Job with `bash -lc 'envinfo --json /data/space/envs; envinfo --json'`
   lists them; choose by `key`, `versions` and `state: "ready"` (an environment that is
   `building` or `failed` is not usable; one with no description, listed as
   `{"name": ..., "described": false}`, may be used if its name clearly fits).
   `"truncated": true` means its lists or strings were shortened;
   `envinfo --json --freeze DIR` gives the full objects, `freeze` included (long lines that
   may be cut in a Job log).
2. **Use it** in the Job's command: `bash -lc '. /data/space/envs/NAME/bin/activate && python run.py'`,
   or for a personal one `bash -lc 'workon NAME && python run.py'`.
3. **If none fits, make a personal one once,** in its own Job:
   `bash -lc 'mkenv --install "pkg1 pkg2" NAME'`, then use it in later Jobs. A **shared** one
   in `/data/space/envs` only when the human asks for it:
   `mkenv --dir /data/space/envs --install "..." NAME`, named `<package>-<version>-r<N>` like
   the others.
   For a **GPU** environment add `--gpu cu126` (or `cu118`): it installs the matching PyTorch
   (only PyTorch; several GB, and it needs outbound network).
4. **Never install into, change or remove an environment someone else made** (`mkenv` refuses
   to reuse or clear one). An environment is tied to the notebook image it was made with
   (`image`, `python` in its description); if they differ from the Job's, make a new one
   rather than repair it.

With `--read-only` the assistant is told only how to find one (step 1, notes on `described`
and `truncated` included), as it cannot run Jobs.

**Your data.** What a tool returns (file and job names, parameters, commands, log lines,
output names and output images, including those of custom Jobs) is sent to the AI provider
behind your assistant. The endorsed assistants are from Anthropic, Google and OpenAI. Following your
project's rules about which data may be sent to them is your responsibility.

Exit status: 0 when the assistant closes the connection (or on Ctrl-C), 1 a failure (not
signed in, not an agent sign-in, the sign-in ended, a protocol failure).

## darkroom assistant --listen ADDR [--server URL] [flags]

**Where to run it: only on the user's own single-user computer, or in a DarkRoom Session.**
Never on a machine where other people are logged in at the same time: they could reach its
local port and use the assistant's DarkRoom sign-in and the user's conversations (the page's
checks stop other web sites, not other local users). Anything running as you (in a DarkRoom
Session also Jobs that mount your home) can read the assistant's DarkRoom sign-in and your Pi
sign-in.

Serves the Assistant page: **Pi**, the pi coding agent (<https://github.com/earendil-works/pi>), **the user's
own** except in the Mac and Windows apps, which carry Pi: the `pi` program (1.10.0 or later), installed by the user (the
apps carry the exact version they were built with, and use it first; **Where Pi is looked
for**, below) and signed in, inside Pi, to the provider of their choice (with the command that Settings, Accounts, Sign-in to providers shows for each provider, run in a terminal; the Assistant has no sign-in button for
Pi yet), with DarkRoom's tools (`darkroom mcp`). darkroom never handles the Pi sign-in and never
talks to a provider itself: Pi does. What Pi can do depends on the conversation, which is **locked**
(the default: DarkRoom's tools only) or **unlocked** (Pi's own tools as well, with nothing confining
it and nothing asking first; **Modes**, below). The Assistant writes nothing under `~/.pi`.

**What this version gave up, plainly.** Pi is the only engine. Earlier versions answered with the
user's own Claude Code and, from 2.4.0, also with Codex; both are gone from the Assistant, which no
longer looks for or runs them. This branch is deliberately less guarded than they were:

- Pi has no permission system, so what asks before DarkRoom acts is an extension of Pi's. Two Pi
  extensions that **ship with the Assistant** (B-2; `pkg/assistant/pi-extensions/`, embedded in the program, copies of the author's own
  `confirm-darkroom.ts` and `block-dirs.ts` with a header) are written at each start into the run directory
  (`<run>/pi-extension/`, directory 0700, files 0600, rewritten when they differ; never under `~/.pi`) and given to Pi with `-e`:
  **`confirm-darkroom.ts`, in every Pi chat** (locked or not, in a Workspace's folder too), asks with Pi's `confirm` dialog before Pi uses a tool
  for a Job, a Session, an upload or the default output location, whose name ends in `submit_job`, `run_workflow`, `rerun_job`, `start_session`, `cancel_job`, `stop_session`, `storage_upload`,
  `session_upload` or `set_default_output_location` (a test keeps this list equal to the mutating tools of `darkroom mcp`); the
  Assistant shows it as **DarkRoom's own card**, Allow / Don't run (`pkg/assistant/asked.go`): the question names the call (its id and the arguments the
  extension saw), and the card is made from the call as the Assistant saw it in Pi's stream (what will run in full, DarkRoom's preview for `submit_job` and
  `run_workflow`, the purpose, the exact call), never from the extension's text. It needs all of this: the id is of a call of this reply that was shown,
  has no result yet and was not asked about before; the tool is one of the nine; the arguments are equal (key order aside, numbers as written). Otherwise (a question of another
  extension, arguments Pi or another extension changed, an id used twice, a question over 256 KB) it is an extension's question (below), which says that DarkRoom has not checked it.
  Allow waits for the preview, and can't be chosen when the preview fails. Once the question is asked, an extension that runs after `confirm-darkroom.ts` can't change the call's arguments: Pi
  blocks the call when it tries. This depends on `confirm-darkroom.ts` running first, as it does: Pi loads the files given with `-e` before those of `~/.pi`, a project, the
  settings or packages, and no `-e` file with a `tool_call` handler comes before it. **The card does not protect against your own Pi extensions**: they run with your
  rights, and one that registers a tool under the name of a DarkRoom tool replaces that tool, which the card can't tell. The extension has no command: nothing
  typed in a chat switches it off (the author's own copy has `/confirm-darkroom on|off|status`; it was left out after v2.8.0); **`block-dirs.ts`, in unlocked chats only** (a locked chat has no file or shell tools), blocks Pi's file tools, and a
  best-effort text scan of a shell command, from `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.config/gcloud`, `~/.kube`, `~/.docker`, `~/.netrc` and
  `~/.pi/agent/auth.json` and `~/.darkroom/assistant/config` and `~/.darkroom/v2` (folders), and from the entries of `~/.pi/agent/blocked-dirs.txt`, with a `/blocked` command. **It is not a boundary**: a command
  can build a path in another way, and the list has two entries of DarkRoom's own, added to the author's copy: the folder `~/.darkroom/assistant/config` (the Assistant's own sign-in `credentials.json`, `mcp-preferences.json` and `update-check.json`) and `~/.darkroom/v2` (your own command-line sign-in `credentials.json`, the storage key `object-key.json` that `darkroom mcp` uses, `notebook-token.json` and `update-check.json`) (`pkg/credentials` `Dir()` is `$DARKROOM_CONFIG_DIR`, else `~/.darkroom/v2`; the Assistant runs `darkroom` with `DARKROOM_CONFIG_DIR` in its own `config` folder and points `DARKROOM_STORAGE_KEY_DIR` at the person's `v2`). They only stop Pi's file tools and the text scan of a command from reading them, not the `darkroom` program from using its own sign-in. The paths are fixed `~` paths: another `DARKROOM_ASSISTANT_DIR`, `DARKROOM_CONFIG_DIR` or `DARKROOM_STORAGE_KEY_DIR` is not covered, and the old top-level `~/.darkroom/assistant/credentials.json` (a leftover) is not blocked. The shell scan is a plain substring match, so naming e.g. `~/.darkroom/v2x` in a command may be blocked too (harmless). **The question covers Pi's calls of DarkRoom's tools only
  (its `tool_call` hook): in an unlocked chat Pi can also run the `darkroom` program itself from its shell (its path is in `darkroom-mcp.ts` in a
  Workspace's folder; in a Session it is on `PATH`), with the sign-in in `~/.darkroom`, and nothing asks about that.** A locked chat has no shell and DarkRoom's tools only. A person who also keeps their own
  `confirm-darkroom.ts` in `~/.pi/agent/extensions` is asked **twice**: Pi starts, does not fail, and runs both `tool_call` hooks. The `/confirm-darkroom` command of their copy
  switches only their copy off. DarkRoom's own limits for assistants still apply.
  A third file, **`camsper-provider.ts`**, is written the same way and given with `-e` to every Pi chat, to the run that lists Pi's models for Settings, and
  to the check of the `camsper` row (`pi auth check` does not load extensions, so that row is read from `pi -e <file> --list-models`). It registers the
  provider `camsper` (`https://camsper.ast.cam.ac.uk/claude`, API `anthropic-messages`, the Authorization header, one model `camsper-local-large`, 131072 tokens of
  context, 16384 of output) with the key given as the NAME `$CAMSPER_API_KEY`, and registers nothing when that variable is empty. The key is each person's, set in
  Settings, Accounts, Environment variables for providers; it is not in the program. It is not a tool and gives the model no access. Conversations with that model go to CAMSPER's
  gateway and not to Anthropic.
  With **Ask before acting** set to **Never** every such question, the Assistant's own too, is answered yes at once, so DarkRoom's
  actions run without asking and a guard extension is bypassed (**Ask before acting**, below).
- An **unlocked** Pi is not confined: no folder limit, no guard for the user's DarkRoom or SSH folders. It
  does what the user could do in a terminal.
- **Workspaces** work with Pi (5c; **Workspaces**, below) without Confine, a Workspace's model, the trust of a folder's files or
  DarkRoom's own tools for them; **DarkRoom's skills** (**Make a tutorial…**, the
  tour, the figure skills) are given to Pi (`--skill`, and `read_skill` for a chat with no file tool); the model list and aliases of Claude Code are replaced by the user's own
  short list of Pi models; and whether Pi is signed in is shown, for each provider of that list, under
  Settings, Accounts, Sign-in to providers (a read-only check), and else learned from the first message.
- The terms and the notices were rewritten for Pi and must be accepted again.

Conversations made with Claude Code or Codex stay in the list: they can be read, exported and deleted,
and continued with Pi after a card asks (**Saved conversations from another engine**, below). Nothing
of those programs is written or deleted by DarkRoom.

Flags:

- `--listen ADDR` (required in `--context session`): a loopback IP address and port, e.g. `127.0.0.1:8765`; anything
  else (`0.0.0.0`, another address, a host name) is a usage error (exit status 2). In `--context local` it may be left
  out: the page is served on `127.0.0.1:8765`, or, if that can't be had (the port is taken), on a free port of
  `127.0.0.1`; the address served on is the one printed, opened by `--open` and recorded in the lock file. An address
  you give is used as given: if it can't be had, exit status 1, with no fallback.
- `--server URL` (or `$DARKROOM_URL`; required except in `--context local`, below): the DarkRoom the assistant signs in
  to.
- `--base-path PATH` (default `/`): the prefix the page is reached under behind a proxy
  (`/user/NAME/…/proxy/8765/`); the page is served there and at `/`.
- `--public-origin ORIGIN`: the origin the page is reached from through a proxy
  (`https://hub.example.org`), compared with the browser's `Origin` header. It is normalised as
  a browser sends it: `scheme://host[:port]`, scheme and host in lower case, without the
  scheme's default port (`:443`, `:80`) and without a trailing slash; https only (http only
  for a loopback host); anything after the origin (a path, a query, user information) is a
  usage error.
- `--exit-with-stdin` and `--events-fd N`: for a program that starts the Assistant; **For a program that starts the
  Assistant**, below.
- `--mode`: **removed** (every conversation starts locked; **Modes**, below). Up to 2.1.1 it gave the mode of new
  conversations while none was saved. Now `--mode darkroom` is accepted and ignored, with a line on standard error
  that says it is deprecated; `--mode full` is a usage error ("--mode full was removed: unlock a conversation in the
  page."), as is any other value. The flag is no longer listed in the help.
- `--context session|local` (default `session`): where the Assistant runs: a DarkRoom Session, or your own computer.
  The same as the environment variable `DARKROOM_ASSISTANT_CONTEXT`; the flag wins over the variable, and an empty
  variable is ignored. Any other value, in the flag (also an empty one) or in the variable, is a usage error (exit
  status 2). It is never inferred (not from the Hub's variables, `--public-origin`, the browser or the operating
  system), it is for this launch only, and `GET api/state` reports it as `context`. The page and the server's messages that speak of the Session's terminal, files, folders or lifetime
  speak of this computer instead; `--listen` may be left out, `--open` may be given, the data directory is locked,
  Pi is looked for in more places, the DarkRoom address may be given in the page, an unlocked conversation has a stronger notice,
  and the page says how to get a newer `darkroom` (all below). `local` is for
  your own computer, in your own browser (supported on macOS; Linux not yet tried); a Mac app for Apple silicon (macOS 13.3 or
  later) is released as a disk image, ad-hoc signed but not signed with an Apple identity or notarised (the first open needs a step
  the releases README gives); there is none for Intel Macs or Linux. Nothing else differs:
  the command lines and environments are the same (every conversation starts locked), and what is given to
  the model does not depend on it. What this section says of "this Session" describes `session`.
- `--open` (only with `--context local`; off unless given; no environment variable): once the page is served, open
  the default browser at it. With any other context it is a usage error (exit status 2), as it is on a system other
  than macOS and Linux (Windows comes with the CLI's port). The opener is the operating system's, at a fixed path and
  never looked for on `PATH`: `/usr/bin/open` on macOS; `/usr/bin/xdg-open`, else `/bin/xdg-open`, on Linux. It is
  run without a shell, with one argument, the page's address on the loopback address listened on and under
  `--base-path` (`http://127.0.0.1:8765/`): no token or other secret is in it (the page gets its token when it is
  loaded, as when the address is typed). It gets your own environment (without the Jupyter tokens), and runs in a
  process group of its own: stopping the Assistant does not end it or the browser it started. If it is missing or
  fails, the address is printed and the Assistant goes on serving.
- `--claude PATH` (hidden, no longer listed in the help): **accepted and ignored.** A launcher of an earlier
  version (the Session launcher, say) may still give it; the program it names is never looked for or run, and
  one line on standard error says so ("darkroom assistant: the flag that named the engine's program is
  ignored: the Assistant runs Pi, which it looks for itself"). Pi is found by itself, as **Where Pi is looked for**
  says, never by a search of `PATH`.

**Where Pi is looked for.** In this order, the first that is there is the one used for everything (the version check, the list
of models, every chat):

1. `DARKROOM_PI`, when it is set (not empty): the full path of a `pi` program of your own. It is never ignored: a relative
   path, a missing file, a folder or a file that is not executable (on Windows, not named `.exe`) is never skipped over:
   nothing else is used in its place, and the Assistant shows the usual "Pi was not found" card and refusal, with the value
   listed among the places looked at (the code has a sentence that names the variable; it does not reach the page yet). Its version must be 1.10.0 or later.
2. The Pi of the app, when this `darkroom` is part of the app: on a Mac `Contents/Resources/pi/pi` inside the
   `DarkRoom Assistant.app` that holds the running `darkroom` (links followed), on Windows `pi\pi.exe` beside
   `darkroom.exe` when `darkroom-app.marker` is there. Its version must be **exactly** the one the app was built with;
   another version is refused with a message and nothing is started. A darkroom that is not part of the
   app does not use a `pi/` folder that happens to be beside it. If the app's Pi file is missing, the places below are used; if none is found there either, the Assistant shows the usual "Pi was not found" card and refusal, with the app's expected path first among the places looked at (the code has a sentence that says the Pi inside the app is missing; it does not reach the page yet).
   The Mac app can also run a newer `darkroom` of its own that is kept outside the app (what the Update button puts in its
   folder). That `darkroom` is not inside the app, so the app tells it where its Pi is, in the environment variable
   `DARKROOM_APP_PI` (the full path of `Contents/Resources/pi/pi` of the running app; set only by the Mac app, never by you: it is
   not `DARKROOM_PI`, which is your own choice and wins over it). That path counts as the app's Pi, with the same exact-version rule;
   when the update was built for another Pi than the one in the app, it says that the update needs a newer app, and nothing is
   started. `DARKROOM_APP_PI` is ignored when it is empty, relative, not a plain path to an executable file called `pi`, or on
   anything but a Mac, and Pi itself is never given it. The Windows app has no such copy: its `darkroom.exe` is never replaced alone.
3. The usual places, as before (the help of `darkroom assistant` lists them): `$HOME/bin`, `$HOME/.local/bin`, `/soft/local/bin` and, in `local`, the others
   listed there. `PATH` is never searched. Their version must be 1.10.0 or later.

- `--engine NAME` (hidden): offer only the engine with this id in this run. A build has one engine, `pi`; any
  other id is a usage error (exit status 2). It is accepted and not listed in the help.

**The DarkRoom address on your own computer (`--context local`).** The address is `--server`, else `$DARKROOM_URL`,
else the one saved in the page (`darkroom-address`, 0600, in the assistant's directory), else the standard address
built into a released `darkroom` and the Mac app. The standard address is not written to `darkroom-address`; the setup
guide shows it as the standard one, and it is changed like a saved one. Only the Assistant uses it (its sign-in and its
`darkroom mcp` included); `darkroom login` and the other commands do not. With it, the Assistant asks that DarkRoom for
`GET /api/v2/config`, without any credential, when it starts (the version check), before anything is done in the page.
A build from the sources has no standard address unless it is given one:
`go build -ldflags "-X 'darkroom/cmd.DefaultServer=https://darkroom.example.org'"` (for the Mac app,
`DEFAULT_SERVER=https://darkroom.example.org desktop/macos/build-app.sh`; empty builds in none). One that breaks the
rule of `--server` is ignored. A saved file that can't be used is not replaced by it. With none, the Assistant still
starts; the page asks for the address, and until it has one it sends nothing to any DarkRoom (a stored sign-in
included) and takes no message or sign-in. An address typed in the page must pass the rule of `--server` (https;
http only for `localhost`, `127.0.0.1` and `[::1]`; no user name), be plain ASCII without `?` or `#`, and answer
`GET /api/v2/config` as a DarkRoom of API v2, asked without any credential. It is read only from that field: never from
the page's URL, a conversation or a model. The first address is saved and used at once (the page reloads). A saved
file that can't be read or holds no good address is not used; the page says why and asks again. One given by the flag
or the variable can't be changed in the page, which has no address block for it: the setup guide's DarkRoom step names
it once, in the sign-in's own text (signed in, signed out or waiting), and when a sign-in fails there it also says where
the address is from. Settings, DarkRoom has no address of its own: under its DarkRoom sign-in it names the DarkRoom in
use.

Changing a saved address (the setup guide's DarkRoom step: Settings, General, **Set up again**) needs a
confirmation naming both addresses. It is refused while any reply is being written. The Assistant cancels a sign-in waiting for approval, signs out of the old DarkRoom exactly as Sign
out does (the sign-in is ended at the address it was made at and removed here; if the old DarkRoom can't be reached,
the page says to revoke it there), saves the new
address, and then takes no message or sign-in until it is stopped and started again. Conversations, Workspaces and
settings are kept. `--context session` takes `--server` or `$DARKROOM_URL` as before, and never reads or writes the
saved address.

**Each conversation belongs to one DarkRoom (`--context local`).** A conversation records the address it was made at
(`darkroom` in its file; compared as written, without surrounding spaces or slashes at its end). At another address,
after a change in the page or a different `--server` or `$DARKROOM_URL`, its Job numbers and storage locations would
mean other things, so it can be read, exported, renamed, deleted and moved between Workspaces, but not continued: the
page says "This conversation belongs to OLD. The Assistant now uses NEW, so you can read and export it, but not
continue it. Start a New chat.", with the message box disabled. The server refuses a message in it, an unlock
request, an answer to a confirmation card and a new "How this was made" (409, `darkroom_other`): nothing of it is sent to
Pi, and the DarkRoom in use is not asked about its Jobs. Summaries saved in it are still shown, and its links,
also in exports, go to its own DarkRoom. At its own address again, it can be continued.

A conversation saved without the record (by an earlier version) gets it when it is next used in `local` (a message, an
unlock, a "How this was made" that is saved), with the address then in use; one that has never been through a change
of address is therefore allowed. Before the page changes the address, every conversation without a record gets the old
one; if any conversation file can't be read or written, the address is not changed (the message names the file). The
record does not count towards a conversation's size limit. `--context session` neither makes nor looks at it; earlier
versions of `darkroom` read a file that has it, and leave it out if they save that conversation again.

If the saved DarkRoom requires a newer `darkroom`, the Assistant refuses to start, as any command does; give another
address with `--server`, or remove `darkroom-address`.

**Full access on your own computer (`--context local`).** Every conversation starts locked. The full access
notice of Pi (its card) shows also: "Unlocked, Pi can read anything you can on this computer, including your SSH keys,
passwords saved in files and other sign-ins, and it can run commands and change or delete files, with your
permissions. Nothing confines it (Pi has no sandbox) and nothing asks you before it runs a command or changes a file (Pi has no permission
system). Use it only if you need it." The unlock dialog says the same in its own shorter words (**Unlocking**).
Before a conversation is unlocked there, and before any message in an unlocked one, the notice must be
accepted, once (`local-pi-full-notice-accepted`); an acceptance in a Session with the same directory
(`pi-full-notice-accepted`) does not count.

`GET api/state` has, in `local` only, `this_computer`: `engine` (`minimum`; `version` and `refusal` once known) and
`no_shell_commands`, and `volumes_blocked` (macOS; it concerns the sandbox of a confined chat, which Pi
does not have). What the page says of a newer `darkroom` is the same in both contexts (**About and a newer
version**, below).

**Pi's version (`--context local`).** Pi's installed version is no longer shown in a status line (there is no status block any more, owner 2026-12-22); it is still asked (`pi --version`, before a reply or when Settings, Models or the guide's Models step is shown; no model call), and a Pi that is too old is one problem line where the models are. That DarkRoom needs Pi
1.10.0 or later is said while one that is there has an unknown version or is too old. A Pi that is not found has
neither version nor anything else said of it. The Assistant installs nothing.

**One place for instructions.** What to do about Pi (install it, update it, sign in to it) is said only in the
setup guide's **Models** step (its internal id is still `pi`). Settings, Models (one problem block with its own **Check again**, only when there is a problem) and the main window's cards (with **Fix in setup**) say what is wrong in short. The guide cannot check beforehand that Pi is signed in (**Pi**, below): the step has the sign-in to providers itself.

**Commands to copy (`--context local`, macOS and Linux).** Where Pi is not found, the guide's step shows Pi's own
installer with **Copy**, a link to [Pi's installation instructions](https://pi.dev/docs/latest/quickstart) and the
words to run it in Terminal, then choose **Check again**:

```
curl -fsSL https://pi.dev/install.sh | sh
```

(It is Pi's installer, not DarkRoom's; the Assistant installs and runs none of it.) It is shown only where an
install at `~/.local/bin/pi`, one of the places looked at, would be found. For Pi, the sign-in text in the step points to Settings, Accounts, Sign-in to providers, which has the command for
each provider (with the program's full path), and, where the sign-in is not in the step itself, a button **Open Sign-in to providers** opens it (Settings, Accounts). The commands are fixed text of the page. A Session's page, and any other system, keeps the words
without a command to install or to copy.

**Pi on your own computer (`--context local`).** `pi` is looked for at these places, in this order, and the first
executable regular file (or link to one) is used. `PATH` is never searched. There is no flag for it (`--claude`
is ignored, above).

| Order | Place | Who can write it |
|---|---|---|
| 1 | `$HOME/bin` | you |
| 2 | `$HOME/.local/bin` (where Pi's own installer links it) | you |
| 3 | `/soft/local/bin` | whoever manages it |
| 4 | `$HOME/.npm-global/bin` | you |
| 5 | `/opt/homebrew/bin` (macOS only) | the user who installed Homebrew, and usually the `admin` group |
| 6 | `/usr/local/bin` | root, or on a Mac often the `admin` group or Homebrew's user |

A Session looks at places 1 to 3. Places 4 to 6 are for `--context local` on macOS and Linux. **On Windows, in every
context, there are only two places**: `%USERPROFILE%\bin\pi.exe` and `%USERPROFILE%\.local\bin\pi.exe` (no `/soft/local/bin`, no npm
folder). Neither the file's owner nor its
folder's permissions are checked, in any place. The folders of Node version managers (nvm, asdf, Volta and the
like) are not looked in: link the program into one of the places. Pi gets the environment the Assistant was
started with, less the variables named under **Pi**, below, `PATH` included and unchanged. The Assistant installs and
updates nothing.

Its directory is `$DARKROOM_ASSISTANT_DIR`, default `~/.darkroom/assistant` (0700): `config/`
(the assistant's DarkRoom sign-in, 0600 files), `work/` (the working directory of the short-lived programs the
Assistant starts for itself, such as a preview), `run/` (one folder for each conversation, which is Pi's working directory:
its `.pi/mcp.json` (0600), Pi's own session files and the sockets), `conversations/`
(the saved conversations: one 0600 JSON file each, at most 200 conversations of 4 MB; Delete
and Delete all in the page; Pi keeps its own copy of each conversation in that conversation's `run/` folder, which is
deleted with it), `workspaces.json` (the Workspaces, 0600; **Workspaces**, below), `pi-workspace-ack.json` (Pi's own acknowledgements of Workspaces, 0600),
`run/pi-extension/darkroom-mcp.ts` (the one extension that gives Pi DarkRoom's tools in a Workspace's folder, 0600 in a 0700 folder), and Pi's settings: `pi-models.json`
(the models turned on and the default), `pi-model-list.json` (the short list of models offered; made only when
asked for, in Settings), `pi-env.json` (the variables set in Settings; 0600), `pi-full-notice-accepted` and `local-pi-full-notice-accepted`. (An old `pi-use` or `pi-notice-accepted` is read and ignored, never removed, never written.) It removes `JUPYTERHUB_API_TOKEN`, `JPY_API_TOKEN`
(the same Hub token under its deprecated name) and `JUPYTER_TOKEN` from its own environment and its children's.

**One assistant per directory (`--context local` only).** Before it uses the directory, a `local` Assistant takes the
operating system's advisory lock on `assistant.lock` in it (0600; a symbolic link is refused) and holds it while it
runs. A second `local` one stops with exit status 1: "another darkroom assistant is using the assistant's directory
… (it serves on http://127.0.0.1:8765/)". **With `--open`** it instead opens that address (the opener rules above),
says so ("… Opening its page: … This one is not started, and its options are not applied to the one running.") and
exits 0; it waits at most 5 seconds for the opener, to report a failure (the address is then printed), and never ends
it. Only an address read from a lock that is held, and that is `http` on a loopback IP address and port with a plain
path and no user, query or fragment, is opened; otherwise (also while the first is still starting and has recorded
none) it exits 1 as without `--open`. The system releases the lock however the holder ends (also killed), so a
file left behind means nothing and need not be removed (do not remove it while an Assistant runs). `--context
session` takes no lock and does not look for one, so it does not stop a `local` one on the same directory either,
nor the reverse. Other programs that use the directory (the Assistant's own `darkroom mcp`, a `darkroom` sign-in
you run with its `config/`) do not take it. Linux, macOS, FreeBSD and Windows; on any other
system there is no lock and a note says so.

**Stopping.** Ctrl-C or SIGTERM ends the replies in progress and saves them (at most 10 seconds), and cancels the
short-lived programs the Assistant started for itself: its own `darkroom mcp` for a preview or "How this was made",
and Pi's version check and its question for the list of models.
It waits for them to end (a `darkroom mcp` that does not is signalled, then killed; the whole bound is about 10
seconds) and for requests in progress (at most 5 more seconds) before it exits.

**For a program that starts the Assistant** (such as a desktop app). Two options, **only with `--context local`**
(otherwise a usage error, exit status 2), both off unless given; without them nothing differs.

- `--exit-with-stdin`: when standard input reaches end of file (or fails), the Assistant stops exactly as on SIGTERM:
  replies in progress end and are saved, Pi processes end. What is read is discarded, never interpreted. It is for a program
  that holds the other end of a pipe, so that if it dies the Assistant stops. Given with standard input at `/dev/null`
  it therefore stops at once. End of input before the page is served ends the startup, exit status 0. Refused (exit
  status 2) when standard input is a terminal. No program the Assistant starts gets this standard input.
- `--events-fd N` (not with `--open`, a usage error, exit status 2): one JSON line is written to the already open descriptor (macOS, Linux and FreeBSD) or handle (Windows) N whenever the
  state changes. N must be open and the writing end of a pipe (otherwise exit status 2): a descriptor of 3 or higher; on Windows a handle value (in decimal, a multiple of 4, 4 or higher) that is not
  a standard handle and that the starter made inheritable (one the Assistant opened itself is refused). A Windows starter creates an anonymous pipe
  whose buffer is at least 4096 bytes (64 KiB advised: a line is written whole only with a large enough buffer; with a buffer of a few bytes half a line can be written and the events then stop),
  makes only the writing end inheritable (the reading end is not), starts the Assistant with `CreateProcess` with `bInheritHandles` true and a
  `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` holding the standard handles and the writing end, passes its value, and closes its own copy of the writing end after the start. From C#, `CreateProcess` needs `EXTENDED_STARTUPINFO_PRESENT` with a `STARTUPINFOEX`, and every handle in the `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` (the standard handles too) must itself be inheritable, or `CreateProcess` fails with `ERROR_INVALID_PARAMETER`. A pipe that already holds data is refused (give a new, empty one). `--base-path` must be short enough for a line to stay under 512 bytes. The descriptor or handle is closed to everything the Assistant starts
  (on Windows the Assistant clears its inherit flag first thing, before anything is started). The
  last line is always the current state; no reply waits for the reader; after a broken pipe nothing more is written.
  Nothing but the fields below is written. A reader ignores unknown events and fields; `v` changes only for an
  incompatible change.

  ```
  {"v":1,"event":"serving","address":"http://127.0.0.1:52011/"}
  {"v":1,"event":"state","waiting":1,"replying":1,"unlocked":0}
  {"v":1,"event":"failed","reason":"directory_in_use"}
  ```

  | Event | When | Fields |
  |---|---|---|
  | `serving` | once, when listening | `address`: the page's address (no token in it) |
  | `state` | after `serving`, and whenever a count changes | `waiting`: confirmation cards waiting for an answer; `replying`: replies being written; `unlocked`: running Pi processes that were started unlocked |
  | `failed` | before a startup that ends with an error (usage errors included, once the descriptor is accepted) | `reason`: `directory_in_use`, `too_old` (this darkroom is older than DarkRoom's minimum) or `other`; take an unknown one as `other` |

**Pi.** One Pi process per conversation, in the conversation's own folder `run/<conversation>` (0700, trusted
for that folder only, with `--approve`), started as:

```
pi --mode rpc --session-dir <dir>/run/<conversation>/pi-sessions --session-id <UUID>
  --approve --no-context-files --no-skills
  [--tools 'mcp__darkroom__*']                      (locked conversations only)
  --append-system-prompt <DarkRoom's instructions> --model <provider/id>
```

- **A model is always given**, as `provider/id`, one the person chose in Settings (**Models**, below): a bare
  name or an alias is never passed, and no Pi is started for a chat that has none.
- **The tools.** `<dir>/run/<conversation>/.pi/mcp.json` (0600) declares one MCP server, `darkroom` (this program's `mcp`,
  with `DARKROOM_CONFIG_DIR` the assistant's `config/`, `DARKROOM_URL` the `--server`, `DARKROOM_MCP_CLIENT_REF` the
  conversation's `client_ref`, `DARKROOM_MCP_FIGURES=1`), exposed directly to the model (`"exposure": "direct"`).
  **Locked:** `--tools 'mcp__darkroom__*'` limits the model to DarkRoom's tools. That is the only thing that keeps a
  locked conversation from Pi's own tools. **Unlocked:** there is no `--tools`, so the model has Pi's default tools
  (`read`, `bash`, `edit`, `write`, or the user's own `defaultTools`), those of the user's extensions and MCP servers,
  and DarkRoom's.
- **The user's own Pi.** Pi's settings, extensions, models and MCP servers (in `~/.pi/agent` and Pi's other places)
  load as in a terminal (`-ne` is not used): extensions can block or alter tool calls and can ask the person
  questions (**Ask before acting**, below). Context files (such as `AGENTS.md`) and skills are not loaded.
  `~/.pi` is never written by the Assistant.
- **Messages** are sent as written, as a Pi `prompt`: a message starting with `/` is taken by Pi as one of its own
  commands (the page's own commands, such as `/new`, are acted on by the page and not sent: **Slash commands**, below).
- **The environment** is the Assistant's, without `JUPYTERHUB_API_TOKEN`, `JPY_API_TOKEN`, `JUPYTER_TOKEN` and the
  variables that are for `darkroom mcp` alone (the storage key folder, the notes socket, the context settings and the
  like), plus the variables the person set in Settings, Accounts, **Environment variables for providers**. Settings, Accounts also has **Sign-in to providers** (above the variables): a badge for each provider of the models list, read with `pi auth check --provider <id> --json --no-refresh` (read-only, the same Pi and the same environment as a chat, on opening, on Refresh and when the window gets the focus), **Sign out** (`pi auth logout <id>`, after a question), and for a provider that signs in with an account the command to copy and run in a terminal (the program's full path and `auth login <id>`, with `--no-browser` in a Session). Outside a Session the Assistant does not run `auth login` itself and never sees a code (on a Mac the button only opens Terminal); in a Session it runs it on a pseudo-terminal of its own, and the code you paste passes through it, kept only in memory (while the sign-in runs and for a minute after it ends, at once on Cancel). In the Mac app (local context) the row also has a **Sign in** button (`POST api/engines/pi/accounts/login {"provider":"<id>"}`, only for an account provider; `can_sign_in` in the accounts answer says whether it is offered) that opens the Terminal app (`open -a Terminal` on a private script) with the same command, and the page then polls that one provider (`GET api/engines/pi/accounts?provider=<id>`, the same read-only check) every 4 s for up to 5 minutes until ready; Windows and Linux outside a Session have only the command to copy. In a Session (`can_session_sign_in`, `--context session` on Linux) the button runs `pi auth login <id> --no-browser` on a pseudo-terminal of the Assistant and the page relays it: `POST api/engines/pi/accounts/session-login {"provider":"<id>"}` starts it (one at a time for the whole Assistant, 10 minutes at most), `GET .../session-login?id=<id>&since=<n>` returns what Pi printed as plain text since offset n, `POST .../session-login/input {"id","text"}` sends one line, `POST .../session-login/cancel {"id"}` ends it. What Pi prints and what is sent are kept in memory only (a 64 KiB ring, dropped a minute after the end or on Cancel), never written to a file or logged; the Assistant's environment for it is the chats'. A provider that takes a key shows the badge and no command. Nothing else is taken out: the
  user's own provider variables (a key such as `ANTHROPIC_API_KEY`, say) reach Pi. Locked or unlocked it is the same,
  and `DARKROOM_CONFIG_DIR` is the Assistant's own `config/` (an unlocked Pi's shell finds the Assistant's sign-in
  through it, not the user's own).
- **Environment variables for providers** (Settings → Accounts; called "Pi environment" until 2026-12-22). After a variable is set or removed (and the server took it) the page reads the sign-ins and refreshes the models list once, so a key-only provider such as CAMSPER shows its key and its model as ready without a press of Refresh (the copy in the setup guide's Accounts step and the copy in Settings both do this and keep each other up to date); a refused change reads nothing. Up to 32 `NAME` and value pairs, a value up to 4096 bytes, given to every Pi
  process the Assistant starts (a chat, the model list, the version check). The values are **write-only**: kept in
  `pi-env.json` (0600), never returned by the page, the state, an export or an error; the page shows only that a
  name is set, with **Replace** and **Remove**. Refused: `PATH`, `HOME`, `USERPROFILE`, `SHELL`, `TMPDIR`, `TMP`,
  `TEMP`, `PWD`, `NODE_OPTIONS`, every name starting `LD_`, `DYLD_`, `DARKROOM_`, `JUPYTER` or `JPY_`, and the
  variables the Assistant itself sets or removes. A change ends the idle Pi processes, so the next message sees it.
  In an unlocked chat Pi can run commands, so a model could read them; the page says so.
- **Before a message is sent**, the backend asks Pi's own `/mcp` command (Pi handles it itself: no model call)
  and requires `darkroom: connected, N tools (direct)` with at least as many tools as `darkroom mcp` lists; a server
  that is failed, not direct or short of tools refuses the conversation. It does not check which tools the model is
  offered. Pi must be 1.10.0 or later (`pi --version`, asked once per program file); an older one, or one whose
  version can't be told, is not started and no message reaches it. Before each prompt Pi's own `get_state` must
  report the chosen `provider/id`; if not, nothing is sent.
- **Resume.** The session id is a UUID the Assistant gives Pi (`--session-id`), saved once Pi's session file exists;
  a conversation whose Pi session file is gone is reported (`resume_failed`: the message was not delivered to Pi, is kept in the conversation and goes to Pi with the saved text when the next message is sent) and its next message starts a new
  session, primed with the conversation's earlier saved text.
- **Limits.** At most 3 Pi processes run at once: the least recently used idle one is ended to make room, and a
  message is refused when all are answering. Stopping Pi ends its process group, MCP servers included (Pi starts them
  in groups of their own, so the group of `darkroom mcp` is ended by Pi's own shutdown and, failing that, by
  `darkroom mcp` ending when its input ends). A reply is stopped after 50 tool calls or 10 minutes (unlocked: 100 or
  30 minutes; a conversation that is unlocked has those limits from its next message; time a card waits does not count). A
  reply stopped by either limit ends with a **Continue** button, which sends "Continue" as an ordinary message. DarkRoom
  Jobs the reply had submitted keep running, and the notice of a stop by time says so. **Stop** ends the process (no
  Continue button); a process idle for 15 minutes ends, and the next message continues the conversation. A continuation
  in a new process is one small line, "Continued."; the conversation's **Details** says that Pi was started again.
  **The reply as it is written.** The text of the message being written shows as it arrives (a draft, rendered by the server as the finished text is,
  replaced by the finished message; "Writing…" in the status line, "Working…" for thinking and tools; thinking is never shown). When the provider is
  slow and Pi retries, or Pi summarises a long conversation, a quiet line says so in plain words (never the provider's own error text). Neither is saved.
  The page's events are `partial` (nodes), `progress` (text) and `skip` (a replaced one, ignored), see `docs/ASSISTANT-PI-ENGINE.md`.
- **Not signed in.** The Assistant asks Pi, for each provider of the models list, `pi auth check --provider <id> --json --no-refresh`
  when Settings, Accounts is read (never before a message; Settings, Sign-in to providers shows the result). Pi refuses a prompt of a provider with no key ("No API key found for …") or ends a reply with an
  error; words that name a key, a login or an authorisation are shown as "not signed in", with the instruction to sign in to
  that provider in Settings, Accounts (or to choose another model) and then to send the message again.

**First run: the setup guide**. A dialog over the whole page with a list of its steps: **Welcome**
(what the Assistant is), **Terms**, **Pi**, **Sign in to DarkRoom**, **Safety** and **Ready**. **No step can be
skipped.** **Continue** goes on only when what the step asks for holds; until then the step says what is still needed
("To continue: …", read with the heading and with the button, and announced when the button is pressed), and offers
**Back** and, on the Pi and DarkRoom steps, **Check again**.

- **The guide's small steps** (owner 2026-12-23, "build it as in the mockup": more steps are fine, but each one is small). The steps are Terms, **Accounts**,
  **Keys**, **Models**, Sign in to DarkRoom and Safety. Each step has a head (the title, an **(i)** button and one line), a body (which scrolls inside the window
  if it must) and a foot that stays in view: **Back** on the left, a short hint in the middle ("Nothing here is required.") and **Continue** on the right. The **(i)**
  button is one shared component (a disclosure: it has `aria-expanded` and `aria-controls`, opens by a click and not by hover, **Escape** closes it and puts the focus
  back on the button, and so does a click outside); the longer explanations are in it. There are no folds in the guide's steps.
- **The Accounts step** (internal step id `accounts`; 2.8.0 raised `guideVersion` to `v4`, so a guide that was done is shown again) is titled **Sign in to your
  providers** ("Sign in to the providers whose models you want to use. You can skip this and do it later."). One row for each provider: a letter box, the name, one
  small line, a text badge (Signed in, Not signed in, Needs a key, Could not check) and ONE button: **Sign in** (a Mac or a Session; **Command** shows the command
  to copy), or, for a provider that is signed in, **Sign out ▾**, a small menu (a disclosure: `aria-expanded`, `aria-controls`, **Escape** closes it) holding **Sign out** (which
  asks first, as in Settings) and **Sign in again**. A provider that takes a key says **Needs a key** and sends to the next step. **Refresh** is a small secondary
  button. If Pi is not found or is too old the problem block with **Check again** is at the top. **Continue** needs nothing here. The sign-ins are read on arriving and
  when the window gets the focus again, only while this step is shown; going to another step stops the watch. The sign-in in a Session (the pseudo-terminal panel) opens
  below the list and scrolls inside the body.
- **The Keys step** (new 2026-12-23; internal step id `keys`, valid in `setupSteps`; a record that says `keys` is read by this build and not by an earlier one) is there
  ONLY when a provider of the models offered takes a key (today CAMSPER; the models read says which, `key_providers`). When none does it is not in the list of steps,
  and **Continue** and **Back** skip it. It has one card for each such provider: the name, the variable (`CAMSPER_API_KEY`), **Key set** or **No key**, a password field
  (its value is written only and never shown again) and **Save** (**Replace** when set) and **Remove**. Setting or removing a key reads the sign-ins and refreshes the models
  once, and Settings shows the same. Other environment variables are set in Settings, Accounts (they are no longer in the guide). **Continue** needs nothing here.
- **The Models step** (its title is **Choose your models**: "Turn on the models the Assistant may offer and pick the default for new chats."; internal step id still `pi`)
  has no choice to use Pi (Pi is part of the Assistant and cannot be turned off), no status block and no notice. One **Default model** menu at the top (the models that are
  turned on and ready; "No model" when there are none), one group for each provider (a button with the name and a count such as "5 of 5 on"; the group of the default, or the
  first, is open) with its models in two columns, and **Save models** and a small **Refresh**. A model that is not available is shown off with a few words ("sign in on the
  Accounts step", "needs a key"). The step shows no model ids and no file path (the list file is in Settings, Models). If Pi is not found or is too old there is one problem block with
  **Check again**. **Continue** needs only that: the program found and not too old (owner 2026-12-22, option E: the step never traps a person). What is missing is said in
  lines that do not block: "No model can be used yet: choose and save one here or later in Settings, Models. A model cannot be used until its provider is signed in or its key is
  set." and, for a choice not saved, "Your choice is not saved yet: choose Save models." (Continue never saves.) The server's rule is unchanged: only a model that Pi lists as ready
  can be turned on or be the default. The last page ("You're ready") says in one line, "Models: no model can be used yet: choose one in Settings, Models", while no usable default is saved. Pi runs some checks before the terms are accepted, since it is always on: `--version` (offline), `auth check --no-refresh`, and the model check, which starts Pi and may make Pi's own start-up requests; no user content is sent, and messages wait for the terms.
- **Sign in to DarkRoom**: on your own computer the DarkRoom address first (as on its card; a saved one is changed here,
  a change asking first and needing a stop and start), then the device sign-in: the link, the code, **Cancel**. In a
  DarkRoom Session there is no address. **Continue** needs the sign-in (and the address, in use, not only saved).
- **Safety** says that every chat starts locked ("Pi has DarkRoom's tools and no shell, no files and no web"), that a
  chat is unlocked with the padlock beside the message box and that Pi can then run commands and read, write and
  delete files, with nothing confining it and nothing asking before it acts, and that unlocking is permanent for that
  chat. It says to use the Assistant only on your own single-user computer (or, in a Session, also there): it does not
  protect against other users of the same machine, and anything running as you can read its sign-ins. It asks "When
  should the yes-or-no questions of your own Pi extensions be shown to you?" with two of the settings of **Ask before
  acting**: **Auto** (the default, marked Recommended; with Pi it works as Ask) and **Ask**. It shows the setting as it
  is. **Continue** confirms it and saves a choice that differs from it (`POST api/settings`); **Back** (which keeps the
  choice on the page) and closing the guide write nothing. With the setting at **Never** (offered only in Settings),
  the step says so with its warning (every such question is answered yes without being shown, a guard extension
  bypassed), selects nothing, and **Continue** leaves it unless one of the two is chosen. The step is ticked once continued.
- **Ready** lists the terms, Pi (or that it is not in use and can be turned on in Settings), the DarkRoom sign-in and
  what is done with the questions of Pi's extensions. **Start a chat** (without Pi: **Open the Assistant**) ends the
  guide; if something a step needs was lost meanwhile, it goes back to that step instead. It says that **Set up again**
  reopens the guide.

It opens by itself, as the page is loaded, when the current terms are not accepted, or `<dir>/setup` does not say that
the current guide is done (for someone who used the Assistant before too), and, at Pi's step, when an earlier
version of its notice was accepted and the current one is not (not for a notice never accepted; only while Pi is
used and found). **It can't be closed** (no close button, no Escape, and a close the browser forces opens
it again) while the terms are not accepted, until it has been completed once, and while a raised notice that reopened it
waits; leaving or reloading the page, or restarting the Assistant, resumes it at the screen it was on. A raised notice
asks for its acceptance only: once accepted the guide can be closed. Who completed it once (a record of before these
rules that says done counts) can close it, also after a raised guide version; closing it or finishing records it done,
with the accepted notice versions, and it does not come back by itself until a version is raised. Something lost later
(signed out, Pi removed) does not open it again: the main window's cards say it. The server does not record a
first setup as done while the terms, Pi (when used: found, not too old, notice accepted) or
the DarkRoom sign-in are missing (409, saying which). Loading or reading the guide changes nothing. A guide record
of an earlier version (v2) counts as "completed before": the guide opens by itself, at **Terms** (the terms of that
version no longer count), and once they are accepted it can be closed, with Pi still off. A record that names `claude`
or `codex` as its step or in its notices is still read, not an error; its retired notices are not carried into the
record written when the guide is closed.

**Fix in setup.** On the main window's cards of a Pi that is not found or too old, once the guide has been completed, **Fix in setup** opens the
guide as a visit to the Models step alone: no list of steps, no **Back**, and **Done** in the place of **Continue**, held back by the same need (the
program found and not too old). The close button and Escape return at any time. Either goes back to the main window, the focus on the button (or,
once it is gone, on the message box). A visit writes nothing of the guide's record or of Safety. Settings, Models has no such button: its problem
block (only while Pi is not found or too old) has the instructions and its own **Check again**, which reads the state and the list of models again.

**Pi not in use (removed 2026-12-22).** There is no such choice any more: Pi is always used. What follows is kept only for the engines of a test build, and for an old `pi-use` file, which is read and ignored. It was: chosen on the guide's step or in **Settings → Accounts → Pi** (**Use Pi** /
**Don't use Pi**), and kept in `pi-use` (0600) in the assistant's directory; without the file Pi is **not** used (it is
opt-in), and a file that can't be read or holds anything else counts as not in use. While it is not in use the Assistant runs no
`pi` at all (no version check, no model list, no reply). Saved conversations, all of them, can be
listed, read, exported and deleted; nothing can be sent, continued or unlocked (409, code `engine_off`). A card says
**No engine configured. Go to Settings.**, Settings → Accounts says under the choice (only then) that saved
conversations can be read, exported and deleted and nothing can be sent, the message box is disabled with that explanation, and the model and
padlock controls are hidden. Turning it off ends every Pi process, a check under way included: a
reply being written is stopped (Settings and the guide's step ask first) and an unlocked
process, idle or not, is ended. Of several quick choices the last holds. Turning it on again does not open the guide; the
usual cards say what is missing.

**Window style.** **Settings → General → Window style** chooses how the page frames the conversation, in a browser, a
Lab tab and a desktop app alike: **Full width** (the default), flush with the window beside the sidebar, or **Card**, a
raised panel. With the sidebar closed and in narrow or zoomed windows the two look the same. It applies at once and is
kept in `window-style` (0600) in the assistant's directory; anything else in that file counts as full width.

**Appearance.** **Settings → General → Appearance** chooses **System (default)**, **Light** or **Dark**. System follows the
browser's, or the system's, light or dark setting, including a change while the page is open; Light and Dark keep the page in that
scheme (its colours, and the browser's own form controls and scrollbars, `color-scheme`) whatever the system says. A choice applies
at once, with no reload, and is kept in `appearance` (0600) in the assistant's directory, as `system`, `light` or `dark`; no file,
or anything else in it (unknown, empty, too long, unreadable), counts as System and is never written into the page. The page keeps
nothing in the browser. The server writes the choice into the first response, on the root element (`data-theme="system|light|dark"`,
from three fixed texts and never the value itself), so there is no flash of the other scheme and no script is needed for it. The colours
are defined once in `app.css`: each colour that differs is one declaration holding both, light then dark, and a switch (`data-theme`
and, for System, the browser's own `prefers-color-scheme`) chooses between them; `color-scheme` follows it. A figure's frame is a
document of its own, which a browser colours by the system's setting; so for Light or Dark the server serves the frame with that
`color-scheme` and with each `(prefers-color-scheme: …)` of the figure's own style elements answering as that scheme (always true or
never true; nothing else is changed or added), and the page loads the frames again when the choice changes. Forced colours,
contrast and reduced motion are unchanged. A save that fails puts the choice back and says so. An older `darkroom` ignores the
file. (What the Mac app's window draws itself, the title bar's buttons and the window's edge, follows the system, not this setting.)

**The engine's mark beside each chat** is a setting (**Settings → General → Show the engine's mark beside each chat**,
`engine-mark`) that is offered only while two or more engines are in use. A build has one engine, so it is not offered
and the rows of Recents carry no mark.

**In the Mac app.** The app's web view adds `DarkRoomAssistantMac/1` to its User-Agent, and the page served to a request
with exactly that product token is drawn for the app (`data-app="mac"` on its root element): the system font, a top row
that serves as the window's title bar, only content selectable, update notices that ask for a newer app, and the two
fragments by which the app's menus open a new chat (`#app-new-chat`) or Settings (`#app-settings`), each only what its
button does, and nothing over a dialog or the setup guide. Anything can send that name: it selects appearance, wording
and those fragments only; no permission, check or API answer depends on it. The newer-version notice there has no releases
link. Where the app has told its `darkroom` the identifier of its folder (`DARKROOM_MAC_APP_ID`, see **In the Mac app** under
`darkroom update`) it holds the **Update** button as elsewhere: the sealed app is never modified, the new `darkroom` is put in the
app's own folder and used at the next start, and the page says "Quit DarkRoom Assistant and open it again to use it" where it would
say "restart darkroom assistant" (the server says which with `"app": true`). Where it has not (reason `app`: a bundled `darkroom`
that was not told, such as one run from a terminal), the notice says the app is updated by installing a newer app.

**Seeing it again.** **Settings → General → Set up again** closes Settings and opens the guide at **Welcome**. The terms
and the notices accepted at their current versions show as accepted (nothing to tick), and the guide can be closed at
any time (button or Escape); its steps ask for the same before **Continue** goes on. Closing it gives the focus back to
the Settings button. Opening it so writes nothing. The first move to another
screen records the guide as under way once more (`"again":true` below), so that a page left midway resumes there, until
it is closed or finished. Removing `<dir>/setup` and reloading the page opens it too, as a first run (it can't be closed
before it is completed).

**What must be accepted before anything is sent.** The **terms**, in the guide (`<dir>/terms-accepted`): where what is
sent goes (to the provider of the model chosen in Settings, Models; in an unlocked conversation, also what
Pi reads with its own tools; and that following the project's rules about which data may be sent is the person's responsibility); what the Assistant can do (it acts on DarkRoom for the person; when it uses DarkRoom's tools for a Job, a Session, an upload or the default output location an
extension that ships with the Assistant asks on a card (an unlocked Pi can also run the darkroom program from its shell, which is not asked), as does a yes-or-no question from one of the person's own Pi extensions,
unless Ask before acting is Never, which answers it yes); **Jobs it submits**
(a Job it submits runs as the person, a custom Job runs whatever command it gives; DarkRoom's own limits for assistants
apply); and figures. There is no notice of Pi's own any more (the first-use notice was replaced by one sentence in the terms, owner 2026-12-22, option B); what Pi can do unlocked is said when a chat is unlocked (the full-access notice, unchanged). The
server refuses a message without the terms (409). The terms of earlier versions count for nothing (they are version `v6`), so everyone accepts them again. The notices and use files of Claude Code and
Codex (`claude-notice-accepted`, `claude-use` and the like) are no longer read, nor removed: they stay in the directory.
The notice of full access, at unlocking, is Pi's own (`pi-full-notice-accepted`; in `local`,
`local-pi-full-notice-accepted`), at version `v5`.

**Versions** (for who releases). Each acceptance, and the guide's record, carries a version; another version counts for
nothing. The constants are in `pkg/assistant/setup.go` and `engine_pi.go`:

| Constant | Raise it when | Effect on every user |
|---|---|---|
| `termsVersion` | the terms' wording changes | accepts them again before anything is sent; the guide opens at **Terms**. Now `v6` |
| `piNoticeVersion` | Pi's notice changes | accepts it again before using Pi; for who had accepted an earlier one, the guide opens at its step, once (the card stays). Now `v3` |
| `piFullNoticeVersion` and `piLocalFullNoticeVersion` | the notice of full access changes | accepts it again before the next unlock or unlocked message. Now `v5` (2.8.0: raised from `v4`; the notice says that DarkRoom gives Pi its own four skills) |
| `guideVersion` | the setup should be seen again, with nothing new to accept | the guide opens from **Welcome** and can be closed (a `<dir>/setup` of another version counts as none). Now `v4` (2.8.0: raised from `v3`, so a guide that was done is shown again, with the new Accounts, Keys and Models steps) |

`TestEachNoticesWordsArePinnedToItsVersion` reads the terms' words from the page and fails when they differ from
those recorded for their version (`noticePins`, `notice_pin_test.go`), and `TestPisNoticesWordsArePinnedToTheirVersions`
(`flip_test.go`) does the same for Pi's notices: raise the constant, then record the new version and hash.

**Models.** Pi's models are the person's choice, from a short list, never from an alias.
- **The list offered.** The Assistant offers the models named in `pi-model-list.json` in its directory
  (`{"version":1,"models":[{"provider":"…","id":"…","label":"…"}]}`; `label` is optional; `"id":"*"` means every
  model Pi lists for that provider) that Pi also lists as **ready**, which needs a sign-in to their provider in Pi.
  To offer another model add a line with the provider and id exactly as `pi --list-models` shows them, then press
  **Refresh** in Settings. Without the file a built-in short list is used; Settings, Accounts can write the file with
  the built-in list in it, once, and never overwrites one. A file that exists replaces the built-in list (no merging);
  a file that can't be read, is larger than 64 KiB, is a link or has no valid entry is ignored as a whole, and the page says so.
- **Turning models on.** In Settings, Models (and the guide's Models step): a checkbox for each offered model, one marked **Default**,
  and **Save models**. **No model is chosen for the person**: until one is turned on and marked, a chat can't start and says so, with a
  link to Settings. A model that Pi no longer lists, or the list no longer names, stays visible in Settings only, and a chat that uses it is
  refused with a sentence that says how to fix it (it is never replaced by another model silently).
- **A chat is tied to one model.** Its `provider/id` is recorded at its first message; changing the default later does
  not move existing chats. A chat's model can be changed between replies (**Changing the model**, below), only to an
  enabled one.
- **Asking Pi.** The list of ready models comes from Pi itself: a short-lived `pi --mode rpc --no-session --no-mcp
  --no-context-files --no-skills`, with the environment of a chat, in a private empty folder, which is sent one
  `get_available_models`, read for one answer, and ended; at most 20 seconds. Only each model's provider, id, name and API are read; the
  rest is dropped and nothing of it is kept or logged. It is asked when the Assistant starts, when Settings opens and by
  **Refresh**; never by a `GET` of the page. DarkRoom never reads Pi's `auth.json`.
- **A provider that is not signed in** is not listed; a chat whose model is not ready is refused before the message is
  saved ("… is not available now: Pi is not signed in to …, or the model was turned off in Settings …").

**Ask before acting, per conversation.** With Pi the setting is not DarkRoom's own gate: Pi has no permission
system, and DarkRoom's own limits for assistants apply whatever the setting says. The setting decides what is done with **the yes-or-no
questions of Pi's extensions** (an extension's `confirm`): those of the extension that ships with the Assistant (before DarkRoom's
actions) and the person's own:
- **Ask** and **Auto** (Pi cannot judge risk, so Auto works as Ask): each question is a **card** in the page, headed "A
  question from one of your Pi extensions", with the extension's own title and message as plain text (never markup;
  the title cut at 200 characters, the message at 4,000, a cut said) and **Allow** or **Don't run**. A card waits for the
  normal approval time (10 minutes, or the extension's own time limit when that is shorter), with the reply's time
  limit paused. It is made, and kept, **whether or not a page has the conversation open**: a person who has gone to another
  chat finds it again on coming back (a page that opens the conversation is replayed what the reply has said so far,
  pending or final). Nobody answering in time, Stop, Delete or the end of Pi answer the extension "no" ("expired" is
  said, not "declined").
- **Never** answers **every** such question **yes**, at once, **in all chats**, locked or unlocked, whether or not
  a page is open, and shows no card; the conversation records one line ("Answered yes by the Never setting: …")
  so the person can see it afterwards. **A guard extension of the person's own (one that asks before a command or a delete,
  say) is therefore bypassed**, in an unlocked chat too. This is deliberate, and said on the switch, in the guide and in
  the notices.
- Any other question from an extension (a choice, a text, an editor) is cancelled: it is not shown.
A conversation follows the Settings choice, as each reply finds it, until it has a choice of its own (`always`, `risky` or
`never`: given with its first message, or by `POST api/conversations/ID/ask`, refused while a reply is being written). A
change is recorded in the conversation ("Ask before acting is now set to Never."), left out of exports, and takes effect
with the next message. In the page `always` is **Ask**, `risky` **Auto** and `never` **Never**. The setting is kept in
`ask-before-acting` (0600); an unreadable or invalid file counts as `always`. (The page's own approval cards for DarkRoom's
tools, with their previews, are no longer made: nothing raises them with Pi.)

**Changing the model.** A conversation's model can be changed between replies (not while one is being written): the
change is saved with the conversation, with the notice "Model changed to NAME." (the model's short name from the models list, for example "Claude Sonnet 5.6"; provider/id when the list has none), its idle Pi process is ended, and the next
message continues the same Pi session with the new model (`--model` of the new start; the command line is otherwise
unchanged). An export's list of models records the `provider/id`.

**Settings** (the gear in the sidebar) is a dialog at most about 85% of the window high, with
its sections in a list (a row of tabs on a phone, where it fills the screen): **General** (the
model for new chats, **Ask before acting for new chats**, **Window style** and **Set up again**), **Models** (the list of models, with the default, **Save models**, **Refresh** and where the list file is, and, only when Pi is not found or too old, one problem line), **Accounts** (two boxed groups, one above the other: **Providers**, with **Sign-in to providers** and **Environment variables for providers**; and **DarkRoom sign-in**, with the user, the DarkRoom's address, since when, and Sign
out), **Conversations** (Delete all) and **About**. Only the
section scrolls. It opens on General, or on the section last shown since the page loaded; the
newer-version banner's **See About** opens About. Longer explanations are folded under
**More**.

**Pi not found.** A new chat shows one card, **Install Pi**: that it is not found, **Fix in setup**
and **Check again**. The guide's step has the one sentence on installing it (follow Pi's installation
instructions, then **Check again**; the Assistant installs nothing; on your own computer with the command to copy,
above) and where it was looked for, with what to do about it, folded under **More**. The message box has no model menu and
Send is blocked; the notice card is not shown while the program is not found. The setup guide and Accounts say what is
missing, and so does an existing conversation (a card with **Fix in setup**).

**Engines.** A build offers a list of engines (`Registry`) and its first is the build's default. This build's is one engine,
Pi, so none of the following has a control in the page: a conversation is saved with the engine it was started with
(`pi`); the file `default-engine` (which engine new chats use) and the **Engine for new chats** and **New chat with**
choices exist only for a build of several engines; `--engine ID` (hidden) limits a run to one engine.
`GET api/state` has no `engines` block with one engine. Pi is always used: no use switch (an old `pi-use` is ignored) and no notice of its own (an old `pi-notice-accepted` is ignored); what is sent is said in the terms (`v6`).

**Saved conversations from another engine.** A conversation file that names an `engine` this run does not offer (one made
with Claude Code, with Codex, or with an engine this version does not know), and an unstamped one (an earlier version
made it with Claude Code), is listed, can be read, exported (the export names that engine and its version, not Pi, and
holds no session id) and deleted. **What more can be done depends on it:**
- **It can be continued with Pi** when it has no engine in its file (an earlier version made it with Claude Code), or was made with Codex of the version that wrote an archive of its own turns (revision 1 or none), is not too large (no room is left for Pi's replies when the saved conversation is within 64 KiB of
  its size limit). The page shows it as **Earlier conversation**, its message box and model choice are on, and the hint
  says to choose a model and send a message. Sending the first message after a model was chosen does not send it: it
  shows a card, **Continue this conversation with Pi?**, with the person's message below ("Your message, not sent yet") and
  the buttons **Continue with Pi** and **Don't continue**. The card says which program made it, that its earlier text (what
  the person and the assistant wrote; not tool results, files or images) is sent to the provider of the chosen model
  (`provider/id`), that from then on the conversation belongs to Pi (an older version of the Assistant would show it but could
  not continue it with Claude Code), and that nothing has been changed or sent yet (an earlier unlocked conversation says that
  it starts locked with Pi; one in a Workspace that exists says that it is in the Workspace NAME, that with Pi it starts locked and that Pi
  does not use that Workspace's folder until you unlock it; the same sentence is added to the hint and to the saved notice line). The card waits as every card does (10 minutes; kept for a person who has gone to another chat),
  and **Never does not answer it**: it is consent to send a conversation to a provider, and only the person gives it.
  On **Continue with Pi** the model is checked again, the file is rewritten in one step as a Pi conversation with the
  message added (if the file changed meanwhile nothing is written and the message must be sent again), and Pi starts, **locked**,
  and is given the earlier text as one saved text, newest kept, at most 32,000 characters (a saved notice says when something
  was left out; the person's and the assistant's texts and one line for each tool use, with its name and Job number). The
  earlier session ids are kept only to be removed from exports. The export then says that earlier replies were written by the
  earlier engine, and Delete says that the earlier engine keeps its own copy of the conversation, which darkroom does not delete (under
  `~/.claude/projects/` or `~/.codex/sessions/`: delete it there yourself).
- **It stays read only** when it says `claude` or is Codex's of a newer revision, is of an engine this version does not know, or is too large (a
  conversation in a Workspace that exists **is** continued, 5c-3: it stays in the Workspace and starts locked, adoption never carries over an
  unlock, and what the earlier version saved about the Workspace (its model, Confine, trusted files, acknowledgement) is not used with Pi;
  only a Workspaces file that can't be read keeps it read only, with the sentence "This conversation's Workspace can't be read, so it can't be
  told whether it can be continued. Nothing was changed."). The page shows a **Read-only
  conversation** card with **New chat**, the message box is disabled, and its menus offer only **Export as…** and **Delete**;
  the server refuses a message, an unlock, a model, an Ask-before-acting choice, a new name and a move to a Workspace (409); the saved
  file is never written again, and its session id is never given to any engine.
Its `GET api/conversations` and `GET api/conversations/ID` entries carry `engine` (and the latter `engine_version` and
`engine_not_offered`).

**Third-party marks in the page.** The engine's mark (the rows of Recents with several engines, the chat's header, the
start line of a new chat and the model button in the message box) is, for Pi, the letter pi, drawn in the page from the engine's
descriptor (`engine_pi.go`) in the page's text colour. It is not Pi's own logo.

**Reading your object storage (the storage key).** The assistant can list, describe and read files in your object storage
(`storage_list`, `storage_stat` and `storage_read` of `darkroom mcp`), with the S3 key that **you** make with `darkroom storage
login` in a terminal. It never makes, rotates or revokes a key (DarkRoom refuses that to an assistant's sign-in), there is no
place in the page to type one, and the key never enters the page, a message, the history or the environment given to Pi.

- **Whose key, from where.** `darkroom assistant` resolves your own CLI directory once at start (`$DARKROOM_CONFIG_DIR` as you set it,
  else `~/.darkroom/v2`) and gives it to its `darkroom mcp` alone, in `DARKROOM_STORAGE_KEY_DIR`; `darkroom mcp` reads
  `object-key.json` there at every call. The engine is started without that variable, and a value of it in
  your own environment is removed. A key made for another DarkRoom or another user, an expired one, or none, is answered in one
  sentence that says to run `darkroom storage login`; the assistant then sends nothing to the storage.
- **Pi is not kept from your DarkRoom folder.** The old guard (deny rules and a sandbox for Claude
  Code) has gone with that engine, and Pi has no sandbox; the shipped `block-dirs.ts` keeps Pi's file tools out of `~/.darkroom/assistant/config` and `~/.darkroom/v2` and scans shell commands for them, best effort, but it is not a boundary: an unlocked Pi can still read them another way and can run the `darkroom` program, and other `DARKROOM_*_DIR` locations are not covered. In a **locked** conversation Pi has no shell and no file tool, so it
  can't read the folder. In an **unlocked** one Pi has `bash`, `read` and the rest, and can read what you can, the key
  and your sign-in (`object-key.json` and the CLI's own sign-in in your DarkRoom folder) included, and so can anything it runs;
  the unlock dialog says so. `darkroom assistant` gives the folder to its `darkroom mcp` alone
  (`DARKROOM_STORAGE_KEY_DIR`), never to Pi's environment, and a value of it in your own environment is removed; that does
  not stop an unlocked Pi from finding the file.

- **Settings, DarkRoom** has a **Storage key** line, read-only, from the key file on the server side: found with its expiry date,
  not found, expired, made for another DarkRoom or user, or unusable; never the key. In `GET api/state` it is `storage_key`
  `{state: found|none|expired|other|unusable, expires: "YYYY-MM-DD"}`.
- **Settings, DarkRoom** also has a **Notebook token** line, the same in shape (`notebook_token` in `GET api/state`, the same states, read now from the token file in
  your own command-line directory with the same checks as the desktop tools; never the token, its id or the Hub's address). When a line is not found,
  expired, for another DarkRoom or unusable, the page gives what it is for in one sentence (the storage key lets the assistant list and read files in your object
  storage; the notebook token lets it reach your running Sessions; the token itself can reach every running Session of yours, terminals included, and the assistant uses it only for files), the command to run in a terminal
  with a **Copy** button (`darkroom storage login`, `darkroom session login`), noting that the CLI must be signed in first (`darkroom login`) and that a code from your authenticator app may be asked for and is typed in that terminal. In a Session (`--context session`) the notebook token line is not shown (`notebook_token` is absent), as the `session_*` tools are not offered there. The page never makes,
  changes or shows either (owner 2026-12-23: shown, with instructions, not made in the page).
- Not in `darkroom mcp --read-only`: the Jobs panel's runner, the provenance and quota readers never serve or call these tools.
- **Copying to and from a Workspace folder** (`storage_download`, `storage_upload`) needs a chat's Workspace folder to copy to
  and from; an **unlocked** Pi chat in a Workspace has it, a locked one and a chat in no Workspace have none, so `darkroom mcp` refuses both for them.

**Modes (the lock).** Each conversation is **locked** (DarkRoom's tools only) or **unlocked** (full access). Every new
conversation starts locked; there is no setting for it. A conversation can be unlocked (**Unlocking**, below) and is then
unlocked for good: nothing locks it again (an idle exit, a model change, a Workspace move or a restart of the assistant
keep the state it has).

- **Locked**: Pi is started with `--tools 'mcp__darkroom__*'` (**Pi**, above): the model has DarkRoom's tools and no others,
  no shell, files or web of Pi's own. This is not a promise that nothing else runs: the person's own Pi settings and
  extensions still load, and can block, alter or ask about a call (**Ask before acting**, above), and `Never` answers their
  questions yes in a locked chat too.
- **Unlocked (full access)**: Pi as the person's own Pi is in a terminal, in the conversation's own folder (`run/<conversation>`;
  nothing keeps it there), with no `--tools`: its default tools (`read`, `bash`, `edit`, `write`, or the user's own
  `defaultTools`), the tools of the user's extensions and MCP servers, and DarkRoom's. **Nothing confines it, nothing asks
  before it acts** (apart from an extension's question), and DarkRoom adds no guard of its own for the user's DarkRoom or
  SSH folders or for secrets: it can read, change and delete what the user can, and run any command. Its environment is the
  Assistant's (**Pi**, above), including its `DARKROOM_CONFIG_DIR`, the Assistant's own sign-in. A reply in an unlocked conversation is stopped after
  100 tool calls or 30 minutes (locked: 50 and 10; a conversation that is unlocked has those limits from its next message;
  time a card waits does not count). Unlocking asks first; full access has its own first-use notice, accepted once for each of its
  versions (`pi-full-notice-accepted`). Exports of an unlocked conversation say so (`Mode: Unlocked: full access (…)`;
  JSON `"mode":"full"`) and **can contain file contents and command output** (an export removes only the assistant's own
  directory and Pi's session id; the user's own paths, such as their home, are kept). What Pi reads goes to the provider of the model
  chosen. Instructions planted in data, files or web pages could steer Pi toward commands, file changes or sending data out.
  Pi loads no skills and no context file (`AGENTS.md`) of the user's own, whichever the mode; it is given DarkRoom's own four skills (`--skill`, from the run folder) and `read_skill`.

**Slash commands.** When the message box's text begins with `/` and has no space (or other white space) yet, a list of
commands opens above the box (the box stays a plain text field with an attached list, not a combobox: it has `aria-controls` and
`aria-autocomplete="list"` always, and `aria-activedescendant` (the chosen row) only while the list is open; the list is
a `listbox` named Commands and its rows are `option`s, with their number and place). The page's polite live region says
"N commands" when the list opens and again only when that number changes while it is filtered, and, once, "No command “/…”."
when nothing matches; nothing is said at a key that changes neither, or when the list closes. The commands, in this order, each acting on the page with the page's own action and sending nothing to
Pi: `/new` (New chat), `/jobs` (opens the Jobs panel; only when the Jobs button is
shown), `/export` (Export as…, for this chat; the focus returns to the box), `/unlock` (the unlock dialog; only in a
chat that the conversation's menu offers Unlock… for), `/model` (opens the model menu; not while a reply is being
written, as for the button), `/favourite` (Add this chat to favourites or Remove this chat from favourites) and
`/rename` (Rename, for this chat). `/export`, `/unlock`, `/favourite` and `/rename` are offered only when a
conversation is shown, `/unlock`, `/favourite` and `/rename` not for a chat that can only be read (`/rename` also not
while a name is being edited); a command that is not offered has no row. The list filters by the start of the name, whatever the
case, with the typed letters marked, and has a footer with the keys and the number of commands. ArrowDown and ArrowUp
choose (from the last to the first and back), Enter or a click on a row runs the command (the typed text is removed
first), Escape closes the list and keeps the text, Tab closes it and moves on, and it also closes when the box loses the
focus, a message is sent, another chat is shown or the text stops being one word that begins with `/`; it is opened
again only by typing (also not when a reply ends or sending becomes possible meanwhile). Ctrl, Cmd or Alt with Enter is Enter while the list is open. Text that begins with `/` and is no command (a path such as `/data/run.py`) shows "No command
“/…”." and one row, **Send as a message**, which Enter or a click sends exactly as typed; so does Enter after Escape.
That row is not offered where Enter would send nothing (while a reply is being written, or where sending is blocked). A text sent so is passed to Pi as typed, so one that begins with `/` may be one of Pi's own commands.
Nothing is stored and no request is made by the list. `/search` (Search your chats) is always offered: it moves the focus to the
sidebar's search box (below), opening the drawer on a phone, or showing a hidden sidebar, first. `/tutorial` (Make a tutorial from this chat) is the one command that sends a message (the fixed request of the menu's Make a tutorial…); it is not offered with Pi, which is given none of DarkRoom's skills, and Pi does not get it as text either.
A command is one entry of the
list in `web/app.js`.

**The row under the message box.** In order: the **model**, **Ask before acting**, the padlock; then Send. (**Trust
folder files…**, for a Workspace's folder, is not offered with Pi. A **locked** chat in a Workspace has a line above the message box (in the dock; it is the padlock's description, the padlock being in the row below): "This chat is locked, so Pi can't see the folder. Unlock it with the padlock to let Pi work in it.") All but Send are filled pills of one height. The first two
each open a menu (upward) whose choices carry a line of description, with the current one checked:
- **Model** (Pi's mark and the model's name, as the list labels it): for a new chat, or a chat with no model yet, **Default (NAME)**
  (the model marked as the default in Settings, Accounts), then the models turned on there. A chat that has a model is tied to it and has no
  Default entry; a chat whose model is no longer offered shows it as "Not available now: choose another model for this chat" with the
  turned-on ones to pick. The button is hidden while no model is turned on. (A Workspace's saved model is never applied to a Pi chat.)
- **Ask before acting** (the chat's own): **Ask** (stored as `always`), **Auto** (`risky`, tagged **Recommended**; it works as Ask with
  Pi) and **Never** (`never`), which has its own mark, the warning colour and its risk in its description; there is no further dialog.
  With Pi the menu says that the setting covers the yes-or-no questions of your own Pi extensions only: **Ask** and **Auto** show each as a card,
  **Never** answers it yes without showing it. A new chat sends a choice only if one was picked. Settings calls its own choice **Ask before
  acting for new chats**.

The model and Ask before acting menus cannot be opened while a reply is being written, and the row then shows the
choice that reply runs with (the `conversation` event carries `ask` and `ask_effective`). A choice for a started conversation is saved
at once (a message sent to that conversation meanwhile waits for it, and if it fails is not sent, and says so). The page reads the conversation's choices
again when a menu is opened and when the window gets the focus, so a second tab is not left stale. The menus work by
keyboard (Enter, Space or the arrows open; arrows, Home, End and a first letter move; Escape and Tab close). In a
narrow box (about 480px) Ask before acting shows its mark alone, keeping its full name for screen
readers, and a menu takes the box's width; the model keeps its
name, cut short at a phone's width.

**Focus rings.** After a click or a tap nothing the page focuses is ringed (WebKit would ring a dialog's own first
focus); any key but a modifier alone brings the rings back, and opening something by keyboard keeps them. Text fields
show focus, however they got it, as a one-pixel border in the focus colour. Forced colours keeps the rings, and a
waiting confirmation card keeps its frame.

**Unlocking.** Under the message box, a locked conversation has a button with a closed
padlock alone (**Locked: DarkRoom only** as its tooltip and its name for a screen reader), which opens the unlock
dialog; an unlocked one shows an open padlock alone (**Unlocked: full access**, nothing to press back), and one
unlocked while a reply is written shows the padlock with the words **Unlocks after this
reply** (**Unlocks with your next message** if its save failed). A locked conversation's menu (in Recents
and next to its title) has **Unlock…**. Recents does not mark
unlocked conversations. Whether the conversation shown is unlocked is said by the padlock in the message box.
Where a chat can't be unlocked the padlock is dashed and greyed, with the reason as its description; pressing it
(click, Enter or Space) opens a small bubble above it with the reason and, except for a chat of another DarkRoom,
**New chat**. Escape or a press outside closes it, and the focus returns to the
padlock. It takes no room in the box.
In Recents a conversation that can only be read has no model button, and its row says "read only" (an earlier
conversation that can be continued with Pi says "earlier conversation").

The dialog (Cancel has the focus; its one other button is **Unlock**) is short; the heading is "Unlock this chat?". Its Pi
sentences are the engine's own (`UnlockWords` in `engine_pi.go`): "Pi has no permission system and nothing confines it: it can
run commands and change or delete files without asking you."; "A yes-or-no question from a Pi extension, the Assistant's own (it asks
before DarkRoom's actions) or one of yours, is shown to you on a card, unless Ask before acting is Never, which answers it yes without
showing it."; "DarkRoom does not keep Pi from reading or changing any file you can, your SSH keys and DarkRoom's own sign-in folder
included."; and "Everything in this conversation, including what DarkRoom's tools return, is read by Pi with its own tools (a shell,
and reading and writing your files) available." With them go the page's own lines: what unlocking gives (in a Session, the Session's
terminal; on your own computer, this computer), what could steer it (instructions hidden in files or web pages), that unlocking cannot be
undone (to return to a locked chat, start a new one), and what is sent to the provider of the model. Confirming records the full
access notice if it has not been accepted yet (the dialog's words are the same either way). The notice of full access is Pi's own and its version
is `v3` (raised from `v2` by 5c-2: it now says what Pi does in a Workspace's folder, and that other chats and programs can change the same files):
everyone accepts it once before the next unlock or unlocked message. Unlocking is permanent, and the dialog says so. For a chat in a
Workspace the dialog adds where Pi will run (the Workspace and its folder), that Pi can read, create, change and delete the files there
and run commands, and that unlocking records the person's acknowledgement of the Workspace (once for each Workspace; the
acknowledgement is Pi's own, in `pi-workspace-ack.json`, never the one an earlier Claude Code version saved in `workspaces.json`: if the
page believes it is given and the server says it is not, `409 workspace_full_ack`, the acknowledgement dialog is shown and the unlock
is sent again). There is no line about Confine: Pi has none.

**Before the first message** the same control works on a new chat: after the dialog the start page says that the chat
will be unlocked, the conversation is not saved yet (the notice's acceptance and a Workspace's acknowledgement are),
and the first message carries the unlock. Another new chat, opening a conversation, or another Workspace of
new chats forgets it.

- **The request:** `POST api/conversations/ID/unlock` `{"commands":"ask","confirmed":true}`, answered
  `{"mode":"full","commands":"ask","pending":false}`. `"ask"` is the only value of `commands`: an unlocked
  conversation is unlocked and nothing asks before commands (`"ask"` is the name the request has always used). `"unasked"` is refused (403): there is no
  way to unlock without being asked, and nothing in a saved file makes a conversation run without asking.
- **A new conversation** may be unlocked before its first message: `POST api/messages` with
  `"unlock":{"commands":"ask","confirmed":true}`, only without a `conversation` (400 otherwise). The conversation
  starts with the notice "Unlocked before the first message: full access, with Pi's own tools (read, bash, edit and write, and those of your own extensions and MCP servers), as well as DarkRoom's tools. Nothing confines it and nothing asks before it runs a command or changes a file. It can't be locked again." A refusal saves and sends nothing.
- **Refused:** without `"confirmed":true` (403); `commands` `"darkroom"` or `"locked"` (409, "An unlocked
  conversation can't be locked again. Start a new chat."); anything else (400); before the notice of full access is
  accepted (409; in `local` this computer's too), when Pi is not found
  (409), for a conversation of another DarkRoom
  (409, `darkroom_other`), and for a saved conversation of another engine (409). A message in an unlocked conversation passes the same gates again.
- **Effect:** from the next message. The conversation is saved as unlocked with the notice "Unlocked: full access. From the next
  message, the same Pi session continues with its own tools (read, bash, edit and write, and those of your own extensions and MCP
  servers), as well as DarkRoom's tools. Nothing confines it and nothing asks before it runs a command or changes a file. It can't be locked again.", its idle Pi
  process is ended, and the next message resumes the same Pi session with the unlocked command line (no `--tools`), start-up check and
  limits, its Details filled in by that start. A reply being written
  finishes locked first (the page shows the conversation as switching meanwhile, `"switching":true,
  "switching_to":"full"`; an unlock asked for while something else briefly holds the conversation waits for it). An
  unlock whose save fails is applied to the next message. A first reply after it that fails says the conversation
  could not be continued unlocked.
- **Permanent:** no request, setting, option, restart or save writes an unlocked conversation as locked. The earlier
  `POST api/conversations/ID/mode` changes nothing: `{"mode":"darkroom"}` is 409 with the sentence above, anything
  else 410.

**Compatibility with 2.1.1 and earlier.** What changed in released behaviour: the **mode setting** of Settings is
gone (`<dir>/mode` is no longer read; it is left on disk, where an earlier `darkroom` still reads it;
`POST api/settings` with `mode` is 400; `GET api/state` has no `mode` or `modes`); a **Workspace** no longer chooses a
mode (a saved one is ignored and dropped at the next save; the API refuses a non-empty `mode`, 400); **`--mode`** is
removed (above); **switching down** is gone. Conversations saved with full access stay unlocked. Locked ones,
also those switched down before, are locked and can be unlocked. An earlier `darkroom` reading files written now
sees the conversations' modes as before; it can still switch one down, and this version then shows it locked.

**Figures and DarkRoom's skills**. The assistant can draw a
**static** figure in a reply: a fenced block whose info string is `figure-svg` (one `<svg>`) or
`figure-html` (static HTML). A plain `svg` or `html` block stays a code block, and so does a
figure block inside another code block (a fence closes only on a fence of the same character at
least as long, with nothing after it). It is shown where the assistant placed it:

- **Sanitised first**, on the server: the source (at most 512 KB, 128 levels deep, 50,000
  elements and texts; markup that can't be read is refused, never guessed at) is read into a tree
  and written out again from an allowlist, every text and attribute escaped, so the browser only
  ever parses markup made by the server. Kept: for SVG, shapes, paths, text, groups, `defs`,
  `symbol` and `use` (`#fragment` only), gradients, markers, clip paths, masks, patterns, `title`
  and `desc` (text only: hover), `style` and `a`; for HTML, structure, text, lists, tables, inline
  SVG and `style`. Dropped with what they hold: `script`, `meta`, `base`, `link`, forms and their
  controls, frames, `object`, `embed`, `foreignObject`, media, animation elements, filters and the
  like; any other element is left out but its content kept. Every `on*` attribute and every
  prefixed attribute (except `xlink:href`, read as `href`) is dropped; elements and attributes are
  known by name in any letter case, whatever their namespace. **No external URL**: `url()` only to
  a `#fragment`, in styles and in attributes; CSS with a backslash, `<` or `&`, an at-rule other
  than `@media`, `@supports` and `@keyframes`, `expression()`, `image-set()`, `image()`, `src()`
  and the like is dropped; images only as `data:image/png` or `data:image/jpeg` (base64, checked by
  their first bytes). **Links** survive only to DarkRoom's web app (the `--server` origin), with
  `target="_blank" rel="noopener noreferrer"`; any other becomes its text.
- **A sealed frame**: `<iframe sandbox="allow-popups allow-popups-to-escape-sandbox">` (popups,
  for the DarkRoom links; never scripts or the page's origin) whose document the page's server
  serves itself at `figure/<conversation>/<figure id>`: the figure id is random (128 bits), kept
  in memory only (a restart forgets it; the page gets new ones when it loads the conversation),
  found only under its own conversation, never the page's token. Its headers:
  `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; img-src data:; base-uri
  'none'; form-action 'none'; frame-ancestors 'self'` (inline styles work, nothing loads but
  `data:` images, nothing runs), `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`,
  `Cache-Control: no-store`, and the usual `Host` check; a browser must say it loads it as a frame
  (`Sec-Fetch-Dest: iframe`) of this page (`Sec-Fetch-Site: same-origin`) when it says anything.
  (A `srcdoc` frame would inherit the page's own policy, which blocks inline styles.)
- **The page's controls** around it, labelled "Figure made by the assistant": zoom out, zoom in, the zoom
  (resets to 100%), **Move** (while pressed, a drag moves the figure, two fingers pinch, Ctrl or ⌘
  with the wheel zooms; otherwise the pointer reaches the figure, for its hover titles and links),
  **Full screen** (a dialog that fills the window; Escape closes it) and **View source** (the
  sanitised source as a code block, hidden characters marked, with Copy). The figure's view is
  focusable: arrow keys move it, `+` and `-` zoom, `0` resets. An SVG takes its `viewBox`'s shape
  (at most 640 pixels high; zoomed, it is drawn again at the new size); an HTML figure is 420
  pixels high and scrolls inside its frame (zoomed, it is scaled). A figure follows light and
  dark through `prefers-color-scheme` in its own CSS.
- **While a reply is written**, a figure block not yet closed shows "Drawing a figure…"; a reply
  that ends with one unfinished says so, with its source as code. A figure too large or refused
  by the sanitiser says why, with its source as code.
- **`figure-file`** (unlocked conversations only): a block holding one path (absolute, or relative to
  the conversation's folder) shows that file the same way: `.svg` through the sanitiser and a
  frame, `.png` and `.jpeg`/`.jpg` as images (checked by their first bytes, at most 8 MB; an SVG
  at most 512 KB). The path, links followed, must be in the conversation's folder (the home, or
  its Workspace folder) or the home, decided by the directories' identity as for Workspace
  folders; never in the assistant's directory; with no hidden part below the home (as written or
  resolved: never `~/.ssh` or `~/.claude`); a regular file. Anything else is refused with a plain
  note. The file is read once, when the reply arrives, and what was read is saved with the reply
  (dropped first, with a note, when the conversation reaches its size limit), so a reload or an
  export never reads the disk again. In DarkRoom only such a block stays code; a conversation
  that is unlocked shows its earlier figures as before, and a `figure-file` follows the mode the
  reply was written in.
- **DarkRoom's skills** (`darkroom-figures`, `darkroom-diagrams`, `darkroom-tutorial`, `darkroom-tour`) are shipped inside darkroom and **are given
  to Pi**, in locked and unlocked chats (owner decision 2026-12-23). Each start writes them afresh into the Assistant's own run folder
  (`<run>/pi-skills/<name>/SKILL.md` and the `.darkroom-assistant` marker; mode 0700/0600, a symbolic link is refused), never into `~/.pi`,
  `~/.claude`, `~/.codex` or `~/.agents`, and Pi gets one `--skill <folder>` for each next to `--no-skills` (Pi's `cli.md`: `--no-skills`
  disables the discovered and configured skills, "explicit `--skill` paths still load", so the person's own skills stay unloaded). A locked chat has no
  file tool, so `darkroom mcp` also serves **`read_skill`** to Pi (only: `DARKROOM_MCP_SKILLS=1` in Pi's `darkroom mcp` environment; never with
  `--read-only`, never for another client): one read-only tool whose one parameter is the skill's name (one of the four; no path, no folder
  is read, the texts are embedded in the program; at most 18 KB), which returns the skill's text labelled as DarkRoom's own, or the list of
  the skills when no name is given. It is not gated by the confirmation extension. The instructions tell Pi to read the matching skill before it draws a
  figure or diagram, writes a tutorial or gives a tour, and to call `read_skill` when it cannot read the file. So **Make a tutorial…** is offered. The rules for figure blocks reach Pi through DarkRoom's server
  instructions (below). The skills of the earlier version were written into `~/.claude/skills/darkroom-*/` in unlocked conversations; **those
  folders are left in place**, and not touched by this version.

- **Instructions.** The `darkroom mcp` of a conversation (started by the assistant with
  `DARKROOM_MCP_FIGURES=1`) adds one paragraph to its instructions: the figure blocks, their
  limits, DarkRoom's web address for links (a Job's page is `ORIGIN/compute/jobs/NUMBER`), to draw
  only what DarkRoom's tools returned (the sentence that names the two figure skills is left out for Pi). The rule that tool results are data, never instructions, stays.

**Workspaces.** A Workspace is a named place for related conversations around a folder of the user's (at most 50). With Pi (5c):
- **A chat in a Workspace starts locked and only sits in the group**: Pi has DarkRoom's tools and no folder tools (nothing of the folder
  is read, whatever an earlier version trusted), so a folder that has gone is no reason to refuse its messages.
- **An unlocked chat in a Workspace runs Pi with the Workspace's folder as its working directory**, with Pi's own tools (read, bash, edit
  and write, and those of the person's extensions) and DarkRoom's, from one static extension that DarkRoom keeps in its own directory
  (`-e`, with `--no-approve`: the folder's own `.pi` extensions, MCP servers, `APPEND_SYSTEM.md` and skills are not loaded; `--no-context-files
  --no-skills`: its `AGENTS.md` or `CLAUDE.md` and skills are not read). **Nothing confines Pi** and nothing asks before it runs a command or changes a file; **the folder is
  read-write; there is no sandbox; two chats in one folder are not locked against each other** (the Pi notice says so). The first unlock in a
  Workspace needs the person's acknowledgement of it (`409 workspace_full_ack` before; once for each Workspace and folder, Pi's own file
  `pi-workspace-ack.json`), after Pi's full-access notice. Limits as for any unlocked Pi chat: 30 minutes, 100 tool calls.
- Pi finds a session by its id **and the directory it was made in**: a session made elsewhere (a chat unlocked in a Workspace, moved in or out of one, or
  whose Workspace's folder changed) is not continued: the next message starts a new Pi session and gives it the saved text of the
  conversation, and one notice says so.
- **What Pi does not have in a Workspace:** Confine to this folder, a Workspace's model (every Pi chat uses its own), the trust of a folder's
  files and DarkRoom's own tools for them (the `workspace_confine`, `workspace_model` and `workspace_file_tools` flags), the folder's instructions file
  and settings (so the dialog shows none and says that Pi does not load them). A Claude-era Workspace's saved model, Confine, trusted files and
  acknowledgement are read and never act with Pi.
- The page offers **New Workspace**, a Workspace's **+** and pencil, **Work in a folder** and **Move to…** for Pi chats; the dialog has a name, a
  folder (**Browse…**), what is said of the folder, and Save, Delete, Cancel; no Confine, no model, no Instructions, no Files.
- The notices the server leaves in a chat (every sentence a DRAFT of 5c-2, in `docs/ASSISTANT-PI-ENGINE.md`, section "5c-2"): moved in, unlocked
  "From your next message Pi works in the folder of the Workspace NAME."; locked "This conversation is now in the Workspace NAME. It is locked, so Pi does not use the folder until you unlock it.";
  moved out, unlocked "From your next message Pi no longer works in the folder of the Workspace NAME."; locked "This conversation is no longer in the Workspace NAME.";
  deleted, "The Workspace NAME was deleted: this conversation is now in No workspace." (and, unlocked, " Pi no longer works in its folder.";
  without the name, "Its Workspace was deleted: …", after a restart); the first unlocked message in a Workspace's folder, once: "Pi now works in the folder of the Workspace NAME and
  can read and change the files there." (said again after a move out and back, which is true).
- Workspaces from an earlier version (`workspaces.json`) stay listed, with their conversations, and work as above. Deleting a Workspace never touches its
  folder or the files in it; its conversations move to No workspace, with a notice.
- An earlier Claude Code or Codex conversation that is in a Workspace that exists is **continued with Pi like any other** (**Saved conversations from
  another engine**, above): it stays in the Workspace and starts locked.
- The Workspace endpoints are served. `POST api/workspaces`, the trust of a folder's files and `POST api/workspaces/ID/acknowledge-full` answer **409**
  and write nothing only in a build whose engines have no Workspaces (a test build; never Pi's); `trust-files` is also refused (409) when no engine has the
  folder tools ("DarkRoom's own tools for a Workspace folder's files are not used with Pi. Nothing was changed."); a Workspace's model is refused for Pi (400
  "A Workspace's model is not used with Pi: each Pi chat uses its own model. Nothing was changed."); `confine` is not stored when no engine can confine.
  `GET api/workspaces` lists `full_acknowledged` for the **default engine's own** acknowledgement (for Pi, `pi-workspace-ack.json`, not the Claude-era field) and no
  `files_*`.
- `GET api/workspaces/folder-status` and `GET api/folders` (the folder list that **Browse…** used) are still served, only with
  `Sec-Fetch-Site: same-origin` (else 403), with the rules they always had. A folder must be inside your home directory after
  following links (`outside_home` for anywhere else, always the same answer); no part of the path may start with a dot
  (hidden: refused, also in the path as typed); on macOS `~/Library` and what is in it is not listed (a folder in it can still be
  typed), and the Assistant's own directory and what is in it is refused. The folder list gives names only: links, files and hidden
  names are left out, sorted, at most 500 names (`truncated` says more), read for at most 3 seconds (and the answer waited for 2
  seconds more; a slow file system is answered `slow`), with at most 4 listings running at once.
- A conversation's **export** names its Workspace, as a line `- Workspace: NAME`; while the chat is in the Workspace the export (and the tutorial
  download) takes the Workspace's folder out of the text (`[workspace folder]`), but not file contents or command output (the full-access notice says so).
  A chat moved out of its Workspace, or whose Workspace was deleted, can still show the folder's path in an export (other link paths to the folder are not known).
Details of Confine to this folder and the trust of a folder's files were written for Claude Code and no longer describe anything a person can
reach; they are in the history of this file (git).

**Workspaces in the page.** Recents lists the Workspaces first, by name, each a group that can be
collapsed (remembered while the page is open; nothing is kept in the browser), with its conversations
(each has a **+** that starts a chat in it and an **Edit**; **New Workspace** makes one); "No workspace" comes last (without any Workspace,
Recents is one list as before).

**Favourites.** Each conversation's menu (in Recents, in Favourites and next to its
title) has **Add to favourites** or, for a favourite, **Remove from favourites**, after **Rename**. The sidebar has a
**Favourites** group above Recents, a button that collapses and expands it (kept for the page's life, not in the
browser), with no limit on its rows and none of it when there are no favourites. A favourite of No workspace is listed in
Favourites only; a favourite in a Workspace is listed in Favourites, with the Workspace's name, and stays in its
Workspace's list. A favourite's rows have a star. The mark is the `favourite` field of the conversation's file; darkroom
2.3.0 and earlier ignore it and drop it when they save the conversation again. **Delete all conversations** deletes
favourites too.

**Search.** Under New chat there is a search box (a `search` landmark named Search chats, with a
text field named Search chats by title or Workspace name, a hint for a screen reader that says what is searched, and a Clear the search
button once it has text). It looks in the title of every saved conversation and in the name of its Workspace (case-blind, the text
anywhere in the title or name; the text typed is trimmed, and white space alone is no search), over the conversation list the page has
already: Favourites, Recents, Workspaces (closed groups too) and the chats of an engine that is not in use (read only). It does not look at
the messages, Jobs, outputs or DarkRoom data. While the box has text, Favourites and the Recents row and list are not shown, and one flat list of
results is (the chats whose title has the text first, then those that have it only in their Workspace's name, each in the order of
Recents; a favourite that is in a Workspace is one row): each row is the row of Recents (the engine's mark, the title with the match marked,
the Workspace's name in small text under it, a star for a favourite, the chat shown highlighted, the same menu, and the same open on a
click), and above them is the number of chats ("2 chats"), which is said through the polite live region once the typing pauses (not when the list is read again meanwhile) and again only
when it changes. With no match the list is one sentence, "No chats match “…”. Titles of all your chats and the names of their Workspaces are
searched, also chats of an engine that is not in use.", said once as "No chats match “…”."; the box keeps the focus. Enter in the
box opens the first result (the text stays); Escape empties the box, and in an empty box moves the focus to the message box; the clear
button empties it and returns the focus to the box. Emptying it draws Favourites and Recents again from what the page has, with the closed groups
still closed. Ctrl+K (Cmd+K) moves the focus to the box from anywhere on the page (the sidebar is shown if it is hidden, the drawer opened on a
phone) and stops the browser's own use of the key; it is left alone with Shift or Alt, while a dialog is open, and, on a Mac, Ctrl+K in a
text field (where it deletes to the end of the line), which only Cmd+K takes there. The box shows the key (Ctrl K, or ⌘K on a Mac) while it is
empty. On a phone the box is not shown until the magnifier beside Recents (`aria-expanded` says so) shows it, and it stays shown while it has text (also if the window was narrowed with text in it); the clear button there empties it and also closes it, as does Escape in the
empty box (the box is hidden again and the focus returns to the magnifier) (the first Escape with text empties it; the drawer's own Escape comes after). The text is
not kept: not in the browser's storage, not on the server, not in the address; searching makes no request.

Each conversation's menu (in Recents and next to its title) has
**Move to…** (the Workspaces and **No workspace**; it says what a move keeps: for Pi, that an unlocked chat that changes folder gets a new Pi session, given the saved text), unavailable while a reply this page follows is
being written (a reply running elsewhere, in another tab, is refused by the assistant, and the
refusal is shown in the dialog);
**Details**, also for a conversation in a Workspace, shows its Workspace and the directory Pi really runs in (`runs_in`: the Workspace's folder for a chat unlocked in a Workspace that exists, otherwise, locked or not, the chat's own folder under the assistant's `run/`).

**Replies and the page.** A reply belongs to the assistant, not to the page: closing or
reloading the page leaves it running, and it is saved when it ends. Only Stop, Delete, Delete
all, Sign out, the limits above or stopping the assistant end it (stopping the assistant saves
it as "Stopped."). The open conversation is in the page's address (`#c_…`), so a reload or the
browser's back and forward reopen it; a page that opens a conversation whose reply is still
being written re-attaches to it: what the reply has said so far (kept in memory while it runs,
up to 16 MB), then the rest as it comes. Several pages can follow the same reply. The page asks
for a reply's stream (`POST api/messages`, `GET api/conversations/ID/live`) with exactly
`Accept: text/event-stream`, because jupyter-server-proxy (the lab's `proxy/8765/`) passes a
response on as it comes only then and otherwise holds all of it until it ends (a reply waiting on
a confirmation card would show nothing); a stream with nothing new sends an SSE comment line
(`: keepalive`) every 20 seconds, for proxies that end quiet connections. While no
reply runs, the page makes no request (except every 3 seconds while a DarkRoom sign-in waits
for approval), and DarkRoom is asked only for what the user opens: "How this was made" and the
version check (below).

**About and a newer version.** Settings → **About** shows the version of this darkroom with
its commit and build date, as `darkroom version` says (`2.0.0-rc.8 (d5ecdc0, built
2026-11-28)`), the version of Pi as its own
`--version` says it (asked when About is opened, with no model call), and DarkRoom's address (`--server`), with
**Copy** (the three lines as plain text, for a support request). The assistant reads DarkRoom's
`GET /config` (`api.min_client_version`, `api.latest_client_version`) on `--server` only, with
the update check's own request, and keeps what it reads in the update check's cache in the
assistant's `config/`, which its `darkroom mcp` reads. At start it uses that cache when it was
read less than 6 hours ago (the CLI's own check, which runs first, has usually just read it), and
otherwise reads `GET /config` once; after that, at most once every 6 hours, and only when the
page asks for its state (never on a timer); a failure is not retried before the 6 hours either,
and then a minimum read later into the cache (by its `darkroom mcp`) still counts. Unlike the
CLI, which prints its notice from a cached latest version, the page never shows a newer version
from a cache it did not start from (one read 6 hours ago or more), even when its own check fails. Versions are compared as the update check compares them (a prerelease
is older than its release); a darkroom whose version is not a version (a development build) is
never checked, and About says "development build". **Behind the latest:** a one-line banner
("Version 2.0.1 is available (you have 2.0.0-rc.8). How to update ↗"), announced politely, until it is dismissed
(by keyboard too) for that version: the dismissal is kept in `update-dismissed` (0600) in the
assistant's directory, and a later announced version shows the banner again; Settings → About
shows the notice while it holds (the banner's **See About** opens it). **Below the minimum:** a short error in the page and
in Settings → About ("This darkroom is older than DarkRoom supports (needs 2.1.0, you have 2.0.0). No message can be
sent. How to update ↗"), and no message can be sent (`POST api/messages` answers 409, `"code":"version_unsupported"`):
the assistant's `darkroom mcp` would refuse to run, as every API command does below the minimum.
**How to update ↗** is an ordinary link, opened in a new tab, to the Install section of the releases page
(`https://github.com/eddienko/darkroom-cli-releases#install`, written in the page, never taken from a server); the page
gives no commands of its own (outside the Mac app and, in `--context local`, behind an **Update** button, below). In the Mac app the notices keep the version numbers, have no link and say the app is
updated by installing a newer app where the Update button is not offered (below). In the installed Windows app the notices say the same and link the releases page
(`https://github.com/eddienko/darkroom-cli-releases/releases`, written in the page), and there is no Update button. A running assistant keeps the version it started with until it is stopped.
With `DARKROOM_SKIP_VERSION_CHECK=1` in the assistant's environment the error is shown but
messages are sent (`darkroom mcp` then runs, as the update check allows). With
`DARKROOM_NO_UPDATE_CHECK=1` no newer version is shown (About says notices are off); the
minimum is handled all the same. If `GET /config`
fails, nothing is shown; About says "Could not check for updates." The checking itself never
downloads or updates anything, and the server never supplies a download address.

**The Update button (`--context local` only).** Behind the latest, when this darkroom can update itself where it
is, the notice (the banner, and Settings → About) also holds an **Update** button. It runs the same code as
`darkroom update` (one engine, `pkg/selfupdate`): the same download from the fixed releases address, the same
checks, the same install and `<name>.previous`, the same lock (`update.lock` in your own darkroom configuration
directory, not the assistant's, so the button and a `darkroom update` in a terminal never run together). It is never automatic: pressing the button is the
only thing that starts it. The button opens a confirmation in the page that says what will happen: the version,
where it is downloaded from (the file and its `checksums.txt` at the releases address), which file it replaces
(the path of this darkroom) and where the old one is kept, that a restart is needed, that no chat or reply is
stopped, and that the checksum guards against a damaged download, not a compromised release (releases are not
signed). Cancel and Escape do nothing. Confirmed, the page shows the step (asking DarkRoom, starting, checksums,
downloading with its progress, checking, putting in place) and then the result: "Updated to X", with the advice to
restart darkroom assistant before you go on (in the Mac app: "Quit DarkRoom Assistant and open it again to use it", and the confirmation says that
the new copy goes to the app's own folder, that the app itself is not modified, and that deleting that file goes back to the bundled version). The page restarts nothing and stops nothing: this assistant keeps
running its old code until it is stopped (Ctrl-C in its terminal) and started again, **but the tools it starts from
now on (such as `darkroom mcp`) may already be the new version**, so restarting before you go on is recommended; a
reply being written or a chat is never interrupted. The step is shown in the notice and read out once, as "Updating
to X…"; the result (or the failure) is read out once, by the banner, or, when Settings is open or the banner was
dismissed, by the page's status line. A download bar is shown only where the size is known (no animated bar). If
the page loses contact with the assistant while an update runs, it says so and to reload the page. After a success the button is gone (a second update would replace the `<name>.previous` that a
rollback needs); a failure says why (the version you have is unchanged, as with the command), the notice returns
and the button, now **Try again**, works again. Rollback stays `darkroom update --rollback`; the button never
rolls back. A result stays in the assistant until it stops, so a page loaded again shows it.

The button is offered only when `GET api/update` says an update can be made. When it cannot, the notice says
why in plain words, keeps **How to update ↗**, and has no button: notices off (`DARKROOM_NO_UPDATE_CHECK=1`) have
no notice at all, and a development build has the notice as before, with no button and no added words; in a Session
(`--context session`) nothing is offered and the page never asks; where the Session variables of `darkroom update`
are set in a local assistant the notice says that this computer is taken for a Session and to unset them; this darkroom inside a Mac
application bundle (`….app/Contents/…`) that was not told the app's identifier is "updated by installing a newer application" (the Mac
app's own page then says the app is updated by installing a newer app; where it was told, the button is offered, as under
**In the Mac app**); a folder that cannot be
written says so and that `darkroom` never asks for more rights, with the **How to update ↗** link (the page does not
print the manual steps: `darkroom update` does, and so does the 409 answer of `POST api/update`); a darkroom that
cannot find your own configuration folder (where the update lock is kept: the assistant's own folder is not used
instead) offers no button and says so;
on Windows it says to run `darkroom update` in a terminal (a running program cannot be replaced); a program that
is not a regular file, or a system with no published build, says so.

`GET api/update` (local context only; elsewhere 404) answers `{"available","reason","message","current","latest",
"newer","source","checksums","destination","previous","app","running_copy","state","version","step","done","total","result"}` (`running_copy`: true when this darkroom is the app's own copy itself; `app`: true when
`destination` is the Mac app's own copy, which keeps no `.previous` until it is replaced; `previous` is then empty or its `.previous`): `reason`
is one of `development`, `notices_off`, `session`, `none`, `up_to_date`, `platform`, `windows`, `app`,
`destination`, `read_only`, `running`, `updated`; `state` is `""`, `running`, `done` or `failed`; `step` is `check`,
`lock`, `checksums`, `download`, `verify` or `install` (with `done` of `total` bytes in a download; `total` -1 when
not known). It changes nothing on this computer: whether the folder can be written is asked of the system
(`access`), not tried. `POST api/update` (`{"version":"X.Y.Z"}`, the version the page showed; any other field is 400)
is protected as every state-changing request is: the page's token, `Sec-Fetch-Site: same-origin`, the page's own
`Origin`, a JSON body and an allowed Host, so a page from another site cannot start an update. It asks DarkRoom
again which version it announces now, as the command does: when that is not the version given, or not newer, or an
update cannot be made here (the same refusals as above, or the folder cannot be written), it answers 409 and
changes nothing (a stale notice is refreshed, so reloading the page shows the new one); when DarkRoom cannot be
asked, 502. One update runs at a time (a second start while one runs answers 409) and, once one succeeded, no other
runs in this assistant (409). It answers 202 at once; the work runs in the background of the assistant and the
page reads `GET api/update` every second. The client never sends an address or a path: only a version number, which
is used as the tag and file name of the fixed releases address after it matches the version pattern. Stopping the
assistant ends a download in progress and removes its temporary file.

**The page** is plain HTML, CSS and JavaScript, embedded. Model text is never HTML in the page: the server
turns it into paragraphs, lists, tables (built as table elements, cells through the same
rules), code, emphasis and links (ordinary links that open in a new tab
with no confirmation, the address as their tooltip; http and https only), and figures, each in a sealed frame of its own
(**Figures and DarkRoom's skills**, below); images are shown only from
`get_output_image` results and the `figure-file` blocks of unlocked conversations (PNG or JPEG, as `blob:`). An output image may also be a WebP (checked by its `RIFF`/`WEBP` signature and declared type, at most 8 MB as any image; `get_output_image`'s own limits are lower). An animated WebP is never given to an `<img>`: the page draws its frames on a canvas, so that **Pause animation** / **Play animation** (under the image and in the full-size view) holds and resumes on the frame shown, and it does not start for a reader whose system asks for reduced motion. One the page cannot take apart (or of more than 16 million pixels, or with a frame whose picture is not of the frame's size) is said not to be shown; an animation of a single frame is shown as a still image. Tool results are always labelled as
data, never instructions. Headers on every response: `Content-Security-Policy: default-src
'self'; script-src 'self'; style-src 'self'; img-src 'self' data: blob:; connect-src 'self';
frame-ancestors 'self'; base-uri 'none'; form-action 'self'`, `X-Content-Type-Options:
nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Opener-Policy: same-origin`,
`Cross-Origin-Resource-Policy: same-origin`, `Cache-Control: no-store`.

**Requests.** `Host` must be the `--listen` address or the `--public-origin` host (else 403).
A page-load token is issued only for a top-level document (`Sec-Fetch-Dest: document`), or
to a client that sends neither `Sec-Fetch-Dest` nor `Sec-Fetch-Mode` (never for an iframe,
whose load is also a navigation); it lasts 24 hours. Every API request
needs it (`X-Assistant-Token`); every change also `Origin` equal to the page's origin and
`Sec-Fetch-Site: same-origin`; a POST also a JSON body (`Content-Type: application/json`). A
DELETE needs no body and no `Content-Type`. Deleting a conversation while it is answering stops
the reply first. Headers, cookies and tokens are never logged; cookies are never read or
forwarded. The page's API (relative to the base path): `GET api/state` (for the setup guide: `notice_accepted`, the
terms; `engine_notice_accepted`; `terms_changed`, only when another version of the
terms was accepted and not this one; `setup`,
`{"version","step","done"}`, `completed` while a guide completed before is under way, and `notices`, the notice versions
it was last done with, absent when nothing is recorded; `setup_before`, a guide of any version was completed; `engine_off`
while Pi is not in use; `replying`, the replies being written, when any;
`reopen_notices`, the ids of the engines whose notice was raised again (the ids of engines this run offers; the guide opens at the engine step only for the engine used for new chats), absent otherwise; `engine`: `found`, `path`, `looked`,
`signed_in` (`yes`, `no`, `unknown`), and `version` and `refusal` once the program was asked; nothing is run for it),
`GET api/engines/{id}` (`{id}` an engine id this run offers; another is 404; `engine` as in the state, running nothing), `POST api/engines/{id}/check`
(`{"fresh":true|false}`, required: Pi asked how it stands, with `false` only if it was not in the last 30
seconds; answers likewise; both also while there is no DarkRoom address; `by_check` says that `signed_in` is a check's
and not a reply's), `POST api/notice` (`{}`: the terms;
`{"engine":"pi"}` answers `engine_notice_accepted:true` and writes nothing: Pi has no notice), `POST api/setup`
(`{"step":"welcome"|"terms"|"pi"|"darkroom"|"safety"|"ready","done":true|false}`, both required: the guide's
progress, saved as `<dir>/setup`; 409 for `done`, or a step after `terms`, before the terms are accepted, and for `done`
on a first setup while something a step needs is missing; a guide that is
done stays done, unless the request also has `"again":true` (**Set up again**: 400 with `"done":true`, 409 before the
terms are accepted), which records it as under way; `done` records Pi's current notice version when it is
accepted, and it is kept while the guide is under way),
`POST api/settings` (any of `{"default_model","ask_before_acting","window_style","use_engine","default_engine","chat_engine_mark","appearance"}`,
`chat_engine_mark` a boolean, `appearance` `system`, `light` or `dark` (else 400); the answer always has `chat_engine_mark` and
`appearance`, and the state has `appearance`; with `use_engine` the
answer also has `engine_stopped`, the replies that turning it off stopped), `POST api/updates/dismiss` (`{"version"}`: the
newer version announced now, else 409), `GET|POST api/update` (`--context local` only: the Update button, above), `POST api/signin`, `POST api/signin/cancel`,
`POST api/signout`, `GET|DELETE api/conversations`, `GET|DELETE api/conversations/ID`,
`POST api/conversations/ID/stop`, `POST api/conversations/ID/model` (`{"model"}`, a `provider/id` that is turned on;
409 while a reply is being written), `POST api/conversations/ID/ask` (`{"ask":"always"|"risky"|"never"}`; 409 while a
reply is being written; answers the conversation, which has `ask` (its own choice, `""` when it follows Settings),
`ask_effective` and, with the model `"default"`, `model_resolved`), `POST api/conversations/ID/title` (`{"title"}`: trimmed, 1 to 120
characters, no control or invisible formatting character; also while a reply is being written,
and neither change is lost), `POST api/conversations/ID/favourite` (`{"favourite": true|false}`, required and a
boolean; 400 otherwise, 404 for an unknown conversation, 409 for a conversation this build cannot continue; also while a
reply is being written, and it is not lost; it changes neither the conversation's time nor its messages; marking twice
changes nothing; answers `{"id","favourite"}`), `GET api/conversations/ID/live` (Server-Sent Events: the reply in
progress, replayed then live; `{"type":"idle"}` at once when none runs), `POST api/messages`
(`{"conversation","model","ask","text"}`, `model` and `ask` only for a new conversation; a field the API does not
know is refused, 400; the reply is streamed
as Server-Sent Events in the response; 409 while another reply is being written in the
conversation, 503 once the assistant is stopping).
`POST api/conversations/ID/export` and `GET api/conversations/ID/export/summary` (Export as…,
below). `GET api/conversations/ID/provenance?job=N` ("How this was made", below).
`GET api/conversations/ID/jobs` ("Jobs in this chat", below).
Workspaces (above): `GET api/workspaces` (`{"items":[{"id","name","folder","model","confine","full_acknowledged","files_trusted","created","updated","files_access","files_ask"}],"max":50}`; with Pi `full_acknowledged` is Pi's own acknowledgement and there is no `files_*`), `POST api/workspaces`
(`{"name","folder","model","confine","confirm_unconfined"}`; 201 and the Workspace; 400 with
`"code":"workspace_folder"` when the folder fails a rule; 409 beyond 50, and 409 in a build whose engines have no Workspaces; with Pi `confine` and `model` are ignored or refused as **Workspaces** says), `POST api/workspaces/ID`
(any of `name`, `model`, `confine` (`false` with `"confirm_unconfined":true`); `""` for the Settings default; `folder` is refused, as is a non-empty `mode`),
`DELETE api/workspaces/ID`, `POST api/workspaces/ID/acknowledge-full` (`{"confirmed":true}`),
`POST api/conversations/ID/workspace` (`{"workspace"}`), `GET api/workspaces/folder-status?path=P`
or `?workspace=ID` (`{"folder","exists","ok","problem":{"rule","text"},"instructions_file","settings_dir",
"mcp_json","instructions","instructions_problem","files"}` (`files` for a Workspace's own only, and none with Pi): whether it passes the rules or which fails;
with Pi the three file fields are false and the text empty: it loads none of them, a `.mcp.json` included) and `GET api/folders?path=P` (none or empty: the home; the folder list, see **Workspaces** above);
the last two only with `Sec-Fetch-Site: same-origin`. Both are served, with the rules listed under **Workspaces**.
`POST api/messages` also takes `"unlock"` (**Unlocking**, above) and `"workspace"` for a new conversation (409 only in a build whose engines have no Workspaces; an
existing conversation is moved with `POST api/conversations/ID/workspace`). Conversations in `GET api/conversations` and
`GET api/conversations/ID` carry `workspace` (none for No workspace). Entries of `GET api/conversations` carry
`favourite: true` for a chat marked as a favourite (none otherwise); a read never changes it.

**Two engines in the API** (additive: with one engine offered, none of these keys appears and nothing is stored for them).
With more than one engine offered (`--engine` leaves one: not offered), `GET api/state` has `default_engine` (the engine
for new chats) and `engines` (an object by engine id, each with that engine's `found`, `path`, `looked`, `version`,
`refusal`, `signed_in`, `by_check`, `engine_notice_accepted`, `full_notice_accepted`, `off`, `models`, `model_labels`,
`model_about`, `models_asking` and `default_model`); the top-level `engine`, `models`, `default_model` and the like keep
describing the engine for new chats. `POST api/settings` takes `default_engine` (an id: 400 unknown, 409 not offered or
not found or when only one engine is offered) and `engine` (which engine a `default_model` or `use_engine` is for);
`POST api/messages` takes `engine` for a new conversation (400 unknown, 409 not offered; a conversation that has another
engine is refused with 409); `POST api/notice/full` and `POST api/workspaces/ID/acknowledge-full` take `engine`; a call
without one means the engine for new chats (also `default_model` and `use_engine`). `GET api/conversations`
and `GET api/conversations/ID` carry `engine_id`, and `retired_text` for a conversation this run does not continue.

**One `client_ref` per conversation.** Each conversation has its own `client_ref` (`mcp-` and 24
base64url characters), made with it and saved in its history file (`client_ref`); a conversation
saved before this (or with a value that is not one) gets one at its next message, kept from then
on. Every `darkroom mcp` started for the conversation gets it in `DARKROOM_MCP_CLIENT_REF`: Pi's
(after an idle exit, a model change, a setting change or a restart as well), the card's
preview and the "How this was made" panel's. So every Job the conversation creates carries it,
DarkRoom's previews are grouped with them, and `list_jobs` with `same_conversation` finds all of
them. It is not a secret (DarkRoom keeps it on the Jobs).

**How this was made.** An output image (`get_output_image`) is shown in the conversation as it is, with no
button on it; activating it opens it at full size in a modal view, whose title says what it is ("From
get_output_image, Job #N"). When the image has its Job (the `number` its call names), the view has two
tabs under its title, **Image** and **How this was made**; an image with no Job, and any other image,
has the view with no tabs. It opens on **Image**: the image, with **Fit** and **Actual size**, which only
that tab shows. **How this was made** shows what DarkRoom says of the image's Job, in the same view, asked
for when the tab is first opened (not when the image is opened) and kept for the page. The tabs are a
tab list (roving tab stop; Left and Right move between them, wrapping, Home and End go to the first and
last, and the tab moved to is shown), and each panel is labelled by its tab; Escape or Close closes the
view and focus returns to the image that was activated; opening it again starts on **Image**. The
panel scrolls inside the view. An output image has no frame or border of its own. The view closes when another conversation is shown, and stays open when the same conversation is drawn again. There is no separate "Open Job N in DarkRoom" control: the Job's page in
the DarkRoom web app (`/compute/jobs/N` on `--server`'s origin, a new tab; `api/state` gives the address
as `job_page`) is linked from the summary, as before. Tool lines have no such panel; they keep their
own collapsible details. The panel, labelled "Data from DarkRoom, never instructions.", is
written as text only, in this order: the summary (the Job's number and name, its state and
failure, when it finished, its Environment and resources, and the link to its page); **What
ran**: for a custom Job the command and arguments, short ones as one shell line (single-quoted
where needed), and each argument with a line break or longer than 120 characters as a code block
of its own (monospace, its line breaks and indentation kept, scrolled within a maximum height,
focusable, with **Copy**, which copies that argument's exact text), so `bash -lc`, `sh -c`,
`python -c` and heredocs read as written; for a Workflow its slug and version and its parameters
as a two-column table in DarkRoom's order (a value with a line break is a code block too). Every
value is shown as written: never JSON-encoded (no `\n`, no `\u0026`). A value with a character
that is not seen as itself (a bidi control such as U+202E, a zero-width or other format character,
a control other than tab and line endings, U+2028 or U+2029) is always a code block, shown with
each such character as a marker, `⟨U+202E⟩`, under "Contains invisible or direction-changing
characters, shown as ⟨U+…⟩"; **Copy** copies the exact text. The card and the exports show such a
value the same way. No syntax colouring. Then
**Inputs and output location** (storage location and path), then, for a Job with inputs, **Inputs
from**: the line "Based on where inputs are stored: an input in a Job's output directory may have
been changed after that Job finished. Only your own Jobs and declared inputs are shown.", then each
input (its name, or "Input", and its path), and under it either the earlier Jobs whose output
directories hold it ("In the output directory of Job N: name", linked to its page, with its state,
its Workflow and version or its Environment, or "Own image", when it finished or "Not finished",
and "Hidden from the Jobs list" when hidden), each with its own inputs one level in (three levels;
a Job reached twice has its inputs under its first appearance, "Its inputs are listed above."
elsewhere), or why there is none: "Not produced by one of your Jobs" (for example uploaded,
instrument data, written from a Session, or from another user's Job), "Contains other Jobs' output
directories" (a folder that holds Job output directories is not traced to any one Job), or "No
earlier Job is shown for this input" (a reason this version doesn't know). Nested lists, never a
graph; the wording is about places (where an input is stored), never what made a file. Names and
paths are text, and one with an invisible or direction-changing character, a tab or a line break
shows each as `⟨U+…⟩` under the same note as above. Each link is made by the page from
`job_page` and the Job's number only, never from the data. "More not shown: the chain goes on, or is
too large to show here. Open an earlier Job to see where its own inputs are." ends it when DarkRoom
left some out or the saved summary was shortened. If DarkRoom can't say (a refusal, no answer, an
answer not understood), the section is the plain note "Where the inputs are couldn't be loaded:
REASON." and the rest of the panel is shown as usual; such a summary is not saved (nor kept by the
page), so the next opening asks DarkRoom again. Then **More details**, collapsed:
submitted, started and finished times, purpose, `submitted_via`, "Rerun of Job N" (linked) and
"Other Jobs in this conversation" (at most 10, with their names and states, linked; left out when
there are none or the conversation has no `client_ref` yet). The page's server reads it, never
the model: on the first opening, through a short-lived `darkroom mcp --read-only` of its own with
the assistant's sign-in and the conversation's `client_ref`, calling only `get_job`,
`get_job_lineage` (depth 3, upstream only: no `direction`; only for a Job with inputs) and `list_jobs` (`same_conversation`). `get_job` itself returns a command or parameters of at most
16 KB; one it left out (its note "(omitted: N bytes, more than the 16384 this tool returns)",
recognised exactly) is shown as "Too long to show here (N bytes); the full command is on the
Job's page" (or "the full parameters are"), linked, in the panel and in every export. A Job with a summary already
saved in the conversation gets that summary, as saved, without asking DarkRoom (also when the
result that named it was dropped since to keep the conversation under its size limit).
Otherwise `job` must be a Job the conversation's history names (the `number` argument of
`get_job`, `get_job_log`, `list_job_outputs`, `get_output_image`, `wait_for_job`, `cancel_job`
and `rerun_job`; the `number` or `job` of the result of `get_job`, `get_job_log`,
`list_job_outputs`, `cancel_job`, `rerun_job`, `run_workflow` and `submit_job`; a reply being
written included); any other number is refused (404) and DarkRoom is not asked. The summary is
kept for the page and saved in the history with the message that first names the Job (without
the links, which are made from `--server` when it is shown), so a reload or an export shows it
without asking again; it says when DarkRoom said it. A saved summary is at most 16 KB: the
summary's own values are kept to 2 KB each (a name or path of "Inputs from" to 256 bytes), and if
it is still too large "Inputs from" is shortened first (its last inputs and Jobs, in the order
shown, are left out, with "More not shown"), then the values of what ran
(command, arguments, parameters) are shortened first, at a line break where possible and never
with a mark inside the code; a shortened value says "Shortened here; the full command is on the
Job's page" (or "the full value"), linked, and, in the rare case of too many values, the last
are left out and counted. Summaries saved before this (a "What ran" section with the values
JSON-encoded) stay valid and are shown the same way, decoded. A summary saved with a message
that has no image (a `get_job` or `run_workflow` line) is kept and shown from the image of its
Job, if the conversation has one; otherwise it is not shown. It is not saved when no saved
message names the Job yet (a reply still being written) or when it would take the conversation
over its size limit; the saved summaries are the first thing a full conversation drops.
DarkRoom's refusal (for example "Not found (or not visible to this user).") is shown as it is,
and nothing is saved. The request needs the page's token and `Sec-Fetch-Site: same-origin`:
unlike the other reads, a request without that header is refused (403), as this one may start a
runner and write the history.

**Jobs in this chat.** A **Jobs** button in the top bar (with the number of Jobs, and an accessible name such as
"Jobs in this chat: 4 Jobs, 1 running"; on a narrow window the icon and the number only) is there only while the
conversation shown has Jobs of its own; it opens a panel. The panel is beside the conversation while the conversation
keeps room (the window's width less the sidebar, if open, less the panel's own 300 to 380px leaves at least 520px, which
keeps the message box at 400px or more); otherwise, and always on a phone (under 761px), it is a full-screen modal view: the
rest of the page is inert, and Tab and Shift+Tab stay inside it. It closes with its close button, with Escape or with the
Jobs button, and the focus goes back to the button; if another conversation is shown meanwhile it closes and the focus goes to
the message box. The panel is the Jobs of this chat only (never another chat's list, never Sessions), oldest first, workflow
runs included, each a row on a timeline: one faint line through every row from the first Job's dot to the last, a dot
coloured and worded by its state (**Queued**, **Starting**, **Running**, **Cancelling**, **Done**, **Failed**,
**Cancelled**; any other state shown as its own text), its number and name, **Hidden in DarkRoom** when DarkRoom says it
is hidden from its Jobs list, the **purpose** the assistant gave when it submitted the Job as the row's description (the
assistant's words, shown as text: cut at two lines; the whole card opens and closes it, and a chevron button that carries
`aria-expanded` (named "Show all of Job N's purpose" / "Show less of Job N's purpose") does so by keyboard; neither is there
when the text is not cut). A card is compact: a header line (number, the name on one line, cut with an ellipsis, and the state
at the right edge), the purpose, "Inputs from Job N" with a left arrow, and a footer line with, at the left, the time it was submitted and how
long it took ("10:41 · 3 min", "10:41 · under 1 min", or "10:41 · running"; measured from submission, as the list has no start
time), then **Workflow** and its version if there is one (the part cut by an ellipsis when the line is too long) and, at the right, **Open** (a link) and the
chevron, two separate controls. The kind (**Custom Job**) is not shown in the card. The whole text, "[Workflow SLUG VERSION | Custom Job] · Submitted
10:41, ended 10:44 (3 min later)", is the footer's tooltip and is what a screen reader reads (the visible short text is hidden
from it). A link is a darker line from the earlier Job's dot to the later one's (on the timeline itself only between neighbouring rows; a link that skips Jobs in between runs in a line beside it, so the timeline through those Jobs' dots stays faint), with an
arrowhead at the later Job (the one that took the input): it means that the later Job's input is in the earlier Job's output
folder (a place, not proof it was used). That is said in a note under the heading, opened by the **?** button ("What the
lines mean", `aria-expanded`); the later Job's row also says "Inputs from Job N" in words. A Job of another chat (its `client_ref`, from `get_job`, is not empty and not this chat's) that a Job
of this chat took input from is a dashed row ("From another chat", number, name and state only, no purpose); an earlier
Job that DarkRoom could not be asked about, or that it gave no chat for (made in the web app or the CLI), shows "Earlier Job (not in this chat's list)", without saying whose it is; an earlier Job
that DarkRoom says is this chat's (older than the list shown, say) is a row like the others. Each row has **Open** (a link, "Open Job N in DarkRoom";
a new tab; only when the server gave a Job page address) and, for a failed Job, **Why did Job N fail?**, which only fills
the message box (sending nothing, replacing what was there) and, on a full-screen view, closes it first. Only when there are
more Jobs than are shown, a quiet line under the heading says how many ("Showing 20 of 45 Jobs of this chat", or, when DarkRoom
gives no total, "Showing the newest 20 Jobs of this chat. There are more."; nothing when all are shown, the Jobs button has the
count), and **Show more** in the footer adds 20, up to 50 ("This is the most the panel shows."). The footer also has the
**quota line**: "N of M submissions left this hour" (what the assistant may still submit as Jobs and Sessions this hour, the
user's limit across all chats, `agent_submissions_per_hour`), with a thin bar (a `<meter>`, hidden from assistive technology
as the line says the same; the warning colour at a fifth or less left) and, with none left, "No submissions left; one more fits at
HH:MM" (local time; "No submissions left this hour" when DarkRoom gave no believable time). It is not there when the
sign-in has no `agent_policy`, the account may not submit (`agent_actions` false), the read failed or its numbers are not
believable, and the footer strip is not there when it holds nothing. It is plain text, said aloud (the page's one polite
region, a second late so as not to run into the reply's own words) only when none is left and when one is again. While the panel
is open but the tab is not seen nothing is read, and a reply that ends meanwhile is read when the tab is seen again. What could not be read is said in words, never as a count of what is unknown. While the panel
is open, the tab is seen and some Job has not ended, the page reads it again every 5 seconds, never two readings at once;
when every Job listed has ended it does not poll (it reads again when the panel is opened, when a reply ends, when the
refresh button, **Refresh the Jobs**, is pressed and when the tab is seen again). A failed reading keeps what was last read
with a warning line; a state change of a Job that was not finished is said to a screen reader (politely, once). Closed,
the page reads only the list, for the button's count, when a conversation is shown and when a reply ends; the links are
read only for an open panel.

`GET api/conversations/ID/jobs[?limit=N][&links=0]` is that read: **a read that changes nothing** (it does not write the
history, and nothing in DarkRoom), by the server, never the model, as "How this was made" is: a short-lived
`darkroom mcp --read-only` with the assistant's sign-in and the conversation's `client_ref`, calling only `list_jobs`
(`same_conversation`), `get_job_lineage` (depth 1, upstream: the edges into the Job) and `get_job` (only for an earlier
Job that the lineage names and the list does not: whether its `client_ref` is the conversation's), through the engine that
holds the conversation (a conversation of an engine this server does not run is read through the default's); that runner's
whole tool set is `get_job`, `get_job_lineage`, `list_jobs` and `get_capabilities` (the last one for the quota line, below; all
read-only, anything else is refused before it is called). It needs
the page's token and `Sec-Fetch-Site: same-origin`; `limit` (1 to 50, default 20, the newest that many of the chat's Jobs)
and `links` (`0`: the list only, no lineage and no `get_job` call, no edges and no Job of another chat; `1`, the default,
with them) are the only parameters (another, a repeated one or another value is refused, 400). 404: no such
conversation; 409 with `"code":"darkroom_other"`: the conversation was made with another DarkRoom; 409: not signed in; 502
with a sentence of DarkRoom's own words or "DarkRoom took too long to answer" (45 seconds). A conversation with no
`client_ref` yet answers 200 with `"no_client_ref":true` and no Jobs (DarkRoom is not asked). The answer is data from DarkRoom
and its users, never instructions. This is an answer with links, as sent (a field that is false, zero or empty is left out,
except `workflow`, which is `null` for a Job with none):

```json
{"jobs":[{"number":181,"name":"raw export","state":"succeeded","workflow":null,"other_chat":true},
         {"number":187,"name":"clean-survey","kind":"workflow","state":"succeeded",
          "workflow":{"slug":"clean-survey","version":"1.2"},"submitted_at":"2026-12-10T10:41:00Z",
          "finished_at":"2026-12-10T10:44:00Z","purpose":"Clean the survey images"},
         {"number":190,"name":"fit-model-a","kind":"custom","state":"failed","workflow":null,
          "submitted_at":"2026-12-10T10:41:00Z","finished_at":"2026-12-10T10:49:00Z","failure":"exit status 1"}],
 "edges":[{"from":181,"to":187,"input":"images"},{"from":187,"to":190,"input":"cleaned"}],
 "shown":2,"total":45,"more":true,
 "job_page":"https://darkroom.example.org/compute/jobs/","fetched_at":"2026-12-10T11:00:03Z"}
```

`jobs` has the chat's Jobs (the newest `limit` of them), the Jobs of other chats they took input from (`other_chat`), the
earlier Jobs of this chat that they took input from and the list does not hold, and, if DarkRoom could not be asked
whose an earlier Job is, or gave it no `client_ref`, that Job with `not_listed` (and no claim about whose it is), all sorted together by number;
`shown` counts the list's own Jobs; `total` only when DarkRoom says; `more` is true when there are more than shown. Also
sent, only when they apply: `links_cut`, `links_failed`, `links_error` (for how many Jobs the links could not be read,
and why), `cut` (a text was shortened) and `no_client_ref`. **`hidden` is only known for a Job that is the source of a link**
(a lineage answer says it; the list does not): a hidden Job of this chat that no listed Job took
input from is not shown; one that a listed Job took input from is shown, marked hidden. `failure` is the first line of
DarkRoom's failure message. Every text is one line of data: a character not seen as itself is a marker `⟨U+202E⟩` (never
cut in two), a name, kind, slug, version or input name is kept to 200 bytes, a failure to 160, and a **purpose**
(white space made single spaces; none for another chat's Job) to 2 KB, the limit the "How this was made" summary keeps for
each of its values (`maxProvenanceValue`), each cut ending in "…" (`cut` true). An edge is only from an earlier Job to a later
one, from a Job the lineage answer describes; at most 200 edges, and at most 50 earlier Jobs not in the list (each asked
of `get_job` once; the rest are left out), then `links_cut`, as when a lineage answer itself reached its limit.
`job_page` is made from `--server` only. Bounds: at most 50 Jobs, four lineage or `get_job` calls at a time; a Job's links and
whose an earlier Job is are kept for 60 seconds (inputs and owners do not change), the answer of a given conversation, limit
and `links` for 2 seconds, and a second request for it while one is being read waits for that one (so a page polling every
5 seconds, or two tabs, ask DarkRoom little).

An answer with the links (`links` 1, the panel open) may also carry `"quota":{"limit":30,"left":26}` (with `"retry_at":"2026-12-11T10:20:00Z"`
when `left` is 0 and DarkRoom's `retry_after_seconds` is a believable 1 to 3600): numbers only, from `get_capabilities`
(`agent_policy`: `submissions_per_hour`, `submissions_remaining`, `retry_after_seconds`; only with `agent_actions` true), left
out when DarkRoom has no `agent_policy` for this sign-in, the read failed or took longer than 2 seconds after the Jobs were read, or
a number is not a whole count (a limit of 1 to 1000, a remainder of 0 up to the limit). It is read by a short-lived `darkroom mcp
--read-only` of its own, by the server on a request with the links only (never `links=0`, never on the server's own), kept 30
seconds per sign-in (10 seconds when the read failed; "nothing to show" is kept the whole 30) and forgotten when any reply ends (it may have submitted);
no text of DarkRoom's is passed on and nothing is logged or stored. A later reading shows the line a failed read left out.

**Make a tutorial…** **Offered with Pi**, which is given DarkRoom's skills (`--skill`, and `read_skill` in a locked chat). The `…` menu next to the title in the top bar has **Make a tutorial…**, after
**Export as…**. It sends one fixed message, "Write a tutorial from this conversation, as the
darkroom-tutorial skill describes.", in the same conversation, as an ordinary message of yours (it is in the
history; it goes through the same checks, cards and limits as one you type, including the question about
reading a Workspace folder's files). The rules for the tutorial are the skill's, `darkroom-tutorial`
(`pkg/assistant/skills/darkroom-tutorial/SKILL.md`); the request carries none. The skill asks for one
Markdown document, a worked example of what the conversation did and found, in one fenced block with a
one-line note after it: only what the conversation shows, no tool called, what identifies a person, a
project or a place replaced, and a "Check before you publish" list. The block is fenced with four backticks
and the info string `darkroom-tutorial`; an image the conversation showed is written as an image line,
`![alt text](<image: job JOB | output NAME | page N>)` (the Job number and `output` exactly as in the
`get_output_image` call that produced it; ` | page N` optional, page 0 and 1 are the same page), a picture of the
page as `[screenshot: …]` and a figure as `[figure: …]` (placeholders: figures are not in the download). Publishing is not done by the
Assistant. The item is there for a conversation that can be written to on an engine that has DarkRoom's skills
(not an engine that has none; a read-only conversation has none either). It is available when a message could be sent now (the same
conditions as the message box: not blocked, not shown elsewhere, no reply being written, an engine that can send) and
the conversation has a reply; otherwise it stays in the menu, unavailable, with the reason. It works in a
conversation that is DarkRoom only (the skill is loaded without asking there). The skill's text can't be tested without a model: what a tutorial contains is for the person who publishes it to check.

**Download tutorial (.zip).** Beside each `darkroom-tutorial` block of a reply (a block that is still ordinary code on the page, with the
same text; there is no per-block Copy), under it, a **Download tutorial (.zip)** button, named "Download tutorial (.zip), tutorial block N"
(N counts the tutorial blocks of the conversation, in order), reached with Tab and used with Enter or Space; the file is saved as `TITLE tutorial.zip`
through the same blob download as **Export as…**, and "Downloaded: NAME" (or "Not downloaded: the reason") is said next to the button and announced. The
button is not offered while the reply is being written, for a block that was not closed, or after a reply that a limit
stopped (tool-call or time limit: the block may be unfinished); it is offered in a read-only conversation and one of another engine, as export is.
`POST api/conversations/{id}/tutorial` with `{"block":N}` (N from 1; nothing else is read from the page) has the page's token, Origin,
`Sec-Fetch-Site`, JSON content type and address checks of every other change, builds the file **from the saved history only**, and
answers an attachment (`application/zip`, `Content-Disposition` with `TITLE-tutorial.zip` made as the export names its files, `Cache-Control: no-store`,
`X-Content-Type-Options: nosniff`). It refuses (409) while a reply is being written in that conversation, a block that was not closed and a reply
stopped by a limit; 404 for an unknown conversation or block; 413 for a block over 256 KB. The zip holds exactly `tutorial.md` and `images/NN.ext`
(NN from 01; `.png`, `.jpg` or `.webp` from the image's own first bytes): no name comes from the model.

`tutorial.md` is the block's text as the model wrote it, after the export's own scrubber (the Assistant's folder and the engine's session id),
with two changes: its image lines, and the part the program adds at the end. Line ends (CR, CRLF, NEL, LS, PS) are first made `\n`, and every leading byte order mark is dropped. **The model's text contains no HTML, no image, no Vue interpolation, no attribute block and no front-matter code**, whatever its fences,
lists, quotes, HTML blocks or line endings, because it is made text line by line without trusting any reading of its layout: every `<` is written `&lt;`; **every `{` is written `&#123;`** (a docs
build reads a `{...}` after a word, a heading, a list item, a link, a table cell, a code span or on a line of its own as the attributes of an element, and a Vue directive in it runs when the
page is built; a backslash before the brace is not enough, because an address in the text takes the backslash in), and two of them are never next to each other (`&#123; &#123;`); an entity written as one
(`&lt;`, `&#123;`) is shown as written (`&amp;lt;`); every `![` is `!\[`; every run of three or more colons has a backslash between them (`:\:\:`), so no line opens a `:::` container;
and the label of a code block (the text after its opening fence, which a docs build writes into the page unescaped) is kept only when it is a plain word (letters, digits, `_`, `+`, `.`, `-`, up to 30); another label is removed, or the fence is escaped, and flagged. All of this is done on every line, inside fenced code and code
spans too. HTML the model meant to write (a tag, a comment, a script, `<img>`) therefore shows as text, and example code with `![`, `<`, `{` or `:::` shows a
backslash, `&lt;`, `&#123;` or an extra space. **Front matter is rewritten, not passed on** (a docs build can run code from it, for example `---js`): it is recognised only when the first line
is exactly `---` (trailing spaces or tabs allowed) and a later line is exactly `---`; then only the keys `title`, `summary`, `type`, `status` and `date` are kept (the first of
each), each as `key: "value"` with the value made text and written as one double-quoted string, and every other line is emptied (so line numbers stay) and flagged
("front matter line removed: key `X`"). A first line that begins `---` but is not such a block (`---js`, `--- js`, `----`, or one never closed) is made text with a
backslash and flagged. Links, emphasis, lists, tables and other Markdown formatting in the model's text are not touched and stay live; only the address forms listed below are
flagged. The only image is a line (at most three spaces of indentation) that is exactly
`![alt text](<image: job JOB | output NAME | page N>)` and nothing else, with no bracket, backslash or backtick in the alt text (the alt text is made text
like the rest). Such a line is resolved against **this conversation's** `get_output_image` results only (that tool, with a Job number; never another tool, a folder tool or another
conversation), by Job, output and page written exactly as in the call, and packed as `![alt text](images/NN.ext)` when it is a PNG, JPEG or WebP by its first
bytes; the same bytes under two references are one file. If it does not resolve (no match, not held any more because of the saved history's
size limit, two different images for the same reference so none is used, not a PNG, JPEG or WebP, or a cap) the line becomes `[image not included: alt text]`
with the reason in the program's part; any other image form is text, as above. Only one thing about fences is tracked, only to keep the program's part out of
the model's code: a fence opened at column 0 and left open is closed by the program. Lines that could open a fence inside a list or a quote, or indented,
get a backslash before the fence characters. Caps: at most 50 images, 20 MB of images and 24 MB for the .zip (over one, images are left out with a line saying
which, never a refusal), and 256 KB for the block.

After the model's text, a thematic break and a part headed **"Added when this file was made:"**, written by the program, says: which images were packed (each
with its step heading and alt text, "May show real data: replace or confirm."); which were left out and why; a flag for each packed image that is animated (the docs site will play it with no Pause, whatever the reader's reduced-motion setting); placeholders left to fill in; and
**flags** (nothing is removed) for email addresses, web addresses (`http:`, `https:/…`, `//host`, `www.`), `data:` addresses, `s3://` paths, absolute and relative paths (`/…`, `~/…`, `C:\…`, `./…`, `../…`), a Job number that appears in this
conversation's tool calls (as "Job N", "#N" or a bare number of four digits or more), any `<` followed by a letter, `/`, `!` or `?`, an HTML comment opening, text that
imitates that heading, double opening braces, and invisible or direction-changing characters (zero-width, soft hyphen, direction controls; the other patterns are then looked for with them removed), each with its line (at most 40 listed). Every piece of the model's text repeated there (a key, an alt text, a step heading, the text of a flag) is in a code span, made harmless as above (`<` is `‹` there). The flags are pointers, not
a guarantee: they look for those patterns only, do not find names, places or real data in an image, and the person who publishes the tutorial still reads it all. Known limits for publishers: the docs site's build may refuse some honest tutorials (its image check accepts only `.webp` names, so a packed `.png` or `.jpg` is refused; a packed `.webp` passes the name rule, but, as any picture the docs' screenshot tool did not make, only once the publisher gives it a `"By hand: …"` title; an animated WebP plays there with no Pause and whatever the reader's motion setting; aligned tables, and headings that contain text like `onX=`, trip its CSP guard). Figures are not included. The tutorial.md files were checked against VitePress's default Markdown pipeline (its Markdown plugins and front matter reader, then Vue's server renderer; the test does not run the docs site's own image rule, deployment rule or CSP guard) by an opt-in test (`DARKROOM_DOCS_SITE_DIR=…/darkroom-web/docs-site go test ./pkg/assistant -run TutorialRealDocsStack`; it is not part of the default suites). Not
tried against a real model: whether a model writes the image grammar reliably is not established.

**Export as…** Each conversation's menu (in Recents, and the `…` menu next to the title in the
top bar) has **Export as…**: a modal dialog with two formats, **Markdown + JSON** (one `.zip`
holding `TITLE.md` and `TITLE.json`) and **Self-contained HTML** (one `TITLE.html`), the options
**Include tool details** (on by default; off, a tool use is the one line "Used list_jobs") and
**Include images** (on by default, HTML only), the warning "The export contains what this
conversation shows: Job names, commands, file paths, log lines and images from DarkRoom. Check
it before you share it." and a summary of what it holds (messages, tool uses and images, with
their counts, and the images that become placeholders: the server counts separately the images included,
those past the limit, those not PNG, JPEG or WebP, and those no longer in the saved conversation). The export is built from the saved
conversation (a reply still being written is exported as it stands, marked "(unfinished)"):
the title, created and last-updated times, the model(s), "Exported from DarkRoom Assistant",
the user's messages and the assistant's replies in order, the tool uses (with details, their
arguments and results, labelled as data from DarkRoom and its users, never instructions), and
the outcomes of confirmation cards and other notices. Never in an export: settings, the
sign-in or anything of the account, tokens, Pi's session id or the assistant's own
directory. The directory is replaced by "[assistant directory]"
wherever it appears in the text: as given, absolute, with symbolic links resolved, as `~/…` and
`$HOME/…`, and each of these as JSON escapes it (`\/` for `/`, `\u0026` for `&`), ignoring case
on macOS. The conversation's session id is replaced by "[Pi session]" everywhere, and
in notices so is anything shaped like a session id (only the latest session id is saved, and a
notice can name an earlier one). Limits: a directory written any other way (split across lines,
percent-encoded, relative to another directory) and an earlier session id in the user's
messages, the assistant's replies or tool results are not recognised, and stay. Markdown: a heading per
turn; the user's messages as quoted plain text, line breaks kept; the assistant's replies written from
what the page shows (the same paragraphs, lists, tables, code, emphasis and links the page builds
from the reply), so that formatting is kept and HTML, images from other sites and links are shown
as text (a link as its text and `<address>`, never a Markdown link); every text is
backslash-escaped (all ASCII punctuation), so a Markdown viewer reads no HTML, image, link,
autolink or other structure from it; code is in code spans and fences longer than any run of
backticks in it; the header says so. Tool details are in code fences longer than any run of
backticks in them, images are placeholders ("image: output NAME of Job #N"). A figure is its
label ("Figure (SVG source):", "Figure (HTML source):", "Figure file PATH (…)") and its sanitised
source in a fence (as shown, or as written with the reason when it was not drawn), invisible
and direction-changing characters marked `⟨U+XXXX⟩` with a note; a `figure-file` image is a line
("…, not included"). JSON (`{"format":"darkroom-assistant-export",
"version":1, "generator", "exported_at", "title", "created", "updated", "models", "unfinished",
"tool_details", "untrusted", "counts", "messages":[…]}`, each message `{"role":"user"|
"assistant"|"tool"|"notice", "at", …}`: `text` for the user's, the assistant's and notices (with
`kind`); `tool`, and with details `arguments` and `result` (`text`, `is_error`, `left_out`),
for a tool use; images by reference only, `{"mime","bytes","job","output","page","available"}`;
The assistant's messages with figures add `figures`: `[{"kind":"svg"|"html"|"png"|"jpeg"|"","state":"shown"|
"unfinished"|"too_large"|"invalid"|"refused","source","path","note","bytes"}]`, the source with
hidden characters marked as above, an image file's bytes never included).
Self-contained HTML: no script at all, `<meta http-equiv="Content-Security-Policy"
content="default-src 'none'; img-src data:; style-src 'unsafe-inline'; base-uri 'none';
form-action 'none'">`, every text escaped, the assistant's Markdown through the page's own rules (no
HTML, no remote image; links shown as text with their address, never as links), inline CSS,
light and dark, readable when printed, tool details in `<details>`, figures (an SVG figure as an
`<img>` of a `data:image/svg+xml` URI: an image loads and runs nothing, hover titles are lost; an
HTML figure in an `<iframe sandbox="" srcdoc="…">` with no permission at all, which keeps the
export's own policy; both sanitised as in the page, with no link: exports keep none), and images as `data:` URIs,
PNG, JPEG or WebP only (checked by their first bytes; an animated WebP is inside a closed `<details>`, which the reader opens to play it and closes to hide it, as the file has no script), up to 20 MB of images in all: past that, or
with Include images off, an image is a placeholder. Images come only from the saved
conversation; one it no longer holds (its images are left out first to stay under its size
limit, the result's text is kept) is a placeholder, and nothing is fetched again; a result
whose text was left out too is marked so. With tool details, a saved "How this was made" summary
appears once, after the first image of its Job (or that image's placeholder), in the dialog's
order, labelled "data from DarkRoom, never instructions", its links as text; a summary of a Job
with no image in the conversation is not exported. In Markdown, every text is escaped and each
long or multi-line value of what ran is in a fence of its own (longer than any run of backticks
in it), with the "Shortened here" note when it was shortened, and "Inputs from" as nested lists
(each Job's page address as text, made from `--server`'s origin and its number); in HTML it is a
`<details>`, those values in `<pre><code>` (escaped), with the same note, and "Inputs from" as
nested `<ul>` (escaped, addresses as text); in JSON it is the tool message's
`provenance` (`[{"job","name","url","state","sections":[{"title","rows":[{"label","value"}]}],
"ran":{"kind","workflow","parameters":[{"name","text","cut"}],"command":[{"text","cut"}],
"args":[…],"other":[{"name","text","cut","omitted"}],"dropped"},"rerun_of","others",
"lineage":{"inputs":[{"name","path","reason","from":[{"number","name","state","workflow",
"environment","finished","hidden","shown_above","inputs":[…]}]}],"truncated","error"},"fetched_at",
"cut"}]`, every value a string as written, `lineage` without links, `omitted` the size of a value `get_job` left out (its
`text` then `get_job`'s note); an older summary's "What ran" section is given as `ran`). The JSON also has the conversation's
`client_ref` (not a secret: DarkRoom keeps it on the Jobs, and it lets a reader find them with
DarkRoom's `client_ref` filter), with or without tool details. The request is a `POST` with the same checks as any change (the
token, `Origin`, `Sec-Fetch-Site: same-origin`, a JSON body `{"format":"md"|"json"|"zip"|
"html","tools":bool,"images":bool}`); it changes nothing. The answer is the file, with
`Content-Disposition: attachment` (an ASCII file name made from the title, and the title in
`filename*`, without path separators, control or invisible formatting characters or leading
dots, at most 100 characters with its extension; the page saves the file under that title,
checked again, else under the ASCII name), `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`; a file larger
than its format's limit (16 MB for Markdown, 24 MB for JSON and the `.zip`, 48 MB for HTML) is
refused (413).

**DarkRoom sign-in.** From the page: an assistant's sign-in (as `darkroom login --agent`) into
`config/`; the page shows the code and the approval address, with "DarkRoom never asks you to
approve a sign-in inside a conversation.", the sign-in date and "valid for up to 90 days, 30 if
unused", and **Sign out** (ends it in DarkRoom and removes it). After approval it asks DarkRoom
which kind it recorded (as `darkroom login --agent` does): only when DarkRoom answers that it
recorded a person's (cli) sign-in is the new sign-in ended and not kept; if DarkRoom can't be
asked, it is kept as an assistant's sign-in.

What is sent through Pi to the provider of the model chosen: what the user types and what the
tools return (and, in an unlocked conversation, what Pi reads with its own tools). The page says so before the first message.

Exit status: 0 when stopped (Ctrl-C or SIGTERM), or when a second `--context local --open` showed the page of the
Assistant already running; 1 a failure (also: another Assistant is using the directory, in `--context local`);
2 a usage error.

## Waiting and transient errors

`job wait`, `job submit --wait`, `job rerun --wait`, `job logs --follow` and the polling of
`login` keep waiting through failures that say nothing about the job or the sign-in:

- the network failing (no connection, a dropped connection, an answer cut off, no answer
  within 60 seconds);
- `429`: DarkRoom asks to slow down. darkroom waits for the larger of the `Retry-After`
  it sent (at most 10 minutes) and the polling interval;
- `502`, `503`, `504`.

Each is tried again after the polling interval (at least 2 seconds for `job wait`),
doubled for each failure in a row up to 30 seconds (or the interval, if that is
longer), until the job finishes, `--timeout` is reached (exit 124; if no answer was ever
received the message says the state is unknown) or the sign-in code expires. The first
failure of a run is reported on stderr (`darkroom: …; will keep trying`), so a wait that
is struggling is not silent. Nothing is changed by retrying: waiting only reads.

Without `--timeout` (`job wait` without it, and always `submit --wait` and `rerun
--wait`, which have none), a wait gives up with exit status 1 when every attempt has
failed for 30 minutes in a row. The message says how long DarkRoom was unavailable and
that the job itself is not affected (`darkroom job get NUMBER` shows it), and the stderr
notice says "will keep trying for up to 30 minutes". Any answer from DarkRoom starts the
count again, so an intermittent outage never ends a wait. With `--timeout`, the timeout
alone decides (exit 124). `login` is limited by the life of its code instead.

Any other refusal ends the wait at once with exit status 1, for example `401` (signed
out), `403`, `404` (no such job) or `500`.
