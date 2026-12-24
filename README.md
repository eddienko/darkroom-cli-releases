# darkroom

`darkroom` is the command-line client of DarkRoom. It signs you in to a DarkRoom
deployment, submits and follows jobs, lists your Sessions, copies small files to and from a
running Session, and lets a native VNC viewer use its desktop. It is one program with no installer and nothing else to install.
`darkroom` 2.x speaks DarkRoom API v2.

This repository only carries the programs (see [Releases](../../releases)) and these
documents: [USAGE.md](USAGE.md) is the command reference, [CHANGELOG.md](CHANGELOG.md)
the history of changes.

The DarkRoom Assistant, a chat for your Jobs and Sessions (`darkroom assistant`, or the macOS and Windows apps below),
looks like this (the screenshots show invented example data). It answers with Pi, the pi coding agent: the apps contain it;
for `darkroom assistant` you install it yourself (1.10.0 or later).

<p>
  <img src="images/assistant-confirmation.png" width="100%" alt="DarkRoom Assistant: after explaining why a Job failed, it asks to submit it again; the card Submit a custom Job shows the command, DarkRoom's preview, the purpose and the buttons Allow and Don't run. Workspaces and recent conversations are listed in the sidebar." />
</p>
<p>
  <img src="images/assistant-figure.png" width="49%" align="top" alt="DarkRoom Assistant showing, inside a reply, a bar chart of the run times of six Jobs, with the failed one in orange." />
  <img src="images/assistant-settings.png" width="49%" align="top" alt="DarkRoom Assistant settings, General: the model for new chats, Ask before acting for new chats set to Auto, the appearance and the window style." />
</p>

## Install

The files are on the Releases page: `darkroom-linux-amd64` (Linux, 64-bit),
`darkroom-linux-arm64` (Linux, 64-bit ARM), `darkroom-darwin-arm64` (macOS, Apple silicon),
`darkroom-darwin-amd64` (macOS, Intel), `darkroom-windows-amd64.exe` (Windows, 64-bit) and
`darkroom-windows-arm64.exe` (Windows, 64-bit ARM), with `checksums.txt` listing their SHA-256
digests. The two ARM files for Linux and Windows are built the same way as the others but have
not yet been run on real ARM computers. Download your file and `checksums.txt`
from the same release into one folder, either in the browser or in a terminal (a plain
download; never pipe anything to a shell). In a terminal use the explicit version: the
`latest` link skips prereleases, so name the version.

macOS, Apple silicon (for Intel use `darkroom-darwin-amd64`):

```bash
VERSION=<the version shown on the Releases page, for example 2.0.0>   # replace this whole value
curl -fLO https://github.com/eddienko/darkroom-cli-releases/releases/download/v${VERSION}/darkroom-darwin-arm64
curl -fLO https://github.com/eddienko/darkroom-cli-releases/releases/download/v${VERSION}/checksums.txt
grep ' darkroom-darwin-arm64$' checksums.txt | shasum -a 256 -c -     # must say OK
chmod +x darkroom-darwin-arm64
mkdir -p ~/.local/bin && mv darkroom-darwin-arm64 ~/.local/bin/darkroom
```

Linux: the same with `darkroom-linux-amd64` (or `darkroom-linux-arm64` on ARM) and `sha256sum -c -` instead of
`shasum -a 256 -c -`. Make sure `~/.local/bin` is on your `PATH`.

Windows (PowerShell): download both files, print the digest and compare it with the line
for your file; the two must be identical (if not, delete the file and do not run it):

```powershell
$v = "<the version shown on the Releases page>"; $u = "https://github.com/eddienko/darkroom-cli-releases/releases/download/v$v"
Invoke-WebRequest "$u/darkroom-windows-amd64.exe" -OutFile darkroom-windows-amd64.exe
Invoke-WebRequest "$u/checksums.txt" -OutFile checksums.txt
(Get-FileHash .\darkroom-windows-amd64.exe -Algorithm SHA256).Hash.ToLower()
Select-String darkroom-windows-amd64.exe checksums.txt
```

(On Windows ARM use `darkroom-windows-arm64.exe` in the same way.)

Then put the file in a folder of your own, rename it `darkroom.exe`, add the folder to your
`PATH` and open a new terminal. Check the install with `darkroom version`: it prints
`darkroom X.Y.Z (DarkRoom API v2)`, the git commit and the build date.

A checksum shows the file was not damaged or changed on its way to you; it is not a
signature and does not prove who published it. These download commands were written from
standard tool behaviour and not run by us against the published release; only the
`grep ... | shasum` line was checked, locally, against the `checksums.txt` the release
script produces.

**The programs are not signed or notarised by Apple** (nor signed for Windows); this is
not done for these releases.

macOS (observed): a binary downloaded with the browser and then run is blocked by a window
saying it cannot be opened because Apple cannot verify it is free of malware, offering to
move it to the Bin (the wording may differ between macOS versions). Two ways round it,
standard macOS behaviour that we have not tried. Do either only for a file whose checksum
you verified:

1. In Terminal, before the first run, remove the browser's quarantine mark (this does
   nothing else): `xattr -d com.apple.quarantine ./darkroom-darwin-arm64` (use the name of
   your file).
2. After the first blocked attempt, open System Settings > Privacy & Security and choose
   "Open Anyway".

A file downloaded with `curl` or `gh` is not marked by the browser (not tried by us), so
the quarantine step does not apply to it.

Windows (SmartScreen), documented behaviour, not tried: it may show "Windows protected your
PC"; "More info", "Run anyway", or `Unblock-File .\darkroom.exe` in PowerShell. Antivirus
products may also flag unsigned programs.

## The macOS app

A release that carries `DarkRoom-Assistant-VERSION-arm64.dmg` also has the DarkRoom Assistant as a
macOS app (Apple silicon only, macOS 13.3 or later; no Intel file). It is listed in `checksums.txt`
like the programs: check it with `grep ' DarkRoom-Assistant-VERSION-arm64.dmg$' checksums.txt | shasum -a 256 -c -`
(use the real version). It is **ad-hoc signed only, not signed with an Apple identity or notarised**, so macOS blocks it
until you remove the download mark, for a file whose checksum you verified. Open the image, drag
**DarkRoom Assistant** onto **Applications** and run in Terminal
`xattr -dr com.apple.quarantine "/Applications/DarkRoom Assistant.app"`, or after the first blocked
attempt choose "Open Anyway" in System Settings > Privacy & Security. The image's own README says more.
The app **contains Pi**, the pi coding agent (a fixed release, MIT licensed; about 50 MB of the download), so nothing else is installed. You sign in to your model provider yourself: **Settings**, **Accounts** in the Assistant shows how.

## The Windows app

A release that carries `DarkRoom-Assistant-Setup-VERSION-x64.exe` (Intel/AMD) and `...-arm64.exe` (Windows on ARM)
also has the DarkRoom Assistant as a Windows 11 app. Check your download against `checksums.txt` as above (the
`Get-FileHash` lines, with the installer's name), then run it. It installs for your user only, without an
administrator, adds a Start menu entry and nothing to `PATH`. It **contains Pi**, the pi coding agent (a fixed release, MIT licensed, in the `pi`
folder beside the program; about 40 to 50 MB of each installer), so nothing else is installed. You sign in to your model provider yourself: **Settings**, **Accounts** in the Assistant shows how.
The installers are **not signed**: Windows may show "Windows protected your PC" (choose **More info**, then
**Run anyway**), and Smart App Control or a managed computer may block them (general Windows behaviour, not tried by us).
There is no automatic update: quit the app (also from the icon near the clock) and run the newer installer.
Uninstall it in Settings > Apps; your DarkRoom sign-in and conversations (`%USERPROFILE%\.darkroom`) and Pi's sign-ins (`%USERPROFILE%\.pi`) are kept.
In scripts: with the app running, a silent (`/S`) install changes nothing and ends with exit code 2; a silent
uninstall also removes nothing but still reports success (an NSIS limitation), so check that the app is gone.

## Quick start

```bash
darkroom login --server https://YOUR-DARKROOM-ADDRESS    # prints a code and an address; approve in the browser
darkroom job submit --output home --dry-run -- echo ok   # check and resolve, send nothing
darkroom job submit --output home -- echo ok             # submit
darkroom job get NUMBER                                  # state, failure, times
export DARKROOM_NOTEBOOK_TOKEN=...                       # or: --token-file PATH (made in the web app)
darkroom session list                                    # your Sessions: find a Session id
darkroom session rm --dry-run SESSION:old.csv                  # what a deletion would remove (permanent without --dry-run)
darkroom session ls SESSION:data                              # what is in a folder of a running Session
darkroom session desktop SESSION                         # then point a VNC viewer at the printed port
darkroom session cp results.csv SESSION:data/results.csv # copy a small file into a running Session
```

Everything else is in [USAGE.md](USAGE.md).

## Updates

`darkroom update --check` says what DarkRoom announces; `darkroom update` moves your copy to that version (verified
against this release's `checksums.txt`, which guards against a damaged download, not a compromised release: releases
are not signed) and keeps the old one for `darkroom update --rollback`. It never runs by itself. In a DarkRoom Session it
refuses, even for a copy of your own in `~/bin` (the shared copy is updated by hand by whoever looks after it); you can
replace your own copy by hand, as below.
Or by hand:

To update: repeat the [Install](#install) steps over your copy, then restart `darkroom assistant`
(Ctrl-C in the terminal that runs it, then start it again), if you use it. The assistant never updates
by itself. On your own Mac or Linux computer, its notice of a newer version has an **Update** button, which asks first
and then runs the same update; on Windows, run `darkroom update` in a terminal, or install the newer app. In a DarkRoom
Session, ask your administrators for a newer darkroom, or put the Linux file in `~/bin` as your own copy; an assistant
already running keeps its version until its Session is stopped.

`darkroom` tells you, at most once a day and only in a terminal, when DarkRoom announces a
newer version (download it from this repository and verify it against `checksums.txt`); it
stops with a message if your version is older than your DarkRoom supports, and updates only when you run `darkroom update`. Set `DARKROOM_NO_UPDATE_CHECK=1` to turn the notice off. Details are in
[USAGE.md](USAGE.md).

## For AI agents

[SKILL.md](SKILL.md) is a short skill file for an AI agent that runs `darkroom` for you: what
each command is for, the safe patterns, what never to do and when to ask you. Each release
also has it as the file `darkroom-SKILL.md` (listed in `checksums.txt`). Copy it to the place
your agent reads skills or instructions from, or point your agent at its address. We have not
checked which agent products read it.
