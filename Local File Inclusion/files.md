## Title
Path Traversal - Basic

## Description
**Affected URL:** `https://files.pwnedbox.site/?file=`
The application is an "Enterprise Document Viewer" that accepts a `file` parameter to load and display files. The parameter is not sanitized, allowing an attacker to supply an absolute path (e.g., `/etc/passwd`) directly and read arbitrary files from the server filesystem outside the intended document directory.

## Steps to Reproduce
1. Navigate to `https://files.pwnedbox.site/`
2. Observe the file viewer accepts a `file` parameter — legitimate files like `Welcome Message`, `Latest News` are listed in the sidebar.
3. In the **File Access** input box, enter: `/etc/passwd`
4. Click **View File**.
5. The application responds with `File loaded successfully. ACCESS logged.` and displays the full contents of `/etc/passwd`.
   **URL in browser:** https://files.pwnedbox.site/?file=%2Fetc%2Fpasswd

## POC (Proof of Concept)
<img width="1920" height="973" alt="1" src="https://github.com/user-attachments/assets/e79d1dbe-d340-4e7b-a05f-9cf9b9f2cbb9" />

## Impact
- **System user enumeration:** Full `/etc/passwd` exposed — usernames, UIDs, home directories, and shell types are readable by any unauthenticated user.
- **Pivot to deeper reads:** Same vector can read `/etc/shadow` (if permissions allow), SSH private keys (`/home/user/.ssh/id_rsa`), app source code, and `.env` files containing DB credentials or API keys.
- **No authentication required:** The vulnerability is exploitable by any external attacker with no credentials.

## Remediation
- **Whitelist allowed files only:** Maintain a server-side map of permitted filenames; reject anything not in that list — never pass raw user input to filesystem calls.
- **Reject absolute paths and traversal sequences:** Block inputs containing `/`, `\`, or `..` before any file operation.
- **Canonicalize and jail:** Resolve the full path with `realpath()` and verify it starts with the intended base directory before reading.
- **Least privilege:** Run the web server process with a user that has read access only to the document directory, not the entire filesystem.
