# Uppgift 2 – Vagrant

## Översikt
Instead of clicking three VMs together by hand in VirtualBox, one file describes them:
the **Vagrantfile**. It's the blueprint, and Vagrant is the builder that reads it. Running
`vagrant up` builds the same three machines every time, on any PC with Vagrant and VirtualBox.
This is **Infrastructure as Code (IaC)**.

| VM | IP | Role |
|---|---|---|
| corpit-vm101-server | 192.168.56.11 | NFS server |
| corpit-vm102-client | 192.168.56.12 | Client |
| corpit-vm103-client | 192.168.56.13 | Client |

The Vagrantfile **only builds the machines**. Everything inside them (NFS, firewall, users) is
configured by hand in [Uppgift 1](uppgift1.md), and automated with Ansible in
[Uppgift 3](uppgift3.md).

## Förutsättningar
- Windows host with **VirtualBox** and **Vagrant** installed.
- Box `oraclelinux/10` (x86_64), Oracle's official box. Vagrant downloads it on the first
  `vagrant up`.

## Vagrantfile, block by block
The full file: [`vagrant/Vagrantfile`](vagrant/Vagrantfile).

### 1. Shared settings (all VMs)
```ruby
config.vm.box = "oraclelinux/10"
config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"
```
Which base image every VM is built from. `box_url` points to Oracle's own catalog, since the box
isn't on HashiCorp's default list.

```ruby
config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
    vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
end
```
| Line | What it does | Why |
|---|---|---|
| `vb.memory = 1024` / `vb.cpus = 1` | 1 GB RAM, 1 CPU per VM | The lab says the VMs may be weak. NFS is light work, and 3 × 1 GB leaves room on the host. |
| `--nictype2 virtio` | Network card 2 (the host-only network, `eth1`) uses **virtio** | The VM knows it's virtual and talks straight to VirtualBox instead of VirtualBox pretending to be a real Intel card. Faster and lighter on the CPU (**paravirtualization**). Same as in my Proxmox homelab. |

**Why one shared block:** I put these settings in the shared block so every VM gets them, instead of typing them again
and again. The teacher's template repeats the virtio line inside every VM block; here a new VM
gets it automatically and nobody can forget it. Clean code, fewer moving parts, less chance for
it to break (**DRY**, Don't Repeat Yourself).

```ruby
config.vm.synced_folder ".", "/vagrant", disabled: true
```
By default, Vagrant shares the project folder from my PC into every VM at `/vagrant`. I turned
it off for two reasons:
1. **NFS should be the only way files are shared.** Otherwise a file could appear on the VMs
   without NFS doing the work, and the test would prove nothing.
2. The project folder contains `.vagrant/`, which holds the **private SSH keys** for every VM.
   The VMs have no reason to see them.

### 2. The three machines
```ruby
config.vm.define "corpit-vm101-server" do |s|
    s.vm.hostname = "corpit-vm101-server"
    s.vm.network "private_network", ip: "192.168.56.11"
end
```
(Same block for vm102 → `.12` and vm103 → `.13`.)

| Line | What it does |
|---|---|
| `define` | The name Vagrant uses (`vagrant ssh corpit-vm101-server`) |
| `hostname` | The name inside the VM. Same as `define`, so there's only one name to remember. |
| `private_network` | Adds network card 2: a **host-only network**. The VMs and my PC can reach each other, the outside world can't reach in. |

**Two network cards per VM:**
| Card | Inside VM | Type | Used for |
|---|---|---|---|
| 1 | `eth0` | NAT (Vagrant's default) | `vagrant ssh`, internet (`dnf upgrade`) |
| 2 | `eth1` | Host-only, `192.168.56.0/24` | NFS traffic between the VMs |

**Naming convention:** the number follows the machine everywhere: `vm101` = `.11`,
`vm102` = `.12`, `vm103` = `.13`. One look at an IP tells me which VM it is.

## Köra det
From the `vagrant\` folder on the host:

| Command | What it does |
|---|---|
| `vagrant up` | Builds (first time) or starts all three VMs |
| `vagrant status` | Shows which VMs are running |
| `vagrant ssh corpit-vm101-server` | Logs in to a VM (Vagrant handles the key) |
| `vagrant halt` | Shuts down all VMs cleanly |
| `vagrant destroy` | Deletes the VMs (the Vagrantfile and the box stay) |

## Verifiering

**All three running:**
```
$ vagrant status
Current machine states:

corpit-vm101-server       running (virtualbox)
corpit-vm102-client       running (virtualbox)
corpit-vm103-client       running (virtualbox)
```

**Both network cards up, right IP on `eth1`** (on vm101):
```
$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.0.2.15/24 fd17:625c:f037:2:a00:27ff:fe6f:869a/64 fe80::a00:27ff:fe6f:869a/64
eth1             UP             192.168.56.11/24 fe80::2be9:8763:5f04:fb1a/64
```
`eth0` is Vagrant's NAT card, `eth1` is the host-only network with the IP from the Vagrantfile.

**The VMs reach each other** (from the server):
```
$ ping -c 5 192.168.56.12
5 packets transmitted, 5 received, 0% packet loss, time 4027ms
rtt min/avg/max/mdev = 0.640/0.925/1.123/0.159 ms

$ ping -c 5 192.168.56.13
5 packets transmitted, 5 received, 0% packet loss, time 4077ms
rtt min/avg/max/mdev = 0.512/0.810/1.040/0.176 ms
```
0 % packet loss to both clients, under 1 ms on average, and a low `mdev` (jitter), so the
connection is stable.

**Reproducible:** I ran `vagrant destroy` followed by `vagrant up`, and all three VMs came back
identical. That proves the Vagrantfile alone is enough to rebuild the environment.

## Designval
- **No provisioning in the Vagrantfile.** My first idea was to let Vagrant run a shell script
  that configures NFS too. I chose to keep the Vagrantfile to building machines only, and leave
  configuration to Ansible (Uppgift 3). Why: I want people to be able to run something when I'm
  gone, without stuff breaking just because they press buttons too many times. A shell script
  run twice can break things; Ansible is built to be safe to re-run (**idempotent**).
- **Kept Vagrant's SSH keys.** Vagrant replaces its public default key with a new random key per
  VM on the first boot, so I didn't need to make my own for this lab.
- **Guest additions warning** during `vagrant up` is ignored on purpose: it's only needed for
  synced folders, and those are turned off.
- **Habit: `vagrant halt` at the end of every session.** Headless VMs give no visual sign in
  Windows that they're running (unlike Proxmox's web UI), so they'd otherwise keep eating RAM.

## Källor
- Vagrant docs: Vagrantfile, multi-machine, private networks, synced folders
  (https://developer.hashicorp.com/vagrant/docs)
- Oracle's Vagrant boxes (https://oracle.github.io/vagrant-projects/boxes/oraclelinux/)
- VirtualBox manual, `VBoxManage modifyvm` (network card types)

## LLM-användning
- An LLM helped me understand the Vagrant syntax. Virtio was my own idea (from my Proxmox
  homelab).
- Honest note: I first missed that Vagrant stores private SSH keys inside `.vagrant/`. An LLM
  reminded me, and explained that anything in the repo folder can end up on GitHub unless it's
  ignored. That's why `.vagrant/` and key files are in `.gitignore`, and why the synced folder
  is off. Lesson: check what a tool writes into the project folder before the first commit.
- This document: drafted with the LLM from my own Vagrantfile, notes and reflections, then
  reviewed and edited by me.
