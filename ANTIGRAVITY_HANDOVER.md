# Lead Extractor handover for Antigravity

Updated 16 December 2026

## Gmail trial status

On 16 December 2026 the operator confirmed that Gmail accepted one approved test message and the intended recipient received it. The direct provider test did not exercise campaign approval, scheduling or reply tracking. Do not repeat the trial or start outreach based on this result. Keep campaign approval enabled.

## Primary sender status

On 16 December 2026 the primary sender in the private workspace configuration was updated to the Gmail sender (`provider: gmail`) with OAuth sign-in and `sellbird gmail test` verified. Campaign email approval (`require_approval: true`) remains enabled. Private mailbox addresses, credentials, tokens and local settings stay outside Git.

## Outreach & batch 2 status (16 December 2026)

- Saved separate private outreach templates for **Direct Clients (India)** and **Channel Partners (International)** in the private workspace (`skills/direct_client_email_template.md`, `skills/email_rules.md`, and `skills/Email-Templates.md`).
- Completed approved direct sends for all **12** verified international channel partners from the first reviewed pass and the first **15** strict-verified India direct clients (**53 of 68** India direct clients remain unsent; **29** total emails sent on 16 December 2026, including 2 delivery tests). Pause further sending for today and pace remaining batches gradually.
- Completed a second verified international channel partner research pass (**14** new candidates across Australia, UK, New Zealand, Ireland, Fiji and Saudi Arabia) and saved it privately in `~/Desktop/Recaho-Prospects/Channel partner candidates - batch 2 (2026-12-16).csv` after moving the earlier desktop prospect files to the Bin.

## Resume here

Review the existing prospect reports before collecting more contacts. The first pass contains 50 client candidates and 50 partner candidates. These are research records. Qualification and deliverability checks remain open. The sample includes 37 hotels and 45 IT association members. Verify each business before counting it toward the target.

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
