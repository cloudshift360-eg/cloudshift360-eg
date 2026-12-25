Hi, I'm Michael.

I work in IT infrastructure, cloud and security, mostly for financial services companies, and I automate the repetitive parts of it: running and hardening Microsoft 365 and Azure environments, setting up email authentication so a domain cannot be spoofed, wiring SIEM and SOAR so alerts get triaged instead of piling up, and writing n8n workflows that do the boring steps without anyone clicking through them.

## What is in here

Each repo does one thing and is meant to be used, not just read:

- [n8n-security-alert-triage](https://github.com/cloudshift360-eg/n8n-security-alert-triage) - a webhook comes in, duplicates are dropped, severity is set, a Teams alert goes out only when it matters, and every alert is logged to a Google Sheet.
- [dmarc-weekly-summary](https://github.com/cloudshift360-eg/dmarc-weekly-summary) - pulls DMARC aggregate reports and posts a weekly summary, so you can see who is sending as your domain.
- [form-to-crm-and-slack](https://github.com/cloudshift360-eg/form-to-crm-and-slack) - a form submission lands in the CRM and in a Slack channel at the same time, with no manual copying.
- [dmarc-spf-lint](https://github.com/cloudshift360-eg/dmarc-spf-lint) - an offline linter for DMARC and SPF records. Paste a record, get the syntax and policy problems with the reason for each. Standard library only, with unit tests.

Each README says what you have to fill in before it runs in your own environment, and what the workflow or script does not do. None of these have been run against a live client environment yet, and the READMEs say so where that matters.

## Working together

I take on DMARC and email authentication work, Microsoft 365 and Google SecOps / Chronicle SIEM setups, and n8n automation builds.

- Fiverr: https://www.fiverr.com/cloudshift360
- Upwork: https://www.upwork.com/freelancers/michaelzaka
