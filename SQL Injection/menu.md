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
- Blind SQLi on a food delivery platform's menu management API — full database extraction possible character by character, exposing restaurant records, menu data, and potentially customer orders and payment info across all merchants.

## Remediation
- Parameterize `item_id` with a prepared statement — bind it as a typed integer, never interpolate into SQL.
- Reject non-integer values for `item_id` at input validation before the query executes.
