## Title
Time-Based Blind SQL Injection - `item_id` Parameter (Zomato for Business)

## Description
**Affected URL:** `https://menu.pwnedbox.site/index.php`  
**Vulnerable Parameter:** `item_id` (POST body)  
The `item_id` parameter in the `add_menu_item_tags` endpoint is passed unsanitized into a SQL query. Injecting a MySQL time-delay payload causes a confirmed **~10 second response delay**, proving Time-Based Blind SQL Injection. No WAF interference observed — Cloudflare present but bypass not required.

## Steps to Reproduce
1. Navigate to `https://menu.pwnedbox.site/` — Burger Palace restaurant dashboard.
2. Intercept a tag-adding action in Burp Suite — identify `item_id` in POST body.
3. Replace `item_id` value with:
   ```sql
   if(now()=sysdate(),sleep(10),0)
   ```
4. Send — observe **10,613ms** response delay confirming blind SQL execution.
5. *(Intruder):* Fuzz with multiple time-based payloads — only MySQL sleep payloads trigger delay.

## POC (Proof of Concept)
<img width="1918" height="1025" alt="b" src="https://github.com/user-attachments/assets/3db26ae7-40d8-4cf6-aa9c-077bc8ca595c" />
<img width="1918" height="1027" alt="a" src="https://github.com/user-attachments/assets/99c7d88a-9c0b-43f5-958c-4acc88098709" />

## Impact
- **Full database extraction:** Blind SQLi on `item_id` allows enumerating all tables and extracting data character by character — restaurant records, menu configurations, merchant credentials, and customer order history across all tenants are reachable.
- **Multi-tenant blast radius:** A single injection point in a shared restaurant platform compromises data for every merchant and customer on the platform, not just the attacker's own account.
- **No output needed:** Time-based blind technique requires no visible response data — exploitation works silently with zero noise in application logs beyond timing anomalies.
- **Credential theft → account takeover:** If the database stores merchant login credentials or session tokens, SQLi can extract them directly — enabling full account takeover for any restaurant on the platform.
- **Chained escalation:** Depending on DB user privileges, `INTO OUTFILE` or `LOAD_FILE()` can be used to read server files or write a webshell — escalating SQLi to RCE.

## Remediation
- **Prepared statements:** Replace raw SQL construction with parameterized queries — bind `item_id` as a typed integer using `mysqli_prepare()` and `bind_param('i', $item_id)`.
- **Strict integer validation:** Reject any `item_id` value that is not a pure positive integer at the API layer before it reaches the database — a single type check eliminates this class of injection entirely.
- **Principle of least privilege:** The database user executing this query should have no `FILE` privilege and no access to other schemas — limit blast radius if injection does occur.
- **WAF + anomaly detection:** Cloudflare is present but insufficient — implement query-level anomaly detection (e.g., slow query logging with alerting) to catch time-based probing in production.
- **Error handling:** Ensure database errors never surface to the API response — log server-side only.
