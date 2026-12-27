# Business model: campus transit for Nigerian universities

## Context and recommendation

Campus Transit is intended to help universities publish shuttle routes,
schedules, and vehicle locations, while helping students plan trips. University
budgets, uneven mobile connectivity, local hosting needs, and confidence in
how student data is handled all influence which model can last.

**Recommendation:** Keep the essential platform open source under AGPLv3 and
prioritize paid implementation, support, and optional managed hosting (a
services-led model). Offer a commercial license for organizations that need to
make private modifications without AGPL obligations only if the project has the
rights to grant it. Do not put basic safety, accessibility, or useful transit
features behind a paid tier. This approach supports local self-hosting and
community trust while leaving room for sustainable revenue.

## Option A: open-core

Under open-core, the routes, stops, and basic tracking platform would be open
source, while selected capabilities would be commercial. Possible paid
features include multi-campus administration, advanced identity management,
audit and compliance reporting, high-availability deployment, and integrations
with university systems.

**Potential revenue**

- Per-campus or per-deployment licenses for proprietary enterprise features.
- Paid installation, migration, training, and custom integrations.
- Support contracts and service-level agreements.

**Advantages**

- A familiar path to recurring institutional licenses.
- Commercial features can fund ongoing development and support.

**Risks**

- Splitting features can make the community edition less useful and reduce
  adoption.
- Universities may worry that important capabilities or future fixes will
  become paywalled.
- Maintaining separate editions increases engineering and support costs.

## Option B: managed SaaS and services

Under this model, the core remains open source and institutions can self-host.
The project earns revenue by operating the service for universities or by
providing services around installations they operate themselves.

**Potential revenue**

- Managed hosting priced per campus, active vehicle, or service tier.
- Support and uptime agreements, installation, upgrades, and data migration.
- Training for university transport teams and paid integrations.
- Optional analytics or reporting, designed to avoid unnecessary personal data.

**Advantages**

- The same open product remains available to self-hosting and lower-budget
  institutions.
- Universities can pay for operational help rather than for permission to use
  essential features.
- Service revenue can support maintainers without maintaining two codebases.

**Risks**

- Hosting and support require reliable operations, incident response, and
  ongoing staffing.
- Foreign cloud costs, currency changes, and connectivity constraints can make
  pricing unpredictable.
- A single centrally hosted service can create data-residency, availability,
  and institutional-control concerns.

## Licensing and intellectual property

AGPLv3 is a possible license for the server-side core. It requires recipients
who modify the covered program and make it available for network use to offer
those users the corresponding source under the license terms. This can support
reciprocity, but it does not by itself prevent others from offering a hosted
service or protect a brand or trademark.

A separate commercial license can be offered to organizations seeking
alternative terms, but only for code whose copyright is controlled by the
licensor. Before accepting outside contributions, the project should make its
licensing and contribution terms clear and obtain any permissions needed for
dual licensing (for example, through a contributor agreement or another
appropriate rights process). Do not promise exclusive commercial rights to
contributions the project cannot relicense. Seek qualified legal advice before
launching a dual-license program.

Use a project name and logo policy separately from the software license.
Publish the source for the open edition, clearly list any paid-only
capabilities, and give the community notice and a discussion path before
material licensing or edition changes. These practices help protect
community trust.

## Local operating constraints and safeguards

- **Hosting:** Offer self-hosting and evaluate reputable Nigeria-based or
  institution-approved hosting options. Compare data location, backup,
  reliability, support, and total cost rather than assuming one provider fits
  every campus.
- **Bandwidth:** Keep trip and route data small, cache static schedules, and
  make location updates configurable. Provide a polling or low-bandwidth
  fallback when persistent connections are unreliable.
- **Connectivity and power:** Show when location data was last updated, avoid
  presenting stale positions as live, and plan for interruptions in mobile
  networks and campus infrastructure.
- **Privacy and NDPR:** Treat live vehicle or driver location and any linkable
  travel or account data as potentially sensitive personal data. Minimize what
  is collected, limit access and retention, document purposes and lawful basis,
  secure transfers and storage, and establish deletion and incident procedures.
  Universities and operators should assess their roles and obligations under
  Nigeria's Data Protection Act 2023 and applicable NDPC requirements with
  qualified local counsel; this document is not legal advice.
- **Procurement and affordability:** Support institution-controlled
  deployments, transparent pricing in local currency where practical, and
  training for campus IT teams. Avoid requiring students to buy a particular
  device or maintain a continuous data connection to use essential information.

## Decision

Begin with an AGPLv3 core and a services-led Managed SaaS option, keeping
self-hosting viable and essential product capabilities open. Earn revenue from
hosting, support, implementation, training, and integrations. Consider
commercial licensing only as a transparent additional route for eligible
customers, not as the primary gate to using or improving the platform. Revisit
open-core features only when real university needs and community feedback show
that a separate commercial feature set is sustainable and fair.
