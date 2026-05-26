# Lab: Reset the Root Password from the Boot Loader — `rd.break` and `chroot /sysroot`

- **Series:** linux-ops-mastery — RHCSA Boot Process & GRUB
- **Subjects covered:** Interrupting the GRUB menu with `e` to edit a kernel entry, appending `rd.break` to the kernel cmdline to halt boot before `switch_root`, the `switch_root:/#` prompt in the dracut initramfs, `mount -o remount,rw /sysroot` to make the real root writable, `chroot /sysroot` to enter the installed system, `passwd` to reset the root password, `touch /.autorelabel` for SELinux relabel on next boot, `exec /sbin/init` (or `exit; exit`) to resume boot
- **Career arcs covered:** RHCSA (this is a tested EX200 task — every candidate must do it from memory), RHCE (incident playbook step when a privileged account is compromised), SRE (recovery of a locked-out cloud VM with console access), DevOps (golden-image first-boot recovery when the password seed file fails), AI/MLOps (recovering single-tenant compute nodes whose IAM-bound passwords drift)
- **Prerequisite:** Lab 85 (GRUB Timeout — you can see the menu), Lab 86 (Verbose Kernel — you understand `GRUB_CMDLINE_LINUX`), console access to a RHEL 9 VM where you control physical or virtualized boot
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 confirm console access and snapshot · 2 interrupt GRUB and edit the entry · 3 add `rd.break` and boot to the dracut shell · 4 remount, chroot, passwd · 5 SELinux relabel · 6 capstone — full procedure end-to-end, then restore the original password

---

## Objective

Acquire the most-tested **RHCSA recovery skill**: with nothing but console access to the machine, regain root password ownership in under five minutes. By the end of this lab you can interrupt the GRUB countdown, append `rd.break` to a single boot entry, drop to the dracut initramfs shell, remount `/sysroot` read-write, chroot into the installed root, run `passwd`, flag SELinux for a full relabel, and resume boot — without ever inserting installation media.

This procedure is **not** an attack technique. It is **the canonical RHEL recovery procedure** and it is documented in the Red Hat product documentation. It works because anyone with physical (or virtual console) access to a Linux machine can already influence the boot loader; root password reset is just the most direct expression of that fact, and it is exactly why **production servers protect the GRUB menu with a password** (a separate hardening lab).

The capstone is the RHCSA-realistic prompt: *"You have forgotten the root password on a RHEL 9 VM. Recover root access using only the GRUB menu and console, set a new password, ensure SELinux contexts are correct, and boot normally."*

> **Lab safety note:** This lab is tested in a **recoverable lab environment** — a snapshot VM or disposable VM where you can roll back if anything goes sideways. Do **not** practice this on a production server you do not own. Always **snapshot the VM** before starting so you can revert. The procedure is safe when followed end-to-end; the danger is stopping in the middle (e.g., setting a password but forgetting `/.autorelabel`, which can leave SELinux unable to relabel `/etc/shadow` and cause the new password to fail).

---

## Concept: Interrupt the Boot, Get a Shell, Chroot, Reset

The recovery procedure exploits two **deliberate** features of the Linux boot architecture:

1. **GRUB lets the operator edit any menu entry at boot time** (press `e`).
2. **The dracut initramfs has a debug hook (`rd.break`) that halts boot just before `switch_root`** — when the real root is already mounted at `/sysroot` (read-only) and a recovery shell can chroot into it.

```
   ┌────────────────────────────────────────────────────────────────┐
   │  Normal boot:                                                  │
   │    firmware → GRUB → kernel + initramfs → switch_root /sysroot │
   │                                                                │
   │  With `rd.break`:                                              │
   │    firmware → GRUB → kernel + initramfs → STOP at switch_root  │
   │                                          │                     │
   │                                          ▼                     │
   │                                  switch_root:/# shell          │
   │                                  /sysroot is mounted READ-ONLY │
   │                                                                │
   │  Recovery from the shell:                                      │
   │    mount -o remount,rw /sysroot                                │
   │    chroot /sysroot                                             │
   │    passwd root                                                 │
   │    touch /.autorelabel                                         │
   │    exit ; exit       ← back into normal boot                   │
   └────────────────────────────────────────────────────────────────┘
```

> **Why this matters:** Every Red Hat-family admin must own this procedure. It is faster than rescue media (Lab 89), works on any installed system, requires no extra tools, and is the most likely **incident response** drill of your first sysadmin year.

---

## 📜 Why `rd.break` Exists — The Story

In the early 2000s, recovering a forgotten root password required booting from installation media into rescue mode, chrooting, and running `passwd`. It worked, but it was slow — you had to find the install ISO, attach it, change boot order, sit through the rescue boot, manually select the right disk, etc.

When dracut became Red Hat's initramfs framework around RHEL 6, it introduced a family of debugging parameters: `rd.break`, `rd.break=pre-mount`, `rd.break=mount`, `rd.break=initqueue`, `rd.break=switch_root`. Each one halts the initramfs at a specific point in the boot sequence and drops to a shell so a developer (or a recovering admin) can inspect the state.

The bare `rd.break` parameter halts at the **default break point**: just before `switch_root` runs. At that exact moment, the real root filesystem is already mounted under `/sysroot` (read-only, for safety), and `/proc`, `/sys`, `/dev`, and `/run` are populated. It is the perfect moment to chroot in, repair something, and resume.

**Red Hat adopted `rd.break` as the supported root-password-recovery procedure starting in RHEL 7.** Before that, the older trick was appending `init=/bin/bash` to the kernel cmdline, which still works but has fewer guard rails (you bypass the initramfs entirely and have to remount root manually with no `/dev` populated by dracut).

In the RHEL 7 → RHEL 8 transition, two SELinux behaviors changed:

1. The `chroot /sysroot` step now needs `passwd` to run **with the SELinux policy of the chroot**, which it does because `passwd` reads `/etc/selinux/config` from the chroot.
2. After `passwd` writes to `/etc/shadow`, the new file may have the wrong SELinux context. The fix is `touch /.autorelabel` — a tag file that tells systemd at next boot to perform a full SELinux relabel of the filesystem. The relabel takes a few minutes; without it, the system boots but root cannot log in because `/etc/shadow` is denied.

> **The point of the story:** `rd.break` is a debugging hook that happens to be perfect for password recovery. The SELinux relabel step is what catches most operators the first time. Memorize both.

---

## 👪 The Recovery Procedure Family — Who Lives There

The procedure has three distinct toolsets, and you should know which command belongs to which phase.

### Phase 1 — GRUB menu (firmware-level shell)

| Key / Action | Effect |
|---|---|
| Boot to GRUB menu | Power-cycle or reset the VM; press a key during the countdown |
| Arrow keys to highlight the current kernel | Select the entry you will edit |
| `e` | Edit the highlighted entry in place |
| Arrow keys to find the `linux` line | Inside the entry, find the line starting with `linux` (or `linuxefi`) |
| `End` (or arrow to end) | Move cursor to the end of that line |
| Type ` rd.break` (with a leading space) | Append the dracut break parameter |
| `Ctrl+x` (or `F10`) | Boot this edited entry **once** (not saved to disk) |

### Phase 2 — dracut switch_root shell

| Command | Effect |
|---|---|
| `mount` (no args) | Inspect what is mounted — `/sysroot` should appear as `ro` |
| `mount -o remount,rw /sysroot` | Make the real root writable |
| `chroot /sysroot` | Enter the installed system (now `/` is the real `/`) |
| `passwd` (or `passwd root`) | Set a new password for root |
| `touch /.autorelabel` | Flag SELinux for full relabel on next boot |
| `exit` | Leave the chroot |
| `exit` | Leave the dracut shell — kernel completes `switch_root` and continues boot |

### Phase 3 — first normal boot after recovery

| Behavior | Notes |
|---|---|
| SELinux relabel runs | The autorelabel tag triggers a full `restorecon` over the filesystem |
| Boot takes several minutes | Normal for the first boot after relabel; a progress message is shown |
| `/.autorelabel` is consumed (deleted) | Automatic — do **not** delete manually |
| Login as root with the new password | Confirms the procedure worked |

> **The point of the family tree:** three phases, three different shells. Get to each one in order; do not skip steps; verify at the end of each phase before moving on.

---

## 🔬 The Anatomy of an `rd.break` Edit at the GRUB Menu — In One Diagram

```
At the GRUB menu, pressing `e` shows the entry. The key line looks like:

   linux ($root)/vmlinuz-5.14.0-362.el9.x86_64 root=/dev/mapper/rhel-root ro
   crashkernel=1G-4G:192M resume=/dev/mapper/rhel-swap rd.lvm.lv=rhel/root
   rd.lvm.lv=rhel/swap rhgb quiet

You append a single token at the end of that line:
                                                                  ┌─────────┐
   ...rd.lvm.lv=rhel/swap rhgb quiet rd.break                     │ ADDED    │
                                     └──────┘                     └─────────┘
                                     Halt initramfs just before
                                     switch_root → drop to shell.

Then Ctrl+x to boot this edited entry ONCE (no disk change).

After boot reaches the break point, the screen shows:
   Generating "/run/initramfs/rdsosreport.txt"
   Entering emergency mode. Exit the shell to continue.
   Type "journalctl" to view system logs.
   switch_root:/#                  ← your shell prompt

From here:
   switch_root:/# mount -o remount,rw /sysroot
   switch_root:/# chroot /sysroot
   sh-5.1# passwd
   New password: ********
   Retype new password: ********
   passwd: all authentication tokens updated successfully.
   sh-5.1# touch /.autorelabel
   sh-5.1# exit
   switch_root:/# exit
   (boot resumes; SELinux relabel runs; system comes up normally)
```

> **Reading rule:** the dracut shell prompt is **`switch_root:/#`**. If you see that prompt, you have made it to the recovery point successfully. If you see a different prompt (`#`, `(initramfs)`), you used a different parameter or a different distro — refer to its documentation.

---

## 📚 Root Password Recovery Reference Table

| Step | Action | Where |
|---|---|---|
| 1 | Reboot the VM | host hypervisor or `systemctl reboot` |
| 2 | Press a key during the GRUB countdown to keep the menu | Console |
| 3 | Highlight the current kernel entry, press `e` | GRUB menu |
| 4 | Find the `linux` line, append ` rd.break` at the end | GRUB editor |
| 5 | Press `Ctrl+x` to boot the edited entry | GRUB editor |
| 6 | Wait for the `switch_root:/#` prompt | dracut shell |
| 7 | `mount -o remount,rw /sysroot` | dracut shell |
| 8 | `chroot /sysroot` | dracut shell |
| 9 | `passwd` (sets root) — type the new password twice | chroot |
| 10 | `touch /.autorelabel` (SELinux) | chroot |
| 11 | `exit` to leave chroot, `exit` to leave dracut | dracut shell |
| 12 | Wait for SELinux relabel on next boot (several minutes) | Console |
| 13 | Log in as `root` with the new password | Console / SSH |

| Verification | Command |
|---|---|
| Confirm a recent passwd | `sudo passwd -S root` (shows date) |
| Confirm `/etc/shadow` SELinux context | `ls -Z /etc/shadow` (should be `shadow_t`) |
| Confirm relabel happened | `dmesg \| grep -i 'autorelabel\\|restorecon'` |
| Confirm `/.autorelabel` is gone | `ls /.autorelabel 2>/dev/null \|\| echo "consumed"` |

> **Rule one of recovery:** **never** skip `touch /.autorelabel`. Skipping it has caused more "I cannot log in after the reset" support tickets than every other mistake combined.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | The single most-asked recovery task on EX200. Practice until you can do it without notes in under five minutes. |
| **RHCE candidate** | Ansible's role in this is **prevention** — automating password rotation via `ansible.builtin.user` so the human procedure is rare. But the manual procedure is still your last line of defense. |
| **SRE / Platform** | Locked out of a cloud VM with only console access? This procedure works on every RHEL-family AMI. Document it in your runbook. |
| **DevOps** | Golden image first-boot password seeding can fail; `rd.break` is the unstuck-the-pipeline tool. |
| **AI / MLOps** | Compute nodes that drift from IAM-managed credentials sometimes lose privileged access; physical-console recovery is the regulated-shop fallback. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **snapshot → interrupt GRUB → rd.break → chroot → passwd → autorelabel → resume → verify** habit.

---

### Task 1 — Confirm console access, snapshot the VM, and capture the current state

**Purpose:** Make absolutely sure you have console access and a rollback before doing anything that could lock you out. Capture the current `/etc/shadow` mtime so you can prove the password actually changed.

```bash
sudo whoami
sudo cat /etc/redhat-release
sudo passwd -S root
sudo ls -lZ /etc/shadow
sudo grep ^GRUB_TIMEOUT /etc/default/grub
echo
echo "TAKE A VM SNAPSHOT NOW (hypervisor / cloud panel) BEFORE PROCEEDING."
```

**Human-Readable Breakdown:** Confirm you can run privileged commands (so you can read `/etc/shadow`), show the OS version, show the current password status and last-change date for root, show the SELinux context on `/etc/shadow`, and confirm the GRUB countdown is long enough for you to interrupt (5+ seconds recommended). Then take a hypervisor snapshot.

**Reading it left to right:** `whoami` confirms identity; `cat /etc/redhat-release` proves you are on RHEL 9; `passwd -S root` prints the status line (`root PS YYYY-MM-DD 0 99999 7 -1` — date is last-change); `ls -lZ` shows the SELinux context (`system_u:object_r:shadow_t:s0`); the `grep` confirms `GRUB_TIMEOUT` is not `0` (no interruptible countdown).

**The story:** This is the **before** snapshot. Senior admins refuse to start any recovery procedure without (1) confirming they can recover, (2) capturing the state they will compare against, and (3) confirming the prerequisites for interruption are in place.

**Expected output:**

```text
root
Red Hat Enterprise Linux release 9.3 (Plow)
root PS 2026-03-14 0 99999 7 -1 (Password set, SHA512 crypt.)
-rw-------. 1 root root system_u:object_r:shadow_t:s0 1024 Mar 14 09:31 /etc/shadow
GRUB_TIMEOUT=5

TAKE A VM SNAPSHOT NOW (hypervisor / cloud panel) BEFORE PROCEEDING.
```

**Switches**

| Token | Meaning |
|---|---|
| `whoami` | Print effective username |
| `passwd -S USER` | Print password status (date, algo, hashed?) |
| `ls -lZ FILE` | Long listing including SELinux context |
| `grep ^PATTERN FILE` | Anchored grep |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `passwd -S root` shows `LK` | Root is locked — `usermod -U root` first |
| `GRUB_TIMEOUT=0` | No interruptible menu — increase per Lab 85 first |
| Cannot `sudo` | You need the existing root password to bootstrap — if forgotten, this lab **is** the procedure |
| `/etc/shadow` context is not `shadow_t` | Existing SELinux issue — relabel before practicing |

---

### Task 2 — Interrupt the GRUB countdown and enter the entry editor

**Purpose:** Reboot, catch the GRUB menu before it auto-boots, highlight the current kernel entry, and press `e` to edit it.

```bash
echo "About to reboot. WATCH THE CONSOLE — press any arrow key during the GRUB countdown."
sudo systemctl reboot
```

After reboot, at the GRUB menu **on the VM console**:

```text
1. Press an arrow key during the countdown to stop the timer.
2. Use ↑ / ↓ to highlight the entry titled "Red Hat Enterprise Linux (5.14.0-362.el9.x86_64) ..."
3. Press `e` to enter the entry editor.
```

**Human-Readable Breakdown:** Trigger a reboot. On the next boot, you are no longer driving by SSH — you must be **on the console**. Watch the GRUB menu, stop the countdown with any arrow key, highlight the current kernel, and press `e` to enter the per-entry editor.

**Reading it left to right:** `systemctl reboot` is a normal reboot; the menu is the same menu Lab 85 makes visible; arrow keys move the highlight; `e` edits the entry temporarily (the change only applies to this single boot — disk is not touched).

**The story:** The single biggest mistake on this task is **not being on the console**. SSH disconnects when the system reboots, and the boot loader is not network-accessible. On a hypervisor (libvirt, VMware, Proxmox, EC2 with serial console), you must connect to the VM's console before triggering the reboot.

**Expected output (on console):**

```text
                       GNU GRUB  version 2.06

  +----------------------------------------------------------------------------+
  | *Red Hat Enterprise Linux (5.14.0-362.el9.x86_64) 9.3 (Plow)               |
  |  Red Hat Enterprise Linux (5.14.0-284.30.1.el9_2.x86_64) 9.2 (Plow)        |
  |  Red Hat Enterprise Linux (0-rescue-...)                                   |
  +----------------------------------------------------------------------------+

  Use the ↑ and ↓ keys to change the selection.
  The selected entry will be started automatically in 5s.
  Press 'e' to edit the selected entry, 'c' for a command-line.
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl reboot` | Clean reboot via systemd |
| Arrow keys | Highlight a menu entry |
| `e` | Edit the highlighted entry for this boot only |
| `Esc` | Cancel the edit, return to menu |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Menu does not appear | `GRUB_TIMEOUT_STYLE=hidden` — set to `menu` in `/etc/default/grub` and regenerate |
| No arrow key stops the countdown | The serial console is not connected — switch to TTY0 or use IPMI |
| Cannot find a console | Use the hypervisor's "console" tab (libvirt: `virsh console <vm>`) |
| Wrong entry selected | Use ↑/↓ to pick the **current** kernel, not the rescue entry |

---

### Task 3 — Append `rd.break` to the kernel line and boot the edited entry

**Purpose:** Inside the GRUB editor, navigate to the `linux` (or `linuxefi`) line, append ` rd.break` to its end, and boot the entry with `Ctrl+x`.

```text
Inside the GRUB editor:

  load_video
  set gfx_payload=keep
  insmod gzio
  linux ($root)/vmlinuz-5.14.0-362.el9.x86_64 root=/dev/mapper/rhel-root ro \
        crashkernel=1G-4G:192M ... rhgb quiet                                <-- this line
  initrd ($root)/initramfs-5.14.0-362.el9.x86_64.img $tuned_initrd

Edit it:
  1. Arrow ↓ to the `linux` line.
  2. End-of-line (End key, or arrow-right to end).
  3. Type a space, then  rd.break
  4. Resulting line ends:    ... rhgb quiet rd.break
  5. Press Ctrl+x to boot this entry (F10 also works).
```

After `Ctrl+x`, the kernel boots and the initramfs halts. You will see:

```text
[  OK  ] Started Switch Root.
Generating "/run/initramfs/rdsosreport.txt"

Entering emergency mode. Exit the shell to continue.
Type "journalctl" to view system logs.
You might want to save "/run/initramfs/rdsosreport.txt" to a USB stick or /boot
after mounting them and attach it to a bug report.

switch_root:/#
```

**Human-Readable Breakdown:** Inside the entry editor, the kernel boot line is the one starting with `linux` (UEFI uses `linuxefi`, BIOS uses `linux16` on some older versions — same idea). Append a single space and then `rd.break` to the very end of that line, then `Ctrl+x` to boot only this entry. The edit is **not saved to disk** — the next normal reboot will not have `rd.break`.

**Reading it left to right:** `rd.break` is a dracut parameter (read by the initramfs, not the kernel). With no value, it defaults to halting at `pre-pivot` / `switch_root`. After `Ctrl+x`, GRUB hands off to the kernel; the kernel hands off to the initramfs; the initramfs sees `rd.break`, runs through its normal init up to the break point, and then drops to a shell.

**The story:** This is **the precise moment** that separates "I can recover any RHEL system" from "I have to call somebody." The `switch_root:/#` prompt is a recovery shell with `/sysroot` already mounted (read-only) — exactly the state you need.

**Expected output (on console):**

```text
switch_root:/#
```

**Switches**

| Token | Meaning |
|---|---|
| `linux` line | Kernel boot line in the entry editor |
| `rd.break` | Dracut parameter — halt before `switch_root` |
| `Ctrl+x` | Boot the (in-memory) edited entry |
| `F10` | Same as `Ctrl+x` on most consoles |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Ctrl+x` does nothing | Console keymap; try `F10` |
| Boot continues normally instead of halting | `rd.break` was misspelled or added to the wrong line |
| Drops to a different prompt like `(initramfs)` | You added `init=/bin/bash` instead — different procedure |
| Black screen, no prompt | The kernel panicked — pick the rescue entry instead |

---

### Task 4 — Remount `/sysroot` read-write, chroot, and reset the password

**Purpose:** From the dracut shell, make the real root writable, chroot into it, and run `passwd` to set a new root password.

```text
switch_root:/# mount | grep sysroot
sysroot on /sysroot type xfs (ro,relatime,seclabel,attr2,inode64,...)

switch_root:/# mount -o remount,rw /sysroot

switch_root:/# mount | grep sysroot
sysroot on /sysroot type xfs (rw,relatime,seclabel,...)

switch_root:/# chroot /sysroot

sh-5.1# passwd
New password: ****************
Retype new password: ****************
passwd: all authentication tokens updated successfully.
```

**Human-Readable Breakdown:** First, confirm `/sysroot` is mounted read-only (the default for `rd.break`). Remount it read-write. Verify the remount took effect. Enter the chroot, which makes the real root filesystem (with all its binaries) act as `/`. Run `passwd` — it reads `/etc/passwd`, `/etc/shadow`, and `/etc/pam.d/passwd` from the chroot, so it behaves exactly as if you were logged in normally as root.

**Reading it left to right:** `mount | grep sysroot` filters the mount table to the one we care about — `ro` means read-only. `mount -o remount,rw /sysroot` is a kernel `MS_REMOUNT|MS_RW` call. `chroot /sysroot` swaps `/` to `/sysroot` for the rest of the shell. `passwd` (no username = current user, which is root inside the chroot) prompts twice and updates `/etc/shadow`.

**The story:** This is **the recovery itself.** The previous tasks were the journey; this task is the work. Set a password you will remember — and that you will throw away at the end of the lab.

**Expected output (continued):**

```text
sh-5.1#
```

**Switches**

| Token | Meaning |
|---|---|
| `mount` (no args) | Print the current mount table |
| `mount -o remount,rw PATH` | Remount an already-mounted filesystem read-write |
| `chroot PATH` | Run a shell with PATH as new `/` |
| `passwd` | Set the current user's password |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mount: cannot remount, read-only filesystem` | The disk is genuinely read-only (e.g., readonly LUKS, snapshot) — fix lower-level issue |
| `chroot: failed to run command '/bin/bash': No such file or directory` | `/sysroot/bin/bash` missing or wrong arch — pick rescue media instead |
| `passwd: Authentication token manipulation error` | `/etc/shadow` is read-only (forgot remount) — go back one step |
| `passwd: Passwords do not match` | Re-run, type carefully (the prompt does not echo) |

---

### Task 5 — Flag SELinux for relabel, exit, and resume boot

**Purpose:** Create `/.autorelabel` so that SELinux restores the correct context on `/etc/shadow` (and the rest of the filesystem) on the next boot, then exit out of the chroot and the dracut shell to resume normal boot.

```text
sh-5.1# touch /.autorelabel

sh-5.1# ls -l /.autorelabel
-rw-r--r--. 1 root root 0 May 26 14:25 /.autorelabel

sh-5.1# exit
exit
switch_root:/# exit
exit
[  OK  ] Started Switch Root.
[  OK  ] Reached target Local File Systems.
...
*** Warning -- SELinux targeted policy relabel is required.
*** Relabeling could take a very long time, depending on file
*** system size and speed of hard drives.
.......... (5-15 minutes)
```

After relabel, the system reboots once more automatically and brings up the login prompt with the new password active.

**Human-Readable Breakdown:** `touch /.autorelabel` creates an empty file at the root of the real filesystem (you are still inside the chroot, so `/` is `/sysroot/` from the dracut shell's perspective). `exit` leaves the chroot. The next `exit` leaves the dracut shell — at which point the initramfs finishes its job and the kernel completes `switch_root`. Systemd then sees `/.autorelabel`, runs the full relabel, deletes the file, and reboots one more time.

**Reading it left to right:** Two `exit` commands — first out of the chroot, second out of the dracut shell. The autorelabel pass is automatic. The reboot after relabel is automatic. You do not press any more keys until the login prompt appears.

**The story:** **The autorelabel is the part nobody remembers the first time.** If you skip it, your new password is written to `/etc/shadow` with the wrong SELinux context, and SELinux denies the read on next login — root cannot log in, and you appear to have done the procedure wrong. The fix is to repeat the recovery and `touch /.autorelabel` properly. Save yourself the trip.

**Expected output (final login prompt):**

```text
Red Hat Enterprise Linux 9.3 (Plow)
Kernel 5.14.0-362.el9.x86_64 on an x86_64

host.example.com login: root
Password: ****************
Last failed login: ...
[root@host ~]#
```

**Switches**

| Token | Meaning |
|---|---|
| `touch FILE` | Create empty file (or update mtime) |
| `/.autorelabel` | Magic tag-file that triggers SELinux relabel at boot |
| `exit` | Leave the current shell |
| Two exits | First leaves chroot, second leaves dracut shell |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Cannot log in with the new password | `/.autorelabel` was forgotten — repeat the procedure |
| Relabel takes "forever" | Normal for a large root filesystem; do not interrupt |
| Boot loops | One of the exits dropped you into a different prompt — verify you typed `exit` twice |
| SELinux still complains after relabel | Boot once more; some contexts only settle on the second boot |

---

### Task 6 — Capstone & cleanup: complete the procedure, then **restore the original password**

**Task statement:** *"On a snapshotted RHEL 9 VM, recover root access without using installation media. Set the root password to `LabPass!2026Tmp`, ensure SELinux contexts are correct after the change, log in successfully, then restore the original password (or revert from snapshot) so the lab is non-destructive."*

**Purpose:** Run the full procedure end-to-end as a single contiguous drill, then explicitly clean up so the VM is left in its starting state.

```text
DRILL (no shell automation — this is a console procedure):

  1. Confirm snapshot exists (Task 1 prerequisite).
  2. sudo systemctl reboot
  3. Console: catch GRUB menu, highlight current kernel, press `e`.
  4. Console: navigate to the `linux ...` line, append `  rd.break` at end.
  5. Console: Ctrl+x to boot.
  6. dracut shell:
        mount -o remount,rw /sysroot
        chroot /sysroot
        passwd
            <new password: LabPass!2026Tmp>
            <retype:       LabPass!2026Tmp>
        touch /.autorelabel
        exit
        exit
  7. Wait for SELinux relabel + auto-reboot.
  8. Log in as root with LabPass!2026Tmp.
```

After login, **verify** the procedure from the running system:

```bash
sudo whoami
sudo passwd -S root
sudo ls -lZ /etc/shadow
sudo ls -l /.autorelabel 2>/dev/null || echo "autorelabel consumed: ok"
sudo dmesg | grep -i -E 'autorelabel|relabel' | head -n 3
```

**Human-Readable Breakdown:** The drill is **the same five-minute procedure** you ran in Tasks 2–5, executed as a continuous flow. The post-boot verification confirms four things: you are root, the password was changed today, the `/etc/shadow` context is `shadow_t`, and the relabel ran (which deletes `/.autorelabel`).

**Reading it left to right:** Each verification is one line. `passwd -S root` shows the current change date (today). `ls -lZ /etc/shadow` shows the correct SELinux context. The absence of `/.autorelabel` confirms relabel happened. The `dmesg` line is informational.

**Layer stack you built:**

```text
GRUB menu      <- interrupted with `e`
   │
   ▼ append `rd.break` to the linux line, Ctrl+x
   │
dracut shell   <- switch_root:/#
   │
   ▼ remount rw, chroot
   │
chroot /sysroot
   │
   ▼ passwd ; touch /.autorelabel
   │
exit exit      <- resume boot
   │
   ▼ SELinux relabel
   │
normal login prompt with new password
```

**The story:** This is **the canonical RHCSA recovery answer**. It is timed at five minutes by experienced admins. Practice it three times on a disposable VM until the drill is reflex.

**Expected verification output:**

```text
root
root PS 2026-05-26 0 99999 7 -1 (Password set, SHA512 crypt.)
-rw-------. 1 root root system_u:object_r:shadow_t:s0 1024 May 26 14:33 /etc/shadow
autorelabel consumed: ok
[    8.124] systemd[1]: Triggered SELinux autorelabel (will reboot when done).
```

**Cleanup**

```bash
# === OPTION A — restore the ORIGINAL password ===
# (Requires knowing the original; in a real recovery you would not.)
# In this lab, you set LabPass!2026Tmp during the drill. Restore the
# password to whatever it was before the lab started.
sudo passwd root
# Type the original password twice.

# === OPTION B — revert from snapshot (preferred for lab cleanliness) ===
# In the hypervisor / cloud panel, revert the VM to the snapshot taken
# in Task 1. This guarantees the password, /etc/shadow context, and
# autorelabel state are all back to baseline. This is the recommended
# cleanup for a lab environment because it removes any residual changes.

# Verify cleanup either way:
sudo passwd -S root
sudo ls -lZ /etc/shadow
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Locked out after the drill | Revert from snapshot — that is why Task 1 required one |
| `passwd: Authentication token lock busy` | Wait a minute (PAM lockout window) and retry |
| Cleanup `passwd` rejected by complexity policy | Adjust `/etc/security/pwquality.conf` temporarily, or set a stronger password |
| Snapshot revert leaves VM in inconsistent state | Take a fresh install if necessary — disposable VMs are cheap |

---

## 🔍 Root Password Recovery Decision Guide

```
You are locked out of root. Pick a path:
  │
  ├── "I have console access AND the system boots to GRUB"
  │       └── ✅ rd.break procedure (this lab)
  │
  ├── "I have console access but the system does NOT boot past GRUB"
  │       └── ✅ Boot from rescue media (Lab 89) and chroot /mnt/sysimage
  │
  ├── "GRUB is password-protected and I do not know the GRUB password"
  │       └── ✅ Boot from rescue media (Lab 89)
  │
  ├── "I am on a cloud provider — no console, only SSH"
  │       └── ✅ Use the provider's serial-console feature (AWS EC2 Serial Console,
  │           GCP Serial Console, Azure Serial Console) — same rd.break procedure
  │
  ├── "Root login is allowed but disabled with `usermod -L`"
  │       └── ✅ Not a password problem — `usermod -U root`
  │
  └── "Just want to add a new admin user, not change root"
          └── ✅ rd.break, chroot, useradd + usermod -aG wheel  (same shell)
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Confirm console access; snapshot the VM; capture `passwd -S root` and `ls -lZ /etc/shadow`
- [ ] 02 Reboot; interrupt GRUB; highlight current kernel; press `e`
- [ ] 03 Append `rd.break` to the `linux` line; `Ctrl+x` to boot; reach `switch_root:/#`
- [ ] 04 `mount -o remount,rw /sysroot`; `chroot /sysroot`; `passwd`
- [ ] 05 `touch /.autorelabel`; `exit` twice; wait for relabel + auto-reboot
- [ ] 06 Verify with `passwd -S root` and `ls -lZ /etc/shadow`; restore original password (or revert from snapshot)

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Forgot `touch /.autorelabel` | Cannot log in after recovery — looks like the procedure failed | Repeat the procedure; this time add the tag file |
| Forgot to remount `/sysroot` rw | `passwd: Authentication token manipulation error` | Remount, then chroot, then passwd |
| Tried over SSH (no console) | Cannot interrupt the GRUB menu | Use the hypervisor or cloud serial console |
| Added `rd.break` to the `initrd` line | Boot proceeds normally | Add to the `linux` line, not `initrd` |
| Did not take a VM snapshot | No rollback if anything goes wrong | Always snapshot before recovery drills |
| Used `init=/bin/bash` instead of `rd.break` | Different prompt, different procedure | `rd.break` is the modern, supported path |
| Pressed `Esc` after editing | Edit discarded | Press `Ctrl+x` or `F10` |
| Set a password the policy rejects | `passwd: Authentication token manipulation error` | Pick a password matching `pwquality` rules |
| Ran `passwd` outside the chroot | Sets the dracut-shell user's password, not the real root | Always `chroot /sysroot` first |
| Did not wait for SELinux relabel | Login still fails | Be patient on the first boot after relabel |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- This procedure is on the exam in some form. Practice on a disposable VM three times. Time yourself. Sub-five-minute is the goal. The graders just want a successful login as `root` with the new password.

**RHCE candidate**
- Build an Ansible playbook that enforces root password rotation across a fleet so manual recovery is rare. But document the manual procedure in your runbook — Ansible cannot recover a host it cannot log into.

**SRE / Platform interview**
- "How do you recover a locked-out RHEL VM on AWS?" → "AWS EC2 Serial Console plus the `rd.break` procedure. No need for rescue media." Bonus: explain that you would then rotate the IAM-bound SSH credentials and audit `/var/log/secure` for the original lockout cause.

**DevOps**
- Bake a `kickstart`-managed initial password into golden images, then rotate on first boot via cloud-init. The manual `rd.break` procedure is the break-glass when cloud-init fails.

**AI / MLOps**
- GPU compute nodes that drift from a central IAM should be recoverable via this procedure. Document the per-fleet console access method (IPMI / BMC / iDRAC / DRAC / hypervisor console).

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 85 — Modify GRUB Timeout | You need a non-zero timeout to interrupt the menu |
| Lab 86 — Enable Verbose Kernel Messages | Helps debug if the dracut shell fails to appear |
| Lab 87 — Generate New GRUB Config | Background on the entries `e`-editor edits |
| Lab 89 — Chroot into Rescue Filesystem | The alternative recovery path using install media |
| Lab 02 — Standard Error Redirection | Used when grepping post-boot verification commands |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
