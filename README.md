Hi, I'm Michael.

I work in IT infrastructure, cloud and security, mostly for financial services companies, and I automate the repetitive parts of it: running and hardening Microsoft 365 and Azure environments, setting up email authentication so a domain cannot be spoofed, wiring SIEM and SOAR so alerts get triaged instead of piling up, and writing n8n workflows that do the boring steps without anyone clicking through them.

## What is in here

Each repo does one thing and is meant to be used, not just read:

- [n8n-security-alert-triage](https://github.com/cloudshift360-eg/n8n-security-alert-triage) - a webhook comes in, duplicates are dropped, severity is set, a Teams alert goes out only when it matters, and every alert is logged to a Google Sheet.
- [dmarc-weekly-summary](https://github.com/cloudshift360-eg/dmarc-weekly-summary) - pulls DMARC aggregate reports and posts a weekly summary, so you can see who is sending as your domain.
- [form-to-crm-and-slack](https://github.com/cloudshift360-eg/form-to-crm-and-slack) - a form submission lands in the CRM and in a Slack channel at the same time, with no manual copying.
- [dmarc-spf-lint](https://github.com/cloudshift360-eg/dmarc-spf-lint) - an offline linter for DMARC and SPF records. Paste a record, get the syntax and policy problems with the reason for each. Standard library only, with unit tests.
- [dmarc-report-digest](https://github.com/cloudshift360-eg/dmarc-report-digest) - reads DMARC aggregate reports and shows which senders fail, so you know who breaks before you enforce a policy.
- [email-header-check](https://github.com/cloudshift360-eg/email-header-check) - reads a raw email header: the Received chain with hop delays, the SPF, DKIM and DMARC results, and the mismatches worth a second look.
- [failed-logon-triage](https://github.com/cloudshift360-eg/failed-logon-triage) - triages a failed-logon export for password spray, repeated failures per account, and a successful logon after a run of failures.
- [kql-lint](https://github.com/cloudshift360-eg/kql-lint) - lints KQL hunt queries for missing time filters, joins without a kind, and the other patterns that cost money or drop rows silently.
- [sentinel-identity-detections](https://github.com/cloudshift360-eg/sentinel-identity-detections) - six KQL queries for identity attacks: password spray, spray that worked, MFA fatigue, mailbox forwarding rules, OAuth consent grants and legacy auth.
- [siem-source-health](https://github.com/cloudshift360-eg/siem-source-health) - flags SIEM log sources that went silent, dropped, spiked or have gaps, from a CSV of event counts.
- [dkim-key-check](https://github.com/cloudshift360-eg/dkim-key-check) - reads a DKIM key record: the real key size from the DER, plus the flags that change how receivers treat your signatures.

Each README says what you have to fill in before it runs in your own environment, and what the workflow or script does not do. None of these have been run against a live client environment yet, and the READMEs say so where that matters.

## Working together

I take on DMARC and email authentication work, Microsoft 365 and Google SecOps / Chronicle SIEM setups, and n8n automation builds.

- Fiverr: https://www.fiverr.com/cloudshift360
- Upwork: https://www.upwork.com/freelancers/michaelzaka
