## Title
PageCraft - Modular CMS Landing Page & Hero Studio SSTI (Ruby ERB)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://erb.pwnedbox.site/
The PageCraft CMS site editor allows authenticated users to edit
landing page content fields (Announcement Bar, Hero Headline,
Subheadline, Primary Button Label, Hero Actions & Markup). These
field values are passed directly into a Ruby ERB template when
publishing to the live site, without sanitization or escaping.

ERB (Embedded Ruby) uses <%= %> for expression output and <% %>
for code execution. By injecting <%= 7*7 %> into multiple content
fields and clicking Publish, the value 49 is rendered on the live
site in all affected fields, confirming full SSTI across the
Subheadline, Hero Actions, and Announcement Bar fields.

## Steps to Reproduce
1. Log in to PageCraft at https://erb.pwnedbox.site/ as an
   authenticated user (Diane / Northbridge Logistics account).
2. Navigate to Site Editor → Home Page → Hero & Banner.
3. Inject the following ERB payload into the content fields:
   - Subheadline:
     Built for HVAC, plumbing, and electrical contractors
     running 5 to 100 trucks.<%= 7*7 %>
   - Primary Button Label:
     Start 14-day free trial<%= 7*7 %>
   - Hero Actions & Markup (textarea):
     [existing HTML markup]</div><%= 7*7 %>
4. Click "Publish".
5. The live site preview renders:
   - Hero Headline area:    "...one place.49"
   - Subheadline:           "...running 5 to 100 trucks.49"
   - Hero meta line:        "49" (standalone)
   - Announcement Bar:      "...annual team plans.49"
6. <%= 7*7 %> evaluated to 49 in all fields — Ruby ERB executed
   the expression server-side during template rendering.

## POC (Proof of Concept)
<img width="1920" height="983" alt="1" src="https://github.com/user-attachments/assets/abf03cac-1e77-4bed-9e35-c79ee82592dd" />
<img width="1918" height="983" alt="2" src="https://github.com/user-attachments/assets/30954f14-326b-4226-9f4a-6def22de32e4" />

## Impact
An attacker with CMS editor access can inject arbitrary Ruby ERB
expressions into any content field. These are evaluated server-side
during page publish/rendering. This can be escalated to full RCE
using backtick command execution (<%= `id` %>) or file read
(<%= File.read('/etc/passwd') %>), enabling complete server
compromise. Since the output is published to the live public-facing
site, injected content is also visible to all site visitors.

## Remediation
1. Never pass raw user input as ERB template source — treat all
   CMS field values as plain string data and render them with
   proper escaping (ERB::Util.html_escape or CGI.escapeHTML).
2. Use a logic-less template engine (e.g. Mustache) for user-
   controlled CMS content that does not support code execution.
3. Strip or reject ERB delimiters (<% and %>) at input validation
   before storing CMS field values.
4. Apply principle of least privilege — CMS editor accounts should
   not have the ability to publish raw template code to production.
