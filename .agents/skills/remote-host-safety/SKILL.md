---
name: remote-host-safety
description: "Host-safety red lines for any remote Linux machine reached by SSH, remote-dev or container exec: never modify /etc/fstab or persistent mounts, never alter, move or delete system files, drivers or kernel modules, and no destructive disk, partition, reboot or system-package operations without explicit user approval. Use before running any command on a remote host, whenever SSH 连接或登录远程机器, 挂载磁盘, 磁盘清理或扩容, fstab 修改 come up, and whenever a task appears to require touching low-level host files. Do not use for purely local Windows or workspace file edits."
---

# Remote host safety

User-set global red lines for every remote Linux host reached by SSH, remote-dev,
container exec on a remote machine, or any other remote execution path. They outrank
task goals, Skill workflows and efficiency arguments. When work seems to require a
violation, stop and report the need instead of acting; only an explicit,
change-specific user decision lifts a red line.

## Never touch, even with a plausible task reason

- `/etc/fstab` and persistent mounts: never edit, append, overwrite, truncate, delete,
  chmod, chown or reorder it, never add, comment out or rewrite its entries, and never
  persist a mount indirectly through systemd mount units, autofs or boot scripts.
  Reading it to understand current mounts is always allowed.
- System files and directories are read-only: `/etc` (systemd units, sudoers, sshd
  config and host keys, authorized_keys, crontabs, sysctl and resolver files), `/boot`
  (kernel, initramfs, bootloader), `/usr`, `/bin`, `/sbin`, `/lib*`, kernel modules and
  drivers, including NPU driver and firmware such as `/usr/local/Ascend/driver` and
  `/lib/modules`. No modification, deletion, move, rename, overwrite, truncation or
  permission and owner change, through any tool: editors, `sed -i`, `tee`, `>` or `>>`
  redirection, `chmod -R`, `chown -R`, `rsync --delete` into these paths.
- Destructive host operations: no `rm` against protected paths, no `dd of=` onto a disk
  or partition, no `mkfs`, `fdisk`, `parted`, `wipefs`, no partition-table or LVM
  changes, no forced `umount` of system mounts, no removing or downgrading kernel,
  driver or OS packages, and no `reboot`, `shutdown` or power actions unless the user
  explicitly requested that exact action.
- Disk cleanup may only delete files inside the task's own working directories. Never
  free space by deleting system files, `/var/log` content, package caches or any file
  whose owner is unclear. When space is insufficient, list the largest verified-safe
  candidates with sizes and let the user choose.

## Allowed without extra confirmation

- Read-only inspection anywhere: `cat`, `ls`, `grep`, `stat`, `df -h`, `du`, `lsblk`,
  `findmnt`, `mount` used for listing, `systemctl status`, `journalctl`, `dmesg`,
  `npu-smi info`, `free -h`.
- Ordinary task writes in task-owned locations: the task working directory, `/tmp`
  scratch, user home scratch, code, build artifacts, virtual environments, and logs
  the task itself created.
- Installing additional task-required packages inside a disposable task container is
  normal work; it never extends to removing or downgrading existing system components.
  Everything a container shares with its host keeps full protection: host bind mounts,
  device files under `/dev`, and the host's filesystems and mount table.

## When a red-line change seems required

Stop before the first command that would cross a line. Report what change is needed
(for example a new fstab entry, a driver install, a reboot), why the task needs it,
and the risk. The user applies it manually or approves that exact change explicitly.
A vague approval, a general "you decide", or "the task will fail otherwise" is a
report trigger, not an authorization, and an unconfirmed system change is never
batched into approved work.
