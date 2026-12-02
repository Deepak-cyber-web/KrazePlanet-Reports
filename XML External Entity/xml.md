## Title
XML External Entity (XXE) via Employee Directory Search

## Description
**Affected URL:** https://xml.pwnedbox.site/index.php
The GlobalTech Employee Directory application accepts XML data in the
body of its search POST request (Content-Type: application/xml). The
server-side XML parser processes external entity declarations without
restriction, allowing an attacker to define a custom XML entity that
references local files using the file:// protocol.

By injecting a malicious DOCTYPE with an external entity into the XML
body, the attacker can read arbitrary files from the server. The file
contents are reflected back in the JSON response, making this a Classic
(in-band) XXE vulnerability.

## Steps to Reproduce
1. Log in to the GlobalTech application at https://xml.pwnedbox.site/
2. Navigate to the Directory tab and perform any employee search.
3. Intercept the POST request to /index.php in Burp Suite.
   The normal request body is:
   <?xml version="1.0" encoding="UTF-8"?>
   <search>
     <name>sarah</name>
     <department></department>
   </search>
4. Confirm Content-Type is application/xml — the app accepts XML input.
5. Replace the request body with the following XXE payload:
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE foo [ <!ENTITY payload SYSTEM "file:///etc/passwd"> ]>
   <search>
     <name>&payload;</name>
     <department>&payload;</department>
   </search>
6. Send the request. The response returns the full contents of
   /etc/passwd reflected in both the "name" and "department" fields
   of the JSON response.

## POC (Proof of Concept)
<img width="1910" height="1025" alt="a" src="https://github.com/user-attachments/assets/f7dfd331-46c6-4ada-9641-c437cd16da71" />
<img width="1920" height="1030" alt="b" src="https://github.com/user-attachments/assets/876455b2-39da-40da-8131-302212746b77" />

## Impact
An attacker can read arbitrary local files from the server by injecting
external entity references into the XML body. The full contents of
/etc/passwd were retrieved and reflected in the response. Further
exploitation could allow reading application source code, .env files,
database credentials, and SSH private keys stored on the server.

## Remediation
1. Disable external entity processing in the XML parser — set
   LIBXML_NOENT to false and do not load external subsets.
   In PHP: libxml_disable_entity_loader(true) (PHP < 8.0)
   or use LIBXML_NONET | LIBXML_NOENT flags on load.

2. Disable DOCTYPE declarations entirely if not needed by the
   application logic.

3. Use a JSON API instead of XML where possible — eliminates
   the XXE attack surface completely.
