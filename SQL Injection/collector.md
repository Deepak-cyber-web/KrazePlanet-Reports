## Title
Time-Based Blind SQL Injection in User-Agent Header (GSA / labs.data.gov)

## Description
**Affected URL:** `https://collector.pwnedbox.site/index.php?url=example.csv`  
**Vulnerable Parameter:** `User-Agent` (HTTP Request Header)
The application logs or processes the `User-Agent` header value and passes it unsanitized into a SQL query. Injecting a MySQL conditional time-delay payload into the `User-Agent` header causes a confirmed **~10 second response delay**, proving Time-Based Blind SQL Injection via an HTTP header — a vector commonly overlooked in security reviews since it lies outside standard form/URL parameter testing.

## Steps to Reproduce
1. Navigate to `https://collector.pwnedbox.site/index.php?url=example.csv`.
2. Intercept the GET request in Burp Suite → send to Repeater.
3. Replace the `User-Agent` header value with the payload:

Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z

4. Send — observe **10,443ms** response delay confirming blind SQL execution via the header.
5. *(Intruder):* Fuzz `User-Agent` with multiple time-based payloads — only single-quote + XOR + sleep variants trigger the delay.

## POC (Proof of Concept)
<img width="1918" height="997" alt="a" src="https://github.com/user-attachments/assets/17008ec5-3794-4acb-aefb-3e1b69beb906" />
<img width="1918" height="1027" alt="b" src="https://github.com/user-attachments/assets/ad27d89c-23d4-4e4a-a35b-bcc9c6d07126" />

## Impact
- **HTTP header injection bypasses standard WAF rules:** Most WAF configurations inspect URL parameters and POST body — `User-Agent` injection evades parameter-focused filters entirely, making this harder to detect and patch.
- **Government data platform:** labs.data.gov processes public datasets — SQLi here exposes internal database schema, logged user/session data, and potentially PII of platform users.
- 
## Remediation
- **Sanitize all HTTP headers before DB operations:** Treat `User-Agent`, `X-Forwarded-For`, `Referer` and other logged headers as untrusted input — parameterize any query that stores or looks up header values.
- **Use prepared statements:** Bind the `User-Agent` value as a string parameter — `INSERT INTO logs (ua) VALUES (?)` with bound param, never string interpolation.
- **Extend WAF coverage to headers:** Configure WAF rules to inspect and sanitize SQL injection patterns in all HTTP headers, not just query string and body parameters.
- **Handle DB exceptions gracefully:** Catch `mysqli_sql_exception` server-side — never let a bad query crash the response thread or return a zero-byte response to the client.
