# Uppgift 1 – NFS-server och Linuxklienter

## Översikt
CorpIT replaces OneDrive with an internal file share that only exists on the company's own
server. One Oracle Linux server shares a folder over **NFS 4.2**, and two Linux clients mount
it. Everyone works in the same folder: a file saved from one machine is immediately visible on
the others, because nothing is copied (shared, not synced).

| VM | IP | Role |
|---|---|---|
| corpit-vm101-server | 192.168.56.11 | NFS server |
| corpit-vm102-client | 192.168.56.12 | Client |
| corpit-vm103-client | 192.168.56.13 | Client |

Security in short: **two locks.** The firewall decides who can reach the NFS door at all, and
the export list decides who may mount the folder and as which user.

I build it this way because I always assume every device could already be breached
(**assume breach**). One lock is never enough, so each layer has to hold on its own
(**defense in depth**).

## Förutsättningar
- The three VMs from [Uppgift 2](uppgift2.md) (Vagrant + VirtualBox), box `oraclelinux/10`.
- Host-only network `192.168.56.0/24` (eth1 on every VM).
- SELinux in enforcing mode (`getenforce` → `Enforcing`), left on throughout.

## Server (corpit-vm101-server)

### 1. Uppdatera systemet
First we upgrade the system before we do anything so
kernel is fresh and we have less vulnerabilities

```bash
sudo dnf upgrade -y && sudo reboot
```
Verify:
```
$ uname -r
6.12.0-209.119.7.el10uek.x86_64
```

### 2. Installera paket
We install only the packages we need

- nfs-utils for NFS protocol for server/client
- nano text editor for the config files

```bash
sudo dnf install nfs-utils
sudo dnf install nano
```

### 3. Brandvägg
The Vagrant box ships with firewalld installed but **disabled** (not uninstalled), so we
enable and start it.

```bash
sudo systemctl enable --now firewalld
sudo systemctl status firewalld
```
On the server, firewalld logged `Permission denied` on its log file: the file had the wrong
SELinux label. `restorecon` puts back the correct label without turning SELinux off.

```bash
ls -Z /var/log/firewalld
sudo restorecon -v /var/log/firewalld
sudo systemctl restart firewalld
```
Verify:
```
Loaded: loaded (...firewalld.service; enabled; preset: enabled)
Active: active (running) since Thu 2026-12-17 00:20:34 UTC
```

### 4. Tjänstekonto nfsshare
A dedicated service account owns the share. Every client user is mapped to it (step 7), so all
files end up with one owner. The account can't log in, has no home folder and no sudo: if it's
ever abused, the damage stays small (least privilege).

```bash
sudo useradd --system --user-group --no-create-home --shell /sbin/nologin nfsshare
```
| Flag | Why |
|---|---|
| `--system` | UID under 1000, the convention for service accounts |
| `--user-group` | Creates the group `nfsshare` too |
| `--no-create-home` | No home = no `.ssh/authorized_keys` or `.bashrc` to abuse |
| `--shell /sbin/nologin` | Logins are refused |

Verify:
```
$ id nfsshare
uid=996(nfsshare) gid=996(nfsshare)
```
The number **996** is used in the export (step 7).

I got the same idea from my podman setup and least privilege, and looked up if there is a
way to do it here as well.

### 5. Delad mapp
```bash
sudo mkdir -p /srv/nfs/share
sudo chown nfsshare:nfsshare /srv/nfs/share
sudo chmod 2770 /srv/nfs/share
```
- `/srv` = the standard place for data a server *serves*.
- `770` = owner and group get full access, everyone else nothing. (Oracle's tutorial uses
  `777`; that would let every local user on the server in.)
- `2` = **setgid**: new files in the folder always get the group `nfsshare`, whoever creates them.

Verify:
```
$ sudo ls -ld /srv/nfs/share
drwxrws---. 2 nfsshare nfsshare 123 Dec 17 00:34 /srv/nfs/share
```
The `s` in `rws` is the setgid bit.

### 6. NFS-versioner
Only NFS 4.1 and 4.2 are allowed. NFSv3 needs `rpcbind` (port 111) plus random ports, which are
hard to firewall. v4.x only uses **TCP 2049**. v4.0 is outdated, and RDMA needs hardware we
don't have. 4.1 is kept for older clients (same port as 4.2, no extra cost).

```bash
sudo cp /etc/nfs.conf /etc/nfs.conf.bak
sudo nano /etc/nfs.conf
```
Under `[nfsd]`, uncommented and set:
```
vers3=n
vers4.0=n
rdma=n
```
```bash
sudo systemctl enable --now nfs-server
```
Verify:
```
$ sudo cat /proc/fs/nfsd/versions
-3 +4 -4.0 +4.1 +4.2
```

Here the LLM suggested turning off v3 and v4.0. v3 uses extra ports (rpcbind on 111 plus
random ports), so turning it off leaves only one door: TCP 2049. I kept 4.1 next to 4.2 for
backward compatibility, so older clients can still connect. Our own clients use 4.2

### 7. Export
The export list is the **guest list**: which folder is shared, with whom, and as which user.
`/etc/exports` is left untouched; our rules live in their own file in the drop-in folder (the
name must end in `.exports`).

```bash
sudo nano /etc/exports.d/10-corpit-clients.exports
```
```
# Shared company folder (CorpIT)
# all client users are squashed to nfsshare (UID/GID 996)

### Who may connect ###

# 192.168.56.12 corpit-vm102-client
/srv/nfs/share 192.168.56.12(rw,sync,all_squash,anonuid=996,anongid=996,no_subtree_check)

# 192.168.56.13 corpit-vm103-client
/srv/nfs/share 192.168.56.13(rw,sync,all_squash,anonuid=996,anongid=996,no_subtree_check)
```
| Option | Means |
|---|---|
| `rw` | Read and write |
| `sync` | Write to disk before answering "saved" |
| `all_squash` | Every client user, even root, becomes one user |
| `anonuid/anongid=996` | That user is `nfsshare` |
| `no_subtree_check` | Skip an extra path check (recommended default) |

One line per client: removing a client = deleting two lines. `IP(options)` must be written
without a space; a space would give the options to everyone.

Saving the file changes nothing; it has to be loaded:
```bash
sudo exportfs -rav
```
Verify:
```
$ sudo exportfs -v
/srv/nfs/share 192.168.56.12(sync,wdelay,hide,no_subtree_check,anonuid=996,anongid=996,sec=sys,rw,secure,root_squash,all_squash)
/srv/nfs/share 192.168.56.13(sync,wdelay,hide,no_subtree_check,anonuid=996,anongid=996,sec=sys,rw,secure,root_squash,all_squash)
```

### 8. Brandväggszon nfs-clients
The firewall is the **first lock**: only the two clients can reach NFS at all. A new zone starts
empty (allows nothing). Clients are sent into it by source IP, and only the `nfs` service
(TCP 2049) is opened there. Everyone else lands in `public`, where NFS is closed.

```bash
sudo firewall-cmd --permanent --new-zone=nfs-clients
sudo firewall-cmd --permanent --zone=nfs-clients --add-source=192.168.56.12/32
sudo firewall-cmd --permanent --zone=nfs-clients --add-source=192.168.56.13/32
sudo firewall-cmd --permanent --zone=nfs-clients --add-service=nfs
sudo firewall-cmd --reload
```
- `--permanent` writes the rule to disk, `--reload` makes it live.
- Service name `nfs` instead of `--add-port=2049/tcp`: easier to read for the next admin.
- Only `nfs` (v4), not `nfs3` / `mountd` / `rpc-bind`: those are v3's extra doors, and v3 is off.

Verify:
```
$ sudo firewall-cmd --get-active-zones
nfs-clients
  sources: 192.168.56.12/32 192.168.56.13/32
public (default)
  interfaces: eth1 eth0
$ sudo firewall-cmd --zone=nfs-clients --list-all
  sources: 192.168.56.12/32 192.168.56.13/32
  services: nfs
```

### 9. Servern skriver som nfsshare
The task requires files to be created from the server too. Clients are "demoted" to `nfsshare`
when they come in through NFS, but the server writes straight to its own disk and skips that.
So the server is demoted on purpose: it writes **as** the service account, and the normal
`vagrant` user has no access to the share at all.

```bash
sudo -u nfsshare touch /srv/nfs/share/coolfile_fromserver2.txt
echo "text" | sudo -u nfsshare tee /srv/nfs/share/notes.txt     # file with content
```
`sudo -u nfsshare` runs one command as that user. `nologin` only blocks logins, not this.

Verify (`vagrant` itself is locked out):
```
$ touch /srv/nfs/share/should_fail.txt
touch: cannot touch '/srv/nfs/share/should_fail.txt': Permission denied
```

comment: If this was a real service in a real production setup, I would never let the server touch
the NFS share. It would only offer the service. In short: least privilege.

## Klienter (corpit-vm102-client, corpit-vm103-client)
Same steps on both clients.

### 1. Uppdatera + brandvägg
```bash
sudo dnf upgrade -y && sudo reboot
sudo systemctl enable --now firewalld
```
A client only connects *out* to the server, so the default `public` zone (SSH in) is enough.
Verify:
```
$ systemctl status firewalld
Loaded: loaded (...firewalld.service; enabled; preset: enabled)
Active: active (running)
```

### 2. nfs-utils + monteringspunkt
`nfs-utils` contains `mount.nfs`, the tool the client uses to mount the share.
```bash
sudo dnf install -y nfs-utils nano
sudo mkdir -p /mnt/nfs/share
```
`-p` creates the parent folders and gives no error if they already exist.

### 3. Testmontering
Mount by hand first, to prove the connection before making it permanent.
```bash
sudo mount -t nfs -o vers=4.2 192.168.56.11:/srv/nfs/share /mnt/nfs/share
```
`-t nfs` = type, `-o vers=4.2` = exactly 4.2 (fails loudly instead of quietly falling back),
then **from** server:folder **to** local folder.

Verify:
```
$ findmnt /mnt/nfs/share
TARGET          SOURCE                        FSTYPE OPTIONS
/mnt/nfs/share  192.168.56.11:/srv/nfs/share  nfs4   rw,relatime,vers=4.2,...,hard,proto=tcp
```
Then unmount again, so the next step proves that fstab works on its own:
```bash
sudo umount /mnt/nfs/share
```

### 4. fstab
fstab is the list of things to mount at every boot. The line goes **after** `#VAGRANT-END`,
because Vagrant owns the block between BEGIN/END and may overwrite it.
```bash
sudo nano /etc/fstab
```
```
# NFS share: nosuid,nodev,noexec = least privilege (man 8 mount, man 5 nfs)
192.168.56.11:/srv/nfs/share  /mnt/nfs/share  nfs  vers=4.2,nosuid,nodev,noexec,_netdev,nofail  0 0
```
| Option | Means |
|---|---|
| `nosuid` | Programs on the share can't run with raised privileges |
| `nodev` | Device files on the share are ignored |
| `noexec` | Nothing on the share can be run as a program: storage only |
| `_netdev` | Wait for the network before mounting |
| `nofail` | If the server is down, boot anyway instead of hanging |

```bash
sudo systemctl daemon-reload
sudo mount -a
```
`daemon-reload` makes systemd re-read fstab. `mount -a` mounts everything in fstab, the same
way the boot does, so a mistake shows up now instead of at the next reboot.

Verify:
```
$ findmnt /mnt/nfs/share
/mnt/nfs/share  192.168.56.11:/srv/nfs/share  nfs4  rw,nosuid,nodev,noexec,relatime,vers=4.2,...
```
`nosuid,nodev,noexec` now show up: the mount comes from fstab.

### 5. Omstartstest
```bash
sudo reboot
findmnt /mnt/nfs/share
```
Verify: same `findmnt` output as above after the reboot, on both clients.

## Verifiering

**Clients write as `nfsshare`** (a normal user, no sudo):
```
$ touch /mnt/nfs/share/test_file_vm103.txt
$ ls -l /mnt/nfs/share
-rw-r--r--. 1 vagrant vagrant 0 Dec 14 06:43 coolfile_fromserver.txt
-rw-r--r--. 1     996     996 0 Dec 15 21:49 test_file_vm102.txt
-rw-r--r--. 1     996     996 0 Dec 15 23:11 test_file_vm103.txt
```
- vm103 sees vm102's file and the server's file: one shared folder.
- Files written by clients get owner **996** (`nfsshare`): `all_squash` works. The client shows
  a number because no user 996 exists there; NFS sends numbers, not names.

**Before/after: editing files the server created** (from vm102):
```
$ echo "edit test" >> /mnt/nfs/share/coolfile_fromserver.txt     # old: written as vagrant
-bash: /mnt/nfs/share/coolfile_fromserver.txt: Permission denied
$ echo "edit test" >> /mnt/nfs/share/coolfile_fromserver2.txt    # new: written as nfsshare
$ cat /mnt/nfs/share/coolfile_fromserver2.txt
edit test
```

**Final state on the server:**
```
$ sudo ls -l /srv/nfs/share
-rw-r--r--. 1 nfsshare nfsshare 10 Dec 17 00:42 coolfile_fromserver2.txt
-rw-r--r--. 1 vagrant  vagrant   0 Dec 14 06:43 coolfile_fromserver.txt
-rw-r--r--. 1 nfsshare nfsshare  0 Dec 15 21:49 test_file_vm102.txt
-rw-r--r--. 1 nfsshare nfsshare  0 Dec 15 23:11 test_file_vm103.txt
```
`coolfile_fromserver2.txt` is 10 bytes: the edit from vm102 landed on the server's disk.
The old `coolfile_fromserver.txt` is kept on purpose as before/after evidence.

The full demo (creating files from all three machines and seeing them everywhere) is shown in the video.

## Felsökning

**firewalld crashed after `dnf upgrade` on the server** (`Operation not permitted` from
nftables). Fixed by a reboot; never came back. The clients had no issue.
Possible causes (unconfirmed):
- firewalld/nftables were upgraded while running (on the clients firewalld was off): likely
- The box shipped with a broken state: possible
- Different kernel build (server 209.119.7, clients 209.119.7.1): unlikely

**`Permission denied` on `/var/log/firewalld`** on the server. `ls -Z` showed the generic label
`var_log_t`, but firewalld may only write to `firewalld_var_log_t`. Fixed with
`restorecon -v`, without turning SELinux off.
```
$ ls -Z /var/log/firewalld
unconfined_u:object_r:var_log_t:s0 /var/log/firewalld
$ sudo restorecon -v /var/log/firewalld
Relabeled /var/log/firewalld from unconfined_u:object_r:var_log_t:s0 to unconfined_u:object_r:firewalld_var_log_t:s0
```

**Clients couldn't edit files created on the server.** First the server user `vagrant` was
added to the group `nfsshare` so it could write. Those files got `vagrant:vagrant 644`, and the
clients (as `nfsshare`) could only read them. Fixed in server step 9: `vagrant` was removed
from the group (`sudo gpasswd -d vagrant nfsshare`), the folder got setgid (`2770`), and the
server now writes as `nfsshare`.

**`showmount -e` doesn't work** on the clients. Expected: it needs NFSv3/rpcbind, which are off.

## Källor
- ORACLE-BASE, *Linux Firewall (firewalld, firewall-cmd)*:
  https://oracle-base.com/articles/linux/linux-firewall-firewalld
- Oracle Linux tutorial, *Create an NFS Share*: https://docs.oracle.com/en/learn/ol-nfs/
- ArchWiki, *NFS* (client configuration, fstab): https://wiki.archlinux.org/title/NFS
- Man pages: `man 5 exports`, `man exportfs`, `man 5 nfs`, `man 8 mount`, `man 5 fstab`

## LLM-användning
I used Claude (LLM) as a sounding board throughout. Specifically:
- **NFS versions** (step 6): the idea to turn off v3 and v4.0 came from the LLM.
- **File ownership problem** (Felsökning): the LLM spotted that clients couldn't edit files
  created on the server, before I tested it.
- **`sudo -u nfsshare`** (step 9): the design (demote the server too, remove `vagrant` from the
  group) was mine; the command came from the LLM.
- **This document**: drafted with the LLM from my own commands, outputs and notes, then
  reviewed and edited by me.

I ran every command myself and verified the output. Firewall commands I looked up myself on
ORACLE-BASE.
