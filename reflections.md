# Reflektioner

## Uppgift 0
- No vim rules in `.gitignore`: I use nano. In an earlier repo, a vim pattern
  accidentally matched my `.sql` files, so I only add rules for tools I actually use.
- Added private keys and `.vault_pass*` beyond what was required: Vagrant and
  Ansible create keys that must never end up on GitHub.
- Repo name ends with `_johan_v` to keep the same naming convention as my other
  projects, so they're easy to find.

## Uppgift 2
- I picked virtIO for the network card because the VM knows it's virtual and talks
  directly to VirtualBox, instead of VirtualBox pretending to be a real Intel card.
## Uppgift 0
- No vim rules in `.gitignore`: I use nano. In an earlier repo, a vim pattern
  accidentally matched my `.sql` files, so I only add rules for tools I actually use.
- Added private keys and `.vault_pass*` beyond what was required: Vagrant and
  Ansible create keys that must never end up on GitHub.
- Repo name ends with `_johan_v` to keep the same naming convention as my other
  projects, so they're easy to find.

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

## LLM-användning
- I used Claude as a sounding board: to test ideas, challenge my choices and explain
  concepts. The decisions, commands and tests are my own. Where an LLM contributed
  something more concrete, it is marked in that file.