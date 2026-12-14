# Changelog

Changes to the OpenProposal specification. Every normative entry references the
issue that caused it, so the comment record and the spec history line up.

## [Unreleased]

### 1.0 (in progress)

Decisions on the draft 1 comments, made 10 December 2026. Breaking unless noted.

- **New: core and channel profiles** (§ 2.3), **common types** Party, Interval and TaxonomyRef (§ 2.4), and **§ 9 Security considerations** (#155): typed fields govern, free text never instructs an agent.
- `proposal_id`: minted by the seller only; rules in § 4.1.1 (#31, #24, #73).
- `version`: offered-terms rule and freezing (§ 4.1.2) (#64, #140).
- `seller` replaces `seller_id` and `seller_name` (#139).
- `type` removed. `brief_ref` removed (#34).
- New `issued_to` and `issued_from` (§ 4.1.4).
- `assent` becomes `assent[]` with `record_digest` (#142, #63, #45). The WS1 reference is dropped; signing moves to the OpenProposal Trust Layer.
- `offer_window` replaces `valid_from` / `valid_until` (#37, #157).
- New `sold_as` for packaging: whole or separately, minimums, bundle price, unlocks (#6, #23, #86). Replaces linked execution, `requires` and `min_commitment`; supersedes #70 and #154.
- `negotiation_history[]`: new actions, `paths[]`, reason codes, errors and options (#140, #130).
- `description` is a structured pitch with a 10,000-character cap. `specifications`, `best_for[]`, `not_suitable_for[]` and `seasonality_notes` removed.
- New `case_studies[]` (§ 4.2.1). Not breaking.
- New § 4.3 Lifecycle (#65, #140, #35).
- Line items: rules for `line_item_id`; new REQUIRED `name`; `channel` values revised, `dooh` becomes `ooh` (#119, #148); new `service` line items.
- `properties`: one Property shape on every channel: `seller_relationship`, `child_audience`, typed `ids[]`, `content_languages[]`, `content_categories[]`, `location`, `units`, and `total_count` on the list (#88, #97, #43, #17, #149). Profiles state which id types are required; no per-channel keys on the property (11 December).
- `linear_tv` (`medium`: traditional, addressable) and `print` (`medium`: newspaper, magazine) are full 1.0 channels. `medium` is one line-item field for every channel that has one (11 December).
- § 8 Open questions: OQ-1, OQ-2, OQ-4 and OQ-6 answered, OQ-3 deferred to 1.1, OQ-7 still open; the WS4 reference is removed (#2, #3, #4, #5, #7, #36). Not breaking.
- `issued_to`: route nodes are only the companies that take custody of the bid request, with the ads.txt roles; new `curation` from the Deals API 1.0 Curation object; real-time `source.schain` validation is required (11 December).

## [3.0-draft-1] — 2026-09-22

Initial draft published for public comment. Ported from the working-group
document with no normative changes.

Notable from earlier working drafts:

- `audience_pricing` is **removed**, generalised into the `pricing` key on any
  `selectable` field (§ 3.1).
- Per-field mutability markers introduced (§ 3). See open question OQ-1.
- Explicit no-inheritance rule (§ 2): line items are fully self-contained.
- `channel` added as the line item discriminator; `committed_metrics[]`
  generalised to `{ metric, value, basis }` tuples, rather than a schema fork
  per channel.
