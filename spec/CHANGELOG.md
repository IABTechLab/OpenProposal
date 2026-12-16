# Changelog

Changes to the OpenProposal specification. Every normative entry references the
issue that caused it, so the comment record and the spec history line up.

## [Unreleased]

Nothing yet.

## [1.0] — 2026-12-16

Revised from the public comments on draft 1, with decisions made 10 to 15 December 2026. Breaking unless noted.

- Status block updated for the 1.0 release; § 1.1 lists the deal mechanisms of § 5.6.1 (open auction removed); § 7 and § 8 brought up to date. Not breaking.
- Service line items: `deliverable` adds `creative_asset`, `printed_material` and `installation`; `custom_unit` carries `spec`; `custom/<line_item_id>` is a listed namespace.
- `pricing_id` MUST NOT be reused for a different `cost_method` or `currency` in a later version.
- New `issued_to.advertiser.categories[]` (Ad Product Taxonomy), checked against `ad_policy` and `exclusivity`.
- OOH: `ooh.frames` moves to the normative key table; `ooh.shareoftime` applies to static and digital; `ooh.framecount` and `ooh.slots_per_loop` use the settable shape. CTV app ids are SHOULD. Print format list matches Appendix C.
- Examples: Interval ends are exclusive midnights, seats and catalog ids match, the audio example carries its required fields. Not breaking.
- § 5.7.1 gives shapes for `frequency_cap` (settable `{ basis, count, period }`) and `device` (selectable, AdCOM Device Types); `environments`, `activation_route` and `third_party_tags` are Reserved until 1.1.
- § 5.7.1: `device` and `addressable_scale` on addressable linear TV follow in 1.1.
- New cost method `per_thousand_copies` for print inserts.
- Linear TV: assets MUST carry `creative_id`; the traffic order entry in `external_references[]` is SHOULD.
- Linear TV, print and in-app key tables state each key's marker.
- `commitment.basis` adds `share` for share-of-voice lines.
- § 4.1.8 (`negotiation_history[]`) lists the reason codes; an unknown code is read as `other`.
- § 4.1.6: `offer_window.end` MUST NOT move earlier than a firm entry's `price_valid_until` while it holds.
- § 4.3: the open statuses are defined, and the `sold_out` roll-up rule now applies.
- § 4.1.5: `linear_tv.rotation`, `ooh.frames` and `print.material_reference` are removed from the binding record; they are written after the deal.
- § 5.5.2: `commitment.bounds[]` is published with the offer; only the buyer's keys and `derived` are absent until the buyer commits.
- § 2.2: collection picks are written out in full in the version the buyer commits to, before the commitment, so both parties' `record_digest` covers the same text.
- Requestable keys are named: `creative_delivery.due`, `commitment.bounds[]` and `pricing[].gross_rate`, besides the `guarantee` field (§ 3, Appendix B).
- § 3 defines the `mixed` marker; `commitment` is `mixed`: `bounds[]` seller-set, `derived` derived, the buyer's keys settable (11 December).
- § 2: a receiver MUST ignore a key the specification does not define, and MUST NOT treat it as a term (#33).
- § 5.7.1 defines `buyer_supplied`: `segments[]` narrow the seller's audiences; `suppression_list { list_id, match_key }` removes people as `audiences.excluded[]` does.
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
- § 3: selectable fields gain `selected[]` (the buyer's choice) and `available_from` collections, replacing per-entry `catalog_ref` (§ 2.2) (#3, #9, #129, #141). Settable fields are `{ allowed, default, value }`; `included[]` always means the seller's base set (11 December).
- Proposal status gains `sold_out` in the roll-up (§ 4.3).
- Line items regrouped into Identity & Lifecycle, Inventory, Targeting, Creative, Terms and Handoff; § 5.8 Transaction eligibility removed (`visibility`, `required_credentials[]` and `terms_acceptance_required` leave the proposal; `eligible_bidders[]` becomes `issued_to.route.allowed_seats[]`) (11 December).
- New `hold` (§ 5.1.3) and `hold_terms` (§ 5.5.4), from PR #143, with extensions from #164 (#66). Replace `hold_status`.
- Inventory: `content_detail` renamed `content_scope` (§ 5.2.2); `availability` moves to Inventory (§ 5.2.3); new `property.ad_policy` replaces `creative_policy` (#53, #134); `environments` moves to the digital profiles.
- Targeting: `audiences` gains `groups[]` and `excluded[]` (#91, PR #151, 14 December); `geo` and `daypart` take typed shapes (§ 5.3); `device`, `frequency_cap`, `addressable_scale`, `activation_route` and `buyer_supplied` move to the profiles.
- Creative: formats from one versioned format registry (#5, #104); `specs` pins `registry_version` and may only tighten (#87); `creative_delivery` gains `method`, `destination`, `due` and `review`, replacing `materials_due` and `approval` (#78, #125); one `assets[]` shape with `revision` and `made_with` (#32, #122, PR #152); `production` becomes service line items.
- Terms: `pricing[]` entries are alternatives named by `pricing_id`, with a `cost_method` vocabulary, `agency_commission`, derived `net_rate` (replaces `seller_rate`) and `min_rate` (replaces `floor`) (#94, #103, #16, #19, PR #146); firm entries replace the review flag (#67, PR #140); `commitment` gains `bounds[]` (replaces `commitment_bounds` and `min_spend`), `pricing_id`, `weeks[]`, `seats[]` and `derived`, and loses `idempotency_key` and flight dates (#126, #127, #128); new `flight`; new `guarantee` replaces `committed_metrics[]`, `delivery_type` and `shortfall_remedy` (PR #147, #93, #163); `measurement_source` becomes `measurement` with `invoiced_on` (#38, #95); `cancellation_policy`, `exclusivity` and new `preemption` from PR #146 (#85, #98).
- Handoff: `transaction_mechanism` is optional, absent = `direct_io`, with PR #145's mapping table; `buying_route`, `serving_platform`, `deal_id_issuance`, `buyer_requirements`, `correlation_id` and `supported_order_systems[]` removed; `serving_mode` moves to the profiles (#101, PR #150); `external_references[]` takes `reference_type` (#124, #132, #68); `reporting` moves to Handoff with report types (PR #147); `billing` is `{ invoicing_party, invoice_period, over_delivery }` (#7, #163).
- Digital profiles: creative inspection and previews must not fire production notifications (#42, PR #118, 14 December). Provisional profile fields named in § 5.7 (14 December).
- **Channel profiles published in § 5.7** (15 December): display, video, CTV and audio (Provisional); out-of-home (Normative, static additions Reserved), from the OOH working sessions of 18 November and 9 December (#49, #96, #125, #148, #149); linear TV, print and in-app additions (Provisional). Profile key statuses Normative, Provisional and Reserved are defined. `environments`, `device`, `frequency_cap` and `addressable_scale` do not apply to OOH; audio `environments` is streaming only.
- OOH: every OOH property carries a `frame` id (one face or screen) or a `venue` id (a place or group sold as one unit), and one DOOH venue-taxonomy entry (OpenOOH 1.2) in `content_categories[]`. OOH `line_type`, `service` and `bills_on` are replaced by core service line items; `screens[]` are properties; spot duration is the `dooh/*` format entry.
- § 5.1.2: a CPM on a service line item counts the delivered impressions of its `applies_to[]` line items (15 December). Not breaking.
- § 5.2.1: an `app` property is checked against app-ads.txt on the developer domain (#165 comment, 15 December). Not breaking.
- § 5.6.2: `ReportingOption` gains optional `evidence[]` (#165 comment, 15 December). Not breaking.
- § 5.5.1: new `cost_method` term `per_unit` for linear spots (11 December).
- New Appendix C: format registry 2026.1, seeded from the IAB New Ad Portfolio (display), the IAB Tech Lab Digital Video and CTV Ad Format Guidelines (video, CTV, DOOH durations and aspect ratios) and OpenRTB Native 1.2 (native); audio, linear and print starter ids; static OOH sizes follow in 2026.2. `dooh/` is a registry namespace (#5, #104, 15 December).
- § 5.1.1, § 5.7.6: MOVE (Australia) named beside Geopath and Route as an OOH audience currency (jaanijuk on #165, 15 December). Not breaking.
- § 5.2.1: PropertyId `type` gains `frame` (one OOH face or screen); `venue` now means a place or group sold as one unit, such as a station. The kind of place stays in `content_categories[]` (premesh on #165, matching OpenOOH's signage-properties draft, 15 December).
- § 2.4: an Interval includes its `start` and excludes its `end`, for every flight, offer window, hold and reporting period (jaanijuk on #165, 15 December). Pricing per local calendar day across midnight or a clock change (#146's `calendar_zone`) follows in 1.1.
- § 5.1.3 holds: one hold per line item, replaced only when the seller grants a new composition; an identical request is an extension; a request after a hold ends starts a new one; only a commitment on the held composition keeps it alive (jaanijuk on #165, 15 December).
- § 5.5.1 firm entries: a seller MAY also decline when an accepted exclusivity term applies and it cannot establish the advertiser's category (`category_unknown`) (jaanijuk on #165, 15 December).
- § 4.1.5: `record_digest` rules: the binding record and its removed paths, RFC 8785 canonical form, `sha256:` digest, byte-for-byte recompute, `record_mismatch` (#142, #63, #45, 15 December). Signing stays in the Trust Layer.
- Seats are one `{ platform, seat_id }` entry each in all three places; grouped per DSP only at handoff (PR #145's grouped SeatRef considered, 15 December). Not breaking.
- § 5.7.6: `ooh.serving_mode` states its marker, `seller-set`, as #148 and #150 defined it. The marker was left out when the profile was consolidated. Not breaking.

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
