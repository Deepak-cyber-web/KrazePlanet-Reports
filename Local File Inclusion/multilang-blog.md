## Title
Local File Inclusion - Multi-Language Blog CMS

## Description
**Affected URL:** `https://multilang-blog.pwnedbox.site/?lang=`
NexusCMS uses a `lang` parameter to load language/locale files for internationalization (EN, ES, DE, FR, AR). The parameter value is passed directly to a file inclusion function without sanitization, allowing an unauthenticated attacker to supply `../` traversal sequences and read arbitrary files from the server filesystem. The `/etc/passwd` contents are rendered at the top of the page before the CMS layout loads, confirming direct file inclusion.

## Steps to Reproduce
1. Navigate to `https://multilang-blog.pwnedbox.site/` — observe language switcher (EN, ES, DE, FR, AR) in the navbar.
2. Intercept a language switch request in Burp Suite — identify the `lang` parameter.
3. Replace the value with a path traversal payload:

https://multilang-blog.pwnedbox.site/?lang=../../../../../../../../../../../../../../../etc/passwd

4. The server responds HTTP 200 — `/etc/passwd` contents are rendered as raw text at the top of the page, before the HTML layout.
5. *(Burp Intruder — depth fuzzing):* All traversal depths from 3 onward return HTTP 200 with `/etc/passwd` content (response length ~13421–13753), confirming no depth restriction.

## POC (Proof of Concept)
<img width="1920" height="1016" alt="1" src="https://github.com/user-attachments/assets/77e71461-05b6-499c-9581-15429183d937" />
<img width="1920" height="978" alt="2" src="https://github.com/user-attachments/assets/0e5ef61c-65f7-418a-be1f-53f7e9ee5199" />

## Impact
- **Unauthenticated arbitrary file read:** No login required — exploitable by any internet user via a single URL change.
- **Credential & source exposure:** Same vector can read `.env`, `config.php`, or `wp-config.php` to extract DB credentials and API keys — leading to full application compromise.

## Remediation
- **Whitelist valid language codes only:** Accept only known values (`en`, `es`, `de`, `fr`, `ar`) and map them server-side to their locale files — reject anything not in the allowlist.
- **Never pass `lang` directly to file operations:** Resolve locale files from a fixed internal map, not from the raw parameter value.
- **Canonicalize and jail:** Use `realpath()` and assert the resolved path starts with the designated locale directory before any file read or include.
- **Input sanitization:** Strip or reject `../`, `..\`, and their URL-encoded forms (`%2e%2e%2f`) at the entry point.
