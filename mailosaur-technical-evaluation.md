# Technical Evaluation: Mailosaur for Email QA & Testing

**Prepared by:** Email Development Team
**Date:** 21 July 2026
**Purpose:** Evaluate Mailosaur as an addition to our email testing workflow (MJML + Mailjet + CRM)

---

## Context

We recently spent significant time resolving a Microsoft IP blocklist incident caused by list hygiene and spam trap hits. That process exposed a related but separate gap: **we have no automated way to test email content, rendering, and flows before they go live.** Every template change and every transactional flow (double opt-in, password reset, receipts) is currently verified manually.

---

## Current State — Manual Testing Gaps

| Area | Current process | Risk |
|---|---|---|
| MJML template changes | Send to personal/team inboxes, eyeball rendering | Broken rendering ships to production; inconsistent across clients (Outlook vs Gmail vs dark mode) |
| Spam/content scoring | Occasional manual check via Mail-Tester | Not run consistently; not part of any deploy process |
| Double opt-in flow (new CRM logic) | Manually triggered and checked per release | No regression protection — a future ITDEV sync change could silently break confirmation emails and we won't know until complaints rise |
| Transactional emails (OTP, reset, receipts) | Manually triggered, visually checked | No automated verification that links/codes are extracted correctly |
| Regression testing | None | Same bugs can reappear release after release |

**Bottom line:** every safeguard we have is manual, one-off, and dependent on someone remembering to run it.

---

## What Mailosaur Adds

| Capability | Direct benefit to us |
|---|---|
| Unlimited disposable test inboxes | Test MJML/Mailjet sends without touching real inboxes or contact lists |
| Real email client/device previews (Outlook, Gmail, dark mode) | Catch MJML rendering breakage before send, not after complaints |
| SpamAssassin content/spam score via API | Automated pre-send content check — a real check on the "content quality" half of deliverability (list hygiene is the other half, already covered by our existing plan) |
| API + CI/CD integration (Cypress/Playwright/Selenium) | Turn manual QA into automated, repeatable tests that run on every template or flow change |
| Automated link/OTP extraction | Directly tests our double opt-in confirmation flow and any 2FA/reset flows end-to-end |
| Message search, retrieval, forwarding | Debug production-like scenarios without relying on personal inboxes |

---

## Business Case

**Cost of the status quo:**
- Manual QA takes developer time on every release with no guarantee of coverage
- Rendering bugs and broken flows are discovered by users/complaints, not before send
- No safety net for the double opt-in flow we just built — if ITDEV's sync changes break it silently, we're back to a hygiene incident
- Content-side spam signals are checked inconsistently, if at all

**What automation buys us:**
- Template and flow regressions caught in CI, before deploy — not after a customer complaint
- Consistent, repeatable spam-score checks on every send, not "when someone remembers"
- Direct regression coverage for the exact flow (double opt-in) that is central to our current remediation plan with Mailjet/Microsoft
- Reduced manual QA time per release, freeing developer time for actual template/feature work

---

## Comparison

| | Manual process (today) | Litmus / Email on Acid | Mailosaur |
|---|---|---|---|
| Client/device previews | Yes (manual) | Yes | Yes |
| Automated via API/CI-CD | No | No | **Yes** |
| Spam/content score | Ad hoc | Limited | **Yes (API)** |
| End-to-end flow testing (OTP, links, opt-in) | No | No | **Yes** |
| SMS testing | No | No | Yes |

Litmus and similar tools are strong for marketing preview QA. They do not cover automated flow testing or CI/CD integration — which is the actual gap we have.

---

## What Mailosaur Does Not Solve

To be transparent: Mailosaur does not replace anything in our Microsoft remediation plan. It does not monitor IP/domain reputation (SNDS, Postmaster Tools), validate list quality (ZeroBounce/NeverBounce), or manage CRM sync rules. It solves a **different, adjacent problem**: verifying what we send is correct before it goes out.

---

## Recommendation

Pilot Mailosaur on two concrete, low-risk items:

1. Automated render/spam-score check for MJML templates in CI, before merge
2. End-to-end test of the new CRM double opt-in confirmation flow

If the pilot demonstrates reduced manual QA time and catches at least one real issue, expand to transactional flows (password reset, receipts) and make pre-send checks a standard part of our release process.

**Ask:** Approval to trial Mailosaur (free/trial tier or lowest paid tier) for a 2–3 week pilot on the two items above, with a follow-up readout on results.
