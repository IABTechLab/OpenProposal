# OpenProposal

**AAMP 3.0 · Object Model Specification · Version 1.0**

OpenProposal is the core AAMP 3.0 object: the descriptive specification for what
is being bought and sold, engineered so a buying agent can parse and evaluate it
at machine speed. It pulls through from initial brief to binding commercial
terms, and is the canonical object a seller manages alongside its OMS and ad
server.

> **OpenProposal 1.0** was released on 2026-12-16, revised from the public
> comments on draft 1. The core fields and the out-of-home profile are
> normative. The other channel profiles are Provisional and MAY change in 1.1;
> keys marked Reserved have a fixed name and a shape still to come (§ 5.7).

| | |
| :--- | :--- |
| **Specification** | [`spec/openproposal-3.0.md`](spec/openproposal-3.0.md) · Version 1.0 |
| **What changed from draft 1** | [spec/CHANGELOG.md](spec/CHANGELOG.md) |
| **Draft 1 comment period** | 2026-09-22 to 2026-10-22 |
| **Announcement** | [IAB Tech Lab introduces AAMP 3.0 with OpenProposal](https://iabtechlab.com/press-releases/iab-tech-lab-introduces-aamp-3-0-with-openproposal/) |
| **Short link** | [iabtechlab.com/AAMPv3](https://iabtechlab.com/AAMPv3) (points to this repository) |
| **How to comment** | [CONTRIBUTING.md](CONTRIBUTING.md) |
| **Open questions for 1.1** | [docs/open-questions.md](docs/open-questions.md) |

---

## What's in here

```
spec/openproposal-3.0.md   The normative specification. The single source of truth.
examples/                  Worked examples from § 6, as parseable YAML.
schema/                    Machine-readable schema (coming — see schema/README.md).
docs/                      Comment process, open questions, disposition log.
```

## About this repository

`main` holds the current release and the work towards the next. Each release
is tagged: 1.0 is [`v1.0`](https://github.com/IABTechLab/OpenProposal/releases/tag/v1.0),
and the draft announced for public comment is
[`v3.0-draft-1`](https://github.com/IABTechLab/OpenProposal/releases/tag/v3.0-draft-1).
Changes to `main` go through pull requests, and every normative change is
recorded in [spec/CHANGELOG.md](spec/CHANGELOG.md) with the issue behind it.

## How to comment

**You do not need to be an IAB Tech Lab member to comment.** All you need is a
GitHub account.

Commenting and deciding are separate. Anyone may comment; the working group
reviews every comment and decides its disposition. See
[GOVERNANCE.md](GOVERNANCE.md) for who is on the working group and how
decisions are made.

Pick the route that matches what you have to say:

| You want to… | Do this |
| :--- | :--- |
| Flag something unclear, wrong, or missing | [Open a **Comment**](https://github.com/IABTechLab/OpenProposal/issues/new?template=comment.yml) |
| Propose specific normative wording | [Open a **Change request**](https://github.com/IABTechLab/OpenProposal/issues/new?template=change-request.yml), or send a pull request against `spec/openproposal-3.0.md` |
| Answer one of the 7 open questions | Comment on that question's [tracking issue](docs/open-questions.md) |
| Report what happened when you tried to implement it | [Open **Implementation feedback**](https://github.com/IABTechLab/OpenProposal/issues/new?template=implementation-feedback.yml) |
| Ask a question rather than raise an issue | Use [Discussions](https://github.com/IABTechLab/OpenProposal/discussions) |

Every comment filed on draft 1 got a written disposition on its issue, and the
changes it caused are in [spec/CHANGELOG.md](spec/CHANGELOG.md). Comments on
1.0 feed 1.1 and are handled the same way. See
[docs/comment-process.md](docs/comment-process.md) for the full process.

## Reading the spec

Three things to understand before the field tables make sense:

1. **No inheritance.** Every line item is fully self-contained. A field never
   takes its value from the parent proposal or a sibling line item.
2. **Every field carries exactly one mutability marker** (§ 3) — `immutable`,
   `seller-set`, `selectable`, `settable`, `supplied`, `requestable`,
   `derived` or `mixed`. The marker is what tells a buying agent whether it can
   act unilaterally.
3. **Composition is constraint satisfaction, not negotiation.** Of 43 core
   fields, only `guarantee`, and three keys inside other fields, need the
   seller's yes (Appendix B). Everything else resolves against bounds the
   seller declared up front.

## Downstream standards

OpenProposal does not replace IAB Tech Lab execution standards — each line item
lands in the one its `transaction_mechanism` maps to (OpenDirect 2.1, Deals API,
OpenRTB 2.6). See § 1.1.

## Schemas

Machine-readable schemas for 1.0 are coming. Until they are published,
[`examples/`](examples/) is the best reference for shape. See [schema/README.md](schema/README.md).

## Contributors and governance

OpenProposal is developed by an IAB Tech Lab working group. Roles, the decision
rule and how comments are adjudicated are in [GOVERNANCE.md](GOVERNANCE.md) and
[docs/comment-process.md](docs/comment-process.md).

## Contact

For more information, or to get involved, email
[support@iabtechlab.com](mailto:support@iabtechlab.com).

## About IAB Tech Lab

The IAB Technology Laboratory is a nonprofit research and development
consortium charged with producing and helping companies implement global
industry technical standards and solutions. The goal of the Tech Lab is to
reduce friction associated with the digital advertising and marketing supply
chain while contributing to the safe growth of an industry.

Learn more at [iabtechlab.com](https://iabtechlab.com).

## For maintainers

[docs/repo-setup.md](docs/repo-setup.md) lists the settings that cannot be
committed — branch protection, Discussions, labels, the tagged draft — and the
placeholders still to be filled.

## Licence and IPR

OpenProposal Specification by IAB Tech Lab is licensed under a Creative Commons Attribution 3.0 License. To view a copy of this license, visit [creativecommons.org/licenses/by/3.0/](https://creativecommons.org/licenses/by/3.0/) or write to Creative Commons, 171 Second Street, Suite 300, San Francisco, CA 94105, USA.

By submitting a contribution to the OpenProposal repository, to any member of the IAB Tech Lab working group responsible for OpenProposal, or to the IAB Tech Lab in relation to OpenProposal / AAMP 3.0, you agree to the Contribution Terms in [section 6 of CONTRIBUTING.md](CONTRIBUTING.md#ipr), including the copyright and patent licenses set out there. If you are a member of the IAB Tech Lab, the [IPR Policy](https://iabtechlab.com/ipr-iab-techlab/acknowledge-ipr/) also applies to your contribution and controls in the event of a conflict.

Software code in this repository (scripts/ and .github/workflows/) is licensed under the Apache License, Version 2.0. See [LICENSE-CODE](LICENSE-CODE).

Read [CONTRIBUTING.md](CONTRIBUTING.md#ipr) before filing anything.

## Disclaimer

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE.
