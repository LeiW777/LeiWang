---
name: "remote-host-safety"
description: "Host-safety red lines for any remote Linux machine reached by SSH, remote-dev or container exec: never modify /etc/fstab or persistent mounts, never alter, move or delete system files, drivers or kernel modules, and no destructive disk, partition, reboot or system-package operations without explicit user approval. Use before running any command on a remote host, whenever SSH 连接或登录远程机器, 挂载磁盘, 磁盘清理或扩容, fstab 修改 come up, and whenever a task appears to require touching low-level host files. Do not use for purely local Windows or workspace file edits."
---

<!-- Generated from .agents/skills/remote-host-safety/SKILL.md. Do not edit. -->

# Remote host safety

Read `.agents/skills/remote-host-safety/SKILL.md` and only the references needed
for the current task. The canonical skill owns the workflow.
