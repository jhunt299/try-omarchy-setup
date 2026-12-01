# Prompt for a new instance

Two prompts. Use **Upgrading** when the new VM replaces an old one (UPGRADE.md,
step 17). Use **Fresh instance** for a VM with nothing to bring across. Both
are written in your voice, so they can be pasted verbatim.

## Upgrading

---

This is a new Try Omarchy VM (v1.4.1, Omarchy on the `edge` channel, aarch64)
replacing my old one. I'm partway through `~/Work/try-omarchy-setup/UPGRADE.md`:
`upgrade-restore home` has copied my home folder from the old VM, and
`./setup.sh` has run. Read UPGRADE.md and the repo's CLAUDE.md first. Your
memory came across with `~/.claude`, so read it too.

Please merge my old desktop config into the new one:

- The old config is held in `~/.config-previous/config/` and
  `~/.config-previous/home/`. What I had changed from the old defaults is in
  `~/upgrade-carry/<latest>/config-diffs/`. Bring those changes into the new
  files in `~/.config/hypr/`, `~/.config/omarchy/shell.json` and `~/.bashrc`,
  using the new files as the base. Never copy an old file over a new one.
- Try Omarchy now has its own Mac keyboard support. Check each of my
  Mac-style text keys in `hypr_bindings.lua.diff` against what the new
  bindings already do, keep mine only where they add something, and tell me
  which ones you dropped and why.
- Bring back my `jh.notifications` shell plugin from
  `~/.config-previous/config/omarchy/plugins/` and the `claude-listen` button
  on the bar.
- `./setup.sh hyprland` may already have added the workspace rules block;
  don't add it twice. The Gmail rule in it is unused.
- Reload with `hyprctl reload`, check `hyprctl configerrors` and
  `omarchy restart shell`, and tell me what to test.

Then run `~/Work/try-omarchy-setup/bin/upgrade-restore check` and
`./setup.sh --check`, and go through UPGRADE.md's "Check" list with me. Record
anything that had to change in the repo (README, setup.sh) and in your memory.
Remove the old `--disable-gpu` and audio-bridge notes from memory: the new
version fixed both.

---

## Fresh instance

---

I'm on a fresh Try-Omarchy instance: aarch64 Arch Linux ARM, Omarchy (the
`edge` channel on Try Omarchy v1.4.1), running as a VM guest on an Apple Silicon Mac. None of my
apps or config are set up yet.

Please set this machine up from my repo:

```bash
git clone https://github.com/jhunt299/try-omarchy-setup
cd try-omarchy-setup
./setup.sh --check     # reports what's missing, changes nothing
./setup.sh             # installs and configures everything
```

**Read `README.md` before you start.** It explains why each app needs special
handling — the obvious install command fails for every one of them, each for a
different reason — and its "Known issues on this platform" section documents
four environmental problems that will otherwise waste your time.

That installs 1Password, Obsidian, Claude Desktop, Espanso and Voxtype, then
applies my Hyprland workspace rules, the Claude Code trust flag, the
`SUPER + N` Obsidian note jumper, and a Japanese font without which the matrix
screensaver renders as a screen of boxes. Individual targets work too, e.g.
`./setup.sh voxtype hyprland`.

### How to work on this machine

- **`sudo` needs a password and you cannot supply one.** When something needs
  root, hand me the command and tell me to prefix it with `!` so it prompts in
  this session. `setup.sh` calls `sudo` itself, so I'll run the whole script
  that way — it asks once at the start and holds the credential for the rest of
  the run, so don't split it into per-target invocations to avoid prompts.
- **Never assume a package exists.** This is Arch Linux ARM, not x86_64 Arch.
  Check `pacman -Si <pkg>` first, and check the `arch=()` line of any AUR
  PKGBUILD — several common packages are x86_64-only and simply cannot be
  installed here.
- **Read real state instead of assuming it.** `pacman -Q`, `hyprctl clients`,
  `systemctl --user status`, `/proc/cpuinfo`. The CPU in particular advertises
  neither SVE nor SME, and the exposed feature set has differed between boots,
  so check it rather than trusting any cached list.
- **Look before deleting.** An app installed outside pacman looks identical to
  an orphaned leftover. Check `pgrep` and config mtimes before proposing to
  remove anything — 1Password in particular is installed from a tarball and
  owned by no package.
- **Ask before opening windows on my desktop.** Launching an app to test
  something is fine, just tell me first.

### After Obsidian is signed in

The `SUPER + N` note jumper reads vaults from Obsidian's own registry, so it
finds nothing until Obsidian has been opened at least once and pointed at my
vaults. Set Obsidian up first, then re-run `./setup.sh obsidian-jump` and I'll
test it.

### When you're done

Run `./setup.sh --check` and tell me what's still missing and why. Expect
`fcitx5 MISSING` — that's an upstream gap the script documents but doesn't fix;
offer me `sudo pacman -S fcitx5 fcitx5-gtk fcitx5-qt`. The README's notes on
`omarchy update` and the `aquamarine`/`hyprland` pins were written for the
pre-v0.5.0 image; check whether they still apply before acting on them.

### Two things the repo deliberately leaves out

It's a public repo, so anything with my email addresses in it was excluded:

1. **Per-account Gmail web apps** — one per account, via
   `omarchy webapp install`, using `https://mail.google.com/mail/?authuser=<email>#inbox`.
   Note the URL form: `/mail/u/?authuser=` silently drops the parameter and
   lands on the default account, and `/mail/u/<email>/` 404s.
2. **A `mailto:` handler** pointing at one of them, via a small translator
   script using Gmail's `extsrc=mailto` entry point so subject and cc survive.

Ask me for the addresses when we get to those.
