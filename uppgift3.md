# Uppgift 3 – Ansible (bonus)

## Översikt
In [Uppgift 1](uppgift1.md) I built the NFS server and the two clients by hand. Here **Ansible**
does the same job from one place: a playbook describes how every machine should look, and Ansible
makes it so. Running it again changes nothing if everything is already correct (**idempotent**).

My first playbook. The goal was not just to make it run, but to be able to explain every line.
That took longer than planned, because I wanted to understand every layer before moving on. When
I build something, I want it documented so well that even a blind person could run the servers.

| File | What it is |
|---|---|
| [`ansible/inventory.ini`](ansible/inventory.ini) | **Which** machines: names, IPs, SSH keys, grouped as `servers` / `clients`, plus settings shared by all (`[all:vars]`) |
| [`ansible/playbook.yaml`](ansible/playbook.yaml) | **What** to do: one play for the server, one for the clients |
| [`ansible/upgrade.yaml`](ansible/upgrade.yaml) | Placeholder for a future update playbook |

## Förutsättningar
- Control node: **WSL Debian** on the Windows host, `ansible` from apt (ansible-core 2.19,
  includes the `ansible.posix` and `community.general` collections).
- The three Vagrant VMs from [Uppgift 2](uppgift2.md) running.
- Vagrant's private keys copied into WSL `~/.ssh/corpit/` with `chmod 600` (keys on `/mnt/c` look
  world-readable to Linux and SSH refuses them). The keys are never in the repo (`.gitignore`).
- Each host key accepted once by hand (`ssh vagrant@<ip>` → yes).

### Testa anslutningen
```
ansible all -m ping -i inventory.ini
```
![Ping pong on all 3 VMs](images/07-ansible-ping-inventory-vars.png)

## Inventory
The inventory is the address book. INI format, because for a list of machines it is the easiest
to read:
```ini
[all:vars]
ansible_user=vagrant
ansible_python_interpreter=/usr/bin/python3

[servers]
corpit-vm101-server ansible_host=192.168.56.11 ansible_ssh_private_key_file=~/.ssh/corpit/vm101

[clients]
corpit-vm102-client ansible_host=192.168.56.12 ansible_ssh_private_key_file=~/.ssh/corpit/vm102
corpit-vm103-client ansible_host=192.168.56.13 ansible_ssh_private_key_file=~/.ssh/corpit/vm103
```
- The name is an alias; `ansible_host` is the real address.
- Settings that are the same for every machine live once in `[all:vars]` instead of being
  repeated on every line.
- I first had these settings in `group_vars/all.yaml`. But it's a small setup, and it fits easily
  in `inventory.ini`. I would only split it out if there were a lot of groups and settings;
  here a separate folder just spreads things out instead of keeping them organized.
- Make plays by the **job**, not one per VM.

## Playbooken, steg för steg
Every task describes a **state** ("the user exists with UID 996"), not a command. The module
checks first and only acts if something differs.

**Play 1: NFS server** (`hosts: servers`)
| Task | Module | Manual step it replaces (Uppgift 1) |
|---|---|---|
| Install `nfs-utils`, `firewalld` | `dnf` | `dnf install` |
| firewalld enabled + started | `systemd_service` | `systemctl enable --now firewalld` |
| Group `nfsshare` (GID 996) | `group` | `groupadd -r` |
| User `nfsshare` (UID 996, nologin, no home) | `user` | `useradd -r` |
| `/srv/nfs/share`, nfsshare:nfsshare, `2770` | `file` | `mkdir`, `chown`, `chmod` |
| `vers3=n`, `vers4.0=n`, `rdma=n` in `[nfsd]` | `community.general.ini_file` | editing `/etc/nfs.conf` in nano |
| Exports file for .12 and .13 | `copy` + handler `exportfs -ra` | nano + `exportfs -rav` |
| nfs-server enabled + started | `systemd_service` | `systemctl enable --now nfs-server` |
| Zone `nfs-clients`, sources .12/.13, service `nfs` | `ansible.posix.firewalld` | `firewall-cmd --permanent ...` + `--reload` |

**Play 2: NFS clients** (`hosts: clients`)
| Task | Module | Manual step it replaces |
|---|---|---|
| Install `nfs-utils`, `firewalld` + firewalld on | `dnf`, `systemd_service` | same as the server |
| `/mnt/nfs/share` mounted + in fstab | `ansible.posix.mount` (`state: mounted`) | `mkdir` + nano fstab + `mount` |

Small client, smart server: all the decisions (who, as whom, through which door) live on the
server. The client only plugs in.

**Handlers** only run when a task reports `changed`: a new exports file → reload the exports;
changed NFS versions → restart nfs-server. That is where "restart" belongs, not in a normal task
(a normal task with `restarted` would restart on every run).

## Körning och verifiering
```
ansible-playbook -i inventory.ini playbook.yaml --syntax-check   # grammar only
ansible-playbook -i inventory.ini playbook.yaml --check --diff   # dry run, shows what WOULD change
ansible-playbook -i inventory.ini playbook.yaml                  # real run
```
Before touching anything I saved a snapshot of all three hand-built VMs
(`vagrant snapshot save v01_handbuilt`), so the teacher can still see the manual work.

My first small playbook (packages only) proved idempotency early: the first run installed
`tree` (`changed=1`), the second run changed nothing (`changed=0`).

![First playbook: second run changed=0](images/05-ansible-ping-and-idempotent-run.png)

The first dry run showed **one** difference: two comment lines in the exports file. I changed the
playbook to match my hand-made file exactly. Result, against the hand-built VMs:

```
corpit-vm101-server : ok=12  changed=0  unreachable=0  failed=0  skipped=1
corpit-vm102-client : ok=4   changed=0  unreachable=0  failed=0  skipped=0
corpit-vm103-client : ok=4   changed=0  unreachable=0  failed=0  skipped=0
```
`changed=0` everywhere = the playbook describes exactly what I built by hand.

![PLAY RECAP, changed=0](images/06-ansible-play-recap.png)

## Vad jag lärde mig
- **Organize by job, not by machine.** My first idea was one file per VM (`host_vars/` with a
  file for each machine). That just repeats the same thing three times. Grouping (`servers`,
  `clients`) and one playbook with one play per group is the point of Ansible: describe it once,
  apply it to many.
- **Split by job:** *which* machines and how to reach them (inventory), *what to do* (playbook).
  Each file has one job, so each is small and easy to read. `group_vars/` is the tool for when
  the shared settings grow; with two lines, `[all:vars]` in the inventory was enough.
- **States, not commands.** Writing `command:` tasks for everything fights Ansible. A module
  (`user`, `file`, `firewalld`) checks before it acts, which is what makes reruns safe. A shell
  script would fail or repeat itself on the second run.
- **`present` vs `latest`, and updates.** "Always update" is still right, the question is *how*.
  An update can break a service (my own `dnf upgrade` in Uppgift 1 crashed firewalld). So the
  config playbook uses `present`, and updates belong in their own deliberate playbook, run when I
  decide, ideally tested first on a copy of production (staging).
- **Verify before changing:** `--check --diff` turned "I think it matches" into proof.

## Nästa steg (inte gjort)
- `upgrade.yaml`: a separate playbook for updates (`dnf` `name: "*"`, `state: latest`, reboot if
  needed). The file [`ansible/upgrade.yaml`](ansible/upgrade.yaml) is only a placeholder: I ran
  out of time before the deadline.
- Prove the playbook from zero: `vagrant destroy` + `vagrant up` + run → it should build the whole
  setup (`changed` the first time, `changed=0` the second).
- A "Managed by Ansible" header in managed files, so nobody edits them by hand (drift).
- Kerberos (`sec=krb5`) so the server can tell users apart.

## LLM-användning
I used an LLM (Claude, in Claude Code) as a sounding board: we went back and forth until I
understood what I was building. I asked for skeletons several times to learn the YAML/Ansible
syntax and to check that I was writing it correctly, but the goal was always to understand my
code deeply enough to explain every line.

**What the LLM wrote:** because of the deadline (23:59), everything below the marked comment in
`playbook.yaml` was written by Claude at my request: the firewall reload, sources and service, the
handlers and the whole client play. It used the values from my own Uppgift 1.
 
**How I checked it:** I went through every line with the LLM until I could explain it myself, and
verified the whole playbook against my hand-built VMs with `--check --diff` (`changed=0`).

## Källor
- Ansible docs, *Getting started* (inventory, playbooks):
  https://docs.ansible.com/ansible/latest/getting_started/index.html
- Module docs via `ansible-doc` (`ansible.builtin.user`, `file`, `copy`, `systemd_service`,
  `ansible.posix.firewalld`, `ansible.posix.mount`, `community.general.ini_file`).
