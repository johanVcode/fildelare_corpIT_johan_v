# Uppgift 0 – Repo setup

## What I did
- Created the repo `fildelare_corpIT_johan_v` (the `_johan_v` suffix is how I name all my course repos).
- Added `.gitignore`, `reflections.md` and one `uppgift*.md` file per task.

## How the .gitignore was made
I generated the base with [gitignore.io](https://www.toptal.com/developers/gitignore) (Toptal) by
picking the tools I use, then added my own rules by hand at the bottom.

## Why it looks like this
- **Windows, macOS and Linux, all three.** I'm on Windows now, but I always include every OS. If I
  work on this repo from another machine later (a work laptop, a different OS), that system's junk
  files (`Thumbs.db`, `.DS_Store`, `*~` etc.) still never get committed.
- **Vagrant:** `.vagrant/` holds local VM state that only makes sense on my machine, and `*.box`
  files are huge VM images.
- **Ansible:** `*.retry` files are leftovers from failed runs.
- **VS Code:** personal editor settings and local history stay out; shared ones (`settings.json`,
  `extensions.json` etc.) are allowed back in with `!`.
- **nano:** `*.save` is what nano leaves behind when it can't save normally.
- **Secrets and keys (suggested by an LLM, I had forgotten them):** `.env`, `.vault_pass*`,
  `*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`. The point is that a careless `git add .` won't pick
  up a password or a private key by accident. `!*.pub` lets public keys through, since those are
  safe to share.

A nice side effect for this lab: the Linux rules also ignore `.nfs*` files, which NFS clients
create when a file is deleted while it's still open.

## LLM
- **The secrets and private-key rules** were suggested by an LLM. The generator doesn't add them,
  and I had forgotten them. I checked what each one matches before keeping it:
  - `id_rsa*`, `id_ed25519*`: the default file names of SSH private keys. RSA and Ed25519 are the
    two key types (signature algorithms).
  - `*.pem`, `*.key`: common file types for private keys and certificates (e.g. TLS).
- **This file:** drafted by an LLM from my own reasoning and my `.gitignore`, reviewed by me.

## My comment
A generator only covers the tools you pick, not your secrets. From now on I add the secrets block
myself in every repo. A .gitignore is one layer, not a guarantee: it only matches file names. A
secret-scanner like gitleaks would be the next layer.

While checking this I also learned that a public key isn't completely anonymous: its comment field
(often `username@hostname`) can leak a login name. So I went through my own `.pub` files and found
one to clean up.