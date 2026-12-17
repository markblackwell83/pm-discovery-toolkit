# Requirements: Single sign-on and automated user provisioning

**Source:** independent feature (brought by the user)
**Based on:** no market analysis (the user chose to skip it; [market-analysis-2026-12-17.md](market-analysis-2026-12-17.md) exists and is referred to only for context)
**Date:** 2026-12-17

---

## The feature in one sentence

Customers' own identity provider (Microsoft Entra ID or Okta first) signs users into ADVANCE AI and creates, updates and removes their accounts through SCIM. Directory groups decide what each person can see: medical or commercial, which markets, and aggregated or individual-level insight. Every sign-in, role change and view of individual-level data is logged.

## Why this opportunity

### The problem and who has it

- **Marcus Webb (commercial technology director)** names it directly. Among his frustrations is "Single sign-on and user provisioning handled manually for each tool", and one of his goals is "Single sign-on and automated user provisioning". He also has a CIO target to cut commercial vendors by 20%. A tool that adds manual admin makes ADVANCE AI an easy one to cut. He also cites "Security questionnaires that take months because vendors answer vaguely".
- **Helen Marsh (economic buyer)** lists "Too many point solutions, each with its own login and its own version of the truth". She also notes that "Very few managers log in" to APEX dashboards, and that a stalled rollout is a reason to say no: "Another market rollout blocked for a year by data protection or a works council".
- **Dr Anja Becker (DPO)** wants "Role-based access that limits who sees individual scores" and "An audit trail of who viewed what". She would say no if there were "No way to switch off individual-level scoring for a market".
- **Dr Tomasz Kowalski (Head of Field Medical)** would veto "Any shared view, dashboard or data export between medical and commercial". He also wants "A separate medical environment and access model that compliance can audit".
- **Jordan Clarke (rep, works council advisor)** has "no clear answer on who would see her scores and for what purpose". She wants "A written, enforceable limit on how APEX data can be used about individuals".

The access-control and audit parts of this feature address concerns that gatekeepers and analysed users raise directly. The sign-in parts mainly serve Marcus and Helen.

### Relation to the market analysis (context only)

SSO and SCIM are table stakes for enterprise SaaS, not a differentiator. Veeva Vault CRM and Salesforce both run on the customer's corporate identity already, so this feature closes a gap with them rather than opening one. None of the three gaps in the market analysis is about identity. The **data-scope mapping** does strengthen two of them, though:
- Gap A (rep-first coaching) needs an enforceable rule on who sees individual-level insight.
- Gap C (medical insight) needs provable medical/commercial separation.

As a standalone bet, SSO doesn't fit the recommended positioning ("the layer that makes field conversations better"). As an enabler for A and C, it does.

### Assumptions to validate

1. **Logins are a real cause of low manager usage.** Rachel Okafor receives APEX **by email** and still opens it only "one month in three", because "it tells her the region's score... but not what to do about it". That points to the value of the insight, not to the login, as the barrier. **This is the assumption most at risk.**
2. **SSO and SCIM measurably shorten IT security reviews and new-market rollouts.** This is plausible for the security questionnaire. It's less plausible for the DPIA and works council, which turn on data use rather than login.
3. **Entra ID and Okta cover most target customers.** This is believed for large European pharma. It's unverified for US mid-size customers and for Ping or other identity providers.
4. **Customer directory groups are clean enough to drive data scope.** For example, there would be reliable groups for "medical", "market = DE" and "manager". Marcus is "still fixing data quality issues" after his CRM migration.
5. **Customers will trust directory groups to enforce medical/commercial separation.** The alternative is that medical compliance insists on a separate tenant whatever the group mapping says.
6. **Vault CRM, Salesforce and Teams allow links that open ADVANCE AI already signed in** without extra configuration work by Marcus's team.
7. **Automatic provisioning won't inflate seat costs.** Helen would say no to "Pricing that rises with seats while usage stays flat". If SCIM provisions every rep automatically, seat-based pricing could rise even while usage stays flat.

## User stories

### Story 1: Sign in and provision through the customer's identity provider
**Persona:** `personas/marcus-webb.md`
**As** the director of commercial technology, **I want** ADVANCE AI to use our Entra ID for sign-in and SCIM to create, update and remove accounts, **so that** my team does no manual user admin and leavers lose access the same day.

**Acceptance criteria**
- **Given** a customer has configured SAML 2.0 or OIDC with Entra ID or Okta, **when** a user opens ADVANCE AI, **then** they are sent to the customer's identity provider. Multi-factor authentication and conditional access are enforced there, and ADVANCE AI never asks for a password.
- **Given** SCIM is enabled, **when** a user is added to an assigned directory group, **then** an account is created with the mapped role within 15 minutes and no manual step.
- **Given** a user is disabled or removed from all assigned groups, **when** SCIM pushes the change, **then** all sessions and API tokens are revoked within 15 minutes and the account is deactivated.
- **Edge case:** **Given** the SCIM connection fails or returns errors, **when** the sync can't complete, **then** the customer admin is alerted within one hour, existing access is not widened, and pending deprovisioning is retried. If deprovisioning can't be confirmed within 24 hours, the account is suspended.
- **Edge case:** **Given** the customer's identity provider is unavailable, **when** a user tries to sign in, **then** access is denied with a clear message. A customer-controlled break-glass admin account, which is logged and alerted on use, can still reach admin settings.

**Constraints:** documented security posture (Marcus: "No published security documentation" is a reason to say no); no writes to the customer's CRM.

### Story 2: Open APEX insight from Vault CRM, Salesforce or Teams already signed in
**Persona:** `personas/rachel-okafor.md`
**As** a regional sales manager, **I want** a link in Vault CRM or Teams to take me straight to the right APEX view without signing in again, **so that** checking insight before a one-to-one takes seconds, not a separate login.

**Acceptance criteria**
- **Given** Rachel is signed in to Vault CRM through the corporate identity provider, **when** she follows an ADVANCE AI link from a CRM record or a Teams message, **then** the linked view opens without a sign-in prompt.
- **Given** the link points to a rep outside her scope, **when** she opens it, **then** she sees "You don't have access to this view" and nothing about that rep, including whether data exists.
- **Edge case:** **Given** her identity-provider session has expired, **when** she follows the link, **then** she re-authenticates once and lands on the original view, not the home page.

**Constraints:** the link must not carry personal data or a score in the URL.

### Story 3: Directory groups decide data scope, with individual-level access off by default
**Persona:** `personas/anja-becker.md`
**As** the Data Protection Officer, **I want** directory groups to control which markets, which data domain (medical or commercial) and which level of detail (aggregated or individual) each user can see, with individual-level insight switchable per market, **so that** access matches the lawful basis and works agreement in each country.

**Acceptance criteria**
- **Given** a customer admin maps directory groups to scopes, **when** a user signs in, **then** their access is the intersection of domain, market and detail level from their groups, and nothing more.
- **Given** individual-level insight is switched off for a market (for example Germany until a works agreement exists), **when** any user views that market, **then** only aggregated views with a minimum group size are available. This applies to admins too.
- **Given** a scope mapping changes, **when** it is saved, **then** the change takes effect at next request (not next login), and the before and after state is logged.
- **Edge case:** **Given** a user is in groups that grant conflicting scopes (for example both medical and commercial), **when** they sign in, **then** they get the more restrictive scope, and the admin is alerted to resolve the conflict.
- **Edge case:** **Given** a user has no mapped scope, **when** they sign in, **then** they get no data access, not a default role.

**Constraints:** GDPR purpose limitation; works council agreement in Germany; EU AI Act human-oversight and logging duties if individual scores are used to evaluate workers.

### Story 4: Medical and commercial separation that compliance can audit
**Persona:** `personas/tomasz-kowalski.md`
**As** Head of Field Medical, **I want** medical users and data to sit in a scope that no commercial group mapping can reach, **so that** I can show compliance that commercial staff can't see MSL insight.

**Acceptance criteria**
- **Given** a medical scope exists, **when** a commercial group is mapped to it, **then** the mapping needs approval from a named medical admin, and the approval is logged.
- **Given** the separation is in place, **when** medical compliance asks for evidence, **then** they can export a report listing every user with medical access, how they got it and when.
- **Edge case:** **Given** a user moves from a commercial to a medical role in the directory, **when** SCIM updates their groups, **then** their commercial access ends before medical access begins. Their history stays in the scope where it was created.

**Constraints:** strict separation of medical and commercial data and access. Medical users must not be scored like sales reps; that's out of scope here, but access design must not assume a score exists.

### Story 5: Reps can see who is allowed to view their individual-level data
**Persona:** `personas/jordan-clarke.md`
**As** a rep advising the works council, **I want** to see which roles can view my individual-level insight and a log of who actually viewed it, **so that** the limits in our works agreement are visible and enforceable, not just promised.

**Acceptance criteria**
- **Given** individual-level insight is enabled for my market, **when** I open my privacy page, **then** I see the roles (not just named people) allowed to view my individual data, in line with the configured scope.
- **Given** someone views my individual-level data, **when** I check the access log, **then** I see the date, the viewer's role and what was viewed. The customer can choose whether the viewer is named, to fit their works agreement.
- **Edge case:** **Given** an admin widens access to individual-level data in my market, **when** the change is saved, **then** affected reps and the customer's designated works council contact are notified before it takes effect.

**Constraints:** works council co-determination (Germany, Austria); data minimisation; audit logs kept under a customer-set retention period.

## One-page spec

**Problem statement**
Enterprise pharma customers expect every commercial tool to use corporate identity. ADVANCE AI's separate logins and manual user admin add work for IT, leave a security gap when people change roles or leave, and give DPOs and works councils no enforceable answer to "who can see individual data?".

**Proposed solution**
- SSO through SAML 2.0 and OIDC, with Entra ID and Okta certified first.
- SCIM 2.0 provisioning and deprovisioning.
- Group-to-scope mapping across three dimensions: domain (medical or commercial), market, and detail level (aggregated or individual). Individual-level is switchable per market, and the most restrictive scope wins when groups conflict.
- Links from Vault CRM, Salesforce and Teams that open the right view already signed in.
- An audit log of sign-ins, role and scope changes, and every view of individual-level data. It's exportable to the customer's SIEM and to compliance.
- A rep-facing access transparency page.

**Success metrics**

| Metric | Target | How measured |
|---|---|---|
| Share of active accounts provisioned by SCIM | ≥ 95% within 90 days of enablement | Account source field in ADVANCE AI |
| Time from leaver in directory to access revoked | ≤ 15 min (p95) | SCIM event timestamp vs session revocation log |
| Orphaned accounts (no active directory identity) | 0 at quarterly access review | Reconciliation report against the identity provider |
| Security questionnaire cycle time for identity and access sections | 50% shorter than the last three reviews | Customer security team dates, captured per deal |
| Manager monthly active use | Baseline now; track change. **Not** a success claim for SSO alone (see assumption 1) | Product analytics, users with a manager role |
| DPIA and works council questions on access answered from documentation | All of them, with no follow-up needed | Count of follow-up questions in review logs |

**Risks**
- SSO ships, and manager usage doesn't move, because the real barrier is that the insight isn't actionable (assumption 1).
- Messy directory groups lead to wrong scopes. A medical/commercial leak would be the worst case and could end the relationship.
- Automatic provisioning inflates seat counts and creates a renewal pricing fight.
- Engineering time spent here delays Gap A or C, which the market analysis rates as more defensible.
- The rep transparency page could alarm reps if the default allowed roles are broad.

**Open questions**
- Should SCIM be required, or is just-in-time provisioning at first sign-in acceptable for smaller customers?
- Who at the customer owns scope mapping: IT (Marcus), the DPO (Anja) or the business (Helen)? Does a change need two people to approve it?
- How long should the audit log be kept by default, and where is it stored (EU residency)?
- Does medical separation need a separate tenant for some customers, whatever the groups say?
- Should the rep transparency page name viewers, or show roles only? This likely varies by works agreement.
- Should pricing change, for example to active users rather than provisioned seats?

**Out of scope**
- Embedding APEX panels or writing fields into Vault CRM or Salesforce. That's a separate integration package.
- Identity providers other than Entra ID and Okta in the first release (Ping and others later, through generic SAML or OIDC).
- HCP identity or consent. HCPs are never users (see `personas/priya-nair.md`).
- Changes to how APEX scores are calculated or shown.
- Customer-side directory clean-up.

## Revision history

### 2026-12-17: Reviewed by personas. No changes made.
**Persona review:** [persona-review-2026-12-17-sso-user-provisioning.md](persona-review-2026-12-17-sso-user-provisioning.md)

The stories, acceptance criteria and spec above are unchanged. These proposed changes were not applied and can be picked up later:
1. Split the package into a small hygiene track (SSO, with just-in-time provisioning for pilots and SCIM for production) and a strategic access and purpose model that underpins rep-first coaching and medical insight.
2. Add reporting line as a scope dimension, so individual detail goes only to the direct line manager, and roles involved in pay, bonus or HR can never hold individual scope.
3. Require a second approver, set per market, to enable individual-level access (the works council contact in Germany and Austria, the DPO in other EU markets, compliance in the US).
4. Run medical in a separate tenant by default behind the same identity provider, and remove the commercial-to-medical mapping path.
5. Set a numeric minimum group size for aggregated views and protect against filters that narrow results to one person.
6. Add a separate, DPO-approved analytics scope with pseudonymised, joinable records delivered to the data lake through a service account.
7. Make the rep transparency page configurable per market (on and locked in works council markets), and set a default retention limit for its log.
8. Cover ADVANCE AI's own staff access to individual-level data, and make EU residency for logs and identity data a requirement.
9. Log service accounts, bulk access, API access and exports.
10. Bill on active users rather than provisioned seats before SCIM is switched on.
11. Correct the link targets for users on Veeva CRM (not Vault), Zoom and mobile, and drop the "no extra configuration" assumption.
12. Restrict who can see HCP names and comments within the scope model.
