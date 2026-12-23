# locky

A semi-transparent "don't touch my laptop" overlay for macOS. It covers every
screen, asks for a password, and keeps the Mac awake while it's up — so you can
step away from a machine running long jobs without someone sending a prank
Slack message from your seat.

**It is not a security tool.** It does not lock your Mac, encrypt anything, or
survive a determined person. There is a deliberate no-password escape hatch, it
needs no permissions and no `sudo`, and everything it does is undone the instant
the process dies. It's a *deterrent* — a locked-looking screen that makes a
passer-by move along.

By default it also gets out of your *view*: after 5 idle seconds the banner
fades to a small lock in each screen's corner, so you can still watch your work
run. Any key, click or mouse move brings it straight back.

---

## Contents

- [Requirements](#requirements)
- [Install](#install)
- [Set a password](#set-a-password)
- [Dismiss](#dismiss)
- [Options](#options)
- [The settings window](#the-settings-window)
- [Spotlight and a keyboard shortcut](#spotlight-and-a-keyboard-shortcut)
- [Idle mode](#idle-mode)
- [Keyboard hardening](#keyboard-hardening)
- [Muting](#muting)
- [Lockdown mode](#lockdown-mode)
- [Jumpscare mode](#jumpscare-mode)
- [Wallpaper](#wallpaper)
- [Forensics log](#forensics-log)
- [Keeping the Mac awake](#keeping-the-mac-awake)
- [How it works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [Design notes](#design-notes)
- [License](#license)

---

## Requirements

- **macOS.**
- The **Xcode Command Line Tools** — the only thing you may need to install.
  They provide both `clang` (to build locky) and `git` (to clone it):

  ```sh
  xcode-select --install
  ```

  Click **Install** in the dialog that appears and wait for it to finish. Most
  developer Macs already have them; `install.sh` checks and tells you if they're
  missing.

- **Nothing else.** No full Xcode, no Homebrew, no dependencies, no
  Accessibility or Screen Recording permission, no `sudo`, no code signing.

Developed and tested on **macOS 26.3.1, Apple Silicon**. The APIs it uses are
old and stable, so older macOS versions very likely work — but that is untested,
so treat it as unverified rather than supported.

## Install

On a fresh Mac, four lines from clone to a Spotlight-launchable app:

```sh
git clone https://github.com/prankulsingh/locky.git
cd locky
./install.sh
echo 'your-password' > ~/pass.txt && chmod 600 ~/pass.txt
```

That's it. Now type **locky** into Spotlight (⌘Space) and pick **Locky
Settings** — that opens a **settings window** where you can tweak the options
and hit *Lock now*. Prefer to lock instantly with no window? Pick **Locky Lock
Now** (see below), or run `./locky` from the checkout.

`install.sh` is safe to re-run and does the whole setup:

- checks the one prerequisite (the Command Line Tools) and tells you exactly
  what to run if they're missing,
- compiles `locky.m` into `.build/locky` (about a second),
- creates two launchers in `~/Applications` and registers them so Spotlight,
  Shortcuts.app and Finder can launch them — **Locky - Settings.app** (opens the
  settings window) and **Locky - Lock Now.app** (locks immediately with your saved
  settings),
- prints how to set a password and add a global hotkey.

It installs no launch agents, writes nothing to `/Library`, needs no `sudo`,
and changes no system settings. `./install.sh --banner` *also* installs a
permanent-banner variant; `./install.sh --help` explains the rest.

> **Keep the checkout where it is.** Both the `locky` wrapper and the app
> bundles record the path of this folder. If you move it, re-run `./install.sh`
> so they point at the new location.

### Without the app bundle

If you only ever launch from a terminal, you can skip `install.sh` entirely —
just run `./locky`, which builds on first use. To call it from anywhere, symlink
or alias it:

```sh
ln -s "$PWD/locky" /usr/local/bin/locky
# or, in ~/.zshrc:
alias locky="$PWD/locky"
```

The app bundle only matters for launching from Spotlight or a global hotkey —
see [Spotlight and a keyboard shortcut](#spotlight-and-a-keyboard-shortcut).

## Set a password

locky reads its password from `~/pass.txt`, trimmed of surrounding whitespace,
and falls back to `8888` if the file is missing.

```sh
echo 'your-password' > ~/pass.txt
chmod 600 ~/pass.txt
```

**This is a plaintext file.** That is a deliberate choice for a tool whose whole
threat model is "a colleague walking past", not "someone with an account on your
Mac". Do not reuse a password that protects anything real. `-p/--password`
overrides the file, but note that anything on a command line is visible in `ps`
to every user on the machine.

## Dismiss

- **Type the password** — it unlocks the instant it matches. No Enter needed.
- **✕** beside the field wipes it on every screen. Enter on a wrong entry does
  the same.

**Esc and ⌘Q are both swallowed on purpose.** They're the first things anyone
pokes at, so they had to go nowhere. The overlay displays no hint about how to
get out, because advertising the way out is exactly what defeats the point.

**By default there is no escape hatch at all** — the password is the only way
out. If you want a no-password quit, opt into one:

```sh
locky --escape-key k     # ⌘K quits without the password
locky --escape-key j     # or any single character
```

Its value comes entirely from nobody around you knowing which key it is, so pick
your own and don't write it down where colleagues can read it. Note that every
⌘-combination goes into the [forensics log](#forensics-log), including this one,
so the log names your hatch once you've used it.

> **Know your password before you launch.** With no escape hatch and strict mode
> both on by default, `~/pass.txt` is your only way out short of `pkill locky`
> over SSH from another machine. Killing it restores everything instantly, so
> nothing ever gets *stuck* — but you would have to walk to another machine.

## Options

```
-a, --alpha <0.05-0.95>   overlay opacity (default 0.55 — lower = see more)
-m, --message <text>      main line (default "Locked")
-s, --subtitle <text>     second line
-p, --password <text>     override ~/pass.txt
    --configure           open a settings window first; lock only on "Lock
                          now", and save the choices for next time
    --banner              keep the banner up permanently, never fade to idle
    --idle-delay <sec>    idle seconds before the banner fades (default 5)
    --no-focus-grab       don't pull focus back when you switch apps
    --no-strict           allow ⌘⌥Esc force-quit + the power-button dialog
                          (both are blocked by default)
    --escape-key <c>      add a ⌘<c> escape hatch that quits without the
                          password (default: none at all)
    --nomute              leave the system volume alone
    --no-log              don't write ~/Library/Logs/locky.log
    --debug               print screen/window geometry and kiosk state
-h, --help
```

Examples:

```sh
locky                                   # the usual: fades to a corner lock
locky --banner                          # permanent banner, never fades
locky -a 0.3                            # barely-there tint, see everything
locky -s "back in 10 — build running"   # custom second line
locky --escape-key k                    # add a ⌘K no-password quit
locky --configure                       # pick options in a window, then lock
locky --no-strict --debug               # troubleshooting
```

## The settings window

`locky --configure` (and the **Locky - Settings** launcher that Spotlight/Finder
open) shows a plain window with every option above as a control — opacity slider,
title/subtitle fields, the idle delay, the kiosk and mute toggles, the
⌘-hatch key, and a field to set a new password — plus the
[jumpscare](#jumpscare-mode) and [wallpaper](#wallpaper), which are only
configurable here. Nothing is locked and no
keyboard is grabbed until you press **Lock now**; until then it's an ordinary
window you can close to back out. It needs no permissions.

**Lock now** saves your choices to `~/.config/locky/settings.plist` and drops
the overlay. The instant launchers (**Locky - Lock Now.app** and a bare `./locky`)
read that same file, so whatever you set in the window is what they use next
time — falling back to the built-in defaults if you've never opened it. A new
password goes to `~/pass.txt`, not the settings file. Command-line flags still
override everything, so `./locky --no-strict` works regardless of what's saved.

## Spotlight and a keyboard shortcut

A shell script cannot be indexed by Spotlight or targeted by Shortcuts.app, so
locky ships behind thin `.app` bundles whose only job is to be something
LaunchServices will index. Each sets a sane `PATH`, then hands straight off to
the same `./locky` wrapper. `install.sh` makes two: **Locky - Settings.app**
(adds `--configure`, so it opens the settings window) and **Locky - Lock Now.app**
(no extra flag, so it locks immediately).

### 1. Create the bundles

If you ran [`./install.sh`](#install) during setup, **the bundles already
exist** — skip to the hotkey below. If you installed only the CLI, run it now:

```sh
./install.sh
```

Then type "locky" into Spotlight and press return. The bundles record the repo
path, so **re-run `./install.sh` if you move the checkout.**

<details>
<summary>What the bundle is, and how to build it by hand</summary>

A shell script can't be indexed by Spotlight or targeted by Shortcuts.app, so
`install.sh` creates a thin `.app` whose only job is to be something
LaunchServices will index. It pins a sane `PATH` and hands straight off to the
same `./locky` wrapper. If you'd rather create it yourself (or see exactly what
the installer does), run this from inside your checkout:

```sh
REPO="$PWD"
APP="$HOME/Applications/Locky - Lock Now.app"
BUNDLE_ID="io.github.prankulsingh.locky.locknow"

mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"

cat > "$APP/Contents/Info.plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CFBundleName</key>              <string>Locky - Lock Now</string>
	<key>CFBundleDisplayName</key>       <string>Locky - Lock Now</string>
	<key>CFBundleExecutable</key>        <string>Locky</string>
	<key>CFBundleIconFile</key>          <string>Locky</string>
	<key>CFBundleIdentifier</key>        <string>$BUNDLE_ID</string>
	<key>CFBundlePackageType</key>       <string>APPL</string>
	<key>CFBundleShortVersionString</key><string>1.0</string>
	<key>CFBundleVersion</key>           <string>1</string>
	<key>CFBundleInfoDictionaryVersion</key><string>6.0</string>
	<key>NSHighResolutionCapable</key>   <true/>
</dict>
</plist>
PLIST

printf 'APPL????' > "$APP/Contents/PkgInfo"

cat > "$APP/Contents/MacOS/Locky" <<LAUNCHER
#!/bin/bash
# Thin launcher so Spotlight / Shortcuts / Finder can start locky. All the real
# work (build-on-demand, caffeinate lifecycle) lives in the repo wrapper.
# A GUI launch gets a minimal environment and no terminal, so: pin a PATH, and
# keep a log, since anything printed would otherwise vanish.
export PATH="/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin"
LOCKY="$REPO/locky"
LOG="$REPO/.build/launch.log"
mkdir -p "\$(dirname "\$LOG")"
exec "\$LOCKY" "\$@" >>"\$LOG" 2>&1
LAUNCHER
chmod +x "$APP/Contents/MacOS/Locky"

cp "$REPO/Locky.icns" "$APP/Contents/Resources/Locky.icns"

/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f "$APP"
```

This reproduces the instant **Locky - Lock Now.app**. The GUI **Locky
Settings.app** is the same thing with a different `CFBundleName`/
`CFBundleIdentifier` and one word added to the exec line:
`exec "$LOCKY" --configure "$@"`.

</details>

### 2. Add a global hotkey

Using Shortcuts.app, which ships with macOS — no third-party tools:

1. Open **Shortcuts** → **+** to create a new shortcut.
2. Search the actions list for **Open App**, drag it in, and pick **Locky Lock
   Now** — *not* "Locky - Settings". A hotkey should lock instantly; "Locky
   Settings" would open the settings window instead.
3. Name the shortcut `Locky`.
4. In the right-hand sidebar (ⓘ) choose **Add Keyboard Shortcut**, then press
   your combination.

Pick something nobody hits by accident — ⌃⌥⌘L works well. The shortcut is
global, so it fires from any app. (The hotkey uses whatever you last saved in
the settings window, or the defaults if you've never opened it.)

### More launchers

`./install.sh --banner` adds a third bundle, `Locky Banner.app`, that launches
straight into the permanent-banner mode (`--banner`). So Spotlight can give you
"Locky - Settings" (settings window), "Locky - Lock Now" (instant) and "Locky
Banner" (instant, banner pinned) — pick whichever you reach for.

### The icon

`Locky.icns` is committed to the repo and copied into the bundle. It's the 🔒
Apple Color Emoji glyph rendered at all ten required icon sizes; macOS draws the
rounded container around it automatically. To change it, drop a different
`.icns` in as `Locky.icns` and re-run `./install.sh` — `CFBundleIconFile` just
says `Locky`.

## Idle mode

Two states, and **only the paint changes between them** — the windows never
move, never resize and never go away.

| | Awake | Idle |
|---|---|---|
| Backdrop + banner text | shown | faded out |
| Password field | shown, focused | invisible, **still focused** |
| 🔒 | large, centred | small, bottom-right of every screen |
| Mouse clicks | eaten | **still eaten** |
| Keystrokes | → password field | **→ password field** |

So an idle locky looks like nothing is running, but nothing behind it is
reachable either. You can walk up to an apparently-untouched Mac and just type
the password. Every screen fades in lockstep; waking is fast (0.12s) and going
idle is slow (0.45s) — leaving should be unobtrusive, arriving should feel like
it slammed up.

`--banner` pins the awake state permanently. `--idle-delay` tunes the 5s.

Detecting the wake needs **no Accessibility permission and no global event
monitor**: locky is the active app with a window over every screen, so keys and
mouse moves are already being delivered to it. The full-screen window *is* the
sensor. Mouse movement has a 6px threshold so cursor drift and desk knocks don't
summon the banner all afternoon.

Because the field stays focused while invisible, a prankster's key-mashing lands
in it. Three things deal with that: the field clears itself every time locky goes
idle, there's a **✕ button** beside it, and pressing Enter on a wrong entry
clears it too. Password matching stays an exact comparison — leftovers are yours
to see and wipe, not something the tool quietly works around.

## Keyboard hardening

Blocking mouse clicks is easy — the overlay eats them. The keyboard is harder:
while locky is frontmost your keystrokes land in the password field, so the only
real hole is *anything that makes another app frontmost*. locky closes that with
kiosk presentation options, which need no permissions and no `sudo`:

| Vector | Status |
|---|---|
| Mouse clicks | blocked — the overlay eats them |
| ⌘Tab app switch | blocked (`DisableProcessSwitching`) |
| ⌘H hide | blocked (`DisableHideApplication`) |
| ⌘Q quit | swallowed — there is no hatch unless `--escape-key` adds one |
| Esc | swallowed |
| Dock / menu bar | hidden |
| Clicking another app's window | blocked — nothing behind is reachable |
| Anything that does steal focus | snapped back via `NSWorkspaceDidActivateApplication` |
| **⌘⌥Esc force-quit dialog** | blocked (`DisableForceQuit`) — **this was the one real bypass found in practice** |
| ⌘⌥⇧Esc held 3s | tested, bounces off; blocked anyway |
| ⌃↑ Mission Control, ⌃←/→ Spaces, ⌘F3 | tested, bounce off |
| ⌃⌘Q lock screen | tested, bounces off |
| Power-button shutdown dialog | blocked (`DisableSessionTermination`) |
| ⌘Space Spotlight | not blockable — see below |
| Physical: lid, power cable, hard power-off | not defensible in software |

These options only hold while locky is the active app, and **the system restores
everything the instant the process dies — including a `SIGKILL`.** Verified:
after `pkill -KILL locky`, the Dock and menu bar come straight back. It cannot
wedge your Mac.

Strict mode is the **default**, because ⌘⌥Esc was the only thing that ever
actually defeated the overlay in practice: Force Quit, pick locky, gone. The
cost is that the OS-level escape hatches go with it. Combined with the default
of no `--escape-key`, that leaves **the password, or `pkill locky` over SSH from
another machine**, as your only ways out while locky is up. Worth knowing before you rely on it. `--no-strict` hands the
force-quit and power-button dialogs back.

### The Spotlight hole

⌘Space is handled by the window server before any application sees it, so no
unprivileged process can suppress it. locky cannot close this one.

In practice it has not been reachable on a machine running locky — ⌘Space just
beeps and nothing opens — but treat that as luck rather than a guarantee. If you
want it genuinely shut, cheapest first:

1. Turn the Spotlight shortcut off in System Settings → Keyboard → Keyboard
   Shortcuts → Spotlight. One checkbox, and you probably won't miss it.
2. Strict mode (the default) narrows what someone can do once Spotlight *is*
   open, since they can't force-quit locky to get a clear view.
3. A `CGEventTap` could swallow every keystroke system-wide — but that needs
   Accessibility permission, which this tool deliberately avoids.

The overlay stays on top of Spotlight regardless, so they'd be typing blind.

## Muting

locky mutes the default output device on the way up and puts it back exactly as
it found it on the way down. A prank you can't hear is a prank that didn't
happen, and the speakers are the one thing the overlay can't cover.

```sh
locky --nomute     # leave the volume alone
```

It reads the previous mute state, sets mute, and restores that exact value on
exit — it does not "unmute", so if your Mac was already muted it stays muted
afterwards. Done through CoreAudio directly, so there is no subprocess and no
permission prompt. On an output device with no settable mute (some USB and
Bluetooth outputs), locky notes that in the log and carries on.

**Force quit is covered too.** `SIGKILL` runs none of locky's exit path, which
would otherwise leave you with a silently muted Mac and no clue why. locky drops
a crumb file at `$TMPDIR/locky.audio` holding the previous state and deletes it
on a clean exit; the wrapper's watcher process finds the crumb after an unclean
death, restores the sound, and prints `🔊 sound restored after an unclean exit`.

---

## Lockdown mode

Typing letters at locky is somebody trying to guess the password. Cycling
through ⌘, ⌃, ⌥, fn, Esc and Tab is somebody hunting for a way out. locky scores
the second kind, and if enough of it arrives at once it stops being polite:

- the overlay fades to **full opaque black** over 0.2s — no wallpaper, no
  windows, nothing
- the banner becomes **🚨 / Threat Detected / Initiating Lockdown Mode**
- the speakers are **muted even under `--nomute`**
- it holds for **120 seconds**, or **300** for any later lockdown in the session

| Counts as probing | Harmless on its own |
|---|---|
| ⌘, ⌃, ⌥ or fn — pressed alone or with anything | letters, digits, punctuation |
| Esc, Tab | Return, Delete |
| 2 clicks inside 2 seconds — a double-click counts | moving the mouse, one click |

**Shift is deliberately not on that list.** It's the one modifier you have to
press to type an ordinary password, and scoring it would black the screen on
anyone whose password has a capital letter in it.

**Two probes within 10 seconds** trigger a lockdown, and the score decays to
nothing after that window. Note that a real shortcut delivers the modifier and
the key as two separate events, so a single deliberate `⌘`-anything already
reaches two — the escape hatch is exempt, checked before anything scores it.

**One probe followed by ordinary typing counts too.** That is why the right-hand
column says *on its own*: somebody who tried a shortcut, found it did nothing,
and moved on to guessing the password is not somebody who brushed a key. Plain
typing with no probe before it stays exactly as harmless as it looks.

**Four clicks reach a lockdown**, by exactly the same route two ⌘s do: two
clicks score as one probe, and two probes trigger. A double-click is therefore a
probe on its own — deliberately, since nothing under the shield can be
double-clicked, so trying it is already testing what the overlay lets through.

The threshold, the window, the click burst and the two durations are all
constants at the top of `locky.m`.

**The password and the escape hatch both still work during lockdown** — it is a
deterrent, not a trap, and it can't lock you out of your own machine. There is
no countdown on screen, on purpose: a visible timer tells whoever is standing
there exactly how long they need to wait.

Sound stays muted after the black screen lifts, until locky quits. Handing the
speakers back after two minutes just invites a second attempt.

---

## Jumpscare mode

Flashes a PNG across every screen at whoever is poking at the machine. Set it up
in the [settings window](#the-settings-window):

- **Jumpscare on: Threat Detected** — when a [lockdown](#lockdown-mode) starts.
  On by default.
- **Jumpscare on: Locked banner** — when input brings the banner back from
  [idle](#idle-mode). Off by default. It doesn't fire at launch, and never fires
  with the banner pinned, since a pinned banner never goes idle.
- **Jumpscare image** — any PNG of your own. locky doesn't ship one, so nothing
  plays until you choose it.

Untick both to turn it off. It lasts exactly **3 seconds**: opacity follows a
normal curve (σ = 0.33s) while the image grows from 1/16x to 16x. **1x means "covers
the whole screen"**, not the image's own size, and lands at the midpoint along
with full opacity. Proportions are kept, so whatever overhangs is cropped.
Afterwards it stays quiet for **1 minute**, whichever trigger fired it.

Transparent margins are trimmed before sizing, so it's the visible picture that
covers the screen. Any other transparent areas stay see-through. The password
still works while the image is up.

locky reads the PNG once, when you pick it, and keeps its own copy in
`~/.config/locky/jumpscare.png` once you press **Lock now**. If macOS wants
permission for the folder it's in, that's when it asks, never while locking. You
can move or delete the original afterwards; if you edit it, pick it again.

**If a picked image can't be read**, the settings window says why in red and keeps
the previous one. **If locky's own copy can't be used at lock time**, it still
locks, just without the jumpscare, and the settings window shows the reason in
red the next time you open it. The jumpscare stays off until you pick an image
again.

---

## Wallpaper

Shows an image instead of your running apps while locked. Off by default. Tick
**Wallpaper** in the [settings window](#the-settings-window) and choose an image.

With it on, the background never changes: no tint, and no fade to black in
[lockdown](#lockdown-mode). Only the text changes between the locked banner and
**Threat Detected**, with a soft shadow so it stays readable on a pale image. The
opacity setting has no effect. [Idle](#idle-mode) still fades the text to the
corner lock, leaving just the wallpaper, and the jumpscare plays on top of it.

**Wallpaper size** decides what happens when the image and the screen have
different shapes:

| | Proportions | Result |
|---|---|---|
| **Fill** | kept | covers the screen; whatever overhangs is cropped |
| **Fit** | kept | the whole image is visible; the empty space is solid black |
| **Stretch** (default) | distorted | the whole image covers the whole screen |

Bring your own image; locky doesn't ship one. As with the jumpscare, it is read
once when you pick it and kept as a copy (`~/.config/locky/wallpaper`), and errors
show in red in the settings window. If the copy can't be used at lock time, locky
falls back to the normal see-through overlay, **so your apps are visible again**.

---

## Forensics log

locky appends to `~/Library/Logs/locky.log`: modifier keystrokes, which app took
focus, and how it exited.

```
19:23:08.159  mod   @
19:23:08.303  key   @ k
19:23:08.303  EXIT  escape hatch
19:23:08.314  EXIT  clean shutdown
```

Modifiers are written as `@` Command, `^` Control, `~` Option, `+` Shift.

It exists to answer one question: *how did somebody get past this?* The trick is
that **locky can only log what is delivered to it, and that gap is itself the
finding.** A shortcut handled by the window server — Spotlight, Mission Control,
force quit — never reaches locky's monitor, so a log showing modifiers going
down, **no key**, and then another app taking focus tells you the keystroke was
eaten above locky. Read it as:

| Log ends with | Means |
|---|---|
| `EXIT escape hatch` / `EXIT password` | the `--escape-key` hatch, or the password |
| `EXIT signal 15` | someone ran `kill` |
| `FOCUS lost to Terminal` | went out through Spotlight |
| `THREAT modifier (2/3)` | a probe was scored; 3 in 10s triggers lockdown |
| `LOCKDOWN start 120s (#1)` | the screen went black; `#2` and later last 300s |
| `JUMPSCARE threat` / `JUMPSCARE banner` | the jumpscare played, and which trigger fired it |
| `WALLPAPER off, …` / `JUMPSCARE off, …` | its image could not be used, and why |
| `AUDIO muted` / `AUDIO restored` | the speakers, on the way in and out |
| `COVERAGE a full-screen app …` | a secondary display couldn't be covered (see Design notes) |
| modifiers, no key, then **nothing at all** | `SIGKILL` — force quit |

That last row is not a gap in the log: `SIGKILL` cannot be caught by any
process, so the silence *is* the signature.

`FOCUS lost to …` is normally followed by `REGRAB from …`, which is locky taking
the screen back. There is one `REGRAB` per intrusion rather than one per attempt,
so a persistent app can't flood the log. **A `FOCUS lost` with no matching
`REGRAB` is the line to care about** — something took the screen and kept it. The log is line-buffered precisely
so the lines before a kill survive it.

One caveat worth knowing: because every ⌘-combination is logged, **using an
`--escape-key` hatch records it** — `key @ k` sits right above `EXIT escape hatch`. That
is exactly what makes the log useful, but it does mean anyone who can read the
log learns your hatch. `--no-log` if that matters more than the forensics.

**Plain unmodified keystrokes are never recorded.** The password is typed as
ordinary key events and has no business sitting in a plaintext log, so only
modifier combinations and named keys (Esc, arrows, function keys) go in.
`--no-log` turns the whole thing off.

## Keeping the Mac awake

locky holds a caffeinate assertion for as long as it's up, so idle sleep won't
suspend whatever you stepped away from.

`caffeinate.sh` ships with the repo — a small wrapper around the built-in
`/usr/bin/caffeinate` that runs in the background, tracks a pidfile, and adds
`on` / `off` / `status` verbs. The `locky` wrapper sources it from the checkout,
so there is nothing to install.

Its pidfile lives in `$TMPDIR`, which means locky shares state with any other
copy of the same script — if you already source it from your `~/.zshrc`, the two
will not double-caffeinate. It is also usable on its own:

```sh
source ./caffeinate.sh
caffeinate on 2h     # or: on, off, status, help
```

If a caffeinate session was already running before locky started, it is left
alone on exit — locky only turns off what it turned on. Should `caffeinate.sh`
be missing from the checkout, locky falls back to plain
`/usr/bin/caffeinate -dims`.

Note this prevents *idle sleep*. It does not stop a lid close or a manual sleep.

## How it works

Three files matter:

| File | Role |
|---|---|
| `locky.m` | the whole application — one Objective-C file, no headers |
| `locky` | bash wrapper: build-on-demand, caffeinate lifecycle, then `exec`s the binary |
| `install.sh` | one-command setup: builds, creates the `.app` launchers, registers them |
| `caffeinate.sh` | keep-awake helper, sourced by the wrapper; usable standalone |
| `Locky.icns` | app icon, copied into the `.app` bundle |
| `AGENTS.md` | install/usage guide for an AI coding agent helping someone set this up |

`.build/` holds the compiled binary and `launch.log`, and is gitignored.

The build is one command, which the wrapper runs for you:

```sh
clang -fobjc-arc -O2 -framework Cocoa -framework QuartzCore \
      -framework CoreAudio -o .build/locky locky.m
```

At runtime locky creates one borderless `NSWindow` per screen at
`CGShieldingWindowLevel()`, sets kiosk presentation options, and installs local
event monitors for keys, clicks and mouse movement. Everything else — the fades,
the idle timer, the password field — hangs off that.

## Troubleshooting

**`clang: command not found`** — install the Command Line Tools:
`xcode-select --install`.

**A Spotlight launch does nothing.** GUI launches have no terminal, so the
bundle redirects output to `.build/launch.log` in your checkout. Look there
first. The usual cause is a moved checkout — the bundle hardcodes the repo path,
so re-run `./install.sh`.

**Locky doesn't appear in Spotlight.** Re-register the bundles:

```sh
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f ~/Applications/Locky\ -\ Settings.app ~/Applications/Locky\ -\ Lock\ Now.app
```

Then confirm they resolved. This is the check that matters, because it asks
LaunchServices — the database Spotlight and Shortcuts actually launch apps
through:

```sh
osascript -e 'POSIX path of (path to application "Locky - Settings")'
osascript -e 'POSIX path of (path to application "Locky - Lock Now")'
```

If you want to check the Spotlight *metadata* index as well, note that
`mdfind -name` does not reliably match app bundles. Use:

```sh
mdfind "kMDItemFSName == 'Locky - Settings.app' || kMDItemFSName == 'Locky - Lock Now.app'"
```

**The overlay draws but doesn't take the keyboard.** Something is running the
binary as a *child* process. macOS grants the right to become the frontmost app
to the process LaunchServices launched, and a child does not inherit it — which
is why the wrapper ends in `exec`. Don't wrap it in another shell that waits.

**The icon is stale in Spotlight or Finder.** That's the icon cache:
`killall Dock`.

**Can't get out.** The password, or your `--escape-key` hatch if you launched
with one. Failing that, from another machine:
`ssh you@mac 'pkill locky'`. The Dock and menu bar return immediately when the
process dies.

**Check what's actually applied.** `locky --debug` prints per-screen geometry and
a line like `kiosk: requested 0x1ea active=1 readback 0x1ea APPLIED`. `0x1ea` is
strict mode; `0x12a` is `--no-strict`.

## Uninstall

```sh
rm -rf "$HOME/Applications/Locky - Settings.app"
rm -rf "$HOME/Applications/Locky - Lock Now.app"
rm -rf "$HOME/Applications/Locky Banner.app"   # if you ran install.sh --banner
rm -f ~/Library/Logs/locky.log
rm -rf ~/.config/locky              # saved settings-window choices + jumpscare and wallpaper images
rm -f /usr/local/bin/locky          # if you symlinked it
rm -rf /path/to/your/locky-checkout
```

locky installs no launch agents, writes nothing to `/Library`, and changes no
system settings. `~/pass.txt` is yours to delete.

## Design notes

The non-obvious decisions, and the traps behind them:

- **Windows sit at `CGShieldingWindowLevel()`** and join all Spaces, so they
  float above your *own* full-screen windows. Background work is untouched — the
  overlay is just a window. (One case this doesn't reach on its own: another
  app's native full-screen window on a *secondary* display — see below.)

- **Full-screen app on a second display — best-effort coverage + an honest
  warning.** A native full-screen app gets its own macOS Space, and a
  `CanJoinAllSpaces` window is *not* placed into another app's full-screen Space.
  The system login shield can paint over it because the window server does that
  itself; an app with no Accessibility / Screen Recording / `sudo` can't — those
  are exactly the permissions locky refuses. So locky does two things. First,
  best-effort: when it detects an overlay stranded off its display's active Space
  (`onActiveSpace=0`), it asks the window server to add that window to the
  display's current Space via the undocumented Spaces SPI. That SPI is resolved
  at runtime with `dlsym` and never linked, so if a future macOS drops it the
  feature just switches off — the overlay still runs. Second, if the display
  stays uncovered anyway, the covered screens show an amber notice telling you a
  full-screen app elsewhere isn't covered and to exit full-screen there. **The
  reliable fix is to exit full-screen on the external display before locking.**

- **GUI vs. instant is two bundles, not launch detection.** An app can't tell
  whether Finder, Spotlight or a Shortcut opened it — they all go through
  LaunchServices identically. So the difference is baked into *which* bundle is
  opened: `Locky - Settings.app` passes `--configure` (settings window first),
  `Locky - Lock Now.app` passes nothing (instant). The settings window is built
  and shown
  *before* `-startLock` runs, so no keyboard is grabbed and no kiosk is applied
  while it's up — closing it just quits. Choices persist to a plain file in
  `~/.config/locky` rather than `NSUserDefaults`, because the two bundles have
  different bundle IDs and wouldn't share a defaults domain.

- **The app runs as `NSApplicationActivationPolicyRegular`, not `.accessory`.**
  This matters more than it looks: under `.accessory`, `setPresentationOptions:`
  accepts `DisableProcessSwitching` and reads it back correctly but **does not
  enforce it** — ⌘Tab still works. Only a menu-bar-owning app gets real kiosk
  behaviour. The Dock icon and menu bar that `.regular` brings are hidden by
  those same options, so there's no visible cost.

- **The fades animate the views, never `window.alphaValue`.** A window at alpha 0
  stops receiving mouse events, so animating the window would have silently
  un-blocked the mouse for the entire idle period — a failure that fails *open*
  and looks fine while doing it. For the same reason the window keeps a 1.5%
  black floor under the backdrop rather than becoming a truly empty pane.

- **The faded-out banner is never set `hidden`.** Hiding a view resigns its
  first-responder status, and keeping the password field focused while invisible
  is the one thing idle mode has to preserve.

- **The wrapper `exec`s the overlay** instead of running it as a child, because
  foreground-activation rights belong to the process LaunchServices launched and
  are not inherited. Launched from Spotlight the old way, the overlay drew
  correctly on every screen but never took the keyboard — everything typed went
  to whatever was frontmost before. Sharing the PID fixes it, and means a `kill`
  aimed at locky reaches the overlay rather than a shell blocked waiting on it.
  Caffeinate cleanup therefore runs from a watcher process rather than an `EXIT`
  trap, which also fixed a pre-existing bug where killing the wrapper left the
  overlay running.

- **Focus is taken back on a 0.5s heartbeat**, not only when macOS reports that
  the active app changed. Those notifications are edge-triggered — one event,
  one attempt — so losing the race once used to mean staying in the background
  indefinitely. A timer that just asks *am I frontmost?* makes recovery
  unconditional and retried forever, which matters because macOS can refuse an
  activation request outright. Measured worst case with the fast path disabled:
  437ms. It stands down for the login window and screen saver, on the grounds
  that a real lock beats locky. `--no-focus-grab` turns the whole thing off.

- **One window per screen**, sized to that screen's exact frame; plugging or
  unplugging a display rebuilds them automatically. `--debug` prints the geometry
  if a display ever looks wrong.

- **Objective-C rather than Swift.** No principled reason beyond
  `clang -framework Cocoa` needing nothing but the Command Line Tools — no
  package manifest, no toolchain setup, and a build fast enough to run on every
  launch.

## License

[MIT](LICENSE) © Prankul Singh. Free to use, modify and redistribute,
including commercially — the one condition is that you **keep the copyright
notice** (i.e. credit this project / its author). No warranty.
