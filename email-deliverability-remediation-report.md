# Email Deliverability Remediation Report

**Prepared for:** Head of Department  
**Prepared by:** Email Development Team  
**Date:** 19 July 2026  
**Status:** Priority — Microsoft IP blocklist active

---

## Executive Summary

One of our Mailjet sending IPs is on the Microsoft blocklist following approximately 10 spam trap hits in one week. Mailjet has initiated a delisting request; Microsoft will only proceed once we demonstrate improved list hygiene and sending practices.

Our CRM (managed by ITDEV) is the source of all Mailjet contacts. While double opt-in exists for new registrations, historical and inactive contacts continue to sync into Mailjet — the likely source of trap hits.

This report outlines a remediation plan the Email team can lead, with defined ITDEV dependencies.

---

## Problem Statement

| Item | Detail |
|------|--------|
| **Issue** | Sending IP blacklisted by Microsoft (Outlook, Hotmail, Live) |
| **Trigger** | ~10 spam trap hits in one week |
| **Mailjet status** | Delisting request submitted; pending our corrective actions |
| **Business impact** | Reduced or blocked delivery to Microsoft-domain recipients |

**Spam trap types identified:** Pristine (anti-spam monitors), Recycled (abandoned addresses), Typo (e.g. gmal.com, hitmail.com).

---

## Root Cause Analysis

1. **CRM → Mailjet sync pushes all contacts** — including old, inactive, and pre–double-opt-in records.
2. **Double opt-in protects new signups only** — it does not retroactively clean historical CRM data.
3. **No engagement-based filtering** before sync — long-inactive addresses are a primary recycled-trap risk.
4. **Suppression loop gap** — unsubscribes, complaints, and bounces in Mailjet may not be blocking re-sync from CRM.

---

## Proposed Solution

### Phase 1 — Email Team (Immediate, Days 1–3)

Actions we can execute without CRM ownership:

| Action | Purpose |
|--------|---------|
| Pause marketing sends to Microsoft domains | Stop further reputation damage |
| Audit Mailjet lists and segments | Identify what is currently sendable |
| Export and run list validation | Remove invalid, typo, and high-risk addresses |
| Apply global suppressions in Mailjet | Unsubscribes, complainers, hard bounces |
| Remove inactive contacts (90+ days no engagement) | Reduce recycled-trap exposure |
| Resume sends to engaged-only segment | Small volume to confirmed active recipients |
| Notify Mailjet that remediation has started | Supports delisting request with Microsoft |

**List validation services (recommended):**

- [ZeroBounce](https://www.zerobounce.net/)
- [NeverBounce](https://www.neverbounce.com/)
- [BriteVerify](https://www.validity.com/briteverify/)

Use one provider to validate CRM/Mailjet exports before any re-send campaign.

---

### Phase 2 — ITDEV Coordination (Days 3–14)

Email team to request the following CRM sync changes:

| Requirement | Detail |
|-------------|--------|
| **Sendable-only sync rule** | Sync to Mailjet only if: double opt-in confirmed, not unsubscribed, not complained, not hard bounced |
| **Engagement filter** | Include only contacts with activity in last 90 days, or new opt-ins within 14 days |
| **Suppression feedback loop** | Mailjet webhook events (bounce, unsub, spam) → update CRM → block re-sync |
| **One-time historical purge** | Remove non–double-opt-in and inactive records from Mailjet sync scope |
| **Typo/invalid block at source** | Reject known bad domains at CRM registration and before sync |

Email team will provide: validation results, suppression lists, sync filter specification, and Mailjet webhook requirements.

---

### Phase 3 — Recovery & Ongoing Monitoring (All Providers)

| Action | Owner |
|--------|-------|
| Gradual volume ramp post-delist (engaged contacts only) | Email team |
| Pre-send validation on new list imports | Email team |
| Weekly deliverability review across ISPs | Email team |
| Monthly list hygiene audit | Email team |
| CRM sync rule enforcement | ITDEV |

**Deliverability monitoring toolkit (Gmail, Microsoft, Yahoo, Apple, and global):**

| Provider | Tool | What it monitors | URL |
|----------|------|------------------|-----|
| Gmail / Google Workspace | Google Postmaster Tools | Domain reputation, spam rate, auth, delivery errors | [postmaster.google.com](https://postmaster.google.com) |
| Microsoft | SNDS | IP reputation, complaints, trap hits | [SNDS Portal](https://sendersupport.olc.protection.outlook.com/snds/) |
| Microsoft | Delist Portal | IP block status and removal | [sender.office.com](https://sender.office.com) |
| Microsoft | JMRP (via SNDS) | Spam complaint feedback | Enrol via SNDS |
| Yahoo / AOL | Yahoo Sender Hub | Complaint feedback, sending performance | [senders.yahooinc.com](https://senders.yahooinc.com) |
| Apple Mail | Apple Postmaster | IP and domain reputation | [postmaster.apple.com](https://postmaster.apple.com) |
| All providers | MXToolbox Blacklist Check | 100+ global blocklists | [mxtoolbox.com/blacklists.aspx](https://mxtoolbox.com/blacklists.aspx) |
| All providers | MXToolbox SuperTool | SPF, DKIM, DMARC, DNS lookups | [mxtoolbox.com/SuperTool.aspx](https://mxtoolbox.com/SuperTool.aspx) |
| All providers | Mailjet Dashboard | Bounces, blocks, complaints by campaign | Mailjet Statistics |
| Pre-send | Mail-Tester | Spam score and authentication check | [mail-tester.com](https://www.mail-tester.com) |
| Authentication | Google Check MX | SPF, DKIM, DMARC validation | [toolbox.googleapps.com/apps/checkmx](https://toolbox.googleapps.com/apps/checkmx) |

**Monitoring cadence:** Daily during recovery (Mailjet stats, bounces) · Weekly (Postmaster Tools, blacklist check) · Monthly (full hygiene audit) · Before major sends (Mail-Tester).

---

## Roles & Responsibilities

| Team | Responsibility |
|------|----------------|
| **Email Development** | List cleanup, validation, Mailjet suppressions, send pausing/resuming, monitoring, Mailjet liaison |
| **ITDEV** | CRM sync logic, suppression loop, registration validation, historical data cleanup |
| **Mailjet Support** | Delisting coordination with Microsoft |

---

## Timeline

| Phase | Duration | Outcome |
|-------|----------|---------|
| Phase 1 — Email team cleanup | Days 1–3 | Mailjet lists cleaned; Mailjet notified; sends paused to Microsoft domains |
| Phase 2 — ITDEV sync changes | Days 3–14 | CRM feeds only sendable contacts; suppression loop active |
| Phase 3 — Recovery | Days 7–21+ | Microsoft delisting confirmed; gradual send ramp with monitoring |

---

## Expected Outcome

- Microsoft mitigation request supported by documented corrective actions
- Spam trap exposure reduced through validation and engagement filtering
- Sustainable CRM → Mailjet pipeline that prevents recurrence
- Clear ownership split between Email team (execution) and ITDEV (sync architecture)

---

## Recommendation

Approve immediate Phase 1 execution by the Email team and schedule a joint session with ITDEV to implement Phase 2 sync controls. Without CRM-side changes, list hygiene improvements in Mailjet alone will be temporary.

---

*Reference: [Mailjet — Spam Traps](https://www.mailjet.com/blog/deliverability/spam-traps/)*
