## Title
RCE via Filter Evasion — cat and ls Blocked

## Description
**Affected URL:** https://netmon.pwnedbox.site/
The PulseNet NOC application provides a "Run Diagnostics" feature that
accepts a hostname or IP address and runs a connectivity test. The input
field is vulnerable to OS command injection via semicolon chaining. The
application attempts to block dangerous commands (cat, ls, dir) using a
keyword filter, but the filter only matches exact command names and does
not account for shell quote injection, allowing the blacklist to be
trivially bypassed.

## Steps to Reproduce
1. Log in to PulseNet NOC at https://netmon.pwnedbox.site/
2. Navigate to Diagnostics from the left sidebar.
3. In the "Run Diagnostics" input, enter the following and click Run:
   ;env
4. Observe that full server environment variables are returned including
   DB credentials, SMTP password, and internal paths — confirming RCE.
5. Attempt to read a file using cat:
   ;cat /etc/passwd
6. Observe the error: "Command blocked: cat, ls, and dir are disabled
   on this system." — filter is active.
7. Bypass the filter using shell quote injection in the command name:
   ;c'a't /etc/passwd
8. Observe that the full contents of /etc/passwd are returned —
   the blacklist was bypassed.
9. Also confirmed with an alternative bypass using more:
   ;more /etc/passwd
   — also returns full /etc/passwd contents.

## POC (Proof of Concept)
<img width="1918" height="1002" alt="a" src="https://github.com/user-attachments/assets/38f7b883-779c-406b-a9d0-9eb365f09de0" />
<img width="1917" height="1000" alt="b" src="https://github.com/user-attachments/assets/1e20b7cd-c971-448c-b5f9-40381c91c9c0" />
<img width="1912" height="992" alt="c" src="https://github.com/user-attachments/assets/ba80faff-d459-4f2b-b1d9-5ce1fc15a9d0" />
<img width="1915" height="998" alt="d" src="https://github.com/user-attachments/assets/fe703cc9-83b4-4c06-90cb-bca97e2f0d95" />

## Impact
An attacker with access to the Diagnostics page can execute arbitrary
OS commands on the server. The filter is ineffective and trivially
bypassed. Demonstrated impact includes full environment variable
disclosure (DB credentials, SMTP password, internal paths) and
arbitrary file read. With unrestricted command execution, an attacker
could read all files on the server, pivot to internal services using
the leaked DB credentials, or establish persistence.

## Remediation
1. Never pass user input directly to a shell command. Use parameterized
   system APIs (e.g. exec with an argument array, not a shell string)
   so semicolons and other shell metacharacters have no effect.

2. Remove the keyword blacklist entirely — it provides no real security.
   Blacklists on command names are always bypassable via quoting,
   encoding, or alternative utilities.

3. Validate input strictly — for a host/IP field, only accept characters
   matching a hostname or IP regex and reject everything else.

4. Run the diagnostic process as a low-privilege user with no access
   to sensitive files or environment variables.
