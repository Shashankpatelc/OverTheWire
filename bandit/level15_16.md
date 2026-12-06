# Bandit – Level 15 → Level 16

## Level Goal
> Submit the password for the current level (`bandit15`) to port `30001` on `localhost` using SSL/TLS encryption to retrieve the password for `bandit16`.

## Commands / Concepts Used
* `ssh` – Connects securely to the remote server (`-p 2220` specifies the port)
* `cat /etc/bandit_pass/bandit15` – Reads the current level's password from its restricted password file
* `|` (Pipe) – Sends the password directly as standard input to the `openssl` client
* `openssl s_client -connect localhost:30001` – Establishes an SSL/TLS encrypted connection to `localhost` on port `30001`
* `-quiet` – Suppresses verbose SSL/TLS session and certificate output so only the server's response is displayed

## Walkthrough

1. **Connect to the level:**
   ```bash
   ssh -p 2220 bandit15@bandit.labs.overthewire.org
   ```
   Enter the password obtained from Level 14 → Level 15.

2. **Submit `bandit15`'s password over an SSL/TLS connection to port `30001`:**
   ```bash
   cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
   ```
   The service validates the password and responds with `Correct!` followed by the password for `bandit16`.

## Flag / Password
`[REDACTED]`

## Key Takeaways
* Standard `nc` (netcat) sends unencrypted plaintext and cannot complete an SSL/TLS handshake; `openssl s_client` acts like netcat with built-in TLS support.
* Adding `-quiet` (or `-ign_eof` when piping) keeps the output clean by hiding certificate chains and handshake metadata.
