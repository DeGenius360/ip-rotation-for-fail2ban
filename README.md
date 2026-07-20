# SSH Brute-Force IP Rotation Tool

A Bash-based SSH credential attack tool built for an authorised penetration
testing lab environment, designed to simulate a distributed brute-force
attack by cycling source IPs to evade `fail2ban` and similar NIDS/IPS
rate-limiting defences.

> **Lab use only.** Built and used exclusively against an isolated,
> intentionally vulnerable target in a controlled pentest lab as part of
> university coursework. Not intended, and not safe, for use against any
> system you don't own or have explicit written authorisation to test.
> Usernames and passwords in this repo are generic placeholders — see
> [Configuration](#configuration).

## Why I built this

During a grey-box penetration test of a simulated infrastructure (see my
[SoftCorp pentest write-up](#) — CV/portfolio reference), initial SSH
brute-force attempts against a target were rate-limited and blocked after
a handful of failed logins. Rather than accept the block, I wanted to
understand *why* naive brute-forcing fails against modern defensive
tooling, and build something that addresses it properly — source IP
diversity, graceful failure handling, and adaptive retry logic, rather
than just "try more passwords, faster."

## What it does

- **Source IP rotation across multiple subnets** — binds outgoing SSH
  attempts to a rotating pool of 170+ source addresses spread across
  four private IP ranges, so a `fail2ban`-style defence blocking one
  source IP doesn't stop the attack
- **Smart IP health tracking** — tracks each source IP's status
  (fresh / used / banned / timed out) and automatically skips banned
  IPs rather than wasting attempts retrying through a blocked address
- **Structured SSH interaction via `expect`** — parses connection
  outcomes (auth failure vs. connection refused vs. timeout vs. success)
  into distinct exit codes, so the tool can react differently to each —
  e.g. a "connection reset" means "this IP got banned, rotate", while
  "permission denied" means "keep the IP, try the next password"
- **Verified success detection** — on a positive result, runs `whoami`
  inside the session to confirm real shell access rather than treating
  a password prompt disappearing as success
- **Live pool health reporting** — warns when the fresh-IP pool runs low
  and reports a full breakdown (attempts, successes, IPs banned) at the
  end of a run

## What I learned

- **Naive brute-forcing is not the interesting part of this problem —
  evading rate-limiting defensively is.** Most tutorials stop at
  "loop over a wordlist"; the actual engineering challenge is handling
  partial failure gracefully across a distributed set of source
  addresses without the script grinding to a halt when defences kick in
- **Exit-code-driven state machines beat string matching.** Early
  iterations tried to parse SSH/expect output directly for control flow;
  moving to distinct exit codes per outcome (success / auth fail /
  network block / timeout) made the retry logic far more reliable
- **IP exhaustion is a real constraint, not just a config detail** —
  the pool health tracking and "reset non-banned IPs after a full cycle"
  logic exists because early runs silently died once every IP in the
  pool had been touched once

## Configuration

Before running against your own lab target, edit the top of the script:

```bash
TARGET="192.168.100.50"        # your lab target's IP
declare -a USERS=(...)          # your target's known/candidate usernames
declare -a TIER1_PASSWORDS=(...)  # your authorised assessment wordlist
declare -a SOURCE_IPS=(...)     # source IP pool matching your lab's subnet
```

The usernames and passwords committed here are generic placeholders —
swap them for your own authorised engagement's target list before use.

## Requirements

- Bash, `expect`, `sudo` (for binding additional source IPs via `ip addr add`)
- A lab network where you control routing/interfaces enough to bind
  multiple source addresses on one host

## Usage

```bash
chmod +x ip-rotation.sh
sudo ./ip-rotation.sh
```

Results (verified successful logins only) are written to
`successful_logins.txt`.