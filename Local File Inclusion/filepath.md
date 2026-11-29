## Title
Path Traversal - File Download Parameter LFI (`filePathDownload`)

## Description
**Affected URL:** `https://filepath.pwnedbox.site/index.php?filePathDownload=`
The application exposes a file download endpoint via the `filePathDownload` parameter. The parameter value is passed directly to a file read/serve function without sanitization or path restriction. An authenticated user can supply `../` traversal sequences to read arbitrary files from the server filesystem — the response serves the raw file contents as plain text with no HTML wrapper, mimicking a direct file download. Cloudflare is present (confirmed via `Cf-Ray` and `NEL` response headers) but does not block the traversal payload.

## Steps to Reproduce
1. Identify the `filePathDownload` parameter at `https://filepath.pwnedbox.site/index.php`.
2. Intercept the request in Burp Suite — note the session cookie `PHPSESSID` confirming authenticated context.
3. Replace the parameter value with a path traversal payload:

https://filepath.pwnedbox.site/index.php?filePathDownload=../../../../../../../../../../../../../../../../etc/passwd

4. The server responds HTTP 200 — raw `/etc/passwd` contents are served as plain text directly in the browser with no page layout.
5. *(Burp Intruder):* All traversal depths return HTTP 200 (response length ~1662–1664 — raw file only, no HTML template), confirming no depth restriction.
   
## POC (Proof of Concept)
<img width="1920" height="1028" alt="a" src="https://github.com/user-attachments/assets/89f8901a-ac1a-47d3-81e0-c03e25c27802" />
<img width="1920" height="976" alt="b" src="https://github.com/user-attachments/assets/573fd8a8-dc59-489b-93d3-ebafb3542da5" />

## Impact
- Raw file download endpoint — attacker silently exfiltrates any server file (SSH keys, `.env`, DB configs) in a single request with no page noise.
- Cloudflare present but bypassed — security posture is misleading.

## Remediation
- Whitelist downloadable files by internal ID mapped server-side — never accept raw paths in a download parameter.
- Canonicalize with `realpath()` and jail to the designated download directory before serving any file.
