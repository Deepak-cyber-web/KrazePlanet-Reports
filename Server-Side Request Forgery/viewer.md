## Title
Source Code Viewer - Basic cURL SSRF via Webhook URL Parameter

## Description
**Affected URL:** https://viewer.pwnedbox.site/

The PulsePay application on viewer.pwnedbox.site allows users to register
webhook endpoints that the server contacts when payment events occur. The
`webhook_url` parameter in the "Send Test Event" feature is passed directly
to a server-side cURL request without proper validation or allowlist filtering.

This allows an attacker to supply arbitrary URLs — including internal
addresses and local file paths — causing the server to make requests on
behalf of the attacker. This is a Server-Side Request Forgery (SSRF)
vulnerability.

## Steps to Reproduce
1. Log in to the PulsePay application at https://viewer.pwnedbox.site/
2. Navigate to **Webhooks** from the left sidebar.
3. Click **Send Test Event** on any webhook or use the Send Test Event form.
4. Intercept the request in Burp Suite. The POST request is sent to
   https://viewer.pwnedbox.site/ with the body:
   webhook_url=request&event_type=payment.received&test_webhook=1
5. Replace the value of `webhook_url` with your Burp Collaborator URL:
   webhook_url=https://kd1268ptcmsrnxejihu94voxeokf85wu.oastify.com&event_type=payment.received&test_webhook=1
6. Forward the request. Observe DNS and HTTP hits in Burp Collaborator,
   confirming the server made an outbound request to the attacker-controlled URL.
7. Now replace `webhook_url` with a local file path:
   webhook_url=file:///etc/passwd&event_type=payment.received&test_webhook=1
8. Forward the request. The response in the PulsePay dashboard shows the
   full contents of /etc/passwd from the server.

## POC (Proof of Concept)
<img width="1920" height="1037" alt="2" src="https://github.com/user-attachments/assets/e6de1b21-a9e4-4ea0-b585-b918bf8f287a" />
<img width="1912" height="1040" alt="3" src="https://github.com/user-attachments/assets/fb58f31d-2566-4ef7-b559-ce91bce245f8" />
<img width="1919" height="1041" alt="4" src="https://github.com/user-attachments/assets/fc3a7379-2d03-4c7a-98f0-37e87f295646" />

## Impact
An attacker can read sensitive local files from the server using the
file:// protocol via the webhook_url parameter. In this lab, the full
contents of /etc/passwd were successfully retrieved, exposing all system
user accounts. This could be further used to read application config
files, SSH private keys, or other sensitive data stored on the server.


## Remediation
1. Block non-HTTP protocols — reject file://, gopher://, dict://, ftp://
   in any user-supplied URL field.

2. Validate webhook URLs against an allowlist — only accept HTTPS URLs
   pointing to public IP addresses.

3. Reject private/internal IP ranges after DNS resolution —
   block 127.0.0.1, 10.0.0.0/8, 192.168.0.0/16, 172.16.0.0/12.
