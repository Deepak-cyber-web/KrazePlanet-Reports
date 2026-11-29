## Title
Image Gallery File Inclusion

## Description
**Affected URL:** `https://archive.pwnedbox.site/?file=`
PixelVault, an image gallery application, uses a `file` parameter to serve image files (e.g., `?file=1.jpg`). The application performs no validation or restriction on the file type or path supplied, allowing an attacker to replace the image filename with an arbitrary absolute path and read any file accessible to the web server process — including sensitive system files.

## Steps to Reproduce
1. Navigate to `https://archive.pwnedbox.site/`
2. Observe the gallery loads images via the `file` parameter:

https://archive.pwnedbox.site/?file=1.jpg

3. Replace the image filename with an absolute path to a sensitive system file:

https://archive.pwnedbox.site/?file=/etc/passwd

4. The server returns the raw contents of `/etc/passwd` directly in the browser — no authentication required.

## POC (Proof of Concept)
<img width="1920" height="981" alt="1" src="https://github.com/user-attachments/assets/d65eb76d-1d61-4579-b824-d9792b1c94a9" />
<img width="1920" height="976" alt="2" src="https://github.com/user-attachments/assets/de656bd5-4ecd-4309-b84d-61829cbcbc59" />

## Impact
- **Arbitrary file read:** Any file readable by the `www-data` process is exposed — `/etc/passwd`, app source code, `.env` files, database configs, and SSH keys.
- **User enumeration:** `/etc/passwd` reveals all system usernames, UIDs, and home directories, aiding further attacks like brute-force or privilege escalation.

## Remediation
- **Whitelist allowed filenames:** Only permit known image filenames (e.g., `1.jpg`, `2.jpg`) matched against a strict allowlist — reject everything else.
- **Block non-image extensions and absolute paths:** Reject any input containing `/`, `\`, `..`, or non-image extensions at the application layer before any file operation.
- **Canonicalize and jail paths:** Resolve the absolute path with `realpath()` and enforce that it falls within the designated images directory (e.g., `/var/www/images/`).
- **Serve files via application logic, not direct path mapping:** Never pass raw user input to `fopen()`, `file_get_contents()`, or equivalent — use an internal file ID/index instead.
