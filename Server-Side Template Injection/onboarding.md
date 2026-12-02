## Title
Server Side Template Injection on Name parameter during Sign Up process

## Description
**Affected URL:** https://onboarding.pwnedbox.site/
The Glovo registration form passes the user-supplied First Name field
directly into a server-side email template without sanitization. When
a new account is created, the welcome email subject and body are
rendered using a server-side template engine (Jinja2). Because the
First Name value is interpolated into the template without escaping,
an attacker can inject template expressions that are evaluated by the
engine on the server.

Injecting `{{7*7}}` in the First Name field results in the value `49`
appearing in the rendered email subject and body, confirming full SSTI.
The Last Name field and other fields are not rendered through the
template engine.

## Steps to Reproduce
1. Navigate to https://onboarding.pwnedbox.site/ and click "Sign up".
2. Enter the following in the registration form:
   - First Name: {{7*7}}asdf
   - Last Name: {{7*7}}asdf
   - Email: any valid email
   - Password: any
   - City: any
3. Click "Create account".
4. Observe the welcome email rendered on screen:
   - Subject: "49asdf, welcome to Glovo!" — {{7*7}} evaluated to 49
   - Body: "Hi 49asdf," and "Name: 49asdf {{7*7}}asdf"
5. Note: Last Name value is NOT evaluated — only First Name is
   interpolated into the email template, confirming the injection
   point is the First Name field in the welcome email template.

## POC (Proof of Concept)
<img width="1920" height="1028" alt="1" src="https://github.com/user-attachments/assets/6fda351c-5162-49c8-8500-cf2fb3144243" />
<img width="1920" height="981" alt="2" src="https://github.com/user-attachments/assets/af19a9fd-a2ab-4a3b-bdc3-5fda526447c3" />


## Impact
An attacker can inject Jinja2 template expressions into the First Name
field during registration. The expression is evaluated server-side
when the welcome email is rendered. This can be escalated beyond
detection payloads to achieve Remote Code Execution on the server
using Jinja2 RCE payloads (e.g. accessing __class__.__mro__ chains),
allowing full server compromise.

## Remediation
1. Never pass raw user input directly into template strings —
   always pass user data as template variables (context), not
   as part of the template source itself.
2. Sanitize and escape user-supplied values before interpolating
   them into any template context.
3. Use auto-escaping features of the template engine and avoid
   constructing dynamic templates from user input.
