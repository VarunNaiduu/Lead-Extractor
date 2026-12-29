# Lead Extractor handover for Antigravity

Updated 29 December 2026

## Gmail trial status

On 16 December 2026 the operator confirmed that Gmail accepted one approved test message and the intended recipient received it. The direct provider test did not exercise campaign approval, scheduling or reply tracking. Do not repeat the trial or start outreach based on this result. Keep campaign approval enabled.

## Primary sender status

The primary sender in the private workspace configuration is set to the Gmail sender (`provider: gmail`) with OAuth sign-in (re-authenticated on 29 December 2026). Campaign email approval (`require_approval: true`) remains enabled. Private mailbox addresses, credentials, tokens and local settings stay outside Git.

## Outreach status (16–29 December 2026)

- Saved separate private outreach templates for **Direct Clients (India)** and **Channel Partners (International)** in the private workspace (`skills/direct_client_email_template.md`, `skills/email_rules.md`, and `skills/Email-Templates.md`).
- **16 Dec 2026 (30 `.attempt` logs, including 3 tests/trials):** Completed approved direct sends for **12** verified international channel partners and **15** strict-verified India direct clients.
- **17 Dec 2026 (30 `.attempt` logs):** Completed approved direct sends for **30** EDC & Payment channel partners (`~/Desktop/Recaho-Prospects/EDC & Payment Channel Partners - UK, Ireland & Europe (2026-12-17).xlsx`). Saved **30** researched Business Central partners in `~/Desktop/Recaho-Prospects/Microsoft Dynamics 365 Business Central Partners & Resellers (2026-12-17).xlsx` (unsent).
- **18–29 Dec 2026 (22 `.attempt` logs):** Completed approved direct sends for all **22** Mumbai direct clients from the deduplicated shortlist (**11** on 18–19 Dec, **11** on 29 Dec; **0** remaining in that batch).
- **Total sent to date:** **82** `.attempt` logs in `sellbird/data/` (**79** prospect outreach + **3** tests/trials).

## Resume here

- **Unsent Business Central partners:** **30** partners in `~/Desktop/Recaho-Prospects/Microsoft Dynamics 365 Business Central Partners & Resellers (2026-12-17).xlsx` are ready for outreach when approved.
- **Sellbird campaign setup:** **10** imported prospects in `sellbird/data/sellbird.db` remain marked `email_status: "guess"` and are blocked from campaign sending until an email verification key (Reoon, ZeroBounce, or Hunter) is configured in `#settings`.
- Review qualification and deliverability rules below before collecting or sending to new contacts.

## Qualification rules

- Target India, Australia, New Zealand, Fiji, Saudi Arabia, the UK and Ireland. Cover all seven markets in each report where possible. Report gaps by country.
- For [direct clients](templates/client-candidates.csv), find operators of restaurants, cafés, QSRs, cloud kitchens or chains. Count a hotel only with evidence of an active food outlet. Prefer owners and operations or F&B leaders.
- For [channel partners](templates/channel-partner-candidates.csv), follow the [Recaho partner program](https://www.recaho.com/s/international-technology-partners). Look for POS resellers, hardware distributors, payment or ERP integrators, IT providers and hospitality consultants. Document relevant services. Prefer founders, commercial directors and partnership leads.
- Keep separate tables with company name, contact person name, professional phone, professional email, country and business activity. Include a supporting source URL in each CSV. Verify that the phone and email belong to the same named person using public business sources. Exclude generic inboxes, unassigned switchboards, guessed details and incomplete rows.
- Deduplicate companies and contacts across both lists. Replace weak entries and report shortfalls honestly. Separate published contact details from tested deliverability. Preserve original reports and save reviewed copies privately.
- Keep updates brief. Report qualified counts, exclusions and remaining gaps. Only report usage limits when visible.

## Operations

The `VarunNaiduu/Lead-Extractor` repository is private and tracks source, docs and blank templates. Use the configured private workspace for research and mailbox operations. Compare changes before syncing code between them. Keep credentials, mailbox tokens, lead data, trained product files and local settings outside Git.

Keep email approval enabled. Discovery does not authorize sending. Before outreach, confirm the sender, offer, meeting arrangements, current pricing and postal address. Review the local security audit. The primary mailbox stores its refresh token in a local JSON file.

Check branch status and review the staged diff before publishing. Preserve Sellbird attribution, LICENSE and NOTICE. Verify the remote commit after pushing.

## Repository updates

Include handover changes with each project update. Summarize the proposed changes and obtain the owner's approval before committing and pushing. An explicit request to publish those changes counts as approval. After approval, handle the commit, push and remote verification directly where access permits. Report any pending local commits if publication fails.
