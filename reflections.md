# Reflektioner

## Uppgift 0
- No vim rules in `.gitignore`: I use nano. In an earlier repo, a vim pattern
  accidentally matched my `.sql` files, so I only add rules for tools I actually use.
- Added private keys and `.vault_pass*` beyond what was required (LLM-suggested, I had
  forgotten them): Vagrant and Ansible create keys that must never end up on GitHub.
- Repo name ends with `_johan_v` to keep the same naming convention as my other
  projects, so they're easy to find.

## Uppgift 1
- **Patched before building:** `dnf upgrade` + reboot before installing anything. A server should
  run current security fixes before it's exposed. Lesson learned the hard way: firewalld crashed
  after the upgrade until I rebooted (exact cause still unconfirmed). Upgrade → reboot → then build.
- **SELinux kept on:** firewalld logged `Permission denied` on `/var/log/firewalld`. I searched the
  error myself first: the file had the wrong SELinux label. Fixed with `restorecon`, not by turning
  SELinux off (`setenforce 0`), which is the common shortcut.
- **Only NFS 4.1/4.2 (LLM-suggested):** turning off v3 and v4.0 means NFS only needs one port, 2049.
  I would never have thought of this myself, but I understand why: fewer open doors.
- **Least privilege everywhere:** everyone who comes in through NFS is demoted to `nfsshare`
  (no login, no sudo, no home folder). Oracle's tutorial uses `chmod 777`; I used `2770` and a
  dedicated owner instead. Same pattern as the service accounts in my homelab.
- **The server writes too, but narrowly:** the task requires files from the server. In production I
  would never let the server write; its only job is to offer the storage. So the server writes as
  `nfsshare` on purpose (`sudo -u nfsshare`, LLM-suggested mechanism, my design idea), and `vagrant`
  is not in the group. Before/after kept as evidence (`coolfile_fromserver.txt` vs `...2.txt`).
- **Clients hardened too:** firewalld turned on (the box ships with it off), and I looked up the
  commands myself on oracle-base. Mount options `nosuid,nodev,noexec` found in `man 8 mount`, and
  `_netdev,nofail` so a client still boots if the server is down. Reboot-tested on both clients.
- **Known limits I chose not to fix:** the share sits on the server's OS disk (a full share can
  stop the server; in my Proxmox build I gave it its own disk), and the server only trusts a
  client's IP. In production I'd want clients to prove who they are, like 802.1X does on a network
  (the LLM pointed me to Kerberos for this).
- **What I learned about learning:** guides tell you what to type; man pages and docs tell you what
  exists and let you choose. I want to understand the whole chain before running a command, then
  repeat it until it sticks. I did vm103 mostly from memory.
- **Info leak I spotted myself:** even "access denied" tells an attacker the server exists.
  firewalld's default answers with REJECT; DROP stays silent. Outside the task, noted for
  production.
- **`vers=4.2` pinned on the clients:** the server allows 4.1 for older clients, but my clients
  ask for 4.2, so they fail loudly instead of quietly falling back to an older version.


## Uppgift 2
- I picked virtIO for the network card because the VM knows it's virtual and talks
  directly to VirtualBox, instead of VirtualBox pretending to be a real Intel card.
  That makes it faster and lighter on the CPU. The driver is built into Linux, and I
  already use virtIO in my Proxmox homelab. This is called "paravirtualization".
- I put virtIO in the top block of the Vagrantfile so every VM gets it, instead of
  typing it again and again. Clean code, fewer moving parts, less chance for it to
  break. A philosophy I try to follow, even if I sometimes make mistakes.
- Synced folder disabled: by default Vagrant shares the project folder from my PC
  into every VM at `/vagrant`. I turned it off so NFS is the only way files are
  shared, which proves the files really go through NFS. It also keeps the VMs away
  from the `.vagrant/` folder with the SSH keys.
- Naming convention: keeping it simple, with the same numbers everywhere
  (`vm101` = `.11`) for less confusion.
- Kept Vagrant's SSH keys: Vagrant replaces its public default key with a new random
  key per VM, so I didn't need to make my own.
- Verified: the server has the correct IP on `eth1` and can ping both clients with
  0% packet loss.
- `vagrant destroy` + `vagrant up` rebuilt all 3 VMs identically: proof the Vagrantfile is
  reproducible.
- No provisioning in the Vagrantfile: it only builds machines, configuration belongs in Ansible.
  I want people to be able to run it when I'm gone without things breaking because someone
  ran it twice (idempotent).

  ## Uppgift 3
- My main lessons are in [uppgift3.md → Vad jag lärde mig](uppgift3.md#vad-jag-lärde-mig).
- **`/srv`, not `/home`:** I first thought the share would be easier to find in the service
  account's home folder. But `/home` is for people who log in, and deleting the account
  (`userdel -r`) would delete the company's files with it. `/srv` is the standard (FHS) for data
  a server offers. A team agreement only lives in the heads of the people who made it; a standard
  is known by every new admin. Findability comes from documentation, not from bending the layout.
- **No automatic updates on the NFS server:** the whole office depends on it. Updates should be a
  decision, run in a planned window and tested first, which is why `upgrade.yaml` is kept separate
  from the config playbook.
- **The downside of Ansible:** it is just as fast at being wrong. One bad line hits every machine
  at once. That's why I always ran `--check --diff` first, and why the control node (which holds
  the SSH keys to every server) needs to be protected like the keys to the building.
- **Loops are my next step.** I understand what my playbook does, but I want to master `loop:`
  properly before I use it on my own.

## LLM-användning
- I used Claude as a sounding board: to test ideas, challenge my choices and explain
  concepts. I made the decisions and ran every command and test myself. Where an LLM
  contributed something more concrete (an idea or a command), it is marked in that file.