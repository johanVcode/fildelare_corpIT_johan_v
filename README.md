# Fildelaren: CorpIT:s interna fildelning (NFS)

> CorpIT is phasing out Microsoft 365 for IT sovereignty. This repo replaces **OneDrive** with an
> internal file share that only exists on the company's own server: one Oracle Linux NFS server,
> two Linux clients, built with Vagrant and hardened step by step.

**Video:** [Watch on YouTube](https://www.youtube.com/watch?v=cR4xiPVPWXo) · **Slides (PDF):** [fildelaren-slides.pdf](fildelaren-slides.pdf)

## Översikt

```mermaid
flowchart LR
    subgraph host["Windows host: VirtualBox + Vagrant"]
        subgraph net["Host-only network 192.168.56.0/24"]
            S["corpit-vm101-server<br/>192.168.56.11<br/>NFS server<br/>/srv/nfs/share"]
            C1["corpit-vm102-client<br/>192.168.56.12<br/>/mnt/nfs/share"]
            C2["corpit-vm103-client<br/>192.168.56.13<br/>/mnt/nfs/share"]
        end
    end
    C1 -- "NFS 4.2, TCP 2049" --> S
    C2 -- "NFS 4.2, TCP 2049" --> S
```

Everyone works in **the same folder** on the server. Nothing is copied between machines: a file
saved on one client is on the server's disk, so the other client sees it right away
(**shared, not synced**).

| Uppgift | What | Status |
|---|---|---|
| [0](reflections.md) | Repo, `.gitignore`, reflections | ✅ |
| [1](uppgift1.md) | NFS server + 2 Linux clients, by hand | ✅ |
| [2](uppgift2.md) | 3 VMs with Vagrant | ✅ |
| [3](uppgift3.md) | Ansible (bonus) | _[TODO]_ |
| [4](uppgift4.md) | Samba to Windows (bonus) | _[TODO]_ |

## Snabbstart

**Needs:** [VirtualBox](https://www.virtualbox.org/) and [Vagrant](https://developer.hashicorp.com/vagrant/install) installed.

**1. Download the repo** (to wherever you want it):
```powershell
git clone https://github.com/johanVcode/fildelare_corpIT_johan_v.git
```

**2. Go into the `vagrant` folder.** Vagrant only works from the folder that holds the
`Vagrantfile` (the blueprint), so you must stand *inside* it first:
```powershell
cd <path-to-repo>\fildelare_corpIT_johan_v\vagrant
```
`<path-to-repo>` = where you saved it, e.g. `C:\Users\<you>\Documents`. Replace the whole
`<...>` part, brackets included.

**3. Build and log in:**
```powershell
vagrant up                            # builds (first time) or starts all 3 VMs
vagrant status                        # check: all 3 should say "running"
vagrant ssh corpit-vm102-client       # log in to a client
```
The NFS configuration itself is done by hand, step by step, in [Uppgift 1](uppgift1.md).

## Highlights

### 1. Three VMs from one file
![vagrant status: all three VMs running](images/01-vagrant-status.png)

One [Vagrantfile](vagrant/Vagrantfile) builds the server and both clients, the same way every
time (**Infrastructure as Code**). It only builds the machines; configuration is kept out of it
on purpose. Tested with `vagrant destroy` + `vagrant up`: identical result.

### 2. A locked-down owner for the share
![Server: IP, service account nfsshare, share permissions, SELinux](images/02-server-identity-account.png)

- `nfsshare` (UID/GID **996**) owns the share: a **service account** with no login, no home
  folder, no sudo and no group members. If it's ever abused, the damage stays small
  (**least privilege**).
- The share is `2770` (`drwxrws---`): owner and group only, and **setgid** gives every new file
  the group `nfsshare`. Oracle's tutorial uses `777`.
- SELinux stays **Enforcing** the whole time. A wrong label was fixed with `restorecon`, not by
  turning SELinux off.

### 3. Two locks: firewall + export list
![Server: exports, NFS versions, firewall zone](images/03-server-exports-versions-firewall.png)

| Lock | What it decides | How |
|---|---|---|
| 1. Firewall | Who can reach the NFS port at all | firewalld zone `nfs-clients`: only `.12` and `.13`, only service `nfs` |
| 2. Export list | Who may mount, and as which user | `/etc/exports.d/10-corpit-clients.exports`: `all_squash` → every client user becomes `nfsshare` (996) |

- **Only NFS 4.1/4.2** (`-3 +4 -4.0 +4.1 +4.2`). NFSv3 needs extra ports (rpcbind 111 + random
  ports); v4 uses one door: **TCP 2049**.
- I assume any machine could already be breached (**assume breach**), so each lock has to hold
  on its own (**defense in depth**).

### 4. It mounts itself, and it's really shared
![Client vm102: mount after boot; vm103 reads the file vm102 just wrote](images/04-client-mount-shared-demo.png)

**Top (vm102):**
- `uptime` 25 min, and the share is mounted: **fstab** mounted it at boot, with no manual step.
- Mount options `nosuid,nodev,noexec`: the share is storage only, nothing on it can run.
  `_netdev,nofail`: boot never hangs if the server is down.

**Bottom (vm103):** reads `demo.txt` seconds after vm102 wrote it.
- I'm `vagrant` (UID 1000) on vm102, but the file is owned by **996**: `all_squash` works.
- The single `1000` file is kept on purpose: it's the "before" evidence from a permission problem
  I fixed (details in [Uppgift 1 → Felsökning](uppgift1.md#felsökning)).

## Kända begränsningar
Things I saw and chose not to fix, because this is a lab, not production:

| Limit | Why it matters | In production I would |
|---|---|---|
| The share lives on the server's OS disk (`df` shows **32G**, the whole root disk) | Clients filling the share would fill the server's OS disk, and its services would stop | Give the share its own disk (or a quota) |
| `sec=sys`: the server trusts the client's IP | Anyone who can fake an IP on the network gets in | Make clients prove who they are (see note below) |
| The server can write to the share | The task requires it | Remove it: the server should only offer the storage |
| rpcbind still runs (blocked by the firewall); `cockpit` + `dhcpv6-client` open in firewalld | Unused doors | Mask rpcbind, remove the unused services |

**Make clients prove who they are:** the LLM suggested Kerberos for this. I don't know it well enough yet to
use it, so I would study it before trusting it in production. From what I understand so far, it
gives each client a tag so the server knows *who* it is, not just *where* it stands (its IP).
That reminds me of 802.1X, which I know from networking: you must be identified before you get in.

## Repo-struktur
```
├── README.md          ← you are here (highlights)
├── uppgift1.md        ← NFS by hand, every step + verification
├── uppgift2.md        ← Vagrant, block by block
├── uppgift3.md        ← Ansible (bonus)
├── uppgift4.md        ← Samba (bonus)
├── reflections.md     ← lessons, trade-offs, decisions
├── vagrant/Vagrantfile
├── ansible/
└── images/            ← screenshots used here
```

## LLM-användning
I used Claude (LLM) as a sounding board throughout. Where it contributed something concrete, it's
marked in that file's own "LLM-användning" section. This README was drafted with the LLM from my
own screenshots, commands and notes, then reviewed and edited by me.

---

>*"I don't claim to know everything there is about IT, but I can certainly share some knowledge."*
>
> Adapted from nuclear engineer Tyler. Folse, who says it about nuclear power.