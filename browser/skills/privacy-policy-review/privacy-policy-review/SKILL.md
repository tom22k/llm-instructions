---
name: privacy-policy-review
description: "Review a privacy policy for personal-data exposure and GDPR risk, then plan erasure or restriction of processing. Use when the user shares a privacy policy, or wants to delete their data from, or limit data use by, an online service."
argument-hint: "<policy URL or pasted text> [erase | restrict] [en | es]"
---

# Privacy policy review

Goal: minimise the user's personal-data **exposure** to a service. The user is in the EU and holds full GDPR rights; GDPR binds any service offering to EU users (Art. 3(2)), wherever the service is based. Read the policy as an adversary would: every clause is a grant of permission to the service, and every silence is a gap the service can use.

## Steps

1. **Collect.** Fetch the policy (or take the pasted text) and every privacy document it links to: cookie policy, partner or vendor lists, regional supplements, AI or data-use terms. Record the service, the controller's legal name, version date, and URLs. Done when every linked privacy document is read or listed as unreachable.
2. **Map.** Extract the controller and its contact, DPO, EU representative (Art. 27, required for non-EU controllers), data categories, purposes with their legal basis, recipients, international transfers, retention periods, and the channels for exercising rights. Done when each item is filled from a quote or marked _silent_.
3. **Assess.** Apply every item of the Exposure checklist to the map. Done when every checklist item has a finding or an explicit "not present".
4. **Report** in the Report format below, then ask the user which action to take (**erase**, **restrict**, or none) and in which language (English or Spanish), unless they already said.
5. **Plan the action** per Action plan. Done when every finding at Medium or above has a mitigation in the plan, or is named as one the user cannot mitigate short of erasure.
6. **Draft the request.** When the policy's rights channel is email, or a web form with a free-text field, draft it from [templates.md](templates.md) in the chosen language, filling only what the user supplied and leaving `[placeholders]` for the rest. Name the exact recipient address or form URL from the policy.

## Exposure checklist

Each finding names its **risk level**, quotes the policy (or notes silence), explains the exposure in one line, and gives the **mitigation**: a setting, an opt-out, a permission to deny, data to stop supplying, or a GDPR right to invoke.

1. **Sale and sharing**: data sold, rented, or "shared" with advertisers, data brokers, or "partners" for their own purposes. US-style "we do not sell" wording often coexists with "sharing" for targeted ads; treat that as sharing.
2. **Tracking and advertising**: cross-site or cross-device tracking, ad networks, pixels, SDKs, fingerprinting, data combined with other sources or sister services.
3. **Necessity test** (data minimisation, Art. 5(1)(c)): each data category and purpose that the core service the user signed up for does not need: contacts, precise location, device inventory, browsing history, voice, photo metadata.
4. **Special categories** (Art. 9): health, biometrics, sexuality, religion, politics, ethnicity, union membership, or inferences about them.
5. **Profiling and automated decisions** (Art. 22): scoring, personalisation, eligibility or pricing decisions.
6. **AI training**: user content or behaviour used to train models, especially with no opt-out.
7. **Legal basis**: legitimate interest stretched over marketing, analytics, or sharing; bundled or pre-ticked consent; purposes so vague ("improve our services") they bind nothing.
8. **Transfers** outside the EEA without a named safeguard (adequacy decision, EU-US Data Privacy Framework, standard contractual clauses).
9. **Retention**: indefinite, unspecified, or continuing after account deletion (backups, "anonymised" data, legal-hold catch-alls).
10. **Rights friction**: no stated channel, identity checks demanding ID documents by default, charges, deadlines beyond one month, rights limited to "where required by law".
11. **Control gaps**: missing controller identity, DPO or EU representative; unilateral policy changes without notice; corporate-transaction clauses passing data to any buyer.

## Risk levels

- **Critical**: sale or broker sharing; special-category data used for advertising or shared; content licensed for AI training with no opt-out.
- **High**: third-party advertising or tracking; profiling with significant effects; precise location, biometrics or contact uploads; transfers without a safeguard; indefinite retention.
- **Medium**: vague purposes; legitimate interest for marketing or analytics; broad affiliate sharing; retention after deletion for an unspecified period; bundled consent; rights friction.
- **Low**: processing the necessity test passes, with a named basis and bounded retention.

The overall risk is the highest level present, stated with the count per level.

## Report format

1. Header: service, controller, policy date, URLs read, overall risk.
2. Findings, sorted Critical to Low, numbered, each as: level, checklist item, quote with section reference, exposure, mitigation.
3. Silences: mapped items the policy never addresses.
4. Rights channels: every contact route the policy gives (email, form, in-app setting, postal), with the address or path.

## Action plan

Order the plan so no data leaves before the user has what they need, and every step leaves a dated record.

- **Erase**: export data first if the user wants a copy (Art. 20); revoke connected third-party apps and logins; send the written request through the policy's channel _before_ deleting the account in-app, since the request covers what self-service deletion leaves behind (backups, processors, recipients) and the registered email is the proof of identity; then delete the account in-app if the service offers it.
- **Restrict**: list every in-app privacy, ad, personalisation, and permission setting to switch off, and every opt-out link the policy names; then send the written request to cover what settings cannot reach (legitimate-interest processing, sharing, profiling).
- Send from the registered email. Offer identity verification, but supply ID documents only if the service asks and has reasonable doubt (Art. 12(6)); never volunteer them.
- When the controller is outside the EU, copy the EU representative.
- Deadline: one month from receipt (Art. 12(3)), extendable by two months only with notice and reasons. Give the user the exact due date. Without a reply or a full answer by then, the user may complain to the supervisory authority of their member state of habitual residence (Art. 77); name that authority once the user's country is known.
