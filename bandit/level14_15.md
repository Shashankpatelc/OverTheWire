# Bandit – Level 14 → Level 15

## Level Goal
> Submit the password for the current level (`bandit14`) to port `30000` on `localhost` (`127.0.0.1`) to retrieve the password for `bandit15`.

## Commands / Concepts Used
* `cat /etc/bandit_pass/bandit14` – Reads the current level's password from its restricted password file
* `|` (Pipe) – Sends the output of `cat` directly as standard input to the next command
* `nc 127.0.0.1 30000` – Uses `netcat` (`nc`) to open a raw TCP connection to `localhost` (`127.0.0.1`) on port `30000`

## Walkthrough

1. **Connect to the level** (if not already logged in as `bandit14`):
   ```bash
   ssh -p 2220 bandit14@bandit.labs.overthewire.org
   ```
   *(Or use `ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org` from Level 13.)*

2. **Pipe `bandit14`'s password directly to the local service on port `30000`:**
   ```bash
   cat /etc/bandit_pass/bandit14 | nc 127.0.0.1 30000
   ```
   The service validates the password and responds with `Correct!` followed by the password for `bandit15`.

## Flag / Password
`[REDACTED]`

## Key Takeaways
* `nc` (netcat) is a versatile networking utility for reading from and writing to raw TCP/UDP network connections directly from the terminal.
* Piping (`|`) `/etc/bandit_pass/bandit14` straight into `nc` avoids manual copy-pasting and submits the password cleanly in a single command.
