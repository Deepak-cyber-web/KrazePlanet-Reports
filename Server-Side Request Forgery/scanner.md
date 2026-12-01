## Title
Health Check Monitor - SSRF via Health Check URL Parameter

## Description
**Affected URL:** https://scanner.pwnedbox.site/
The PulseOps application provides a "Run Health Check" feature that probes
a user-supplied URL to test backend service connectivity. The `url` parameter
is passed directly to a server-side request without validating the destination
or restricting allowed protocols.

This is a Normal SSRF — the server's response is returned and displayed
directly in the Result section, allowing an attacker to read the full content
of internal resources and local files.

## Steps to Reproduce
1. Log in to PulseOps at https://scanner.pwnedbox.site/
2. Navigate to Services from the left sidebar.
3. In the "Run Health Check" section, enter any URL and click Check Now.
4. Intercept the request in Burp Suite. The POST request is sent to
   https://scanner.pwnedbox.site/ with the body:
   url=https://google.com&health_check=1
5. Observe that the full HTML response from Google is returned in the
   Result box — confirming this is Normal SSRF (response visible).
6. Replace the url value with your Burp Collaborator URL:
   url=https://4z4mssbdy6eb9h0341gtqfah086zusih.oastify.com&health_check=1
7. Forward the request. Observe DNS and HTTP hits in Burp Collaborator
   from IP 5.189.147.156 at 2026-12-01 05:53:39 UTC — SSRF confirmed.
8. Now replace url with a local file path:
   url=file:///etc/passwd&health_check=1
9. Forward the request. The full contents of /etc/passwd are returned
   in the Result section of the response.

## POC (Proof of Concept)
<img width="1916" height="1037" alt="c" src="https://github.com/user-attachments/assets/3d1f5083-eaa3-40c8-a178-a25fc47414bc" />
<img width="1912" height="1035" alt="a" src="https://github.com/user-attachments/assets/0de66bef-5dda-4dac-9994-59ca8875711f" />
<img width="1919" height="1035" alt="b" src="https://github.com/user-attachments/assets/83303240-0dfa-4221-89cb-d810714a3686" />


## Impact
This is a Normal SSRF — the server response is returned directly to the
attacker. An attacker can read sensitive local files using the file://
protocol. The full contents of /etc/passwd were retrieved, exposing all
system user accounts. The attacker can also probe internal services and
read their responses, since the result is fully visible in the application.

## Remediation
1. Block non-HTTP protocols — reject file://, gopher://, dict://
   in any user-supplied URL field.

2. Validate the url parameter against an allowlist of allowed public
   HTTPS destinations only.

3. After DNS resolution, block requests to private/internal IP ranges —
   127.0.0.1, 10.0.0.0/8, 192.168.0.0/16, 172.16.0.0/12.
