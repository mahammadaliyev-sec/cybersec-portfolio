# Mr Robot CTF: WordPress Credential Brute-Force to Root via SUID Nmap

**Category:** Web (WordPress) / Brute Force / Linux Privilege Escalation | **Difficulty:** Medium | **Date:** December 2026
**Source:** [Mr Robot CTF (TryHackMe)](https://tryhackme.com/room/mrrobot) — based on the *Mr. Robot* TV series, a three-key boot2root room

## Overview

| | |
|---|---|
| **Target IP** | 10.81.132.145 |
| **Attacker IP** | Kali Linux (AttackBox) |
| **OS** | Ubuntu Linux |
| **Services** | SSH (22), HTTP (80), HTTPS (443) — WordPress 4.3.1 |
| **Goal** | Collect three keys hidden across the box, ending in a root shell |

This room is themed around the *Mr. Robot* TV series and its fictional "fsociety" hacker collective. The path to root combined `robots.txt` information disclosure, a WordPress credential wordlist built from leaked content, a brute-forced admin login, a theme-editor-based PHP web shell, and finally a classic SUID-binary privilege escalation via an outdated, interactive-mode `nmap`.

## Tools Used

`rustscan` • `gobuster` • `wpscan` • `searchsploit` / Metasploit • `hydra` • WordPress Theme Editor (authenticated RCE) • `nc` / `rlwrap` • Python `pty` module • offline hash cracking (`rockyou.txt`) • SSH • SUID enumeration (`find -perm -4000`) • legacy `nmap --interactive`

## Methodology

### 1. Network Reconnaissance

A `rustscan` sweep followed by its automatic `nmap` script phase identified three open ports: **22 (SSH)**, **80 (HTTP)**, and **443 (HTTPS)** — with the web service being the obvious entry point.

![rustscan identifying ports 22, 80, and 443](assets-mrrobot/screenshot-01.png)
*rustscan -a — SSH, HTTP, and HTTPS all open on the target*

### 2. Web Directory Enumeration

`gobuster` against the web root revealed a full WordPress installation (`wp-login.php`, `wp-content`, `wp-admin`, etc.), along with `license.txt`, `readme`, and — critically — `robots.txt`, which is rarely this interesting on a default install.

![gobuster directory enumeration revealing a WordPress site](assets-mrrobot/screenshot-02.png)
*gobuster — WordPress structure confirmed, robots.txt flagged for manual review*

### 3. robots.txt Disclosure — Wordlist and First Key

`robots.txt` is intended for search engine crawlers, but here it directly listed two sensitive filenames:

```
User-agent: *
fsociety.dic
key-1-of-3.txt
```

![robots.txt disclosing fsociety.dic and key-1-of-3.txt](assets-mrrobot/screenshot-03.png)
*robots.txt — discloses a custom wordlist (fsociety.dic) and the first flag file*

Fetching `key-1-of-3.txt` directly yielded the first key immediately, with no authentication required:

```
073403c8a58a1f80d943455fb30724b9
```

![key-1-of-3.txt retrieved directly from the web root](assets-mrrobot/screenshot-04.png)
*key-1-of-3.txt — Key #1 obtained via direct, unauthenticated access*

### 4. WordPress Fingerprinting

`wpscan` confirmed the installation was **WordPress 4.3.1** (released 2015, long unpatched) running the Twenty Fifteen theme, though its passive/aggressive user-enumeration scan found no usernames through the standard author-ID technique.

![wpscan identifying WordPress 4.3.1](assets-mrrobot/screenshot-05.png)
*wpscan — WordPress 4.3.1 fingerprinted; no usernames found via standard enumeration*

A quick `searchsploit` and Metasploit search for WordPress 4.3.1 returned no reliable unauthenticated remote code execution exploit for the core — meaning the realistic path forward was credential-based, using the `fsociety.dic` wordlist leaked via `robots.txt`.

![searchsploit / msfconsole search for WordPress 4.3.1 exploits](assets-mrrobot/screenshot-06.png)
*No clean unauthenticated RCE available for this WordPress version — pivoting to credential attack*

### 5. Username Discovery via the Login Form

Submitting a guessed username (`elliot` — a direct reference to the show's protagonist) to `wp-login.php` returned a WordPress-specific error that **confirmed the username was valid** while rejecting the password:

```
ERROR: The password you entered for the username elliot is incorrect.
```

![WordPress login error confirming "elliot" as a valid username](assets-mrrobot/screenshot-07.png)
*wp-login.php — WordPress's own error message leaks valid-username confirmation*

This behavior (different error text for an invalid username vs. an invalid password) was then used to script systematic username discovery with `hydra`, cycling the `fsociety.dic` wordlist through the username field against a fixed password and filtering on the "invalid username" string:

```bash
hydra -L fs-list -p test 10.81.132.145 http-post-form \
  "/wp-login.php:log=^USER^&pwd=^PASS^:F=Invalid username" -t 30
```

![Hydra brute-forcing the username field against wp-login.php](assets-mrrobot/screenshot-08.png)
*hydra — cycling fsociety.dic through the username field confirms valid accounts (e.g., elliot)*

### 6. Password Brute Force

With `elliot` confirmed as a valid WordPress username, `hydra` was re-run against the **password** field using the same cleaned wordlist, filtering this time on the password-specific failure message:

```bash
hydra -l elliot -P fs-list 10.81.132.145 http-post-form \
  "/wp-login.php:log=^USER^&pwd=^PASS^:F=The password you entered for the username" -t 30
```

This recovered a valid password after roughly 11,000 attempts:

```
[80][http-post-form] host: 10.81.132.145   login: elliot   password: ER28-0652
```

![Hydra successfully brute-forcing the WordPress admin password](assets-mrrobot/screenshot-09.png)
*hydra — password ER28-0652 recovered for the elliot account*

### 7. Authenticated Access and Attempted File Upload

The credentials `elliot` / `ER28-0652` logged into the WordPress Dashboard successfully as **"Elliot Alderson."**

![WordPress Dashboard accessed as Elliot Alderson](assets-mrrobot/screenshot-10.png)
*wp-admin Dashboard — authenticated access confirmed as the elliot/admin account*

A direct attempt to upload a PHP reverse shell (`reverse_shell.php`) through the Media Library was blocked by WordPress's built-in file-type filter:

```
"reverse_shell.php" has failed to upload due to an error
Sorry, this file type is not permitted for security reasons.
```

![Direct PHP file upload blocked by WordPress's MIME-type filter](assets-mrrobot/screenshot-11.png)
*Media upload of a .php reverse shell rejected — a straightforward filter bypass was needed*

### 8. RCE via the Theme Editor

As an administrator, WordPress's built-in **Theme Editor** (`Appearance → Editor`) allows direct, unrestricted editing of any PHP file inside the active theme — a legitimate feature that is also a well-known privilege-to-RCE pivot once admin access is obtained. A PHP reverse shell payload was pasted directly into the active theme's stylesheet/template file and saved:

![Editing a theme file directly to inject a PHP reverse shell payload](assets-mrrobot/screenshot-12.png)
*Theme Editor (Appearance → Editor) — PHP reverse shell written directly into a theme file, bypassing the upload filter entirely*

With a listener running beforehand, visiting the corresponding theme page triggered the payload and returned a shell:

```bash
rlwrap nc -lvnp 1234
```

```
connect to [192.168.138.162] from (UNKNOWN) [10.81.132.145] 43304
uid=1(daemon) gid=1(daemon) groups=1(daemon)
```

![Reverse shell received as the daemon user](assets-mrrobot/screenshot-13.png)
*rlwrap nc listener — reverse shell callback received, landing as uid=1 (daemon)*

### 9. Shell Stabilization and Local Enumeration

The raw reverse shell lacked a proper TTY. After confirming Python was available, a full PTY was spawned:

```bash
which python3 python
python3 -c 'import pty, readline; pty.spawn("/bin/bash")'
```

Enumerating `/home` revealed two user directories, `robot` and `ubuntu`. Inside `/home/robot`, two files were readable: `key-2-of-3.txt` (permission-locked to the `robot` user itself) and a world-readable `password.raw-md5`:

```
daemon@ip-10-81-132-145:/home/robot$ cat password.raw-md5
robot:c3fcd3d76192e4007dfb496cca67e13b
```

![Discovering robot's password hash in /home/robot/password.raw-md5](assets-mrrobot/screenshot-14.png)
*python3 pty.spawn stabilizes the shell; password.raw-md5 in /home/robot leaks an MD5 hash for the robot account*

### 10. Cracking the Hash and Pivoting to the robot User — Second Key

The MD5 hash `c3fcd3d76192e4007dfb496cca67e13b` was cracked offline against the `rockyou.txt` wordlist, recovering the plaintext password. This credential was then used to log in directly over SSH:

```
ssh robot@10.81.132.145
```

```
$ id
uid=1002(robot) gid=1002(robot) groups=1002(robot)
```

![SSH access obtained as the robot user](assets-mrrobot/screenshot-15.png)
*SSH login as robot succeeded using the cracked password, confirmed via id*

With a stable shell as `robot`, the second key (`key-2-of-3.txt`) was now readable from the home directory.

### 11. Privilege Escalation — SUID Nmap (Legacy Interactive Mode) — Root and Third Key

Standard SUID enumeration (`find / -perm -4000 2>/dev/null`) revealed `/usr/local/bin/nmap` carrying the SUID bit — a very old `nmap` binary (version 3.81) that still supports a long-deprecated **interactive mode** with a shell-escape feature (`!<command>`).

An initial `pkexec /bin/sh` attempt failed (the shell user was not authorized via Polkit), so the SUID `nmap` path was used instead:

```bash
/usr/local/bin/nmap --interactive
nmap> !sh
```

```
root@ip-10-81-132-145://# id
uid=0(root) gid=0(root) groups=0(root),1002(robot)
```

![SUID nmap's legacy interactive mode exploited for a root shell](assets-mrrobot/screenshot-16.png)
*nmap --interactive → !sh spawns a shell inheriting nmap's SUID-root privileges — full root achieved*

With root access, the third and final key (`key-3-of-3.txt`) was retrieved from `/root`, completing the room.

## Key Takeaways

- `robots.txt` should never be assumed private; here it directly leaked both a custom credential wordlist and a flag file with zero authentication required.
- WordPress's distinct error messages for invalid usernames vs. invalid passwords make username enumeration trivial unless explicitly hardened (e.g., with a generic "invalid credentials" message).
- Administrative features like the Theme Editor are functionally equivalent to arbitrary file write + RCE for any account with admin privileges — file-upload filters alone are not a complete mitigation once admin access is obtained.
- Legacy software kept around "just in case" (here, a decade-old `nmap` binary) can carry forgotten, dangerous functionality; an interactive shell-escape feature combined with a SUID bit is a direct path to root.

## Mitigation and Prevention

**Information disclosure**
- Never place sensitive files, wordlists, or flags in or referenced by `robots.txt`; treat it as fully public.
- Audit the web root regularly for any file unintentionally made web-accessible.

**WordPress hardening**
- Upgrade immediately from end-of-life WordPress 4.3.1 to a current, supported release.
- Normalize login error messages (e.g., always "Invalid username or password") to prevent username enumeration.
- Install a login rate-limiter / brute-force protection plugin (or enforce this at a WAF/reverse-proxy layer) and require strong, unique admin passwords.
- Restrict or disable the built-in Theme and Plugin Editors (`DISALLOW_FILE_EDIT` in `wp-config.php`) so that a compromised admin account cannot be trivially turned into RCE.
- Enforce MFA on all WordPress administrator accounts.

**Password storage**
- Never store password hashes in a world-readable file inside a user's home directory; restrict to `600` and root-only access where possible.
- Replace unsalted MD5 with a slow, salted algorithm (bcrypt, scrypt, or Argon2id) for any locally stored credentials.
- Rotate the `robot` account's password immediately; weak, dictionary-crackable passwords should be rejected at creation time via a password policy.

**SUID binary hardening**
- Remove the SUID bit from `nmap` and any other utility that does not strictly require it: `chmod u-s /usr/local/bin/nmap`.
- Replace outdated binaries; a 2006-era `nmap` (3.81) has no place on a modern production system regardless of SUID status.
- Periodically audit the system for SUID/SGID binaries (`find / -perm -4000 -o -perm -2000 2>/dev/null`) and cross-reference findings against [GTFOBins](https://gtfobins.github.io/).

**General hardening**
- Store password hashes with strong, salted algorithms (bcrypt/Argon2), and ensure no hash files are readable by unprivileged local accounts.
- Restrict `pkexec`/Polkit authorization lists to only the accounts and actions genuinely required.
- Monitor and alert on unexpected modifications to theme/plugin files and on `nmap`/other SUID binary executions in production environments.

## Conclusion

This room required no zero-day exploitation — every step relied on a well-known, independently documented weakness: an indexed `robots.txt`, WordPress's verbose login errors, an administrative feature abused for RCE, and a forgotten, overprivileged legacy binary. Fixing any single one of these (hiding the wordlist, normalizing login errors, locking down the Theme Editor, or removing the SUID bit from `nmap`) would have stopped the chain well short of root.
