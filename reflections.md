# Reflektioner

## Uppgift 0
- No vim rules in `.gitignore`: I use nano. In an earlier repo, a vim pattern
  accidentally matched my `.sql` files, so I only add rules for tools I actually use.
- Added private keys and `.vault_pass*` beyond what was required: Vagrant and
  Ansible create keys that must never end up on GitHub.
- Repo name ends with `_johan_v` to keep the same naming convention as my other
  projects, so they're easy to find.

I picked virtIO for the network card because the VM knows it's virtual and talks directly to VirtualBox, instead of VirtualBox pretending to be a real Intel card. That makes it faster and lighter on the CPU. The driver is built into Linux, and I already use virtIO in my Proxmox homelab. This is called "paravirtualization"

## LLM-användning
- I used Claude as a sounding board: to test ideas, challenge my choices and explain
  concepts. The decisions, commands and tests are my own. Where an LLM contributed
  something more concrete, it is marked in that file.