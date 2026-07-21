# The Case for Integrating Mailosaur Into Our Email Stack

**Prepared by:** Email Development Team
**Date:** 21 July 2026
**Purpose:** Make the case for adopting Mailosaur as a core part of our MJML + Mailjet development workflow

---

## Executive Summary

We build and ship emails the same way teams built websites 15 years ago: write the code, send it to yourself, eyeball it, ship it. Every other part of our software stack has automated testing. Email does not. Mailosaur closes that gap — it lets us treat email like code: tested automatically, verified before it reaches a customer, and protected against regressions.

This is not about fixing a past incident. It is about how a modern email development team should operate going forward.

---

## The Problem: Email Testing Doesn't Scale the Way We Build Everything Else

| What we do for code | What we do for email |
|---|---|
| Automated unit/integration tests | None |
| CI checks before merge | None |
| Regression testing on every change | None |
| Consistent, repeatable QA | Manual, ad hoc, whoever remembers |

Every MJML template change, every new transactional flow, every campaign currently relies on a person manually sending a test email and looking at it — usually in one client, on one device, one time. That process:

- Does not catch rendering differences across Outlook, Gmail, Apple Mail, and dark mode
- Does not verify links, personalization tokens, or attachments actually work
- Does not test end-to-end flows (signup confirmations, password resets, OTP codes) — only that an email "looks fine"
- Provides no regression protection — a template that worked last month can silently break this month and nobody finds out until a customer does

As our email program grows — more templates, more transactional flows, more campaigns — this manual process becomes the bottleneck and the risk.

---

## Why This Matters to the Business

**Every broken email is a visible customer-facing failure.** Unlike a backend bug a customer never sees, a broken email — a dead link, a missing personalization token, a rendering glitch in Outlook, a password reset that doesn't arrive correctly — lands directly in a customer's inbox. There is no staging environment for that; the first person to notice is often the customer, not us.

**Transactional email failures have direct cost.** A broken password reset or confirmation email generates support tickets, lost signups, and abandoned purchases. These flows are high-stakes and currently have zero automated protection.

**Manual QA doesn't scale with velocity.** Every new template or flow adds to a growing pile of things someone has to remember to check by hand, every time, forever.

---

## What Mailosaur Gives Us

| Capability | How it fits our MJML + Mailjet workflow |
|---|---|
| Disposable test inboxes via API | Send real MJML-rendered emails through Mailjet to isolated test addresses — no personal inboxes, no polluting real contact lists |
| Real client/device rendering previews | See exact rendering across Outlook, Gmail, Apple Mail, mobile, and dark mode before a template ships |
| Automated link, image, and attachment validation | Catch a broken CTA or missing asset in CI, not after a campaign sends |
| SpamAssassin content analysis via API | Automated, repeatable content check as part of the build, not a manual one-off |
| CI/CD integration (Cypress, Playwright, Selenium) | Every MJML change gets tested automatically before merge — the same discipline we apply to application code |
| Automated OTP / magic link / confirmation link extraction | End-to-end test signup, password reset, and verification flows without a human in the loop |
| SMS testing | Covers OTP/MFA flows that pair with email, using the same framework |

This turns email QA from a manual chore into an automated gate — the same standard we already hold the rest of our codebase to.

---

## Comparison

| | Manual process (today) | Litmus / Email on Acid | Mailosaur |
|---|---|---|---|
| Client/device rendering previews | Yes (manual, slow) | Yes | Yes |
| Automated via API | No | No | **Yes** |
| CI/CD integration | No | No | **Yes** |
| Link / image / attachment checks | Manual | Partial | **Yes** |
| Content/spam scoring | Ad hoc | Limited | **Yes** |
| End-to-end flow testing (OTP, confirmation links) | No | No | **Yes** |
| SMS testing | No | No | **Yes** |
| Regression protection over time | None | None | **Yes** |

Litmus and Email on Acid are solid preview tools, but they are built for visual QA, not engineering-grade automated testing. They don't plug into CI/CD, and they don't test what happens after a link is clicked. Mailosaur is the only option in this comparison built for testing email as part of a software development lifecycle, not just previewing it.

---

## Return on Investment

**Time:** Manual "send and eyeball" QA is repeated on every template and every release, indefinitely, by a developer. Automated checks run in seconds, on every commit, without anyone remembering to do it.

**Risk reduction:** Regressions in rendering or broken flows get caught before a send, not after customers notice — protecting both customer experience and support load.

**Scalability:** As we add templates, flows, and campaigns, testing cost stays flat instead of growing linearly with manual QA effort.

**Consistency:** Every email gets the same rigor applied automatically, instead of quality depending on who tested it and how carefully.

---

## Implementation Plan

**Phase 1 — Pilot (2–3 weeks)**
- Integrate Mailosaur into our CI pipeline for MJML template builds
- Automated render check + link/image validation on every template pull request
- One end-to-end flow test (e.g., signup confirmation) built as a proof of concept

**Phase 2 — Expand**
- Extend automated testing to all transactional flows (password reset, receipts, notifications)
- Add spam-score checks as a standard pre-send gate for campaigns
- Add SMS/OTP flow testing where applicable

**Phase 3 — Standard practice**
- Every new template or flow ships with an automated test by default
- Manual QA becomes the exception, not the process

---

## Recommendation

Approve a Mailosaur trial to pilot automated MJML rendering checks and one end-to-end flow test in CI. This is a low-cost, low-risk way to validate the approach before expanding it across our full template and flow library.

Treating email like code — tested, automated, and protected against regressions — is a standard our engineering team already holds everywhere else. Mailosaur is how we bring email development up to that same bar.
