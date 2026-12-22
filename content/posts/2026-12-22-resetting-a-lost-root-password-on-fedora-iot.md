---
title: Resetting a lost root password on Fedora IoT
description: Brief documentation for posterity of how to do the recovery, since official docs fell a bit short of the goal.
date: 2026-12-22T19:32:18.582Z
preview: ""
draft: false
tags:
    - data recovery
    - homelab
    - selinux
categories:
    - Linux Fu
keywords:
    - Fedora IoT
    - selinux
    - root password
    - reset
---

I run my k3s setup from a Fedora IoT VM because I liked the idea of trying out an immutable system as a server. When I moved houses I left my old setup behind, and promptly forgot old passwords - yes, I know, shameful to be relying on passwords still.

Anyhow, the usual method of editing boot entries and changing the passwords needs a bit more work here due to selinux and the immutable filesystem. [The Fedora Atomic Desktop Documentation](https://docs.fedoraproject.org/en-US/atomic-desktops/troubleshooting/#_resetting_passwords_in_rescue_mode) gives most of the steps, but still missed a few. In my case, after performing the described actions, I'd log back into the system and found the new password I'd set not to be working at all.

## Full procedure

As per the docs, `e` on the boot entry to edit it, `CTRL+e` on the line beginning with `linux` to go to the end, and then add `enforcing=0 rw init=/bin/bash`. `CTRL+x` starts the modified boot entry (it does not get saved).

Then, once in the bash shell:

```bash
# We remount the filesystem as writable - this is the biggest step I was missing.
mount -o remount,rw /sysroot
mount -o remount,bind,rw /etc

# At this point, we do get selinux back on track:
mount -t selinuxfs selinuxfs /sys/fs/selinux
/sbin/load_policy

# Change the password
passwd root

# Then restore the selinux labels on the files passwd changed - the other missing step from the docs
/sbin/restorecon -v /etc/shadow /etc/passwd
sync
/sbmin/reboot -f
```

