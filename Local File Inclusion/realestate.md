## Title
Local File Inclusion - Real Estate CMS Media Loader

## Description
**Affected URL:** `https://realestate.pwnedbox.site/?view=gallery&media=`
Prestige Realty's property management portal exposes a media loading feature via the `media` parameter under the gallery view. The UI explicitly labels this as **"CMS Media Loader — Direct File Access"** — the parameter value is passed unsanitized directly to a file read operation. An unauthenticated attacker can supply `../` traversal sequences to read arbitrary files from the server filesystem. The raw payload is reflected back in the input field and in the file header below the viewer, confirming zero input sanitization. The loaded file is rendered inside a `<div class="mv-content">` block and tagged as **"CMS DOCUMENT"**.

## Steps to Reproduce
1. Navigate to `https://realestate.pwnedbox.site/?view=gallery` — observe the gallery page with **"CMS Media Loader — Direct File Access"** input.
2. Intercept the request in Burp Suite — identify the `media` parameter.
3. Enter a path traversal payload in the media input:

../../../../../../../../../../../../../../../../etc/passwd

4. Click **Load File**.
5. The server responds HTTP 200 — `/etc/passwd` contents are rendered in the media viewer, with the payload reflected in both the input field and the file subtitle. URL becomes:

https://realestate.pwnedbox.site/?view=gallery&media=../../../../../../../../../../../../../../../../etc/passwd

6. *(Burp Intruder — depth fuzzing):* All traversal depths from 3 onward return HTTP 200 with `/etc/passwd` content (response length ~17915–18108), confirming no depth restriction.

## POC (Proof of Concept)
<img width="1920" height="1025" alt="a" src="https://github.com/user-attachments/assets/3bf49701-beb8-45ca-aa22-dd3cd1002fc5" />
<img width="1920" height="972" alt="b" src="https://github.com/user-attachments/assets/fc403bc8-6f4f-4337-b23d-7b15f0943c56" />


## Impact
- Unauthenticated arbitrary file read — any internet user can read sensitive server files via a single URL change.
- `/etc/passwd` exposed; same vector reaches `.env`, `config.php`, and SSH keys — full credential compromise possible.
- If PHP `include()` is used, escalation to RCE via log poisoning is a realistic next step.

## Remediation
- Whitelist valid file identifiers server-side — never pass raw user input to file operations.
- Canonicalize with `realpath()` and jail to the intended directory before reading.
- Block `../`, `./`, and absolute paths at the input layer.
