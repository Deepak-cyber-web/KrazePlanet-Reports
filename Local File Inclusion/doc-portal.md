## Title
Local File Inclusion - Documentation Portal Engine
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** `https://doc-portal.pwnedbox.site/?doc=&version=v2.4`
DocuSphere Portal loads documentation files via the `doc` parameter (e.g., `?doc=docs/user-guide.php&version=v2.4`). The parameter is passed directly to a dynamic file inclusion function — confirmed by two HTML comments in the response source: `Document Viewing Area (Dynamic File Includer)` and `Rendered Document Viewport (LFI Execution Gateway)`. No path sanitization or directory restriction is applied, allowing an unauthenticated attacker to supply `../` traversal sequences and read arbitrary files from the server filesystem. The secondary `version` parameter is also present in every request but does not block exploitation.

## Steps to Reproduce
1. Navigate to `https://doc-portal.pwnedbox.site/` and browse any documentation page — observe the URL pattern:

https://doc-portal.pwnedbox.site/?doc=docs/user-guide.php&version=v2.4

2. Intercept the request in Burp Suite.
3. Replace the `doc` value with a path traversal payload:

https://doc-portal.pwnedbox.site/?doc=../../../../../../../../../../../../../../../etc/passwd&version=v2.4

4. The server responds HTTP 200 — `/etc/passwd` contents are rendered inside the document viewport `<div class="doc-viewport">`.
5. *(Burp Intruder — depth fuzzing):* Fuzz `../` repetition count from 1 to 20 — all depths from 3 onward return HTTP 200 with `/etc/passwd` content (response length ~9704–10302), confirming no depth restriction exists.

## POC (Proof of Concept)
<img width="1920" height="1023" alt="a" src="https://github.com/user-attachments/assets/7ab88253-14e0-445b-bdd1-5803a8c382bb" />
<img width="1920" height="973" alt="b" src="https://github.com/user-attachments/assets/e0f578f6-4ef7-4062-843e-91862549bd10" />

## Impact
- **Unauthenticated arbitrary file read:** No login required — the `doc` parameter is fully open to manipulation by any internet user.
- **Source code & credential theft:** Targeting `docs/user-guide.php` path pattern suggests PHP source files are in scope — `config.php`, `db.php`, or `.env` files can be directly read to extract database credentials and API keys.

## Remediation
- **Whitelist valid document identifiers:** Map document names to file paths server-side (e.g., `['user-guide' => 'docs/user-guide.php']`) — never pass the raw `doc` value to any file operation.
- **Canonicalize and jail paths:** Resolve the final path with `realpath()` and enforce it falls strictly within `/var/www/docs/` before inclusion.
- **Block traversal sequences:** Reject inputs containing `../`, `..\`, or URL-encoded variants (`%2e%2e%2f`) at the input validation layer.
- **Disable dangerous PHP settings:** Set `allow_url_include = Off` in `php.ini` to prevent remote file inclusion as a chained escalation.
