# Upgrading the Try Omarchy VM to v1.4.1

This moves everything on the current VM (Try Omarchy from before v0.5.0, September 2026) to a new VM made by Try Omarchy
v1.4.1, so work picks up where it left off: repos and worktrees, Claude Code's memory and sessions, the tmux build
sessions, Docker's CMS lab, backups, scripts, app sign-ins and settings.

Allow about two hours. The old VM is never changed or deleted by any of this, so it stays as a fallback until you remove
it yourself (step 23).

## Decide first

| Decision | Recommendation | Why |
|---|---|---|
| New VM disk size | **256 GiB** | The home folder copies over at about 70 GB, plus Docker and the system. The disk can grow later but never shrink, and it only uses Mac space as it fills. |
| User name and password on the new VM | **`jh`, and the same password as now** | Repos, worktrees and Claude Code's memory all store `/home/jh` paths. The keyring holding the GitHub and Cloudflare tokens only unlocks with the old password. |
| CI runners `vm-1` and `vm-2` | **Leave off** | They were already stopped on Nov. 21 (the ARM VM gets no useful jobs; the PC runners cover CI). Their settings come across, so they can be started again later. |
| When | **When the build sessions are at a stopping point** | Every Claude session and Docker must be stopped before the old VM shuts down. |
| Mac shared folder | **Check its name in the app's Sharing pane before step 8** | The new version puts the shared folder in the home folder under its Mac name. If it's named `Work`, `Backups` or `Documents`, it would land on top of a folder of yours; rename it on the Mac first. |

The Mac needs about 100 GB free while both VMs exist. It had 172 GB free on Dec. 1.

## What the upgrade does and doesn't copy

The new version can't start the old VM. Instead it attaches the old VM's disk read-only, and its own "Import Previous VM"
copies only the visible folders plus a few settings (SSH, Git, GitHub CLI). It leaves out `~/.claude`, `~/.config`,
`~/.local` (scripts, keyring, voice models) and Docker, and it would copy about 34 GB of `node_modules` and build output.

So **don't use "Import Previous VM" from the menu.** `bin/upgrade-restore` in this repo copies everything instead, hidden
folders included, and skips what can be rebuilt. Old Omarchy's own config (Hyprland, the top bar, shell files) is held in
`~/.config-previous/` and merged into the new config, because the new Omarchy changed those files.

## Before: on the old VM

1. **Bring the build sessions to a stopping point.** Tell the coordinator the VM is being upgraded, so the sessions
   finish their current step and push what they can.

2. **Run tonight's backup now** and check it finished:

   ```bash
   systemctl --user start nar-backup.service && tail -2 "$(ls -t ~/Backups/backup-*.log | head -1)"
   ```

   The last line should start with `backup done`.

3. **Capture the VM's state and stop the runners, timers and Docker:**

   ```bash
   ~/Work/try-omarchy-setup/bin/upgrade-capture --prepare-shutdown
   ```

   This writes `~/upgrade-carry/<date>/`: the Claude sessions and the commands to reopen them, every repo's state,
   installed packages, enabled services, the CMS lab database and Docker volumes, and the config diffs used in step 17.
   Read its summary. Run it while the Claude sessions are still open, because it records them.

4. **Close every Claude session** (`/exit` in each tmux window: COORDINATOR, HOME GATE, TOPIC PAGES, NAR HOME26, and
   any in terminal windows). **Quit Chromium** (Outlook, Teams).

5. **Shut down from the Omarchy power menu.** Wait for the window to close. A clean shutdown matters: the new VM reads
   the old disk without replaying unfinished writes, so a forced stop could lose the last minutes of work.

## On the Mac

6. **Keep a copy of the current app.** It's the only thing that can start the old VM again. In Finder, open
   Applications, right-click **Try Omarchy**, choose **Compress**, and move the `.zip` somewhere safe.

7. **Install v1.4.1.** Download `TryOmarchy.dmg` from the
   [Try Omarchy releases page](https://github.com/omacom/try-omarchy/releases/latest), open it and drag the app over
   the old one in Applications.

8. **Open the app, but don't launch yet.** Under **Resources → Configure…**, set the disk to **256 GiB** and keep the
   CPU and memory as before. Check the **Sharing** pane names the same Mac folder as now (see "Decide first").

9. **Launch.** The first launch downloads the Omarchy image (about 3 GB). In the setup form, create user **`jh`** with
   **the same password as the old VM**.

## After: on the new VM

Open a terminal (Super + Return). Each command below is one line. Some ask for your password.

10. **Attach the old disk:**

    ```bash
    try-omarchy-import-previous --open
    ```

11. **Preview the copy**, then **copy**. The old disk is mounted so programs can't run from it, which is why these start
    with `bash`. The copy takes 15 to 40 minutes.

    ```bash
    bash /run/try-omarchy/previous-vm/home/jh/Work/try-omarchy-setup/bin/upgrade-restore home --dry-run
    bash /run/try-omarchy/previous-vm/home/jh/Work/try-omarchy-setup/bin/upgrade-restore home
    ```

    Don't open Chromium, Zen or Obsidian before this finishes.

12. **Install the apps that live outside the home folder** (1Password, Claude Desktop, Espanso, Voxtype, Docker,
    Obsidian, Zen, Mailspring, fonts). Allow 25 minutes; it asks for your password once.

    ```bash
    cd ~/Work/try-omarchy-setup && ./setup.sh
    ```

13. **Log out and back in** (power menu), so the `docker` and `input` group memberships take effect.

14. **Install any other packages the old VM had** (previews first):

    ```bash
    try-omarchy-import-previous --packages --dry-run
    try-omarchy-import-previous --packages
    ```

15. **Turn the backups and Espanso back on:**

    ```bash
    cd ~/Work/try-omarchy-setup && ./setup.sh restore-services
    ```

16. **Bring back the CMS lab:**

    ```bash
    ~/Work/try-omarchy-setup/bin/upgrade-restore docker
    cd ~/Work/nar-cms-lab && docker compose build && docker compose up -d
    ```

17. **Start Claude Code** (open a terminal, `cd ~/Work`, run `claude`; the Super + Shift + A shortcut comes back with
    this step) and paste the "Upgrading" prompt from `NEW-INSTANCE-PROMPT.md`. Claude
    merges your Hyprland keys, workspace rules, top bar, notifications plugin and the Cloudflare line in `.bashrc` into
    the new config, and checks the Mac-style text keys against the new Mac keyboard support so nothing is doubled.

18. **Reopen the build sessions:**

    ```bash
    ~/Work/try-omarchy-setup/bin/upgrade-restore sessions
    ```

    They come back in tmux under the same names, with Remote Control on, so they show up in the Claude app as before.

19. **Detach the old disk:**

    ```bash
    try-omarchy-import-previous --close
    ```

## Check

20. Run `~/Work/try-omarchy-setup/bin/upgrade-restore check` and `cd ~/Work/try-omarchy-setup && ./setup.sh --check`.
    Both list anything still missing.

21. Try each of these:
    - **Outlook and Teams** open from the app launcher and are still signed in. In Chromium, `chrome://gpu` shows
      "Hardware accelerated" (this was the crash fix).
    - **Sound** plays and the microphone works in a Teams test call.
    - **GitHub and Cloudflare:** `gh auth status` says logged in, and `set-cf-token personal` finds the saved token. If the
      keyring asks for a password, it's the old VM's password.
    - **A repo builds:** in one worktree, `npm ci && npm run build`. `node_modules` was left behind on purpose, so each
      repo needs `npm ci` the first time you work in it.
    - **Claude remembers:** ask a session what it knows about the nar-web build.
    - **Obsidian** opens the NAR-Notes vault (Obsidian Sync brings it back if needed). If its window is blank, run
      `OBSIDIAN_SOFTWARE=1 ./setup.sh obsidian`.
    - **1Password** opens and unlocks. Touch ID unlock is new in this version and has to be turned on.
    - **Voice:** hold Right Alt to dictate; `claude-speak say hello` speaks.

22. **The CI runners** stay off. To bring one back later, see `docs/review/ci-runner-omarchy.md` in nar-web.

## Later

23. **After two weeks without problems, remove the old VM.** Shut the VM down. In Finder, go to
    `~/Library/Application Support/Try Omarchy/VM/v1` (or the folder shown under **Manage…**) and move only the
    `disks`, `boot` and `locks` folders to the Trash. Leave `shell`, `shell-factory` and `settings.json`. Empty the
    Trash when you're sure, then delete the zipped old app.

## If something goes wrong

- **Nothing on the old VM is changed by any step.** Its disk is only read. The copy in step 11 can be run again; it
  keeps anything already on the new VM it replaces in `~/.config-previous/replaced/`.
- **To go back to the old VM:** quit Try Omarchy, delete the new app, unzip the old one from step 6 and open it. One
  user reported this works ([issue #393](https://github.com/omacom/try-omarchy/issues/393)), but I couldn't confirm the
  old app opens the VM folder after the new one has used it. That's why step 23 waits two weeks.
- **Your work is also in three other places:** every repo on GitHub, the nightly mirrors and unpushed-work bundles in
  `~/Backups` (copied across in step 11), and the weekly Claude Code backup in the Mac shared folder
  (`Claude Code Backups`).
