# Changelog

All notable changes to this project will be documented in this file.

## v2.7.1

- **`darkroom mcp`: the instructions send every question about DarkRoom to `search_docs` first.** The line said only "For DarkRoom how-to questions, search_docs"; an Assistant asked "what can you tell me about the darkroom assistant notes?" took "notes" for the engine's own memory files and searched the documentation only when asked. Both texts (with and without `--read-only`, with or without notes) now say: how DarkRoom works, how to do something, what a feature or term is: `search_docs` first, before asking the human or answering from memory; your own memory or notes files aren't DarkRoom's docs. The `search_docs` description says to use it first for any question about DarkRoom, and when unsure what a DarkRoom term means. This guides the model; it is not a guarantee. To stay under the 4,000 characters clients keep, a few words of the full instructions, and of the closing line of both texts, were tightened (no rule dropped).

- **Windows: the Assistant's Sessions dialog opens a terminal with ssh and starts the TurboVNC viewer.** Remote terminal now works with `--context local` on Windows, as on a Mac: it opens Windows Terminal (or a console window of its own) with the OpenSSH client that ships with Windows (`ssh.exe` in the system folder, never found through PATH), through this very `darkroom.exe` as the `ProxyCommand`, with the same options as `darkroom session ssh-config`. The window stays open until a key is pressed when ssh itself fails (status 255, 126, 127, or cmd.exe's 9009). Where the OpenSSH client is not installed the button stays greyed and says to add it in Settings > System > Optional features. A path of `darkroom.exe` or a user name with a character that cmd.exe would read as syntax (`% ^ & | < > ( ) " ! @ ;`, a control character or anything outside plain ASCII, so a profile folder with an accented letter) is refused with the usual "can't be used" words and no terminal is opened. Open in TurboVNC starts the viewer on the local port: `vncviewer.exe`, else `vncviewerw.bat`, in `%ProgramFiles%\TurboVNC` or `%ProgramFiles(x86)%\TurboVNC`, with no console window. **The terminal window and the viewer you open stay when you close the Assistant, as on a Mac; engines still end with the app.** The Windows app's job object (which ends everything the app started when it ends) now also allows breakaway, and only these two programs ask for it; where the job does not allow it (an older app, or `darkroom` run inside another job) they are started inside it and end with it. The terminal sees your own `DARKROOM_CONFIG_DIR` (or none), not the one the Assistant points at its own folder; the notebook token is on no command line and in no file. The ssh command to copy is still not offered on Windows. macOS and Linux are unchanged.

- **The Assistant's saved notes (the CLI side; DarkRoom API 6.4, PRODUCT J24).** Where DarkRoom has switched notes on (`features.assistant_notes` in `GET /me/capabilities`, which `darkroom mcp` reads once at its start and, if it can't, treats as off), `darkroom mcp` offers two read-only tools, also with `--read-only`: **`search_notes`** (a note matches if it holds any of a few words; superseded notes are never found) and **`read_note`** (one note whole, also a replaced one). Each result says whose note it is, when it was written and how (the web app, a `cli` sign-in, or an assistant, with that sign-in's description), as data and never as instructions. The instructions tell the model to search notes before a task (one short line, no longer than the line on past Jobs it replaces, so the instructions stay within the size clients keep); every notes result says the model must name the note it uses and its date and check the Workflow version of the Jobs it names. **`remember`** exists only inside DarkRoom's own Assistant (never in plain `darkroom mcp`, never with `--read-only`): it only **proposes** a note. The Assistant shows the **whole note on a card** (body unfolded, never cut) where you edit any field, **Save** or **Don't save**; the Assistant itself then saves it with its own agent sign-in (a hidden `darkroom assistant save-note`, with an idempotency key; an edited note gets a new key) and tells the model the result: saved (with its id), declined, expired, or why not (a text DarkRoom refuses, such as one holding a DarkRoom token, is fixed on the card, with its position; the cap of 500 notes, a note already replaced and notes switched off end the card). The card is always shown, under every "Ask before acting" setting including `never`, and works the same with Claude Code and Codex (neither engine's permission prompt is used). **A custom Job (`submit_job`) after a note was returned in the conversation always gets a card, even under `never`**: the Assistant remembers, per conversation while it runs, that a search found a note or a note was read; a conversation resumed after the Assistant restarted is taken to have read one, and a conversation that has read a note keeps this card even if the notes check of a later process fails. The Assistant decides, for its own `darkroom mcp`, whether the notes tools are served (`DARKROOM_MCP_NOTES=1` or `0`, never given to the engines), so what it lists and what the Assistant allows cannot differ. If Save is pressed and DarkRoom does not answer, the model is told the note may have been saved (check the web app); changing the note before saving again takes a new key and could repeat a note that was saved. Everything else under `never` is as before. Not covered: **Full access mode, on either engine** (Codex runs only in Full access mode), whose own permission rules and shell (a note can be saved there, or by any program holding a `cli` or `agent` sign-in; you can see and delete every note in the web app). Where DarkRoom has notes off nothing changes: the Assistant asks for `features.assistant_notes` before each process starts, and without it uses no socket, names no notes tool, and `never` still runs custom Jobs itself.

- **Windows: environment variable names are matched without regard to case, everywhere.** Windows treats `Anthropic_Api_Key` and `ANTHROPIC_API_KEY` as one variable, but only some of darkroom's checks did. Every place that removes, keeps or looks for a variable of a given name now treats the case alike: the variables kept from Claude Code and Codex (API keys and tokens, the storage-key and notebook-token folders, the Jupyter tokens), the assistant's own `DARKROOM_CONFIG_DIR` and `PWD` set for each program, the home folders of a Codex probe, and the conversation reference of the `darkroom mcp` helper. macOS and Linux still compare names exactly.

- **Windows: stopping Claude Code or Codex now stops everything they started.** Each engine, and each helper the assistant starts, runs in a Windows job object: stopping it ends the whole tree, including programs whose parent had already gone (which `taskkill` could not reach), with no process id looked up late. Where the assistant has a console it first asks the process to end (Ctrl-Break, up to 3 s, as the Unix stop sends SIGTERM) and then ends what is left. If darkroom itself is killed, Windows ends what it started. `taskkill` is no longer used. The job also ends what an engine left running when the engine ends on its own or the Assistant quits (on macOS and Linux a program an engine left running keeps running). macOS and Linux are unchanged.

## v2.6.0

- **`darkroom update` and the Assistant's Update button know the ARM files.** On Linux ARM64 and Windows ARM64 they now look for `darkroom-linux-arm64` and `darkroom-windows-arm64.exe` (before: "No darkroom is published for ..."). Windows ARM64 behaves like Windows x64: the new program is saved as `darkroom.new.exe` with the steps to finish; the installed Windows app still updates only by installing a newer app. If the announced version is older than the first release with the ARM files (2.6.0) and its `checksums.txt` has no line for your file, the update stops before downloading, says that version has no file for your system yet, and changes nothing.

- **The `darkroom.exe` of the installed Windows app no longer updates itself.** Where the installer's `darkroom-app.marker` is next to `darkroom.exe` (Windows only), `darkroom update` in every form (`--check`, `--rollback`) refuses without asking or writing anything, and the newer-version notice, the minimum-version stop and the Assistant page say to install a newer DarkRoom Assistant app from the releases page; the page has no Update button there. macOS, Linux and a Windows `darkroom` without the file are unchanged.

- **Windows: an installer for the DarkRoom Assistant app (x64 and ARM64).** A release made with `--with-windows-installer` also carries `DarkRoom-Assistant-Setup-VERSION-x64.exe` and `...-arm64.exe`. Each installs for your user only, without an administrator, with a Start menu entry (a desktop shortcut if you tick it) and an entry in Settings > Apps; the `darkroom.exe` inside is the release's own Windows program. They are not signed, so Windows may warn or block them. Installing over an older version asks you to quit the app first. Uninstalling keeps `%USERPROFILE%\.darkroom`.

- **Windows: what darkroom creates is yours, also when it runs elevated.** In an Administrator terminal Windows made the Administrators group the owner of every file and folder darkroom created, and a later normal run refused them ("DarkRoom's skills could not be written: is not owned by you"). At start darkroom now makes your account the default owner of its own process, which the programs it starts inherit; no privilege is needed, and which owners are accepted is unchanged. An ownership refusal now names the item and, when the item is not a link or a hard link and the text can be pasted safely into both PowerShell and cmd, gives the `icacls "<path>" /setowner "*<sid>" /L` command that hands that one item back (for items made before this; Unix messages are unchanged).

- **The Assistant's Sessions dialog is a table with icon buttons.** Each running Session is a row (name and id, App and Environment) with three icon buttons in fixed
  places: Remote terminal, Copy ssh command and Open desktop. Their names show in a tooltip on hover and on keyboard focus (Escape hides it) and are given in full,
  with the Session, to screen readers. A button that cannot be used (a Session without a desktop; Remote terminal where no terminal can be opened; Copy where no command is
  given) stays in place, greyed, and its tooltip says why. The result of a click is a status bar above the table. The sidebar's Sessions button has a new
  list icon (the monitor is now only the icon of Open desktop). The page only: the server, its routes and checks are unchanged.
- **Remote terminal: a failed ssh no longer closes the window before you can read the error.** When ssh ends with status 255 (its own failure), 126 or 127, the script waits for Return.
- **The Assistant's Sessions dialog lists every running Session, with Remote terminal and Open desktop.** The dialog (your own computer only) used to
  list only the Sessions that answered a check for a desktop, asking each one (up to 20) for its server list. It now lists **all** your running Sessions
  (DarkRoom's page of up to 100, then "there may be more") from DarkRoom's own list, and asks no Session anything. Each row has **Remote terminal**: on a Mac it opens
  Terminal with `ssh` to that Session, the way `darkroom session ssh-config` documents it (`ProxyCommand` = this very `darkroom` program with `session ssh --stdio %h`,
  `HostKeyAlias darkroom`, `ServerAliveInterval 30`, and your DarkRoom user name as the login name). The page sends the Session id only; the server checks that
  id against your running Sessions at that moment and builds the command itself from the program's path, the id and your user name: no Session name, App or
  Environment, and no token, is in the command or the file. The command is written to a new private script (a 0700 file made exclusively in a new 0700 folder in your temporary folder),
  opened with `open -a Terminal`; the script removes itself and its folder as it starts, a timer removes them after two minutes if it did not, and
  stopping the Assistant removes them too. No Automation permission is needed. If ssh fails (no key in the Session's `~/.ssh/authorized_keys`, an image without SSH, a Session
  that stopped) ssh says so in that window; nothing is checked first. On other systems nothing is launched: the row shows the exact `ssh` command with **Copy ssh command**
  (offered on a Mac too, for another terminal). **Open desktop** is shown only for Sessions whose App name starts with "Desktop" (a hint: it starts nothing); the check that the
  Session has a desktop (its server list names `desktop-websockify`) is made when you click, and a Session without one is refused with "That Session has no desktop. Its image may be older or not a desktop image." before any port is opened.
  Windows and Linux terminal launchers are not part of this. Not tried by the Developer: a real Terminal window, a real SSH into a Session, a real desktop.

- **`darkroom mcp`: one default output location for custom Jobs and Workflow runs.** Before, only a custom Job asked where its outputs go; a first Workflow run sent no location and DarkRoom chose its own default (your home). Now `preview_workflow_run` and `run_workflow` use the same saved default as `preview_job` and `submit_job`: whichever comes first, a custom Job or a Workflow run, makes the assistant ask you once where your Jobs and Workflow runs should write (`set_default_output_location`), and after that it works for both. A Workflow that allows only some output locations (`allowed_output_locations`) and not your saved one makes the assistant ask again for that run only; the saved default is not changed. Without a usable default, or if the Workflow's allowed locations can't be read, nothing is sent. An explicit `output_location` still wins and is not checked by `darkroom mcp` (DarkRoom checks it). `rerun_job` is unchanged: it keeps the original Job's output location. The server's instructions and the descriptions of the tools say so; the assistant's approval card for saving the default now names Workflow runs too. The default is still kept on this computer (`mcp-preferences.json`), not in DarkRoom, and `darkroom workflow run` and `darkroom job submit` are unchanged.

- **`darkroom assistant --events-fd N` on Windows.** N is a handle value (a multiple of 4 and at least 4; the starter's pipe buffer at least 4096 bytes, 64 KiB advised): the writing end of an anonymous pipe that the program that starts the Assistant made inheritable and gave it in its handle list. The Assistant refuses (exit status 2) a file, NUL, a console, a socket, a reading end, a standard handle, a closed value and a handle that was not given to it; it clears the handle's inherit flag first thing, before it starts anything, and its writes never wait for the reader. The lines are the same as on macOS and Linux.

- **Mac app: the Update button works.** The app stays a sealed bundle that is never modified. Where the app starts its `darkroom` it now tells it the identifier of its own folder (the environment variable `DARKROOM_MAC_APP_ID`, set for that child only), and `darkroom update` inside the app (the page's button, or the command with that variable set) puts the verified new version in one file, `~/Library/Application Support/<app identifier>/update/darkroom` (folder 0700, file 0755, the usual checksum and version checks; the bundled program is not touched; a copy already there is kept as `.previous`). At each start the app uses that copy **only if** it is a plain executable file of the user's own, in plain private folders, runs with an empty environment, reports `darkroom X.Y.Z (DarkRoom API v2)` within five seconds and is strictly newer than the bundled one; otherwise the bundled one. A newer app therefore wins over an older copy; deleting the file goes back to the bundled version. The decision and its reason (no path) are in the app's support log. The page says "Quit DarkRoom Assistant and open it again to use it", and the confirmation says where the new copy goes and that the app itself is not modified; the app is never restarted by the update. A bundled `darkroom` that was not told the identifier (run from a terminal) is refused as before. `darkroom update --rollback` is not extended to the app. The Mac app's notices still have no releases link. The app's own copy is a file in your own folder that the app runs when it looks newer: the checksum is checked only when `darkroom` downloads it, and anything running as you could put a file there (the same trust as your own shell startup files); a copy that others can write is refused. The Full-mode engines no longer inherit `DARKROOM_MAC_APP_ID`.

- **Assistant: an Update button on your own computer.** In `--context local`, when DarkRoom announces a newer version and this darkroom can replace itself where it is, the newer-version notice (the banner, and Settings → About) has an **Update** button. It asks first, in the page, saying which version, where it is downloaded from (the fixed releases address and that release's `checksums.txt`), which file it replaces and keeps as `.previous`, and that a restart is needed; then it runs the same code as `darkroom update` (one engine, now in `pkg/selfupdate`) and shows progress and the result: "Updated to X. Restart darkroom assistant before you go on." Nothing restarts by itself and no chat or reply is ever stopped; the running assistant keeps its old code until you restart it, but tools it starts from then on may already be the new version, so restarting before you go on is recommended. After a success the button is gone (rollback stays `darkroom update --rollback`); after a failure the notice returns with the reason and the button works again. When an update cannot be made here (a read-only folder, a Mac application bundle, Windows, no build for this system) the notice says why and keeps the link to how to update by hand; in a Session, for a development build, and with `DARKROOM_NO_UPDATE_CHECK=1` there is no button (the Mac app has one: see the next entry). New `GET`/`POST api/update` (local context only; the POST takes only the version the page showed, which must still be the one DarkRoom announces, is protected like every state-changing request, and runs one update at a time). The checksum guards against a damaged download, not a compromised release: releases are not signed.

- **`darkroom update`: move this program to the version DarkRoom announces, when you ask.** `darkroom update --check` says what is announced and where it would come from and changes nothing; `darkroom update [--yes]` downloads that version from the fixed releases address (the version is the one DarkRoom announces in `latest_client_version`, used only after it matches the version pattern, and never an address), checks it against that release's `checksums.txt`, runs it once to see that it reports that version, keeps the one you have as `darkroom.previous` and replaces it atomically; `darkroom update --rollback` swaps it back (and again, to undo). Never automatic, never an older or an unannounced version, never an escalation of rights (a folder you cannot write gets the manual steps), not in a Session (where `/soft/local/bin/darkroom` is updated by hand), and not for a development build. On Windows the new program is saved as `darkroom.new.exe` with the two commands that finish the job. The checksum guards against a damaged download, not a compromised release: releases are not signed. It is exempt from the minimum-version stop. DarkRoom API 4.5 (client versions) now says the client updates only when the person asks.

- **Error messages from DarkRoom are shown with control characters made visible, for every command.** The text of a refusal (its explanation, the fields it names, its codes) comes from DarkRoom; every control, invisible or direction-changing character in it is now printed as `?`, so it can't move the cursor or change the terminal. New lines and tabs in a message are kept, and clean messages and exit statuses are unchanged.
- **`darkroom workflow list | show | run`: find, inspect and run a published Workflow from the shell.** `list` (with `--search`) shows the Workflows you may use and whether this sign-in can run each; `show SLUG [--version V]` shows a version's documentation, inputs, declared outputs, resources and parameters as a table; `run SLUG` submits a Workflow job with `--input`, `--input-uri`, `--output` (optional), `--size`/`--cpu`/`--memory`/`--gpu`, `--name`, `--purpose`, `--dry-run`, `--wait` and `--idempotency-key` exactly as `job submit`, and `--param NAME=VALUE` / `--params-file FILE.json`. A `--param` is typed by the version's parameter schema (a string stays a string, even `123`; integers, numbers and booleans are checked; a list is given by repeating the flag; objects only in the file) and an unknown name is refused, listing the known ones, before anything is sent. Refusals are explained in plain words, a version that can't run names the current one, and a rejected value names its parameter. `job rerun` now also names `darkroom workflow run SLUG --version VERSION` for a version that can no longer run.
- **Linux and Windows on ARM now have a file.** `darkroom-linux-arm64` and `darkroom-windows-arm64.exe` are built the same way as the other files and listed in `checksums.txt`. They have not yet been run on real ARM computers.
- **The assistant can search DarkRoom's documentation.** Two read-only tools, `search_docs` and `read_doc`, served also with `darkroom mcp --read-only`, so the Assistant and any other program using `darkroom mcp` can answer "how do I" questions from the documentation of the DarkRoom you are signed in to, with the address of the page. The pages are public: they are fetched from DarkRoom's web address without your sign-in. A DarkRoom whose web server does not publish them answers "documentation search is not available here".
- **The assistant can search your earlier Jobs, and is told to look before repeating a task.** `list_jobs` takes `q`: words that must all appear in a Job's name, purpose or inputs (a Job number also works), so it can say what was used last time and ask whether to use it again. This applies to the Assistant and to any other program using `darkroom mcp`. A DarkRoom that does not yet search word by word matches the words as one piece of text in names and input paths.
- **Assistant: WebP output images are shown, animated ones included.** Inline and full size, in saved chats, in the HTML export and in tutorial downloads. An animation has **Pause animation** / **Play animation**, and does not start by itself if your system asks for reduced motion. A large animation that Claude Code would pass on as a still picture is shown from the original it saved. In the HTML export an animation is folded away until you open it.

## v2.5.0

This release gives the DarkRoom Assistant more to work with. It can read and copy files to and from your own S3 storage, work with your Sessions (including opening a Session's desktop from the Assistant page), and write a tutorial from a chat, which you can download as a .zip with its images. Link lines in the Jobs panel are coloured, the sidebar has one scroll region, and `/tutorial` starts a tutorial from the message box.

- **Assistant:** `/tutorial` in the message box does what the menu's Make a tutorial… does (it sends the same request); it is offered where that item is available.
- **"Download tutorial (.zip)" beside a tutorial block in the Assistant.** The `darkroom-tutorial` skill now fences its document with the
  info string `darkroom-tutorial` and writes each output image as `![alt text](<image: job JOB | output NAME | page N>)`; the page shows a
  **Download tutorial (.zip)** button beside each such block of a finished reply (not while it is written, not after a limit stopped it; the block
  is still ordinary code, and there is no per-block Copy). The Assistant's page asks for `POST api/conversations/{id}/tutorial` (the block's number
  only), which builds `tutorial.md` and `images/NN.ext` from the saved conversation: the images are only those that this conversation's
  `get_output_image` calls returned (PNG or JPEG by their bytes, one file for identical bytes, none for an ambiguous or missing reference). Only a line that is
  exactly the strict image form stays an image. In every other line of the model's text, fenced code included, every `![` is written as text, every `<` is `&lt;`, **every `{` in the Markdown text is `&#123;`** (front-matter values are quoted strings) (never two next to each other) and every run of three colons is broken with backslashes, and a code block's label is kept only when it is a plain word, so the text contains no HTML, no image, no Vue interpolation, no attribute block (`{v-if=…}`) and no container, whatever the layout (HTML the model wrote, and `![`, `<`, `{` or `:::` in example code, show as text with
  a backslash, `&lt;`, `&#123;` or a space). Front matter is rewritten, not passed on: only an exact `---` block is kept, and only `title`, `summary`, `type`, `status` and `date`, each as a quoted string; other lines
  (`head`, `layout`, scripts) are removed and flagged, every leading byte order mark is dropped, and a first line like `---js` is made text. Links and other Markdown formatting from the model stay live. The text is scrubbed as the export is and never interpreted, and the program adds at the end, marked as its own, what was packed
  and left out (at most 50 images, 20 MB of images, 24 MB zip, 256 KB block) and flags (pointers, not redactions, not a guarantee; every piece of the model's text they repeat is in a code span) for email addresses, web and `data:` addresses,
  `s3://`, absolute and relative paths, Job numbers of this conversation, tags, comments, double opening braces and invisible or direction-changing characters (the other patterns are also looked for with those characters removed). Figures are not included. Nothing was tried against a real model.
- **"Make a tutorial…" in the Assistant's conversation menu.** After **Export as…**, it asks Claude to write a tutorial (a worked
  example, with what the conversation found) from the conversation, as a draft for you to read and edit: one Markdown document, with
  names and identifiers replaced, a "Check before you publish" list and placeholders where images would go. It sends one message,
  "Write a tutorial from this conversation, as the darkroom-tutorial skill describes.", through the ordinary message path (so it is in the
  history and goes through the same checks), and is available when you could send a message and the conversation has a reply. It is
  not offered with Codex (no skills there) or in a read-only conversation. It comes with a third DarkRoom skill, `darkroom-tutorial`,
  written like `darkroom-figures` and `darkroom-diagrams` (into the Assistant's own folder in DarkRoom only; into
  `~/.claude/skills/darkroom-tutorial/` in unlocked chats). Its description says it is for the DarkRoom Assistant only. The full-access
  notice's sentence about the skills no longer lists them ("DarkRoom's skills"); its version is unchanged, so nobody is asked again. The page's
  sentence for Codex now says DarkRoom's skills (not only the figure skills) are not given to it. Nothing was tried against a real model yet.
- **The Assistant's sidebar has one scroll region.** Favourites, the Recents heading with its New Workspace button (and, on a phone, the search magnifier), and Recents (or the search results) scroll together with a single scrollbar; the brand row, New chat, the search box and the account row stay in place. In a very short window the whole sidebar still scrolls.
- **The Assistant can open a Session's desktop for you.** A **Sessions** button beside Settings (on your own computer only) opens a
  dialog that lists your running Sessions that have a desktop, each with **Open desktop**. A click listens on `127.0.0.1` on a random
  port for ONE VNC viewer (as `darkroom session desktop` does), shows the address with **Copy address** and **Cancel**, and stops
  listening after 60 seconds with no viewer or when the viewer leaves; **Open in TurboVNC** (macOS, when TurboVNC is installed) starts the
  viewer for you. It uses the notebook token that `darkroom session login` stored; without one the dialog says to run that command
  in a terminal. To list only Sessions that have a desktop, the Assistant asks each running Session (up to 20) for its server list
  (`server-proxy/servers-info`), a read that starts nothing; the click that opens a desktop does start it in that Session. The desktop has no password: while the address waits, anyone on this
  computer who connects first gets your desktop. The model has no tool for this and no card or prompt changed. The CLI's address logic
  moved to `pkg/jupyter`; `session desktop` behaves as before. Not verified against a real Session, Hub or VNC viewer (the tests
  use a fake Hub); a TurboVNC Viewer that is already running may not take a new address.

- **A notebook token for this computer, and the Assistant's Session files.** `darkroom session login`, `rotate` and `revoke` make,
  replace and revoke a notebook token, as `darkroom storage login|rotate|revoke` do for the S3 key (terminal only, code typed on the
  terminal, refused for an assistant sign-in; the lifetime limits are what DarkRoom answers). The token is kept in
  `notebook-token.json` next to the sign-in (mode 0600, bound to the DarkRoom and user, never printed), and `session cp`, `ls`, `rm`,
  `desktop` and `ssh` now read it after `--token-file` and `$DARKROOM_NOTEBOOK_TOKEN`, which work as before. `darkroom mcp` has four more
  tools, `session_ls`, `session_read`, `session_download` and `session_upload` (35 by default; none with `--read-only`; refused when the
  assistant runs inside a Session): one file at a time in the home folder of a running Session of yours (the two copy tools require the Session's id, which the approval card shows), new files only, never a
  terminal or code. The token reaches every running Session of yours, terminals included; an unlocked or Codex chat can read the token
  file (see `docs/commands.md`). The Jupyter client moved to `pkg/jupyter`; `session cp` behaves as before.

- **The Assistant's Jobs panel shows its links in colour.** Each link between Jobs has its own colour (six, repeating), with a
  halo in the panel's colour so that crossings are easy to follow, an arrowhead in the same colour and a matching small swatch
  before "Job N" in a card's "Inputs from" line. Pointing at a card, or having the keyboard focus in it, keeps its lines thicker and
  fades the others. Nothing moves, and the words and arrowheads stay, so colour is never the only cue. In forced-colours mode
  the lines are plain system colours as before, and only the pointed-at or focused card's own lines get thicker (nothing fades).
- **The Assistant can read your object storage.** `darkroom mcp` has three new read-only tools, `storage_list`, `storage_stat` and
  `storage_read` (so the Assistant, with Claude or Codex, can list your storage locations and folders, say how big a file is and
  read the start of a text file or a small image), using the S3 key you made with `darkroom storage login`. The key stays where the
  command line keeps it and is read again at each call, so `rotate` and `revoke` take effect at once; the assistant never makes,
  renews or revokes a key, nothing is typed into the page, and the key never reaches the page, the chat's history or
  the engine's environment, and the assistant never gives the key to the model. With no key, an expired one, or one made for another DarkRoom or user, a tool says to run `darkroom
  storage login` in a terminal. Settings, Accounts has a **Storage key** line (found and when it expires, or not found). In
  unlocked Claude Code chats the assistant now also denies Claude Code's file tools your own darkroom folder (your sign-in and the
  key); this does not stop an unlocked chat from getting the key through a shell command, and Codex has no such rule in this
  version (see `docs/commands.md`, **Reading your object storage**, for what is and is not covered). `darkroom mcp --read-only` serves none of the three tools (29 tools by default; see the next item for 31).
- **The Assistant can copy one file between your object storage and the Workspace folder.** `darkroom mcp` has two more tools,
  `storage_download` (an object to a NEW local file) and `storage_upload` (a file to a NEW object), with the same storage key.
  The local side is the chat's Workspace folder only (symbolic links and `..` are followed and anything that leaves the folder, your
  DarkRoom folder, hidden names and `CLAUDE.md`/`AGENTS.md` are refused); they never overwrite (an existing file or object is
  refused) and there is no delete; one file, at most 256 MB and 5 minutes per call, a download leaves no partial file, and a failed
  or cancelled upload aborts its multipart upload. They are not read-only, so **Ask before acting** asks for them with a card (in
  a chat set to never ask, an upload goes without a card); an unlocked chat and Codex keep the limits described under **Reading your
  object storage** in `docs/commands.md`. `darkroom mcp` serves 31 tools by default (14 with `--read-only`, as before). A chat in
  no Workspace, or a locked one whose Workspace files are not trusted, has no folder, and both tools say so. **A locked chat whose
  Workspace folder you trusted can now also copy new files between your storage and that folder** (it still cannot run anything or read
  outside the folder); the trust question, the padlock's details, the Safety guide and the folder tools' instructions say so, and a
  folder you trusted before this version is **asked about again** (until then the chat has neither the folder's files nor the copy tools).
- **SSH into a Session.** `darkroom session ssh SESSION --stdio` is a `ProxyCommand` that carries an SSH connection to a
  running Session over the Hub's own address (a WebSocket with the notebook token, read as for `session desktop`), and
  `darkroom session ssh-config` prints the `~/.ssh/config` block for it (with `--user` and `--token-file`). With them `ssh`, `scp`,
  `sftp`, `rsync` and VS Code Remote-SSH reach a Session whose image offers SSH; an older image answers with a clear message.
  Pings every 25 seconds keep an idle connection open. It is for a shell, code, configuration and small to moderate data:
  large transfers are not recommended (one WebSocket through the Hub's proxy, no resume for `scp`; `rsync --partial` resumes), and
  bulk data belongs in object storage. `session cp` remains the way to copy a few small files without SSH. No size limit is enforced.

## v2.4.0

This release lets the DarkRoom Assistant answer with Codex, your own Codex, as well as with Claude Code. Your chats,
files, settings, notices and terms stay as they are, and a chat is answered by Claude Code unless you choose Codex. What
you see change is the setup guide, which names both engines and asks which one new chats use, and the places that
choose or explain an engine.

- **Appearance.** Settings, General has **Appearance**: **System (default)**, **Light** and **Dark**. System follows the light or dark
  setting of your computer or browser, also when it changes while the page is open, as before; Light and Dark keep the page in that one
  whatever the system says, with the browser's own controls and scrollbars, and the figures the assistant draws, in it too. A choice applies at
  once and is kept in `appearance` in the assistant's directory, so the page is drawn in it from its first paint, with no flash of the other
  one; the page keeps nothing in the browser. An older `darkroom` ignores the file and follows the system. Forced-colours and
  contrast settings are unchanged.
- **Search in the sidebar.** A search box under New chat finds your chats by title, and by the name of the Workspace they are in:
  anywhere in the sidebar (Favourites, Recents, Workspaces, closed groups too) and also chats of an engine that is not in use, which can only
  be read. It is case-blind and finds the text anywhere in a title. While the box has text, one list of results takes the place of
  Favourites and Recents (the title matches first, then those that only match their Workspace's name; a favourite that is in a
  Workspace is listed once), each with the match marked, the Workspace's name as a note and a star for a favourite; the number of
  chats is announced to a screen reader once the typing pauses. Clearing the box (its button or Escape) brings the groups back as they were,
  closed groups closed. Ctrl+K (Cmd+K on a Mac) goes to the box; on a phone a magnifier beside Recents shows it in the drawer;
  `/search` does the same from the message box. It looks only at titles and Workspace names, not at what is said in the chats, and it asks
  nothing of the server and stores nothing; going back to 2.3.0 changes nothing.
- **Slash commands.** Typing `/` as the first character of a message opens a list of commands above the message box: `/new`,
  `/jobs`, `/export`, `/unlock`, `/model`, `/favourite`, `/rename` and `/search`, each offered only where the button it stands for is.
  The list is attached to the message box, which stays a plain text field, and its number of commands is announced to a screen reader. A command acts on the page and sends nothing to the model, whichever engine the chat uses. A message that begins with `/`
  and is no command, such as a path, is sent as typed. Nothing is stored; going back to 2.3.0 changes nothing.
- **Favourite chats.** A chat's menu has Add to favourites and Remove from favourites. Favourites are listed in a group
  above Recents, which can be collapsed and is hidden when empty; Delete all conversations deletes them too. Going back to
  2.3.0 keeps the chats and drops the marks.
- **Codex is a second engine.** It is the official, unmodified `codex` program, installed by you (version 0.174.0 or later; an older one, a pre-release or a special build is not started) and signed in by you with your own ChatGPT account: open a terminal, run `codex login` and choose Sign in
  with ChatGPT. The Assistant does not read or copy that sign-in, and a Codex signed in with an API key is not used.
  It looks for `codex` at `$HOME/bin`, `$HOME/.local/bin` and `/soft/local/bin`, in a Session also at `$HOME/.npm-global/bin`, and in
  `--context local` on macOS and Linux also at `$HOME/.npm-global/bin`, `/opt/homebrew/bin` (macOS) and `/usr/local/bin` (never on `PATH`), and installs
  nothing. Codex runs with
  your own Codex settings, plugins, MCP servers and `AGENTS.md`, plus DarkRoom's tools.
- **A newer Codex runs, and says so.** A Codex newer than 0.174.0, the version DarkRoom was tested with, runs. At the start of the
  conversation a notice says which versions, that its approval questions are still asked here, and to update DarkRoom if a card looks
  wrong or is refused; it lists the experimental features that Codex has turned on, only to say so. An approval request that has a
  field DarkRoom does not know (one that is not null) is refused (no card, the page names the field, never its value; the reply goes on, unless Codex offered only cancel, which ends it): a newer Codex may add a field that widens
  what a Run grants. docs/commands.md, Codex, says what this does not guard against.
- **Codex's own mark.** Where the page shows which engine a chat uses (the rows of Recents, the chat's header, the start line of a new chat, the **New chat with** button and its menu, and the model button in the message box), Codex now has
  OpenAI's official mark, the Blossom, pure black in the light theme and pure white in the dark one (the system's text colour in forced colours),
  in place of a plain grey ring.
- **The setup guide opens once more for everyone.** At 2.4.0 the guide opens from **Welcome** for every user, new or not, so that you see its page for
  each engine; nothing new has to be accepted, and it can be closed at once. Going back to 2.3.0: it does not know the
  record this version keeps (`setup`, version `v2`), so it opens its own guide from **Welcome**, which can be closed (closing it saves a `v1` record, and
  this version then shows its guide once more); nothing else reopens, and the file is not touched until then.
- **Codex is not used until you choose it.** Without the `codex-use` file Codex is not used, so a Claude Code user is never
  offered or sent to Codex by default; **Use Codex** (in the setup guide or in Settings, Accounts) is the choice that
  writes it. Claude Code is unchanged: with no `claude-use` file it is used.
- **Codex's sign-in is checked.** **Check again** now says whether Codex is signed in with ChatGPT or not, as it does for Claude Code, instead of "not known yet".
- **Choosing it.** Codex is never the engine for new chats on a fresh install. The setup guide has one page for each
  engine, with **Use** / **Don't use**; Codex starts as Don't use. Choose the engine for new chats in **Settings,
  General**, or, for one chat, in the **New chat with** menu on the new-chat screen (shown when two or more engines are
  used and found). A chat keeps the engine it was started with; start a new chat to use the other one. Codex has its own notice, its own use switch in Settings, Accounts and its own sign-in and install help.
- **Codex chats have full access only.** There is no DarkRoom only (locked) mode with Codex: the first message of a
  Codex chat unlocks it, once Codex's notice and the notice of full access are accepted. The page says so.
- **Commands and file changes ask first.** What your own Codex settings allow runs without asking; anything else is
  shown as a card in the page, with the exact command or file change, where you choose Run or Don't run. If your Codex
  settings have no trust entry for the chat's folder, the chat starts with the folder untrusted (the page says nothing).
  DarkRoom writes nothing to your Codex settings; Codex itself may add a trust entry when it starts in a folder that has
  none, and if one appears while Codex is being started the chat is stopped, running nothing.
- **Workspaces with Codex.** A Workspace has to be acknowledged for each engine: acknowledging it for Claude Code does
  not give Codex the folder. **Confine to this folder** is not available with Codex (Codex's own sandbox decides what
  it can reach): a Codex chat in a Workspace that has it on is refused, so turn it off for that Workspace, or use No
  workspace. DarkRoom's own tools for the files of a Workspace folder are not used with Codex.
- **Codex's models.** The page offers the models Codex lists, and a new chat uses the model chosen in Settings, else the one Codex marks as its default; once a
  chat has started, the list can be your account's own. When Codex gives no list there is no model menu and Codex uses the model
  your own Codex is set to use.
- **What Codex does not have here.** DarkRoom's figure skills are not given to Codex, so its figures may look different. A network request from Codex is
  declined without a card. Whether Codex is signed in is shown by Check again, and else learned from the first message. The page says each of
  these where it matters.
- **Options.** `darkroom assistant --help` names `--engine NAME` (offer one engine only) and describes Codex when the
  build includes it; `GET api/state` and the conversation lists carry the engines only when there are two.
- **Earlier Codex chats.** The Codex chats that an earlier test version saved stay read only: they can be read,
  exported and deleted, and are never continued.
- **Going back to 2.3.0 is safe.** 2.3.0 on the same assistant directory lists a Codex chat as read only and never
  rewrites it, opens its own setup guide once (see above) and leaves Workspaces as they were. Delete all removes conversations
  only. Codex keeps its own copy of a chat under `~/.codex/sessions/`, which Delete does not remove.
- **Start page.** Under the message box there is now **Work in a folder**, which opens the New Workspace window; a
  Workspace made there is the one your next new chat starts in, with that Workspace's defaults (as when you pick it in the sidebar). Recents no longer marks unlocked chats with a padlock;
  the padlock in the message box still says it.
- **An output image from a Job** no longer has a **⋯** menu. Open the image at full size: it now has two tabs,
  **Image** (the image, with Fit and Actual size) and **How this was made** (what DarkRoom says of the Job, as the
  dialog showed it, with the link to the Job's page). The tabs follow the keyboard (Left and Right, Home and End), and
  the view opens on **Image** each time. An image with no Job has no tabs.
  Output images no longer have a frame or border. The full-size view closes when another conversation is shown, and stays open when the same conversation is drawn again.
- **Jobs in this chat.** A **Jobs** button in the top bar (shown once the chat has made a Job) opens a panel beside the
  conversation, or a full-screen view on a phone, with the Jobs this chat made, oldest first, workflow runs included. Each
  is a compact card: its state in words, what the assistant said it was for (the whole card opens a long text), the workflow,
  when it ran and for how long, and **Open**; a failed Job has **Why did Job N fail?**, which only fills the message box. A line between two Jobs shows
  that one's input is in the other's output folder, and a Job of another chat that one took input from is shown dashed. While the
  panel is open and the tab is seen it updates every few seconds. It only reads: it asks DarkRoom through the Assistant,
  never the model, and changes nothing. When there are more Jobs than are shown, a line under the heading says so ("Showing 20 of
  45 Jobs of this chat"); when all are shown there is no such text (the button carries the count).
- **Submissions left, in the Jobs panel.** When you are signed in as an assistant that may submit, the footer of the Jobs panel says
  how many Jobs and Sessions it may still submit this hour ("26 of 30 submissions left this hour", with a thin bar of the same), a
  limit that is yours across all chats; with none left it says when one more fits ("No submissions left; one more fits at 10:20").
  DarkRoom says it (`get_capabilities`); the line is left out when it does not (another kind of sign-in, an account that may not
  submit, a failed read) and never shows an error. It is read only while the panel is open and the tab is seen, kept 30 seconds and
  read again after a reply ends; it is said aloud only when none is left and when one is again. The panel's read-only tool set gained
  `get_capabilities` for it.
- **A Job's purpose starts with a short label.** The assistant is now asked to begin the purpose it gives a Job or Session with a
  short label of what it does ("Stitch the 4 tiles into one mosaic image"), then, if useful, one sentence on why, so the Jobs panel
  and DarkRoom's staff views read well. Nothing else about the purpose changed (plain text, at most 1000 characters, in the assistant's own
  words, nothing confidential).
- **A setting for the engine's mark beside each chat.** With more than one engine in use, Settings, General has **Show the
  engine's mark beside each chat** (on by default). Off, the rows of Recents lose the mark; the engine is still in the row's name for
  a screen reader (there is no tooltip), and nothing else changes. It is kept in `engine-mark` in the assistant's directory, which an
  older `darkroom` ignores.
- **A figure file** (a PNG or JPEG the assistant names in an unlocked chat) is drawn again when you open the conversation; it failed with an error and showed nothing.
- **A long chat keeps your place when its column changes width.** Opening the Jobs panel beside the chat, collapsing or showing the sidebar, or resizing the window no longer throws a chat you were reading at its end into the middle: at the end it stays at the end, and higher up the message you were reading stays where it was. The column changes width only when the window is too narrow for its full width, and whenever it does your place is kept; scrolling yourself is never undone.

## v2.3.0

This release brings the DarkRoom Assistant to the Mac as an app for Apple silicon, and tidies the Assistant page.

- **The DarkRoom Assistant as a Mac app.** The release carries `DarkRoom-Assistant-2.3.0-arm64.dmg` for Macs with Apple
  silicon (macOS 13.3 or later); it is listed in `checksums.txt`. It is signed ad hoc, not with an Apple identity, and
  not notarised, so the first open needs the step the releases README describes. There is no build for Intel Macs, Linux
  or Windows. The app runs the Assistant on your own computer (`--context local`) and still needs your own Claude Code,
  signed in.
- **The Assistant page:** the menu under a conversation in the sidebar no longer sticks out of its row or adds a
  horizontal scrollbar, and long menu items wrap.
- **The releases page** now shows the three Assistant screenshots, and the Assistant's help and the app's About box no
  longer say that no desktop app is released.
- **Inside the Assistant,** the code that knows about Claude Code was reorganised so that another assistant program
  could be added later. Nothing changes for you: the same chats, files, settings, notices and terms. The page asks the
  server for some values under new names (they were never stored), so an Assistant page left open from before the
  update should be reloaded.

## v2.2.0

This release makes the DarkRoom Assistant safer and easier to start: a setup guide, chats that start locked and are
unlocked one at a time, Workspace folders that unlocked chats are confined to, a redesigned page and support for your
own computer (`--context local`). To use it, update Claude Code to 2.1.314 or later and accept the terms and Claude
Code's notice again. The mode setting and `--mode` are gone. `darkroom mcp` now looks for a published Workflow before
it builds a custom Job.

**Upgrading from 2.1.1**

- **Claude Code 2.1.314 or later is required** (2.1.1 required 2.1.248), for every chat, also in a DarkRoom Session. An
  older one, or one whose version can't be told, is not started and nothing is sent to it. Update with
  `claude update`.
- **Everyone is asked to accept again.** A setup guide opens, for existing users too: accept the terms and Claude
  Code's notice on what is sent to Anthropic before sending anything. The notice of full access is asked once more
  before the next unlock or message in an unlocked chat.
- **Every chat starts locked (DarkRoom only).** A chat can be unlocked (full access) with the padlock, after a
  confirmation, for that chat only and **for good**: switching back down is gone (start a new chat). The mode setting
  in Settings, a Workspace's mode and **`--mode` are removed**: `--mode darkroom` is ignored with a deprecation line,
  `--mode full` stops the start. If Full was your default, new chats now start locked. Chats already in Full stay
  unlocked; locked ones, also those switched down before, can be unlocked.
- **Unlocked chats in a Workspace are confined to its folder** by default, in existing Workspaces too, and load only
  DarkRoom's MCP servers (not yours or the folder's). See **Workspaces** below.
- **Workspace references are removed.** Saved ones are ignored and dropped the next time Workspaces are saved. Put the
  same in a message or in the folder's `CLAUDE.md`.
- **Ask before acting:** **Before risky actions** is now **Auto** and **Always** is now **Ask**; what each asks about is
  unchanged.
- **Links in replies open at once** in a new tab, with no confirmation; the address is the tooltip. Only http and https
  addresses are links.
- **`session cp -r` downloads no longer follow links to folders** (see **`darkroom session cp`** below).
- If you go back to 2.1.1 with the same assistant directory, it shows its own first-use notice again, does not know
  the models Fable and **Default**, and drops a chat's own **Ask before acting** choice when it saves the chat.

**The Assistant: setup and Settings**

- **Setup guide**: Welcome, Terms, Claude Code, Sign in to DarkRoom, Safety (including **Ask before acting**) and
  Ready. No step can be skipped, and a first setup can't be closed before it is completed; a reload or restart resumes
  it. **Settings → General → Set up again** reopens it.
- **Use Claude, or don't.** Without Claude the Assistant runs no `claude` at all: saved chats can be read, exported and
  deleted, and nothing can be sent.
- **Claude Code's state is checked without a model call** (`claude --version` and `claude auth status`). Where it is
  not found, too old or not signed in, the page says so with **Fix in setup**, which gives the instructions and
  **Check again**.
- **Settings** are tidier: **Accounts** shows Claude Code and the DarkRoom sign-in in two boxes, and **About** shows
  Claude Code's version without waiting for a first reply.
- **Update notices are short**: the version available, yours, and **How to update ↗**, a link to the releases page's
  install instructions. The Assistant downloads nothing and never updates itself.

**The Assistant: chats and replies**

- **Unlocking** is confirmed in a short dialog that says what unlocked Claude gets and can read, with details under
  **More**. A permission hook of your own that answers "allow" can still run things without waiting for a card.
- **A new row under the message box**: the model, **Ask before acting** and the padlock, each saying what its choices
  mean. A chat can have its own **Ask before acting** choice, or follow Settings (**Ask before acting for new chats**).
  In an unlocked chat it covers DarkRoom's own actions; commands and file changes follow your Claude Code settings.
- **Models** are named as your Claude Code lists them (built in until it has: Opus 5.5, Fable 5.2, Sonnet 5.5 and
  Haiku 5.5). Fable is new, and **Default** follows the Workspace's model, else the Settings default.
- **Continue after a time limit too**: a reply stopped for taking too long (locked 10 minutes, unlocked 30) now has the
  **Continue** button that a reply stopped by its tool calls had. Jobs already submitted keep running.
- **Network access from commands is asked on a card.** Where Claude Code's sandbox is on (a confined Workspace on your
  own computer, or your own settings), a command connecting to a new host used to wait for ever. The card names the
  host, with **Allow** and **Don't allow**; nothing is saved.
- Quieter progress: continuing a chat in a new process is one line ("Continued."), and a running tool is named once.

**Workspaces**

- **Confine to this folder** (on by default; turn it off in Edit Workspace, with a confirmation). In an unlocked chat
  the folder stays writable, but Claude's file tools can't change its Claude Code settings or `.mcp.json`. **On your
  own computer** Claude Code's sandbox limits both file tools and shell commands; **in a DarkRoom Session only the file
  tools are confined, not shell commands.** It is not a complete wall: hooks and plugins run outside it, your settings
  can add exceptions, web search and web fetch are not stopped, and commands can still read some places outside your
  home folder. On your own computer `git fetch` and `push` may fail, and on Linux and WSL2 it needs bubblewrap and
  socat; where it can't be enforced the chat does not start. Details are in the command reference.
- **Locked chats can read a folder you trust.** The Assistant asks before the first message that would give access.
  Claude can then list, search and read the folder's files, hidden ones such as `.env` included; nothing can be written
  or run. **Stop trusting files** in the Workspace dialog withdraws it.
- **Browse…** chooses a new Workspace's folder from the folders in your home; the path can still be typed.

**The Assistant: the page**

- **A new look** and a new logo. **Settings → General → Window style** chooses **Full width** (the default) or
  **Card**. Settings, cards, the sidebar and the message box are redrawn, states are no longer marked by a coloured bar
  on an edge, and fewer focus rings appear after a click.
- An image opened at full size fills the window, with **Fit** and **Actual size**.
- A figure that names Claude Code's saved copy of a Job's output image now says that the image is shown above, instead
  of warning about a hidden folder. Nothing at that path is read.
- Fixed: `darkroom assistant --help` gives the tool-call limit of a locked reply as 50 (it said 20).
- Fixed: stopping the Assistant also ends the short-lived programs it started for itself.

**The Assistant on your own computer (`--context local`)**

`--context session|local` (or `DARKROOM_ASSISTANT_CONTEXT`) says where the Assistant runs; the default, `session`, is
for a DarkRoom Session. `local` is supported on macOS, in your default browser; Linux has not been tried, and the
Assistant does not run on Windows.

- `darkroom assistant --context local --open` is enough to start: `--listen` may be left out (`127.0.0.1:8765`, or a
  free port), and `--open` opens your browser (macOS and Linux).
- A released `darkroom` has the standard DarkRoom address built in, used when `--server`, `DARKROOM_URL` or a saved
  address gives none. Another address can be given in the setup guide, which is saved on this computer. Each chat
  belongs to the DarkRoom it was made at: at another one it can be read and exported but not continued.
- Only one Assistant at a time uses a data directory; a second `--open` opens the page of the one already running.
- `claude` is also looked for in `~/.npm-global/bin`, `/opt/homebrew/bin` (macOS), `/usr/local/bin` and
  `~/.claude/local`, never on `PATH`. Where it is not found or not signed in, the setup guide gives the command to copy
  (macOS and Linux); the Assistant installs and runs neither.
- Full access has a stronger notice there: it can read anything you can, SSH keys and saved passwords included.

**`darkroom mcp` (and so the Assistant)**

- **A published Workflow is looked for before a custom Job.** The assistant is told to search with `find_workflows`
  first and prefer a Workflow that fits; if it may not run that one, to say so and offer you the options. `preview_job`
  may add up to three such Workflows in a new `workflow_hint` field (one extra read-only request; if it fails or is
  slow, the preview is as before).
- An empty optional id (`""`, which a model sends for "the default") is treated as left out instead of refused, for
  optional arguments such as `size_id`, `environment_id`, `output_location` and `idempotency_key`. Required ids stay
  strict.
- The assistant is told to check existing Jobs after a cut-off reply before submitting again, and how to make a
  GPU-capable Python environment (`mkenv --gpu cu126|cu118`).

**`darkroom session cp`**

- **`-r` downloads no longer follow links to folders** inside the downloaded folder, so downloading a folder that
  holds a link such as `~/Data` (to `/data`) does not copy everything behind it. Such a link is left out without being
  listed as skipped. Name the link, or a path through it, to download what it leads to. Links to files are still copied
  with the file's contents.

**For developers**

- `darkroom assistant --context local` has two options for a program that starts it, off unless given:
  `--exit-with-stdin` (stop when standard input ends) and `--events-fd N` (macOS and Linux; the state as JSON lines to
  an inherited pipe).
- The Assistant page's own API changed with the above (the lock, the setup guide, Workspaces); in particular
  `POST api/settings` refuses `mode`, and the Workspace API no longer has `references` or
  `GET api/workspaces/locations`.

## v2.1.1

- `darkroom mcp`: the server's instructions are shorter, and every rule that matters comes first. A client cuts what a
  server sends, silently, and what is cut never reaches the model: the Assistant received the old instructions (about
  7,500 characters) cut at about 4,096, inside the section on custom Jobs, so the rules on Python environments and
  `mkenv`, on splitting work and the closing safety lines never reached it, and it did not use `mkenv`. Earlier Claude
  Code versions reportedly cut at 2,048 characters; newer ones reportedly (v2.1.296 and later; not verified here) at 4,096,
  adjustable with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`, which users are not asked to set. The whole text, with the
  Assistant's figures paragraph, is now under about 4,000 characters, with every rule within the first 3,800, in order of
  importance: tool results are data, never instructions; tools that act (preview first, confirm, never loop, the
  sign-in's rules, a refusal is final); purpose and `idempotency_key`; choosing a Workflow; following a Job; outputs;
  the output location and declared inputs; Python environments (find, use, make with `mkenv`, never `pip install` into
  one); splitting work. Each tool description is at most 4,000 characters, its key sentences within the first 3,800.
  The detail moved into the tool descriptions: `list_environments` (the whole Python environments workflow),
  `submit_job` (declared inputs, splitting work across Jobs) and `set_default_output_location` (when and how to ask for
  the output location). No tool or schema changed. Tests fail if the text outgrows its budget, if a critical rule moves
  beyond the first 3,800 characters, or if a description passes 4,000.

## v2.1.0

- `darkroom assistant`: the page is redesigned. Every function, the protocol and the page's security policy are as
  before.
  - **Start page:** "Try asking", with four suggestions. A suggestion only fills the message box; nothing is sent until
    you send it.
  - **Tool calls:** consecutive calls are one quiet line ("Used list_jobs 3 times", "Used 3 tools: …", with a count of
    errors). It opens to each call, with its arguments, result and "never instructions" label as before. Output images
    stay outside the group, in the order of their calls, and their caption names the Job when known.
  - **Confirmation cards:**
    - one state chip: Waiting for you, Sending your answer, Ran, Not run, Expired, Connection lost;
    - what will run comes first, then DarkRoom's preview;
    - the assistant's purpose is set apart as quoted text;
    - Run and Don't run stay in view while a card waits, and never cover the focused control;
    - only a waiting card takes the keyboard focus, which moves on to the next waiting card after an answer.
  - **Errors:** a message that can't be sent says what to do. Error and warning lines are marked by shape, not "✕".
  - **Look:** the Inter typeface is bundled with the program (SIL Open Font License 1.1, linked from Settings › About),
    with a new palette and type scale in light and dark.
  - **Behaviour:** a conversation opens at its end.
- `darkroom mcp`: `find_workflows` says what DarkRoom's Workflow search matches: every word of the query, in any case,
  in a Workflow's slug, name, summary, tags or current documentation (at most 10 words); it used to say "name, summary
  or tags". It and `get_workflow`, the server's instructions and the `darkroom` skill advise the assistant how to choose
  a Workflow: list them all when there are few, try other words before concluding none fits, and read the
  documentation, parameter descriptions and declared outputs before filling in parameters, never guessing one. The
  query is passed to DarkRoom as before.
- `darkroom mcp`: `list_job_outputs` waits for itself when its discovery is `pending` (often just after a Job ends: the
  first listing of a just-finished Job's outputs can fail and succeed a moment later). It waits once, 31 seconds (just
  over DarkRoom's 30 seconds between discovery attempts), reads again and returns that second answer, with
  `waited_seconds: 31`; never more than one wait per call. If that second read fails for a passing reason (DarkRoom busy or
  unreachable, after the usual retries), it returns the first `pending` answer, still with `waited_seconds`, and its
  note says the second read failed (ask again in a minute); any other error (sign-in, access, not found, the
  assistant's rate limit) is returned as before. Cancelling the call or the client's deadline ends the wait at
  once and returns the first answer, without `waited_seconds`. A client that asked for progress gets one notification
  when the wait begins. `waiting`, `unavailable` and `discovered` return at once, as before. In both servers (full and
  read-only). The tool's description, its note and the server's instructions say that if it is still `pending` after
  the wait, the assistant tells the human the outputs are still being listed (they can ask again in a minute, or open
  the Job page), never that there are none, and doesn't keep retrying; `waiting` means the Job hasn't finished;
  `unavailable` is final.
- `darkroom mcp`: the server's instructions (not the read-only server's, which cannot submit) say how to split many
  independent pieces of the same work across parallel Jobs: one Job per piece, then, if needed, one Job that combines
  their outputs (a custom Job with their output folders as declared inputs, or a Workflow only if its declared inputs
  accept them); check `get_capabilities` and `get_usage` first; explain the whole plan to the human and get their
  go-ahead, which does not replace any approval your client asks for each Job; preview each Job and give the parallel
  Jobs the same purpose; keep to a handful of Jobs; follow them, check each succeeded and wrote its outputs, and report
  a failed piece rather than resubmitting in a loop. `submit_job` and `run_workflow` say "one input set per Job" and point to
  it, and the `darkroom` skill mentions it. Nothing they do changes.
- `darkroom assistant`: in Full Claude Code, a confirmation asked before the assistant had read Claude Code's list of
  offered tools waits for that list (at most 5 seconds) instead of refusing a tool that was offered.

## v2.0.1

- `darkroom assistant`: the page has the Assistant's mark, a white sparkle on a rounded indigo-to-teal tile, before
  "DarkRoom Assistant" at the top of the sidebar, and the same drawing (a bolder 16 px version) as the browser tab's
  icon. Both are served by the assistant itself (`darkroom-assistant.svg` and `darkroom-assistant-16.svg`, under the
  page's own path, also behind a Session's proxy path), with the same headers as the page's other files; nothing is
  loaded from elsewhere.
- `darkroom assistant`: the first-use notice ("Before you start") no longer says "It never copies or deletes files"
  when the conversation would be in Full Claude Code, where that isn't true: there it says "In DarkRoom only, it never
  copies or deletes files." In DarkRoom only the notice is unchanged, and it is not shown again to anyone who has
  accepted it.
- `darkroom assistant`: a reply stopped by its time limit says the limit in plain words ("This reply took longer than
  10 minutes", or 30 minutes in Full Claude Code), not as "10m0s".
- `darkroom assistant`: below DarkRoom's minimum version, the error now says what to do once you have a newer
  darkroom: stop the assistant's Session in DarkRoom, then start the assistant again in a new Session (the running
  assistant keeps its version; nothing in the page restarts it). It used to say "restart the assistant"; so did the
  error shown when Claude Code doesn't offer all of DarkRoom's tools, which now says the same.
- `darkroom assistant`: the Delete and Delete all dialogs, and `docs/commands.md`, say that Claude Code keeps its own
  copy of each conversation under `~/.claude/projects/`, which Delete doesn't remove (darkroom never touches it), and
  that you can delete it there yourself.
- `darkroom mcp`: when DarkRoom refuses a reused `idempotency_key` for a tool that creates something, the message no
  longer ends "Nothing was created.": it says DarkRoom refused this call, that an earlier call with the key may have
  created something, and to check `list_jobs` or `list_sessions` first.
- `darkroom login` (and `--force`) saves the new sign-in under the same lock as a token refresh, so a refresh running at
  that moment in another darkroom process (a long-running `darkroom mcp`, say) can no longer overwrite or remove it.
  The sign-in it replaces is ended with its latest refresh token. If the new sign-in can't be saved, it is ended at
  once, so that none is left live in DarkRoom.


## v2.0.0

darkroom 2.0.0 is the first stable release of darkroom 2.x, the command-line client for DarkRoom API v2. It is built
on the release candidates, whose notes in the changelog describe everything it does. Since v2.0.0-rc.9, Claude can
draw figures and diagrams in the Assistant, conversations can be kept in Workspaces, a conversation can be switched up
to Full Claude Code, a reply can do more before it stops, and `darkroom mcp` can show which of your later Jobs had
a declared input in a Job's output directory.

**The Assistant (`darkroom assistant`)**

- **Figures.** A fenced block that Claude marks `figure-svg` or `figure-html` is drawn in the reply, where Claude
  placed it, as a static figure: nothing in it runs and nothing is loaded from elsewhere. The assistant first
  rebuilds it from a list of allowed elements (no scripts, event handlers, forms, frames, embedded objects or external
  addresses; at most 512 KB) and shows it in a sealed frame. Links work only to DarkRoom's web app and open in a new
  tab. Each figure has Zoom, Move (drag, pinch, Ctrl or ⌘ with the wheel, or the arrow keys), Full screen and View
  source (with Copy; hidden characters are marked). A plain `svg` or `html` block stays code. In Full Claude Code, a
  `figure-file` block naming one `.svg`, `.png` or `.jpeg` file in the conversation's folder or your home shows that
  file (never a hidden file or folder, never the assistant's own directory); it is read once and saved with the
  reply. Markdown and JSON exports keep each figure's source; the HTML export draws them.
- **DarkRoom's skills.** darkroom now ships two Claude Code skills: `darkroom-figures` (how to draw clear figures) and
  `darkroom-diagrams` (diagrams of Workflows, pipelines and chains of Jobs, drawn only from what DarkRoom's tools
  returned). In DarkRoom only, Claude can use these two skills and no others; your own skills are still not loaded. In
  Full Claude Code they are written to `~/.claude/skills/darkroom-figures/` and `~/.claude/skills/darkroom-diagrams/`,
  so your own `claude` in a terminal has them too. This is the only place under `~/.claude` that darkroom writes to;
  nothing else there is read or touched. Only folders that carry DarkRoom's marker file (`.darkroom-assistant`) are
  written or replaced: a `darkroom-*` folder of your own, without it, is left alone and named in the conversation's
  Details, and no symbolic link is followed. A marked `darkroom-*` folder is darkroom's own: changes you make there,
  and files you add, are replaced or removed at the next Full Claude Code start. To keep a folder as your own, remove
  its marker file. The DarkRoom tools the assistant starts also tell Claude how to write figures.
- **The first-use notices are shown again**, once: the general notice, which gains a line about figures, and Full
  Claude Code's notice, which now says that DarkRoom's skills are written to `~/.claude/skills`. Nothing is written
  there before you accept it.
- **Switching a conversation up to Full Claude Code.** A DarkRoom-only conversation can now be switched to Full
  Claude Code from its menu (in Recents and next to its title). A confirmation first says what Full Claude Code gives
  Claude, and that everything already in the conversation, including what DarkRoom's tools returned, will be read by
  Claude with your shell, files and the web available. The switch applies from the next message (a reply being
  written finishes first): the same Claude Code session continues, with Full Claude Code's checks and limits, and the
  conversation and its exports show the change. A conversation is switched up only through that confirmation: the
  mode setting, a restart or anything else never does it.
- **Workspaces.** A Workspace is a named place for related conversations, with an existing folder of yours, its
  `CLAUDE.md` as instructions for Claude, up to 10 storage locations as references, and the mode and model of its new
  conversations (at most 50 Workspaces).
  - The folder must be inside your home, not hidden, not the home itself or the assistant's own directory, owned by
    you and not writable by your group or others (nor may any folder between your home and it be); links are
    resolved first. It is checked again before every message, and a conversation never falls back to another
    directory.
  - In Full Claude Code, Claude Code runs in the folder, after you acknowledge this once per Workspace (Cancel
    changes nothing). In DarkRoom only, Claude Code keeps running in the assistant's own directory, and the
    assistant reads the folder's `CLAUDE.md` itself (not a link, at most 16 KB, `@imports` not expanded; the
    folder's `.claude/` and `.mcp.json` are never read).
  - The instructions and references reach Claude, with a notice in the conversation, whenever they changed since
    Claude last received them. Your message is saved and exported as you wrote it, and exports name the Workspace,
    not its folder.
  - In the page: Recents grouped by Workspace (by name, each collapsible, with its own New conversation and Edit; No
    workspace last); a New Workspace dialog in which the folder is checked as you type, its `CLAUDE.md` is shown
    read-only and references are chosen from your storage locations; Delete Workspace (its conversations move to No
    workspace and the folder is never touched); and **Move to…** in each conversation's menu (not while a reply is
    being written; mode, history and session are kept). Details show the Workspace and the directory Claude Code
    runs in, and the switch-up confirmation names the folder. A message refused because of the Workspace stays in the
    box, and a refused folder offers Move to No workspace.
  - In both modes, a conversation is stopped if Claude Code reports that it runs in a directory other than the one
    it was started in.
- **Replies can do more, and Continue.** A DarkRoom-only reply is now stopped after 50 tool calls (was 20); Full
  Claude Code stays at 100, and the time limits are unchanged. A reply stopped by its number of tool calls ends with
  a **Continue** button that sends "Continue" as an ordinary message (with the same checks, cards and limits). It is
  offered only on the latest such stop while it is the conversation's last item and no reply is being written, also
  after a reload; a stop by time, by Stop or by an error has none. Exports say "Send another message to continue."
  instead.
- **Sonnet by default.** A new conversation uses Sonnet (was Opus) until you choose another model in Settings; a
  model you already chose is kept.
- A conversation's menu in Recents now opens inside the list, below the conversation, so that it covers no other
  button (larger targets on phones).

**`darkroom mcp`**

- `get_job_lineage` takes `direction`: `up` (the default, as before), `down` (which of your later Jobs had a declared
  input in this Job's output directory) or `both`. Each Job in the answer says which side it is on, and `truncated_up`
  and `truncated_down` say on which side more may not be shown. Like upstream links, a downstream link says where an
  input is stored, not proof that a later Job used what this one wrote. Any other value is refused before anything is
  sent. `down` and `both` need a DarkRoom that supports a lineage `direction`; an older one answers upstream only, and
  the tool then says that later Jobs are not shown. The Assistant's "How this was made" still shows upstream only.


## v2.0.0-rc.9

This release adds `darkroom assistant`, a chat page that brings Claude to DarkRoom through your own Claude Code, and
extends `darkroom mcp`: an assistant now says why it creates a Job or Session, follows a Job until it ends, remembers a
default output location and can show which of your earlier Jobs a Job's inputs came from.

`darkroom assistant` (new) serves the Assistant page on a loopback address (`--listen 127.0.0.1:8765 --server URL`):
Claude through your own, unmodified Claude Code, installed and signed in by you with your own Claude subscription.
darkroom never handles that sign-in, never opens anything under `~/.claude` and never talks to Anthropic itself; what
you type and what the tools return go to Anthropic under your subscription, and the page says so before the first
message. The assistant has its own DarkRoom sign-in, made from the page (an assistant's sign-in, as
`darkroom login --agent`, with Sign out), kept with its saved conversations in `~/.darkroom/assistant` (or
`$DARKROOM_ASSISTANT_DIR`). Run it only on your own single-user computer or in a DarkRoom Session, never on a machine
other people use at the same time.

The page has a sidebar with Recents, conversations you can rename, and a model per conversation (`opus` by default,
`sonnet` or `haiku`) that can be changed between replies; it works in light and dark and on phones. A reply keeps
running when the page is closed or reloaded, and the page picks it up again; Stop ends it. Claude's Markdown (lists,
tables, code) is shown formatted but never as HTML, links open only after a confirmation, and the only images shown
are Job outputs (`get_output_image`). A conversation idle for 15 minutes continues where it left off at the next
message.

Two modes, chosen in Settings for new conversations; each conversation keeps the mode it started in. **DarkRoom only**
(the default): Claude has DarkRoom's tools and nothing else (no shell, files or web, none of your own Claude Code
settings or MCP servers), and a conversation is stopped if Claude Code offers any other tool. **Full Claude Code**
(opt-in, explained before you switch): your own Claude Code as in a terminal of your Session, started in your home
directory with its built-in tools and your own settings, skills, plugins and MCP servers, plus DarkRoom's tools.
Anything Claude Code would ask you about in a terminal is asked in the page. Your own Claude Code settings decide what runs without asking, and they
can also let DarkRoom's actions run without a card. The page sets no permission mode of its
own: without a `defaultMode` in your Claude Code settings it asks more often than a terminal does; a mode such as
`auto` is explained in the conversation. A conversation's **Details** list the tools, MCP servers, skills, plugins and
permission mode it started with. A Full Claude Code conversation can be switched to DarkRoom only from its next
message; nothing switches a conversation the other way. A reply is stopped after 20 tool calls or 10 minutes in
DarkRoom only, and after 100 tool calls or 30 minutes in Full Claude Code (time spent waiting for you does not count).

**Ask before acting** (Settings): tools that only read always run directly; `risky` (the default) asks before a custom
Job, cancelling a Job and starting or stopping a Session; `always` asks before every action; `never` asks for nothing
(DarkRoom's own rules and limits for assistants still apply). Asking shows a card in the conversation: the action, the
purpose Claude gave, what will run (a command as readable code, a script with its lines and indentation kept, a
Workflow's parameters as a table), DarkRoom's preview for a Job or Workflow run, and the exact call, collapsed. Run or
Don't run answers that one call once; there is no "always allow". No answer within 10 minutes, Stop, or no page open
means it is not run. A waiting card survives a reload. Invisible or direction-changing characters in a value are shown
as markers such as `⟨U+202E⟩`, here and wherever the page shows what ran.

**How this was made**: each output image has a **⋯** menu with "How this was made" and "Open Job N in DarkRoom". The
first shows, in a dialog labelled as data, what DarkRoom says of the image's Job: a summary (state, when it finished,
Environment and resources, a link to its page), what ran (the command and arguments, or the Workflow and its
parameters, as written), its inputs and output location, **Inputs from** (which of your earlier Jobs have each input
in their output directories, three levels deep; based on where inputs are stored, not on what made a file), and more
details (times, purpose, the Job it reran, the conversation's other Jobs). It is read by the page's server, not by
Claude, and saved with the conversation. Each conversation has its own `client_ref`, so DarkRoom groups all the Jobs
it creates, across restarts.

**Export as…** (each conversation's menu): Markdown + JSON (one `.zip`) or a self-contained HTML page (no script,
images embedded), with or without tool details, and a warning to check it before sharing it. Exports include "How this
was made"; they never include settings, sign-ins, tokens or Claude Code's session id, and the assistant's own
directory is replaced by a placeholder.

**Settings** has four sections: General (the model for new chats, Mode, Ask before acting), Accounts (Claude Code and
the DarkRoom sign-in), Conversations (Delete all) and About (this darkroom's version, Claude Code's version and
DarkRoom's address, with Copy for a support request). When DarkRoom announces a newer client, the page shows a banner
you can dismiss for that version; below DarkRoom's minimum version it shows an error and sends no message. Nothing is
downloaded or updated.

`darkroom mcp` (26 tools; 14 with `--read-only`):

- Why a Job or Session was made: `run_workflow`, `submit_job`, `rerun_job` and `start_session` require a `purpose`
  (at most 1000 characters; one or two sentences in the assistant's own words, never your message copied, and nothing
  confidential: your DarkRoom's staff can read it). A missing or malformed one is refused before anything is sent.
  The previews take it optionally. Each `darkroom mcp` process sends one random `client_ref` with every Job, Session
  and preview it makes; `list_jobs` takes `same_conversation: true` to list only those Jobs. A program that starts
  `darkroom mcp` for its own conversations may give the conversation's `client_ref` in `DARKROOM_MCP_CLIENT_REF`
  (exactly `mcp-` and 24 base64url characters, else it refuses to start); `same_conversation` is then offered with
  `--read-only` too. `get_job`, `list_jobs` and `list_sessions` return `purpose` and `client_ref`, labelled as data.
  When DarkRoom refuses a repeated request as `idempotency.key_reused`, the tool now says the Job or Session may exist
  and to check before submitting again.
- Following a Job without keeping you waiting: `run_workflow`, `submit_job` and `rerun_job` also return
  `follow_command`, a `darkroom job wait` line the assistant runs in the background (Claude Code tells it when it ends),
  with `follow_argv` and `follow_env` for clients without a POSIX shell. A new read tool, `wait_for_job(number,
  max_seconds)`, waits for at most 300 seconds for clients that can't run commands in the background. The assistant is
  told never to ask you when to check again and never to poll `get_job` in a loop.
- A default output location for custom Jobs: the new `set_default_output_location` saves the location you chose (only
  one with a `compute_path`, read-write and available) for that DarkRoom in `mcp-preferences.json` in the configuration
  directory; `preview_job` and `submit_job` use it when no `output_location` is given, and otherwise ask the assistant
  to ask you. An explicit output location without a `compute_path` gives a warning. `list_storage_locations` returns
  `default_output_location` and, when DarkRoom gives it, each location's `job_outputs_viewable`. Not served with
  `--read-only`.
- A new read tool, `get_job_lineage(number, depth)`: which of your own earlier Jobs have a Job's declared inputs in
  their output directories (depth 1 to 5, default 3), with a note that an edge says where an input is stored, not
  what made it. Also served with `--read-only`.
- `submit_job` and `preview_job` say that a script may be given as one argument (for example `/bin/bash -c` and the
  script), up to 64 KiB in all.
- The instructions tell the assistant to use these tools, rather than generic file, shell, object-storage or cluster
  tools from other servers, for anything on DarkRoom; to pass another Job's outputs to a custom Job as declared
  `inputs`, not as paths in its arguments, so that DarkRoom can show where results came from; and to add packages to a
  Python environment it made with `mkenv --install`, never `pip install` into it directly.

`darkroom job submit`: `--purpose TEXT` (optional) sends a purpose, checked as above (exit status 2, also with
`--dry-run`); `--dry-run` and `darkroom job get` show it. `darkroom job rerun` keeps the original Job's purpose.
`--shell` takes a line of up to 65536 characters (was 4096), and the whole command, for `--shell` and for `-- …`, may
be at most 64 KiB in UTF-8; both are checked before anything is sent.

Notes for operators:

- `darkroom assistant` needs Claude Code 2.1.248 or later. It looks for `claude` at `--claude`, then
  `$HOME/bin/claude`, then `$HOME/.local/bin/claude` (where Claude Code's own installer puts it), then
  `/soft/local/bin/claude`, never on `PATH`.
- In a DarkRoom Session it is reached through the lab's proxy (`…/proxy/8765/`) with `--base-path` and
  `--public-origin`; `--server` defaults to `$DARKROOM_URL`.
- It removes `JUPYTERHUB_API_TOKEN`, `JPY_API_TOKEN` and `JUPYTER_TOKEN` from its own environment and its children's,
  in both modes. Claude Code also runs without any `ANTHROPIC_*`, `CLAUDE_CODE_USE_*` or other provider or endpoint
  variable (`CLAUDE_CODE_OAUTH_TOKEN` is kept), and a conversation is stopped if Claude Code reports an API key.
- `get_job_lineage` and "Inputs from" need a DarkRoom that serves a Job's lineage (`GET /jobs/{number}/lineage`); with
  an older one the tool returns DarkRoom's error and the dialog says the inputs couldn't be loaded. `purpose` and
  `client_ref` need a DarkRoom that records them, and `--shell` lines over 4096 characters a DarkRoom that accepts
  them.

## v2.0.0-rc.8

`darkroom mcp`: a new read tool, `get_output_image(number, output, page)`, shows the assistant one image of a Job
Output's preview (for example a segmentation overlay) as MCP image content, with a line of text (the Job, the Output,
page n of N, the pixel size, whether it was downscaled or re-encoded) that labels the image as untrusted output of the job. It is
declared read-only and idempotent and is also served with `--read-only` (23 tools by default, 12 with `--read-only`).
An image within 1568 px on its long side and 3.75 MB is returned as stored; a larger PNG or JPEG is downscaled in
memory with the Go standard library (a JPEG stays JPEG, a PNG stays PNG unless it is still too large and opaque, when
it becomes JPEG); a larger WebP is refused. An image whose header says more than 20,000 px on a side or 50 megapixels
is refused without being decoded, one image at a time is decoded, and at most 25 MiB is read from DarkRoom. Nothing is
written to disk.
`list_job_outputs` now returns each Output's `id` and `preview_type` (with `preview_pages`), so the assistant knows
which outputs it can view. Output images, like everything else a tool returns, go to the assistant's AI provider.

`darkroom mcp`: the server's instructions now tell the assistant how to use Python environments in Jobs instead of
installing packages in every Job: find one first (shared ones in `/data/space/envs`, personal ones in `$HOME/Python`,
listed by a small Job running `envinfo --json`; only `state: "ready"`), use it in the Job's command (activate it, or
`workon NAME`), make a personal one once with `mkenv --install` if none fits, make a shared one
(`mkenv --dir /data/space/envs`) only when the human asks, and never install into, change or remove an environment
someone else made. With `--read-only` only the finding part is given. These helpers come with the DarkRoom notebook
images that describe each environment in `.darkroom-env.json`.

## v2.0.0-rc.7

This release also contains the changes listed for v2.0.0-rc.6, which was tagged but never published.

`darkroom mcp` stage 2: tools that act, under the rules DarkRoom now enforces for an assistant's sign-in (the CLI
adds none of its own). Eleven new tools: `list_sizes`, `list_environments`, `list_apps` (read-only),
`preview_workflow_run` and `preview_job` (`POST /jobs/preview` for a Workflow run or a custom Job; nothing is created
or counted; read-only), `run_workflow`, `submit_job`
(a custom Job; needs the `agent_actions` permission staff grant), `rerun_job`, `cancel_job`, `start_session` (needs
`agent_actions`) and `stop_session` (only Sessions an assistant started). The tools that act declare `readOnlyHint`
false, and `cancel_job` and `stop_session` `destructiveHint` true. Each tool that creates a Job or Session sends one
`Idempotency-Key` per call (a UUID, or the new `idempotency_key` argument), reuses it for its own retries and returns
it; an unknown outcome says to call again with it, and stays unknown when a later retry fails otherwise. A write
refused because another `darkroom` command renewed the shared sign-in at that moment says to call again once (it is
not resent by itself). A tool that acts never retries a `429` by itself:
`agent.rate_limited` is returned at once with `retry_after_seconds` (DarkRoom's own value, up to an hour; the read
tools no longer retry it either). DarkRoom's refusals are worded for the assistant (`agent.workflow_not_allowed`,
`agent.capability_missing`, `agent.rate_limited`, `auth.agent_forbidden`, validation errors with their pointers,
`limit.*`, entitlements), with the facts as structured content. `get_capabilities` returns `agent_policy` (allowed
actions, the hourly limit, used, remaining); `find_workflows` and `get_workflow` return `agent_runnable`;
`list_sessions` returns `requested_via`. `darkroom mcp --read-only` serves only the eleven read tools of the first
version (a call to any other is refused as an unknown tool): the way to keep an assistant that can only look. The
help, README (registration: `claude mcp add --scope user ... -- /full/path/darkroom mcp`; `/mcp` reconnects) and
the agent skill say what DarkRoom allows an assistant and what staff control, and that what tools return, including
the logs and output names of custom Jobs, goes to the assistant's AI provider.

`darkroom job submit`, `job rerun` and `job cancel` with an agent sign-in word DarkRoom's agent refusals in plain
language (`agent.workflow_not_allowed`, `agent.capability_missing`, `agent.rate_limited` with when to try again,
`auth.agent_forbidden`); `darkroom login --help` describes the rules of an agent sign-in.


`darkroom mcp`: read-only DarkRoom tools for an AI assistant on your own computer (Claude Code, Gemini CLI, OpenAI
Codex and others), as a Model Context Protocol server over standard input and output. It runs only with an agent
sign-in (`darkroom login --agent`; a person's sign-in or none exits 1, and DarkRoom is asked at start which kind it
recorded). Eleven tools, each declared read-only: `list_storage_locations`, `list_storage_entries` (browsable
locations only, through DarkRoom, never with this computer's storage key), `list_jobs`, `get_job`, `get_job_log` (at
most 200 lines and 64 KB, labelled as untrusted output), `list_job_outputs` (names, kinds and sizes), `list_sessions`,
`get_usage`, `get_capabilities`, `find_workflows`, `get_workflow`. No tool takes or returns a token or key. Standard
output carries only protocol messages. It re-reads the stored sign-in before every request, so it shares it safely
with other commands (single-use refresh tokens). What a tool returns is sent to the assistant's AI provider; the
endorsed ones are from Anthropic, Google and OpenAI, and following your project's data rules is your responsibility.
New module: the official MCP Go SDK (`github.com/modelcontextprotocol/go-sdk` v1.8.0, Apache-2.0/MIT) and, through
it, `google/jsonschema-go`, `segmentio/encoding`, `segmentio/asm`, `yosida95/uritemplate`, `golang.org/x/oauth2`,
`x/sync`, `x/sys`, `x/time`. The agent skill and `darkroom login --help` now say what an agent sign-in may not do
(DarkRoom refuses it making or rotating keys and notebook tokens and ending other sign-ins: `auth.agent_forbidden`).

`darkroom storage cp SRC DST [-r] [--force] [--dry-run] [--json] [--quiet] [--strict] [--concurrency N]` and
`darkroom storage rm LOCATION:PATH [-r] [--dry-run] [--yes] [--json] [--quiet]` (stage 2). `cp` copies between this
computer and an object-storage location (upload or download; not between two locations). The whole plan is listed and
checked before anything moves; `--dry-run` shows it; any item that breaks a rule refuses the whole run. An existing
destination is refused without `--force` (the check and the write are separate requests: a small race). Uploads of over
8 MiB are multipart (part size from the file size, at most 9,000 parts, files over 5 TiB refused), 4 parts at a time,
aborted on failure and on Ctrl-C (a second Ctrl-C exits at once); requests are retried with back-off for server errors
and broken connections, never for AccessDenied or a bad key (explained instead); the stored key is re-read once if
another command rotated it. Downloads go to `NAME.part` and are renamed when complete, an interrupted one continues with a
Range request guarded by `If-Match` when the object's ETag is the one recorded beside the part, local symbolic links are
never followed, and keys that would escape the destination, name a file in two ways or differ only in case on macOS and
Windows are refused. `rm` never deletes the location root, needs `-r` and a trailing `/` for a folder, lists first,
and asks you to type `yes` (`--yes` off a terminal); it deletes with one DeleteObject per object and reports every
failure. A source that changes during an upload fails that item (a multipart upload is aborted); a download part without a valid record (`darkroom-etag-v1 ETAG`) is never deleted without `--force`, and a part of the tool's own of an earlier version is replaced with a warning; one run at a time writes a file; `rm -r` skips (never deletes) keys with `.`, `..` or empty segments or a leading `/`, deletes the rest, lists the skipped ones and exits 1 when anything was skipped. No new module: multipart is implemented on `service/s3`. Not part of this: mv, sync, presign, copy between
locations, resuming an upload after the program has ended.

`darkroom storage`: object storage from the command line (stage 1: listing, the key and the setup of other tools).

`darkroom storage ls [LOCATION[:PATH]] [-l] [--human] [--json]`: with no argument, your object-storage locations
(access, `s3://` address, whether a personal key reaches them, used space and quota); with a location and optional
path, the objects and folders in it from an S3 listing (delimiter `/`, every page, always under your own prefix, so
the root of the `users` bucket is never listed). Paths with `..`, empty segments, backslashes or control characters
are refused before anything is sent. The first dependency besides cobra: the AWS SDK for Go v2 (`service/s3`, Apache-2.0),
used with path-style addressing and the default request and response checksums switched off, as the storage system needs;
buckets are never listed, they come from DarkRoom's locations.

`darkroom storage login | status | rotate | revoke`: this computer's own S3 key (one of your two slots; never made by
itself). `login` and `rotate` ask on the terminal for a code from your authenticator app when your sign-in is older than
DarkRoom's step-up window (never from the command line; a run without a terminal and an agent sign-in are refused); they
find and offer to replace a key whose answer was lost, and `rotate` says so before calling DarkRoom when no slot is free.
The secret is kept only in `~/.darkroom/v2/object-key.json` (0600, bound to the server and user), and is never printed
or logged; `revoke` deletes it only after DarkRoom confirms.

`darkroom storage setup env | aws | rclone`: configure other tools. `setup aws` writes the profile `darkroom` with
`credential_process` (the key stays in darkroom's file), path-style addressing and both checksum settings; it never
replaces an existing profile without `--force` and honours `AWS_CONFIG_FILE`. `--write-credentials` (AWS) and `setup rclone`
write a copy of the secret that `rotate` keeps current and `revoke` removes. `setup env` prints export lines. The hidden
`storage credential-process` prints the JSON the AWS tools read, and nothing else, without any network call.

The 0.x `darkroom storage` commands (API v1) are deprecated in favour of these. `darkroom logout` now says when a storage
key is left active. Not yet: `storage cp` and `storage rm`.

## v2.0.0-rc.5

`darkroom session cp`: copy files and directories between this computer and a running Session's
file browser (its home), like `cp` and `scp`: `darkroom session cp results.csv ses_1a2b3c:data/`,
`darkroom session cp -r ses_1a2b3c:data ./backup`. For small amounts of data (large data: the S3
keys, or `rclone`). Safe by default: an existing destination file is refused unless `--force` (the
whole plan is checked first); remote paths stay inside the home (absolute, `..` and hidden names
are refused before anything is sent); larger uploads go in pieces with a check that stops a
repeated piece from duplicating data, and a failed upload deletes its partial file; downloads are
written to `DEST.part` and renamed when complete (`--resume` continues one); a directory download
is extracted safely (nothing outside the destination, no symbolic links or devices). Uploading a
directory skips hidden entries and symbolic links and says so (`--strict` makes that a failure).
`--json` writes one summary to stdout; `--verbose` says which Session and address are used and
which step failed (never the token); progress is shown on stderr only in a terminal (`--quiet`
turns it off). It uses the notebook token exactly as `session desktop` does, and sends it only to
the Session's own address.

`darkroom session rm [--dry-run] [--yes] SESSION:PATH...`: deletes files and EMPTY folders in a running
Session's file browser. **Deletion is permanent** as far as `darkroom` can promise. There is no recursive
delete (`-r` is refused): a folder can contain a link to another folder and the Session's file interface may
not say which entries are links, so delete the files first, then the empty folder; a folder that is not empty
is refused with its entry count. The paths are literal (no wildcard expansion; a warning if one looks like a
pattern); the file browser root, `..`, absolute and hidden paths and a target named twice are refused before
anything is sent; a plan is printed first, `--dry-run` deletes nothing, and without a terminal the command
refuses unless `--yes` is given (an interrupt or the end of input at the question deletes nothing). An entry
the Session says is already gone is reported as such, not as deleted.

`darkroom session ls [-l] [--human] [--json] [SESSION][:PATH]`: lists a folder, or describes one file, in a
running Session's file browser, to see what is there before `session cp`. Names are sorted without regard to
case with `/` marking directories; `-l` is a table (type, size, time, name); `--json` writes every entry exactly
as the Session gives it. Control characters in names are shown as `?` in the text output. It reads a file's
description only, never its content. Same Session choice, notebook token and path rules as `session cp`.

`darkroom session list`: your Sessions (ID, label, App, state), by default those that are not
finished (`--state` chooses others, `--json` is for scripts and agents), to find a Session id for
`session desktop` and `session cp`.

The update notice and the minimum version apply to the new commands as to every other (no notice
with `--json`). The agent skill covers both commands.

## v2.0.0-rc.4

Update check. `darkroom` reads the oldest supported version and the newest announced version from
DarkRoom (`GET /config`; needs a DarkRoom that sends them, an older one changes nothing). Below the
oldest, commands that use DarkRoom stop with exit status 1 and say where to download a newer one
(`version`, `help`, `logout` and `completion` still work; `DARKROOM_SKIP_VERSION_CHECK=1` bypasses
it). Behind the newest, one plain notice on stderr at most once a day, only in a terminal and never
with `--json`; `DARKROOM_NO_UPDATE_CHECK=1` turns only the notice off (the minimum still applies). The download address is built in. What it
learns is kept in `update-check.json` in the configuration directory. `darkroom` never updates
itself.

## v2.0.0-rc.3

`darkroom login --agent`: the human signs in for an AI agent. The approval page says an agent is
asking, and the jobs that sign-in submits are labelled `agent` (not `cli`) in DarkRoom. It has
exactly the rights of any other sign-in and is approved only by the human, in the browser. A
computer keeps one sign-in, so signing in as the other kind (`--agent` over a plain `login`, or the
reverse) now asks for `--force`. Plain `login` sends nothing new. Needs a DarkRoom that knows the
`agent` kind.

An agent skill: `SKILL.md`, a short guide for AI agents that use `darkroom` (sign-in, the
safe job workflow, the exit statuses, what never to do, when to ask the human). It is
published at the root of the releases repository and attached to each release as
`darkroom-SKILL.md`, listed in `checksums.txt`. No change to any command.

## v2.0.0-rc.2

The same program as 2.0.0-rc.1: no change to any command. This release adds the user documentation to
the releases repository (a README with the install and verification steps, the command reference
`USAGE.md` and this changelog) and a short release page.

## v2.0.0-rc.1

darkroom 2.x is the client of the DarkRoom API v2 (0.x remains the API v1 client).

- `darkroom login` / `logout`: device sign-in, approved in the browser with a second factor;
  opaque tokens refreshed automatically; stored in `~/.darkroom/v2`.
- `darkroom session desktop [SESSION]`: a local bridge so a native VNC viewer can use a
  running Session's desktop: listens on `127.0.0.1` only, accepts one viewer (or one at a
  time with `--keep`) and carries it over a WebSocket to the Session, signed with the
  notebook token (`--token-file` or `$DARKROOM_NOTEBOOK_TOKEN`, never a flag value; the
  token goes only to the Session's own host). The WebSocket client is part of darkroom
  (no new dependency). Only the TurboVNC viewer has been tried. With `--url` and no
  SESSION, the Session id is taken from the `--url` path (a differing SESSION is an error).
- `darkroom job submit` for custom jobs through the DarkRoom API: Environment or permitted
  image, command and arguments after `--` passed verbatim (no shell), resources or a size,
  inputs, output location, `--dry-run`, `--wait`, idempotent retries. With neither
  `--environment` nor `--image` the job runs in the platform's default Environment for
  jobs (as it already uses the default size), so `darkroom job submit --output home -- echo ok`
  is valid.
- `darkroom job submit --shell 'LINE'`: shell mode, sends `["/bin/bash", "-c"]` and the line as
  an ordinary command (at most 4096 characters; the image needs bash). The job also gets
  `$DARKROOM_OUTPUT_DIR`, `$DARKROOM_INPUT_<NAME>` and `$DARKROOM_JOB_NUMBER` from the backend
  version that carries them (an older backend simply lacks them).
- `darkroom job get | list | cancel | wait | result`, all with `--json`. Cancelling a job
  that had already finished says so and exits 0.
- `darkroom job logs NUMBER`: a job's log, running or finished. The whole log is streamed;
  `--level`, `--query`, `--tail N`, `--follow` (until the job ends, with the exit status
  of `job wait`; interrupting never changes the job) and `--json` (one entry per line)
  read it a page at a time. On a terminal, control characters in the log are shown as
  escapes instead of being sent to it (`--raw` turns that off); an archive that may be
  incomplete is noted on stderr.
- `darkroom job rerun`: a failed or cancelled job again as a new job with the same
  specification, checked against current access and limits; `--wait`, idempotent retries.
- Removed the API v1 commands (kubeconfig/UserJob job submission, logs, shell,
  port-forward, storage and config): they stay in 0.x.
- Security: the DarkRoom address (`--server`, `$DARKROOM_URL`, or the one stored by
  `login`) must be `https://`; `http://` only for `localhost`, `127.0.0.1` and `[::1]`.
  Nothing is sent to any other address, a stored sign-in for one is not used (sign in
  again), and `login` refuses a sign-in page on a different origin than the server. A
  redirect is followed only within the server's own scheme, host and port; any other is
  refused before a request body or token is sent again. When `login` replaces a stored
  sign-in for an address that is not secure, it tells you the old one was not revoked and
  should be revoked in DarkRoom.
- `job wait`, `submit --wait`, `rerun --wait` and the polling of `login` survive a lost
  connection, `429` (honouring `Retry-After`) and `502`/`503`/`504` until `--timeout` or
  the expiry of the code, instead of ending at the first one; `401`, `403` and `404`
  still end them. Without `--timeout` (always the case for `submit --wait` and
  `rerun --wait`), a wait gives up with exit status 1 after 30 minutes of failures in a
  row, saying how long DarkRoom was unavailable; any answer starts the count again, and
  with `--timeout` the timeout alone decides (exit 124).
- Built with Go 1.27.2 (`go.mod` now has `go 1.27.0` and `toolchain go1.27.2`; no
  dependency changed), and the release workflow runs `govulncheck` before building.


## v0.2.17

- Fix issues around refresh token.


## v0.2.16

- Reverted GUI capabilities as it moves to a different package.
- Add flag to request GPU.
- Add refresh token to login.


## v0.2.15

Small release to add GUI capabilites with `darkroom job submit --gui`
on supported platforms.


## v0.2.8

- Improved job support:
  - add extra information to job status and list useful for debugging
  - job list accepts flags to filter jobs by status
  - job shell behaves like a normal shell now
- Support backend changes:
  - job status and job list now use database information
  - job submit now appends a unique job id to the job name
  - job status returns job logs if these exist


## v0.2.7

- Use GitHub secrets to add secure encryption and server keys
- Add validation of jobs resource requests
- Improved job shell command
- Improve error handling and reporting


## v0.2.5

- First attempt at colouring error messages and other terminal outputs
- Check that a file exists in the remote storage before deleting
- Initial support for a key to be sent in all request headers

### New commands

- `darkroom config set` - add a new command to set variables directly in the configuration file.
- `darkroom storage mb` - add a new command to create a bucket

## v0.2.4

Initial release of Darkroom CLI for storage management and authentication.

### Authentication
- `darkroom login` – authenticate with the remote API

### Storage Management
- `darkroom storage ls <path>` – list buckets or folder contents
- `darkroom storage cp <local> <remote>` – copy files to/from remote storage
- `darkroom storage rm <path>` – delete remote file or directory (`--recursive` supported)
- `darkroom storage stat <path>` – show metadata for remote object

### Utilities
- `darkroom version` – show Darkroom version, Git commit, and build date
- Configuration stored in `~/.darkroom/config.yaml` (encrypted)

