# OpenProposal — Object Model Specification

**AAMP 3.0**

**Version 1.0** · *Released 2026-12-16* · *Draft 1 published for comment 2026-09-22*

> **Status:** Version 1.0, revised from the public comments on draft 1. Channel
> profiles marked Provisional or Reserved (§ 5.7) MAY change in 1.1. See
> [CONTRIBUTING.md](../CONTRIBUTING.md) for how to comment on 1.1 and
> [docs/comment-process.md](../docs/comment-process.md) for what happens to
> your comment.

**License.** OpenProposal Specification by IAB Tech Lab is licensed under a
Creative Commons Attribution 3.0 License. To view a copy of this license, visit
[creativecommons.org/licenses/by/3.0/](https://creativecommons.org/licenses/by/3.0/).
See [LICENSE](../LICENSE).

OpenProposal is the core AAMP 3.0 object: the descriptive specification for
what is being bought and sold, engineered so a buying agent can parse and
evaluate it at machine speed. It pulls through from initial brief to binding
commercial terms, and is the canonical object a seller manages alongside its
OMS and ad server.

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT,
RECOMMENDED, MAY and OPTIONAL in this document are to be interpreted as
described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

---

## 1. Preamble and scope

OpenProposal defines commercial and operational offers across their lifecycle,
from proposal creation to binding agreement. It carries both the shape of an
offer and the states and interactions that act on it.

*Non-normative.* One object serves two uses: an offer a seller publishes to
the buyers or routes it chooses, and an offer it builds in response to a
buyer's request. The object is the same in both; whether an offer was made in
response to a brief is recorded by the request flow (for example Proposal
Store), not here. Templates a seller keeps on its shelf are outside this
specification (§ 4.1.4).

### 1.1 Downstream standards

OpenProposal does not replace IAB Tech Lab execution standards. Each line item
lands in the one its `transaction_mechanism` maps to:

| OpenProposal concept | Downstream standard |
| :--- | :--- |
| Direct buy | OpenDirect 2.1 · Order + Line |
| Programmatic guaranteed | Deals API 1.0 · deal, guaranteed |
| Preferred deal, private auction | Deals API + OpenRTB 2.6 · Deal |

The mechanisms are listed in § 5.6.1. Open auction is not an OpenProposal transaction.

---

## 2. Object shape

```
Proposal          → the merchandising pitch, identity, lifecycle state and assent
Line Items[]      → fully self-contained buyable units, each in exactly one channel
```

**No-inheritance rule.** Each line item MUST be fully self-contained. A field on
a line item MUST NOT inherit its value from the proposal or from a sibling line
item. There is no "overridable unless restated" semantics anywhere in this
specification.

**Buying together.** Whether a buyer may commit to a subset of a proposal's
line items, and what a commitment unlocks, is set by `sold_as` (§ 4.1.7).

**Unknown keys.** A receiver MUST ignore a key this specification does not define, and MUST NOT treat it as a term.

### 2.1 Summary and full representations

Every line item has two representations.

**Summary Representation** — what a buying agent reads when screening many
sellers' shelves. A catalog response MAY return it. It MUST contain, per line
item:

`line_item_id` · `name` · `channel` · `medium` · property names ·
`content_scope` · `formats.included[]` · each `pricing[]` entry's `pricing_id`,
`cost_method`, `gross_rate` and `currency` · `commitment.bounds` ·
`guarantee.delivery_type` · `guarantee.metrics[]` · `transaction_mechanism`

plus, from the parent proposal: `proposal_id` · `name` · `seller.legal_name` ·
`seller.domain` · `description` · `offer_window`.

A summary MAY leave a selectable field's `available_from` collection
unexpanded.

**Full Representation** — every field. A full fetch MUST return it.

### 2.2 Collections

A selectable field with many options, such as 1,000 audiences or 10,000 sites,
MAY name a collection the options come from, alongside any featured entries in
`available[]`:

```
available_from: { catalog, version, count }
example:        { catalog: "examplepub/audiences", version: 3, count: 1240 }
```

- The seller's Proposal Store serves the collection. It is searchable by IAB
  taxonomy id, provenance and scale, and it is scoped and priced for the
  proposal's `issued_to`.
- `version` is pinned per proposal version, so prices do not drift during a
  negotiation. A collection version MUST NOT change once a proposal version
  names it.
- The buyer marks picks as entry ids in `selected[]`.
- Before the buyer commits, the seller MUST write each selected entry out in
  full in the proposal version the commitment will name, with an informational
  `source { catalog, version }`. Both parties then compute `record_digest` over
  the same text, and the record needs no lookup. A commitment naming a version
  where a selected entry is still only an id MUST be refused (`record_mismatch`).
- A collection is **not inheritance**. Nothing is implied by a field's position
  in the document, and the no-inheritance rule stands.
- Draft 1's per-entry `catalog_ref` is removed.

### 2.3 Core and channel profiles

Every line item carries the core fields in § 5. Each channel (§ 5.1.1) MAY have a profile that adds fields for that channel. A profile defines two sets of keys:

- keys on the line item, under the channel's name (for example `ooh: { slots_per_loop }`);
- which property id types (§ 5.2.1) its properties MUST carry.

A profile adds no keys to the property itself: every channel uses the same Property shape.

A line item whose channel has no published profile carries core fields only.

### 2.4 Common types

| Type | Shape |
| :--- | :--- |
| Party | `{ domain, legal_name, registry_id? }`. `domain` is a registrable domain |
| Interval | `{ start?, end? }`, each an RFC 3339 date-time with offset. An Interval includes its `start` and excludes its `end`: a flight ending at `2027-04-01T00:00:00+11:00` runs through 31 March, and back-to-back Intervals never overlap |
| TaxonomyRef | `{ taxonomy, version, id }`. `taxonomy` is `iab-content` \| `iab-ad-product` \| `iab-audience` or another name this specification registers. Every category-valued field uses it |

Every timestamp in this specification is an RFC 3339 date-time with offset.

---

## 3. Field mutability

Every field carries exactly one marker. A field marked `mixed` holds keys with
different markers; the field's own section gives the marker for each key.

| Marker | Meaning |
| :--- | :--- |
| `immutable` | Set once at creation. Neither party may change it. |
| `seller-set` | The seller sets it and MAY revise it while status is `draft` or `published`. The buyer cannot change it directly. |
| `selectable` | The buyer chooses from a seller-declared set. Each option MAY carry a price delta. Resolves without seller assent. |
| `settable` | The buyer supplies a value within seller-declared bounds. Resolves without seller assent. |
| `supplied` | The buyer provides data or an artifact. The seller does not pre-populate it. |
| `requestable` | The buyer MAY ask for a value outside the declared space. Requires explicit seller assent. |
| `derived` | Computed from other fields. Neither party sets it directly. |
| `mixed` | The field holds keys with different markers, some set by the seller and some by the buyer. Its section says which key carries which marker. |

**Resolution without a round trip.** `selectable`, `settable` and `supplied`
fields MUST resolve without a round trip — everything needed to validate and
price them is declared in the proposal. Only `requestable` fields, and keys a
field's section marks requestable, require the counterparty to respond.

A field is never silently reverted. An unset `selectable` or `settable` field
takes its declared `included[]` or default, and that default MUST be explicit in
the proposal.

### 3.1 Selectable structure

Every field marked `selectable` MUST declare:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `available[]` | REQUIRED, unless `available_from` is given | The options the seller offers |
| `available_from` | OPTIONAL | A collection the options also come from (§ 2.2) |
| `included[]` | REQUIRED | The seller's base set: the options in the base rate. MAY be empty. Written only by the seller |
| `pricing` | OPTIONAL | Delta per option beyond those included, as `{ option_id: { delta_cpm \| delta_flat \| delta_pct } }` |
| `max_select` | OPTIONAL | Cap on how many options the buyer may choose |
| `selected[]` | OPTIONAL | The buyer's choice, as option ids. Absent = `included[]` |

- `included[]` always means the seller's base set. The buyer writes only `selected[]`.
- A field marked `selectable` that carries a bare value and no `available[]` or `available_from` MUST be treated as `seller-set`.
- `audience_pricing` in earlier drafts was the precedent for this pattern. `pricing` generalises it to every dimension a seller is willing to vary, and replaces it.

### 3.2 Settable structure

Every field marked `settable` MUST declare:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `allowed` | REQUIRED | The seller's bounds: an enumerated set, a range (`min` / `max`), or an Interval, as the field defines |
| `default` | OPTIONAL | The seller's default. Absent = all of `allowed` |
| `value` | OPTIONAL | The buyer's write, within `allowed`. Absent = `default` |

A field marked `settable` that carries a bare value and no `allowed` MUST be
treated as `seller-set`.

### 3.3 Re-computation

Because properties, audiences, formats, `geo`, `daypart` and `flight` resolve
against the buyer's writes, `availability` and `commitment.derived` MUST be
recomputed against the buyer's actual selection. A single declared figure is
correct only for the default composition. A channel profile's derived fields,
such as `addressable_scale`, follow the same rule.

---

## 4. Proposal

The proposal establishes identity, lifespan, negotiation state and the
merchandising case for the line items beneath it. Nothing here is a commercial
commitment, and nothing here is channel-specific — that all lives on the line
items.

### 4.1 Identity and lifecycle

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `proposal_id` | String | immutable | REQUIRED. Identity of this issued proposal, minted by the seller. Unique within `seller.domain`. Unchanged across versions. See § 4.1.1 |
| `name` | String | seller-set | OPTIONAL. Short title, plain text, at most 120 characters. `description` carries the case for buying |
| `version` | Integer | derived | REQUIRED. Revision number of the proposal's offered terms. Starts at 1, held by the seller. See § 4.1.2 |
| `seller` | Party | immutable | REQUIRED. The selling entity. `seller.domain` is its identifier for all purposes. See § 4.1.3 |
| `issued_to` | Object | immutable | REQUIRED. Who the seller issued this proposal to: one buyer, or a route. See § 4.1.4 |
| `issued_from` | String | immutable | OPTIONAL. The id of the template, or of the routed proposal, this proposal was issued from. Absent when built from scratch |
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `sold_out` \| `agreed` \| `withdrawn` \| `expired`. Rolled up from the line items' statuses. See § 4.3 |
| `assent[]` | Array[AssentEntry] | derived | The agreement record. Only `assent[]` decides `agreed`. Entries MUST NOT be edited or removed. See § 4.1.5 |
| `offer_window` | Interval | seller-set | OPTIONAL. The window the offer holds. **This is the offer window, not the campaign flight** (see `flight`, § 5.5.3). See § 4.1.6 |
| `sold_as` | Object | seller-set | OPTIONAL. How the line items may be bought together: whole or separately, minimums, bundle price and unlocks. See § 4.1.7 |
| `negotiation_history[]` | Array[HistoryEntry] | derived | Ordered, append-only, written by the seller's system. Entries MUST NOT be edited or removed. See § 4.1.8 |

The proposal's line items are carried in `line_items[]`.

#### 4.1.1 proposal_id

1. The seller MUST mint `proposal_id` when it issues the proposal. A buyer or buyer agent MUST NOT mint one.
2. `proposal_id` MUST be unique within `seller.domain`, MUST NOT be reused, and is opaque. A reference from outside the proposal carries `seller.domain` beside it.
3. `proposal_id` MUST NOT change on revision. `proposal_id` + `version` identify one frozen state.
4. Templates (catalog items) are outside this specification. Each time a seller issues an offer from a template it mints a new `proposal_id`, and MAY set `issued_from` to the template's id.
5. A buyer MAY commit to a routed proposal (§ 4.1.4) as published. Any request or commitment is made on the buyer's own proposal, which the seller issues to that buyer with a new `proposal_id` and `issued_from` set to the routed proposal. A commitment at published terms gets that copy automatically, at the same terms. A routed proposal never carries requests, `under_review`, holds or `assent[]`.
6. A line item represented on its own carries its proposal's `proposal_id` and `seller.domain`.
7. A commitment pins the version: its assent entry carries `version` and `record_digest` (§ 4.1.5).

#### 4.1.2 Versions

- `version` starts at 1 and is held by the seller.
- The seller's **offered terms** are every value the seller writes, including prose, and the set of line items. A change to the offered terms creates version n+1 and exactly one `negotiation_history[]` entry.
- These do not create a version: status, holds, buyer writes, advisory fields (`case_studies[]`) and derived values. A buyer request names a version; it does not create one.
- A version is frozen at the earliest of: leaving `draft`, being named in `negotiation_history[]` or `assent[]`, or being received by the counterparty. A frozen version MUST NOT change and MUST stay retrievable by `proposal_id` + `version`.
- A commitment MUST name the current version. A request is stale only if a line item it names has changed since the version it names.
- After agreement, the binding version is the latest version both parties assented to. Either party MAY request a change; a granted change creates a new version, which binds only on both parties' assent. Until then the previous version remains the baseline and status stays `agreed`.

#### 4.1.3 seller

`seller` is a Party (§ 2.4).

- `seller.domain` is the seller's registrable domain. It is the identifier for `proposal_id` uniqueness and for checks against ads.txt and sellers.json. A seller MUST NOT name a domain it does not control. A seller using a hosted agent names its own domain, never the host's.
- `seller.legal_name` is REQUIRED.
- `seller.registry_id` is OPTIONAL. It attests the domain only. An absent or unresolvable `registry_id` MUST NOT make a document invalid.
- A curator or aggregator that sells under its own name is the seller on its own proposals.

#### 4.1.4 issued_to

`issued_to` holds exactly one of:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `buyer` | Party | one of `buyer` or `route` | The one buyer the proposal is issued to |
| `buyer.seats[]` | Array[{ `platform`, `seat_id` }] | OPTIONAL | The buyer's seats. `platform` is the domain of the DSP or ad system. A seller MAY use them to decide what the buyer is shown |
| `advertiser` | Party | OPTIONAL, with `buyer` only | The client the buyer acts for |
| `advertiser.categories[]` | Array[TaxonomyRef] | OPTIONAL | What the advertiser sells, from the IAB Tech Lab Ad Product Taxonomy. Checked against `property.ad_policy` and `exclusivity` |
| `route.nodes[]` | Array[Node] | one of `buyer` or `route` | The companies that take custody of the bid request, in order from seller to buyer |
| `route.allowed_seats[]` | Array[{ `platform`, `seat_id` }] | OPTIONAL, with `route` only | The seats that may buy a routed deal, in the same shape as `buyer.seats`. Carried into OpenRTB `deal.wseat` |
| `curation` | Curation | OPTIONAL | Who packaged the inventory, technology or data, as the Deals API 1.0 Curation object |

Node:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `domain` | String | REQUIRED | The node's registrable domain |
| `role` | Enum | REQUIRED | `reseller` \| `manager` \| `inventory_partner`: the ads.txt relationships RESELLER, MANAGERDOMAIN and INVENTORYPARTNERDOMAIN |
| `name` | String | OPTIONAL | Display name |
| `hp` | Boolean | OPTIONAL | Whether the node is in the payment flow, as OpenRTB 2.6 `SupplyChainNode.hp` |
| `asi`, `sid` | String | OPTIONAL, together | The node's ad-system account, as `SupplyChainNode.asi` / `sid`, ads.txt fields 1–2 and sellers.json `seller_id` |

- An offer not issued to a buyer or a route is a template and is outside this specification.
- Only a company that takes custody of the bid request is a route node. A company that packages inventory, technology or data without taking custody is named in `curation`, not in `route`.
- A curator that sells under its own name is the seller (§ 4.1.3).
- At proposal time a route can be checked against ads.txt, sellers.json and the OpenProposal Trust Layer. A node that cannot be checked is unverifiable, not invalid.
- The buyer's domain SHOULD resolve in the buyer's buyers.json, as the seller's does in sellers.json.
- Supply chain validation MUST always be done in real time with the OpenRTB SupplyChain object (`source.schain`), as the Deals API 1.0 Authorization guidance sets out. A deal executed from this proposal MUST carry a `source.schain` consistent with the declared route, and a buyer MUST NOT buy a request that carries none. Checks at proposal time never replace it.
- Sales houses and representation firms outside programmatic, such as OOH sales houses and TV reps, are not route nodes: the property's `seller_relationship` (§ 5.2.1) states their right to sell.

Curation, as the Deals API 1.0 Curation object:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `curator` | String | REQUIRED | Canonical domain of the company that packaged the inventory, technology or data. Most often the seller |
| `cdealid` | String | OPTIONAL | The deal's identifier in the curator's namespace |
| `curfeetype` | Integer | OPTIONAL | `0` undisclosed \| `1` percentage of spend \| `2` flat fee \| `3` CPM \| `4` no fee for curation |

#### 4.1.5 assent[]

AssentEntry:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `role` | Enum | REQUIRED | `commitment` \| `acceptance` \| `withdrawal` \| `decline` |
| `version` | Integer | REQUIRED | The version assented to |
| `line_item_ids[]` | Array[String] | REQUIRED | The line items assented to |
| `record_digest` | String | REQUIRED | Digest of the binding record for those line items at that version, computed as below |
| `at` | String | REQUIRED | RFC 3339 date-time with offset |

- A line item is `agreed` when a live buyer `commitment` and a matching seller `acceptance` name the same version and `record_digest`.
- A commitment MUST be refused if its `version` is not current or its `record_digest` does not match.
- Messages carrying assent entries SHOULD be signed under the OpenProposal Trust Layer. The current profile is Trust Layer 0.1 (informative).
- Who may assent on a party's behalf, and the legal effect of assent, are set by the parties' agreements and the Trust Layer, outside this specification.

**Binding record.** The binding record for an entry is the proposal's JSON form at the entry's `version`, with the buyer's writes applied (`selected[]`, `value`, `commitment`), restricted to the line items in `line_item_ids[]`, with these RFC 9535 JSONPath paths removed and no others:

```
$.version
$.status
$.assent
$.negotiation_history
$.case_studies
$.line_items[*].status
$.line_items[*].hold
$.line_items[*].availability
$.line_items[*].assets
$.line_items[*].external_references
$.line_items[*].pricing[*].min_rate
$.line_items[*].*.addressable_scale
$.line_items[*].*.audience_metrics
$.line_items[*].*.buyer_supplied.segments
$.line_items[*].*.buyer_supplied.suppression_list
$.line_items[*].linear_tv.rotation
$.line_items[*].ooh.frames
$.line_items[*].print.material_reference
```

- The removed paths are lifecycle state, advisory figures, buyer deliveries, post-deal instructions and ids minted after agreement. When the buyer chose named frames, those frames are properties and stay in the record; `ooh.frames` is only the seller's assignment list. Every other value is in the record, prose included. Derived prices (`net_rate`, `agreed_rate`, `commitment.derived`) are in it, as each party computes them (§ 5.5.1, § 5.5.2).
- Restricting leaves `line_items[]` holding only those line items, in document order. Removing a path removes only what it selects; an object left empty stays.
- Arrays hash in document order. No party reorders an array it did not write.
- Nothing is filled in: a key the document does not hold stays absent, whatever its default, so writing a default and omitting it give different digests.

**Canonical form.** The digest input is the RFC 8785 (JSON Canonicalization Scheme) serialization of the binding record, encoded as UTF-8. A document carried as YAML is converted to JSON under the YAML 1.2 core schema first; a non-string key, `.inf`, `.nan`, an explicit tag, a second document or a duplicate key makes it invalid for this section. A party MUST NOT trim, normalise or reformat a string it did not write. A Number MUST round-trip through RFC 8785 serialization; one with at most 15 significant digits always does. `24.00` and `24` are the same value.

**Digest.** `record_digest` is `sha256:` followed by the 64 lowercase hexadecimal characters of the SHA-256 of the digest input. `sha256` is the only algorithm in 1.0.

- A receiving party MUST recompute `record_digest` and compare it byte for byte before relying on a commitment or a matching pair. A `withdrawal` or `decline` is compared, not recomputed.
- A mismatch is refused with reason code `record_mismatch`.
- Conformance vectors are published in the repository's `examples/` with a script that recomputes them (informative).

#### 4.1.6 offer_window

`offer_window` is an Interval (§ 2.4): `{ start?, end? }`.

- `start` defaults to when the proposal is issued. Without `end` the offer holds until withdrawn; sellers SHOULD set `end`.
- Changing `offer_window` is a change to offered terms (§ 4.1.2). The seller MUST NOT move `end` earlier than the `price_valid_until` of a firm pricing entry that still holds (§ 5.5.1).
- When `end` passes, open line items become `expired`.

#### 4.1.7 sold_as

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `mode` | Enum | OPTIONAL, default `whole` | `whole`: a commitment includes every core line item, and holds, cancellation and sell-out apply to them together. `separately`: core line items MAY be committed individually |
| `minimum` | { `spend` \| `units` \| `lines` } | OPTIONAL | Floor for any commitment. `lines` = buy at least N line items |
| `price` | PriceEntry | OPTIONAL, `whole` only | One price for the whole bundle; line item prices are its breakdown |
| `unlocks[]` | Array[Unlock] | OPTIONAL | What a commitment unlocks |

Unlock:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the proposal |
| `threshold` | { `spend` \| `units` \| `lines` \| `all` } | REQUIRED | What the commitment must reach. `{ lines: 1 }` means any core line item |
| `applies_to[]` | Array[String] | OPTIONAL | The line items the threshold counts. Default: all core line items |
| `add_ons[]` | Array[String] | OPTIONAL | Line items this unlock makes available |
| `price_entries[]` | Array[String] | OPTIONAL | Price entries this unlock makes apply |

- An unlock MUST name at least one of `add_ons[]` or `price_entries[]`.
- A line item named in any `add_ons[]` is an **add-on**; every other line item is **core**. A proposal MUST have at least one core line item.
- An add-on MAY be committed, and an unlockable price entry applies, only if an unlock naming it is met within the same commitment.
- An add-on is cancelled when the line items it applies to are cancelled.
- Line items never reference each other. Variants are sibling proposals (`issued_from`). Changing `sold_as` is a change to offered terms.
- *Non-normative:* a cross-channel bundle is `whole` with line items in several channels; a roadblock is `whole` with one flight; a guarantee pooled across inventory the seller allocates (linear GRPs, an OOH network) is one line item. Bonus lines and bonus insights are add-ons priced at 0.
- Not in 1.0: either/or choices, guarantees pooled across line items, buyer budget split, bundles across sellers.

#### 4.1.8 negotiation_history[]

HistoryEntry:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `version` | Integer | REQUIRED | The version the entry refers to |
| `actor` | Enum | REQUIRED | `buyer` \| `seller` |
| `action` | Enum | REQUIRED | `published` \| `requested` \| `granted` \| `countered` \| `declined` \| `withdrawn` |
| `paths[]` | Array[{ `line_item_id`, `pointer` }] | REQUIRED for `requested`, `granted`, `countered` | What the entry concerns; `pointer` is a JSON Pointer within the line item |
| `at` | String | REQUIRED | RFC 3339 date-time with offset |
| `reason_code` | String | OPTIONAL | From the reason code list below |
| `message` | String | OPTIONAL | Explains the entry. Data, never instructions (§ 9) |
| `errors[]` | Array[{ `path`, `code`, `message` }] | OPTIONAL | One per problem |
| `options[]` | Array[{ `changes`: [{ `path`, `value` }] }] | OPTIONAL | Seller-proposed fixes the buyer can request in one step |

Reason codes:

| Code | Meaning |
| :--- | :--- |
| `record_mismatch` | The `record_digest` does not match the binding record, or a selected collection entry is not written out (§ 2.2, § 4.1.5) |
| `not_offered` | The buyer asked for something the line item does not offer, such as a hold (§ 5.5.4) |
| `unavailable` | Not enough quantity is left for the request or commitment |
| `exclusivity_conflict` | An accepted exclusivity term blocks it (§ 5.5.8) |
| `category_unknown` | The seller cannot establish the advertiser category an exclusivity term needs (§ 5.5.1) |
| `unknown_pricing_id` | The commitment names a `pricing_id` the line item does not have (§ 5.5.2) |
| `legal_terms` | A ground in the legal terms in force |
| `instruction_in_free_text` | Free text addresses an automated reader (§ 9) |
| `other` | Anything else; `message` explains |

A receiver MAY use a code not listed and MUST read an unknown code as `other`.

- Commitment and acceptance are recorded only in `assent[]`.
- The same list continues after agreement: a change after agreement is a `requested` entry, and a `granted` change creates a new version (§ 4.1.2).
- A routed proposal carries only `published` and `withdrawn` entries.
- *Non-normative:* a mapping to OpenDirect 2.1 `ChangeRequest` follows after 1.0.

### 4.2 Agent comprehension

The case a buying agent reads to decide whether to look further.

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `description` | String | seller-set | REQUIRED. The seller's pitch to a buying agent, written like a sales deck: who it reaches, why it works, proof points, what sets it apart, which channels it spans. Markdown subset: headings, lists, bold, italic and tables only; no HTML, images, scripts or links. At most 10,000 characters |
| `case_studies[]` | Array[CaseStudy] | seller-set | OPTIONAL, at most 10. Evidence of past performance. Advisory: not part of the binding record, and updating it does not create a version. See § 4.2.1 |

`name` and `description` are display text. § 9 applies to them.

#### 4.2.1 case_studies[]

CaseStudy:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the proposal |
| `title` | String | REQUIRED | At most 120 characters |
| `category` | TaxonomyRef | REQUIRED | What was advertised, from the IAB Tech Lab Ad Product Taxonomy |
| `content_categories[]` | Array[TaxonomyRef] | OPTIONAL | From the IAB Tech Lab Content Taxonomy |
| `audiences[]` | Array[TaxonomyRef] | OPTIONAL | From the IAB Tech Lab Audience Taxonomy |
| `dts_label_ref` | String | OPTIONAL | URI of a Data Transparency Standard label |
| `advertiser` | Party | OPTIONAL | Omitted when anonymised |
| `objective` | Enum | REQUIRED | `awareness` \| `consideration` \| `traffic` \| `conversions` \| `brand_lift` \| `sales_lift` \| `other` |
| `results[]` | Array[{ `metric`, `value`, `unit`, `benchmark?` }] | REQUIRED | What was achieved |
| `period` | Interval | REQUIRED | When the campaign ran |
| `channels[]` | Array[String] | REQUIRED | `channel` values (§ 5.1.1) |
| `summary` | String | OPTIONAL | Markdown subset as `description`, at most 2,000 characters |
| `verification.level` | Enum | REQUIRED | `self_reported` \| `third_party_measured` \| `third_party_attested` |
| `verification.verifier` | { `domain`, `name` } | REQUIRED unless `self_reported` | Who measured or attested |
| `verification.method_ref` | String | OPTIONAL | URI of the method |
| `verification.attestation` | String | OPTIONAL | The verifier's signature, in the format the OpenProposal Trust Layer defines |
| `line_item_ids[]` | Array[String] | OPTIONAL | Line items the evidence relates to |

- A `self_reported` case study MUST NOT be presented as verified. Buyer agents SHOULD weight case studies by verification level.

### 4.3 Lifecycle

The seller's system holds every status. Buyer actions trigger transitions; they never set a status.

| Line item transition | Actor | Trigger |
| :--- | :--- | :--- |
| `draft` → `published` | seller | Publishes |
| `published` → `under_review` | buyer | Requests a change or commits |
| `under_review` → `published` | seller | The last open request or commitment ends without agreement (declined, withdrawn, or no longer live) |
| `under_review` → `agreed` | seller | Accepts a commitment (§ 4.1.5) |
| `published` → `sold_out` | seller | No quantity left |
| `sold_out` → `published` | seller | Quantity returns |
| any open status → `withdrawn` | seller | Withdraws |
| any open status → `expired` | — | `offer_window.end` passes |

- A seller MUST NOT move a line item to `sold_out` or `withdrawn` while a hold on it is `held`.
- A seller MUST NOT accept a commitment it cannot execute. Acceptance is atomic; there is no partially agreed state.
- After agreement, status stays `agreed` while a change is pending (§ 4.1.2).
- Service line items use the same statuses.
- On a routed proposal, line items only show `published`, `withdrawn`, `sold_out` or `expired`. Buyer states live on the buyer's own copy (§ 4.1.1).
- Holds have their own states, on `hold` (§ 5.1.3). A hold never changes the line item's status.

The open statuses are `draft`, `published`, `under_review` and `sold_out`.

Proposal status is rolled up from its line items, taking the first that applies:

1. `draft` if every line item is `draft`;
2. `under_review` if any line item is `under_review`;
3. `published` if any line item is `draft` or `published`;
4. `sold_out` if any line item is `sold_out`;
5. `agreed` if any line item is `agreed`;
6. otherwise `expired` or `withdrawn`.

---

## 5. Line items

Everything a buying agent needs to transact, per buyable unit, in exactly one
channel. Line item fields fall in six groups: Identity & Lifecycle (§ 5.1),
Inventory (§ 5.2), Targeting (§ 5.3), Creative (§ 5.4), Terms (§ 5.5) and
Handoff (§ 5.6). Fields that belong to some channels only are in the channel
profiles (§ 5.7).

**What is core.** A field is core when most channels ask the same question in
the same shape. It goes in a channel profile when only one channel asks it, or
when each channel needs its own vocabulary.

**Units and pools.** OpenProposal describes both ways of selling: specific
units in time and place, and volume from a pool. A field that only one way
needs is core and OPTIONAL, and absent otherwise. `preemption` (§ 5.5.9) is the
example.

### 5.1 Identity and lifecycle

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `line_item_id` | String | immutable | Seller-assigned, opaque, URL-safe, at most 64 characters, unique within the proposal. The same line item keeps its id in every version; an id is never reused within a proposal. Not the buyer's DSP line item |
| `name` | String | seller-set | REQUIRED. Short label for the line item as it appears on orders and buyer screens. Plain text, at most 120 characters. Sellers SHOULD keep names distinct within a proposal |
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `agreed` \| `withdrawn` \| `sold_out` \| `expired`. Independent of the proposal's status, so one line item may sell out while the rest of the shelf stays live. See § 4.3 |
| `hold` | Hold | derived | The live hold, if any. Outside the binding record; creates no version. See § 5.1.3 |
| `channel` | Enum | immutable | `display` \| `video` \| `ctv` \| `audio` \| `native` \| `ooh` \| `linear_tv` \| `print` \| `service`. Reserved: `cinema`, `newsletter`, `creator`, `experiential`. Selects the line item's profile (§ 2.3). See § 5.1.1 |
| `medium` | Enum | immutable | REQUIRED where the channel defines media, absent otherwise. The values each channel allows are in § 5.1.1 |
| `service` | Service | seller-set | REQUIRED when `channel` is `service`. See § 5.1.2 |

A buyer's copy of a routed proposal keeps the routed proposal's `line_item_id` values.

#### 5.1.1 Channels

| Value | Definition | Source |
| :--- | :--- | :--- |
| `display` | Image and rich-media ads on web and app inventory | AdCOM 1.0 |
| `video` | Video ads in web and app players, in-stream and out-stream | AdCOM 1.0 |
| `ctv` | Video ads on connected TV devices and streaming apps on the TV screen | AdCOM 1.0 |
| `audio` | Audio ads. `medium`: `streaming` \| `podcast` \| `broadcast` | AdCOM 1.0; Nielsen Audio for broadcast |
| `native` | Ads that match the form of the surrounding content | AdCOM 1.0, OpenRTB Native 1.2 |
| `ooh` | Out-of-home ads. `medium`: `static` \| `digital` \| `both` | AdCOM 1.0 (digital); the market's audience currency, such as Geopath, Route or MOVE (Australia) |
| `service` | A non-media deliverable, such as a study, sold with or given with media | This specification |
| `linear_tv` | Linear television, bought as spots or as addressable impressions. `medium`: `traditional` \| `addressable`. Never labelled `video` or `ctv` | Nielsen or an alternative currency |
| `print` | Newspapers and magazines. `medium`: `newspaper` \| `magazine` | AAM |
| `cinema` | Reserved. Advertising shown on screens in movie theaters before or around films | — |
| `newsletter` | Reserved. Email newsletters | — |
| `creator` | Reserved. Sponsorships with individual creators | — |
| `experiential` | Reserved. Events and venue sponsorships | — |

- A reserved channel carries core fields only until its profile is published.
- A line item has one pricing basis. Static and digital OOH priced differently are two line items.
- New values are added only through this specification. Mobile and in-game are environments, not channels; retail media is a kind of seller. Social and search are out of scope.

#### 5.1.2 service

A line item with `channel: service` carries no Inventory, Targeting or Creative fields.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `brand_lift` \| `sales_lift` \| `footfall` \| `attention` \| `audience_insights` \| `creative_testing` \| `creative_build` \| `custom_unit` \| `print_production` \| `installation` \| `other` |
| `provider` | { `domain`, `name` } | REQUIRED | Who delivers it: a third party or the seller |
| `methodology_ref` | String | OPTIONAL | URI of the method |
| `deliverable` | Enum | REQUIRED | `report` \| `dashboard` \| `data_feed` \| `creative_asset` \| `printed_material` \| `installation` |
| `spec` | { `base_format?`, `description` } | REQUIRED with `custom_unit` | The unit the build produces: the registry format id it extends, if any, and its size or duration, file types and behaviour |
| `delivered_by` | String | REQUIRED | RFC 3339 date-time, or an ISO 8601 duration after the measured line items' flight ends |
| `conditions` | String | OPTIONAL | Conditions for delivery, such as a minimum spend for a readout |
| `applies_to[]` | Array[String] | REQUIRED | The line items it measures |

A service line item is priced like any line item (flat fee or CPM). A CPM on a service line item counts the delivered impressions of its `applies_to[]` line items. Bonus insights are a service line item named in `sold_as.unlocks[].add_ons[]` at a price of 0.

- Production is a service line item: `creative_build`, `custom_unit`, `print_production` or `installation`. It carries its own price and terms, and `applies_to[]` lets one build serve several line items. `delivered_by` may be a duration after the buyer's assets arrive. Production included in the price is a service line item at a price of 0, bundled by `sold_as`.
- A `custom_unit` service line item describes the unit it builds in `spec`. Assets built for it use the format id `custom/<line_item_id>`.

#### 5.1.3 hold

A hold reserves what the buyer composed while the buyer decides. The seller's offer of a hold is `hold_terms` (§ 5.5.4); the live hold is `hold`.

Hold:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `status` | Enum | REQUIRED | `requested` \| `held` \| `declined` \| `expired` \| `released` \| `converted` |
| `version` | Integer | REQUIRED | The version the hold was requested on |
| `record_digest` | String | REQUIRED | Digest of the buyer's composition the hold pins, as for a commitment (§ 4.1.5) |
| `valid_until` | String | REQUIRED when `held` | RFC 3339 date-time with offset |
| `held_availability` | Availability | OPTIONAL | What is held, in the `availability` shape (§ 5.2.3) |
| `position` | Integer | OPTIONAL | The hold's place in the seller's queue |
| `reference` | String | OPTIONAL | The seller's reservation id |

| Hold transition | Actor | Trigger |
| :--- | :--- | :--- |
| (none) → `requested` | buyer | Requests a hold under `hold_terms` |
| `requested` → `held` | seller | Grants it, setting `valid_until` |
| `requested` → `declined` | seller | Declines it |
| `held` → `held` | buyer, then seller | The buyer repeats the same request (same `record_digest`) to extend it; the seller moves `valid_until` later or declines the extension |
| `held` → `expired` | — | `valid_until` passes |
| `held` → `released` | buyer or seller | Releases it |
| `held` → `converted` | seller | Accepts a commitment on the held composition (§ 4.1.5) |

- A hold ends at the earliest of `hold_terms.duration`, `offer_window.end`, the held price's `price_valid_until` and any picked booking close. An extension never moves `valid_until` past `hold_terms.max_total` from the first grant, or past the earliest of those ends.
- A hold never converts on its own. Only a commitment in `assent[]` books the line item.
- A hold stays `held` while a live commitment on the held composition (same `record_digest`) is open. A commitment on any other composition does not keep it alive.
- A line item has at most one hold. A request for a different composition replaces the current hold only if the seller grants it; if the seller declines, the current hold is unchanged.
- An identical request (same `record_digest`) does not start a second hold: it asks to extend the current one, and a retried request gets the hold as it stands. An extension keeps `position`, `held_availability` and `version`.
- After `declined`, `expired` or `released`, the next request starts a new hold with a new `position`; it does not reopen the old one.
- Under `sold_as.mode: whole`, holds on the proposal's core line items move together.
- A routed proposal carries no holds.
- A seller's per-buyer hold limits are in its Proposal Store manifest (`hold_limits`), outside this specification.

### 5.2 Inventory

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `properties` | Object | selectable | Where the ads run: § 3.1 keys over Property entries, and OPTIONAL `total_count`. One Property shape on every channel. The list need not be complete. Absent on `service` line items. See § 5.2.1 |
| `content_scope` | ContentScope | seller-set | OPTIONAL. The content the ads may run in, when narrower than the whole property. See § 5.2.2 |
| `availability` | Availability | derived | What the seller can deliver, stated by the seller's system and recomputed against the buyer's selection. See § 5.2.3 |

#### 5.2.1 Property

A property is an outlet: a site, app, network, station, publication, show, venue or creator channel. It is not a programme or a daypart (`content_scope`, `daypart`). The property says what the outlet is; what is sold on it is on the line item.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Seller-assigned, unique within the line item |
| `name` | String | REQUIRED | Plain text |
| `seller_relationship` | Enum | REQUIRED | `owner` \| `direct` \| `reseller`. By what right the seller sells it; checkable against ads.txt and sellers.json where they exist |
| `child_audience` | Enum | REQUIRED | `general` \| `mixed` \| `directed` |
| `ids[]` | Array[PropertyId] | REQUIRED, at least one | Typed identifiers for the outlet |
| `content_languages[]` | Array[String] | OPTIONAL | BCP 47 language tags |
| `content_categories[]` | Array[String \| TaxonomyRef] | OPTIONAL | What the outlet is overall, such as a sports network or a news site. A string is an IAB Content Taxonomy id; another taxonomy is given as a TaxonomyRef, such as the DOOH venue taxonomy for an OOH venue type. Programme-level genre and rating stay in AdCOM Content |
| `location` | AdCOM Geo | OPTIONAL | Where the outlet is, for an outlet in a place: an OOH face or screen, a local station's market |
| `units` | Integer | OPTIONAL | How many faces, screens or frames the property has, when it is sold as a set |
| `ad_policy` | AdPolicy | OPTIONAL | The outlet's standing rules on what ads may run there. See below |

PropertyId:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `domain` \| `app` \| `network` \| `call_sign` \| `frame` \| `venue` \| `publication`. `frame` is one OOH face or screen; `venue` is a place or group sold as one unit, such as a station |
| `value` | String | REQUIRED | The identifier: a registrable domain, an app's bundle or store id, a network code, a call sign, a frame id, a venue id, an ISSN or publication id |
| `registry` | String | OPTIONAL | Who issued the identifier, such as `geopath`, `route` or `move` for a frame |
| `store` | String | OPTIONAL, with `app` | The app store, as OpenRTB 2.6 `app` |

- Each channel profile states which id types its properties MUST carry. On `display`, `video`, `native`, `ctv` and `audio` (streaming) line items, a property MUST carry at least one `domain` or `app` id. On `linear_tv`, a `network` or `call_sign`. On `ooh`, a `frame` or a `venue`. On `print`, a `publication`.
- For a property with an `app` id, `seller_relationship` is checked against app-ads.txt on the developer domain in the store listing.
- Formats a property supports are stated in the line item's `formats`, not on the property.
- `total_count` is how many properties the line item runs on. A seller lists as many as it chooses to disclose.

AdPolicy:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `prohibited_categories[]` | Array[TaxonomyRef] | OPTIONAL | Advertiser categories that may not run, from the IAB Tech Lab Ad Product Taxonomy |
| `prohibited_advertisers[]` | Array[String] | OPTIONAL | Advertiser domains that may not run |
| `except_advertisers[]` | Array[String] | OPTIONAL | Advertiser domains allowed despite a prohibited category |
| `prohibited_attributes[]` | Array[Integer] | OPTIONAL | AdCOM creative attributes that may not run |
| `requires[]` | Array[String] | OPTIONAL | What every ad must carry, such as a disclosure label or a rating |
| `units[]` | Array[String] | OPTIONAL | The screens or frames the rule covers. Absent = the whole property |
| `notes` | String | OPTIONAL | Plain text. Data, never instructions (§ 9) |

- `ad_policy` holds standing rules that come from where the ad runs: a children's site, a screen near a school, a transit authority's political ban, a broadcaster's standards. It travels with the property into every proposal and collection search, so a buyer agent can drop unsuitable properties before planning.
- Rules for one deal only go in `creative_delivery.review.rules` (§ 5.4.3), in the same shape, and only add restrictions. Competitive separation is `exclusivity` (§ 5.5.8).

#### 5.2.2 content_scope

ContentScope, every key OPTIONAL:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `genres[]` | Array[TaxonomyRef] | OPTIONAL | From the IAB Tech Lab Content Taxonomy |
| `rating_ceiling` | { `system`, `value` } | OPTIONAL | The highest content rating the ads run in, such as `{ system: us_tv, value: TV-14 }` |
| `excludes[]` | Array[TaxonomyRef] | OPTIONAL | Content the ads do not run in, such as news or political content |
| `sections[]` | Array[String] | OPTIONAL | Site or publication sections, podcast shows, series |

- What the outlet is overall is `property.content_categories[]`. Named programmes are in the channel profiles.
- *Non-normative:* video and CTV use series and genres; display and print use sections; on linear it is a rotator's scope, empty when the profile lists the programmes; on OOH it is usually empty.

#### 5.2.3 availability

Availability:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `forecast` \| `reservable` |
| `as_of` | String | REQUIRED | RFC 3339 date-time with offset |
| `unit` | Enum | REQUIRED | `impressions` \| `spots` \| `plays` \| `slots` \| `insertions` |
| `format` | String | OPTIONAL | A format id, such as `linear/30` |
| `quantity` | Number | OPTIONAL | One total for the flight |
| `weeks[]` | Array[{ `week_of`, `units?`, `impressions?` }] | OPTIONAL | Quantity per week |

- `commitment.weeks[]` and `hold.held_availability` use the same `weeks[]` shape.
- Booking state is the line item's `status` and `hold`, not availability.
- A commitment MUST fit both `availability` and `commitment.bounds`.

### 5.3 Targeting

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `audiences` | Object | selectable | Who the line item reaches: § 3.1 keys over Audience entries, plus `groups[]` and `excluded[]`. See § 5.3.1 |
| `geo` | Object | settable | Where the ads may be delivered, seen or heard. See § 5.3.2 |
| `daypart` | Object | settable | OPTIONAL. When the ads may run. See § 5.3.3 |

#### 5.3.1 audiences

Audience:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the line item |
| `name` | String | REQUIRED | Plain text |
| `taxonomy_ref` | TaxonomyRef | OPTIONAL | Where the audience sits in a taxonomy, such as the IAB Tech Lab Audience Taxonomy |
| `provenance` | String | OPTIONAL | Where the audience data comes from, such as a measurement provider for a linear demo (A25-54 from Nielsen) |

The buyer composes audiences with:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `groups[]` | Array[{ `options`, `combine`, `min?`, `max?` }] | OPTIONAL | Each group lists audience ids in `options` and combines them with `combine`: `any` (OR) or `all` (AND). `min` and `max` bound how many of the group's options the buyer may pick |
| `excluded[]` | Array[String] | OPTIONAL | Audience ids the line item must not reach |

- Groups combine with AND, so `(A or B) and (C or D)` is two groups. One group behaves as a single list.
- `excluded[]` always wins over every group.
- Buyer-supplied segments, where a channel profile allows them, narrow the seller's audiences (AND). That rule holds on every activation route.
- `availability` and `commitment.derived` are recomputed against the groups and exclusions (§ 3.3).

#### 5.3.2 geo

`geo` is settable (§ 3.2):

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `allowed[]` | Array[GeoEntry] | REQUIRED | The seller's envelope |
| `default` | Array[GeoEntry] | OPTIONAL | Absent = all of `allowed[]` |
| `value` | { `include[]`, `exclude[]` } | OPTIONAL | The buyer's write, each an Array[GeoEntry] within `allowed[]`. An empty `include[]` means all of `allowed[]` |

GeoEntry is `{ type, values[] }`, where `type` is one of:

| Type | Values |
| :--- | :--- |
| `country` | ISO 3166-1 alpha-2 codes |
| `region` | ISO 3166-2 codes |
| `metro` | Metro codes, with `system` (such as `nielsen_dma`) |
| `postal` | Postal codes, with `country` |
| `point_radius` | `{ lat, lon, m }` |

- Where the outlet is stays in `property.location`.

#### 5.3.3 daypart

`daypart` is settable (§ 3.2) and OPTIONAL:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `allowed[]` | Array[Window \| Named] | REQUIRED | The seller's envelope. Window is `{ days[], start, end, time_zone? }`, with `time_zone` defaulting to the property's local time. Named is `{ named, system?, window? }` |
| `default` | Array[Window \| Named] | OPTIONAL | Absent = all of `allowed[]` |
| `value[]` | Array[Window \| Named] | OPTIONAL | The buyer's selection, within `allowed[]` |
| `broadcast_day_start` | String | OPTIONAL | `HH:MM`, for linear TV and broadcast audio |

- `daypart` is absent on podcast audio, static OOH, print and service line items.
- On linear TV and broadcast audio, `daypart` is part of the product: it is seller-set and the buyer does not narrow it.

### 5.4 Creative

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `formats` | Object | selectable | § 3.1 keys over format ids from the IAB Tech Lab format registry. See § 5.4.1 |
| `specs` | Array[FormatSpec] | mixed | One entry per chosen format. `registry_version` is derived; `tighten` is seller-set. See § 5.4.2 |
| `creative_delivery` | Object | seller-set | How and when creative reaches the seller, and how it is reviewed. `due` is requestable. See § 5.4.3 |
| `assets[]` | Array[Asset] | supplied | The buyer's creative. See § 5.4.4 |

#### 5.4.1 formats

- Format ids come from one IAB Tech Lab format registry, versioned and published with this specification, and namespaced by channel: `display/`, `video/`, `ctv/`, `audio/`, `native/`, `dooh/`, `ooh/`, `linear/`, `print/`, plus `custom/<line_item_id>` for a unit a `custom_unit` service line item builds (§ 5.1.2). Registry version `2026.1` is Appendix C.
- The registry is seeded from IAB standards: the display New Ad Portfolio; VAST and AdCOM placement types and durations for video, CTV and audio; OpenRTB Native asset sets; linear spot lengths (`linear/30`, `linear/15`); AdCOM `Placement` with `Dooh` for digital OOH screens; print page units. Static OOH sizes follow the market's own standard and are added in registry version `2026.2` (Appendix C.6).
- The line item carries only the id. The spec lives in the registry entry.
- A price that varies by format is a `pricing` delta, such as a :15 priced off a :30.
- Formats a property supports are stated here, not on the property.

#### 5.4.2 specs

FormatSpec:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `format` | String | REQUIRED | A chosen format id |
| `registry_version` | String | REQUIRED | The registry version in force. Set at publish and fixed at `agreed`, so the agreed record carries it |
| `tighten` | Object | OPTIONAL | Seller limits stricter than the registry entry, such as a smaller maximum file size or a shorter maximum duration |

- A seller MAY only tighten the registry entry, never loosen it.
- Placement or per-screen rules are `property.ad_policy` (§ 5.2.1).

#### 5.4.3 creative_delivery

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `method` | Enum | REQUIRED | `tag` (the buyer serves, such as VAST or JavaScript) \| `upload` (the seller hosts the file) \| `platform` (an SSP, DSP or creative API) \| `traffic` (a traffic or distribution service, keyed to Ad-ID or ISCI) \| `print_file` (a print-ready file to the publication's portal or a hub) \| `physical` (printed material shipped to an address) |
| `destination` | String | OPTIONAL | Endpoint URL, portal, hub, traffic service or ship-to address |
| `secure_required` | Boolean | OPTIONAL, with `tag` | Whether tags must be HTTPS |
| `due` | String \| { `before`, `by`, `business_days?` } | OPTIONAL | When creative must arrive: an RFC 3339 date-time, or relative, with `before` one of `flight_start` \| `first_air` \| `issue_date` \| `posting_date` and `by` an ISO 8601 duration. Requestable: the buyer MAY ask for more time |
| `review` | { `sla`, `revisions_allowed?`, `standards?`, `rules?` } | OPTIONAL | How the seller reviews creative. `rules` restricts this deal only, in the AdPolicy shape (§ 5.2.1) |

- *Non-normative:* digital uses `tag`, `upload` or `platform`; digital OOH `upload` or `platform`; linear TV and broadcast audio `traffic`; print `print_file`; static OOH `physical`.
- `due` MAY be overridden per format, such as OOH print material due earlier.

#### 5.4.4 assets[]

Asset:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `asset_id` | String | REQUIRED | Unique within the line item |
| `format` | String | REQUIRED | A format id. Checked against the selected formats on submission |
| `creative_id` | { `id`, `registrar` } | OPTIONAL | An industry creative id, with `registrar` such as `ad-id` or `isci`. REQUIRED where the channel profile says so |
| `content` | Object | REQUIRED, except with `traffic` delivery | Exactly one of `url_or_tag`, `file` or `shipment { carrier, tracking, arrives_by }` |
| `revision` | Integer | REQUIRED | Approval binds to the revision. A changed asset is a new revision and is reviewed again |
| `submitted_at` | String | REQUIRED | RFC 3339 date-time with offset |
| `approval` | { `status`, `reason?`, `at` } | OPTIONAL | Written by the seller. `status` is `pending` \| `approved` \| `rejected` |
| `made_with` | { `ai_generated`, `tools[]?` } | OPTIONAL | How the asset was made. `ai_generated` is `none` \| `assisted` \| `generated` |

### 5.5 Terms

What is agreed and promised: the price, the buyer's commitment, the seller's guarantee, and the commercial options around them.

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `pricing[]` | Array[PriceEntry] | mixed | The prices offered, as alternatives. See § 5.5.1 |
| `commitment` | Object | mixed | The buyer's promise: how much it buys, under which price. `bounds[]` are seller-set and `derived` is derived; `pricing_id`, `basis`, `amount`, `currency`, `weeks[]` and `seats[]` are settable by the buyer. See § 5.5.2 |
| `flight` | Object | settable | When the line item runs. See § 5.5.3 |
| `hold_terms` | Object | seller-set | OPTIONAL. Whether and how the line item may be held. See § 5.5.4 |
| `guarantee` | Object | requestable | The seller's promise, and what the buyer gets if it is missed. See § 5.5.5 |
| `measurement` | Object | selectable | Who measures and counts, and whose count is invoiced. See § 5.5.6 |
| `cancellation_policy` | Object | selectable | OPTIONAL. The rights to cancel. See § 5.5.7 |
| `exclusivity` | Object | selectable | OPTIONAL. Competitive separation. See § 5.5.8 |
| `preemption` | Object | seller-set | OPTIONAL. When the seller may preempt the line item. See § 5.5.9 |

#### 5.5.1 pricing[]

Each entry is an alternative. The buyer commits under one.

PriceEntry:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `pricing_id` | String | REQUIRED | Unique within the line item. Named by `commitment.pricing_id`, `sold_as` and `guarantee.metrics[]`. A later version MUST NOT reuse a `pricing_id` for a different `cost_method` or `currency` |
| `cost_method` | Enum | REQUIRED | From the vocabulary below |
| `gross_rate` | Number | REQUIRED | The rate before agency commission: the price as quoted and on the IO. Requestable: the buyer MAY ask for a lower rate, and the request is against this figure |
| `currency` | String | REQUIRED | ISO 4217 |
| `agency_commission` | Number | OPTIONAL | A fraction, such as `0.15`. Absent = not commissionable |
| `net_rate` | Number | Derived | `gross_rate × (1 − agency_commission)` |
| `agreed_rate` | Number | Derived | The gross rate after the buyer's selections and any granted request, computed by one formula and rounded once. The price handed to the Deals API with its price type |
| `min_rate` | Number | OPTIONAL | The lowest gross rate the seller will consider. A hint that grants nothing; not an auction floor. Readable only by the buyer the proposal is issued to, never on a routed proposal |
| `price_valid_until` | String | OPTIONAL | How long the rate holds, inside `offer_window` |
| `cost_parameters` | Object | OPTIONAL | Terms a cost method needs, such as a CPA `action_type` |

cost_method:

| Term | Counts |
| :--- | :--- |
| `CPM` | Thousands of impressions |
| `vCPM` | Thousands of viewable impressions |
| `CPCV` | Completed views |
| `CPC` | Clicks |
| `CPA` | Actions. `cost_parameters.action_type` from the ECAPI event types, or `verified_purchase` with an `action_definition` naming the evidence, the billing source and how returns adjust it |
| `CPP` | Rating points (linear). Also written `GRP` |
| `FLAT` | Nothing: one price |
| `per_period` | Periods, such as OOH weeks |
| `per_unit` | Units, such as linear spots of the line item's spot length |
| `per_insertion` | Print insertions |
| `per_mm` | Print column millimetres |
| `per_thousand_copies` | Print inserts, per thousand copies distributed |

- An extension term MUST carry `rate_per`, `unit_label` and `cost_definition` (a link to its public definition).
- **Firm entries.** A pricing entry with `price_valid_until` is firm. Until `price_valid_until` or `offer_window.end`, whichever is earlier, the seller MUST NOT change it, and MUST answer a commitment made under it. The seller MAY decline that commitment only for lack of availability, an exclusivity conflict (§ 5.5.8), an advertiser category it cannot establish where an accepted exclusivity term applies to the inventory and dates (reason code `category_unknown`), or a ground in the legal terms in force when the entry was offered. Without a firm entry, the seller answers as it chooses before `offer_window.end`.
- `min_rate` is the only price hint in 1.0.

#### 5.5.2 commitment

`bounds[]` is set by the seller with the offer. The buyer's keys (`pricing_id`,
`basis`, `amount`, `currency`, `weeks[]`, `seats[]`) and `derived` are absent
until the buyer commits. The whole object is frozen when the line item reaches
`agreed`.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `bounds[]` | Array[Bound] | OPTIONAL | Seller-set. The envelope a commitment must fit. Requestable: the buyer MAY ask for a lower minimum or higher maximum |
| `pricing_id` | String | REQUIRED when `pricing[]` has more than one entry | The price committed under. Absent = the only entry. An unknown id MUST be refused |
| `basis` | Enum | REQUIRED | `spend`, `share`, or the chosen price's unit (impressions, spots, insertions, points, weeks). `share`: a share-of-voice line commits the share in `ooh.sov_share` for the flight, and `amount` equals it |
| `amount` | Number | REQUIRED | The figure committed. Spend is gross |
| `currency` | String | REQUIRED when `basis` is `spend` | Equal to the chosen price's `currency` |
| `weeks[]` | Array[{ `week_of`, `units?`, `impressions?` }] | OPTIONAL | Weekly shape, in the `availability.weeks[]` shape. Sums to `amount` and is checked per week |
| `seats[]` | Array[{ `platform`, `seat_id` }] | REQUIRED with a deal mechanism | The buyer's seats the deal is for. Within the seats `issued_to` allows, when set. Carried into the Deals API as `wseat` |
| `derived` | { `spend`, `units` } | Derived | Computed from `amount`, `agreed_rate` and `cost_method`. The seller writes it; the buyer computes it too, to check |

Bound is `{ unit, min?, max?, step?, per?, pricing_id? }`: `unit` is `spend` or a cost method's unit; `per` is `flight` (default), `week` or `insertion`; `step` is the increment; `pricing_id` names the entry it covers (absent = all).

- `issued_to.advertiser` MUST be set before a line item reaches `agreed`. A seller that lacks it reissues the proposal to name it (`issued_to` is immutable). `issued_to.advertiser.categories[]` (§ 4.1.4) is checked against `property.ad_policy` and `exclusivity`.
- A commitment is identified by its `assent[]` entry (§ 4.1.5). An identical entry is not recorded twice; a different entry while a commitment is live is a conflict.
- The binding record at `agreed` is the offered terms at the version, the buyer's writes (`selected[]`, `value`, `commitment`), the derived values, and collection picks as written out in full before the commitment (§ 2.2).

#### 5.5.3 flight

`flight` is settable (§ 3.2):

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `allowed` | Interval | REQUIRED | When the line item can run. Not `offer_window`, which is when the offer can be accepted |
| `value` | Interval | OPTIONAL | The buyer's flight, within `allowed`. Absent = all of `allowed` |

- `availability` and `commitment.derived` are recomputed against `flight.value` (§ 3.3).
- `flight` is derived from the picks for print insertions, static OOH cycles and linear broadcast weeks. There the buyer sets it only through those picks.
- `creative_delivery.due`, `cancellation_policy` notice references, `exclusivity` windows, `guarantee.makegood.window`, `measurement` `final_after` and `service.delivered_by` count from `flight.value`.

#### 5.5.4 hold_terms

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `available` | Boolean | REQUIRED | Whether the line item may be held. `false` with a firm price means the price is held without reserving inventory |
| `duration` | String | REQUIRED when `available` | ISO 8601 duration a hold runs |
| `extendable` | Boolean | OPTIONAL, default `false` | Whether a buyer may extend a hold (§ 5.1.3) |
| `max_total` | String | OPTIONAL | ISO 8601 duration: the longest a hold runs from its first grant, extensions included |
| `renewal_right` | Boolean | OPTIONAL | First refusal on the next cycle |

- Absent: no hold is offered, and a hold request is answered `not_offered`.
- A hold covers what the buyer composed: `flight.value`, the picks and `weeks[]`.

#### 5.5.5 guarantee

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `delivery_type` | Enum | REQUIRED | `guaranteed`: `commitment.amount` is owed. `share_of_voice`: the share is owed. `non_guaranteed`: nothing is owed; `amount` is a ceiling and `metrics[]` are targets |
| `metrics[]` | Array[Metric] | OPTIONAL | Levels the seller promises |
| `evaluation_period` | Enum | OPTIONAL, default `flight` | `flight` \| `invoice_period`: judge delivery over the flight or for each invoice period |
| `makegood` | { `window`, `type` } | OPTIONAL | Offered first on a shortfall. `type` is `same_unit` \| `comparable_unit` \| `added_time`; `window` is an ISO 8601 duration after the flight |

Metric is `{ metric, level, direction, audience?, measurement?, pricing_id? }`: `direction` is `at_least` \| `at_most`; `audience` names an audience entry, for demo guarantees; `measurement` names the measurement option that settles it; `pricing_id` limits it to one price. Core metric terms are the rates `viewable_rate`, `completion_rate` and `ivt_rate`, and the counts `impressions`, `grps` and `circulation`.

- A metric never restates the commitment's own unit. An impression goal on a CPM line is `commitment.amount`.
- The buyer MAY request a stricter level or another makegood, never another direction.
- **Shortfall.** Under `guaranteed`, a shortfall is final delivery on `measurement.invoiced_on` below `commitment.amount`, a missed `metrics[]` level, or preempted delivery not replaced within the flight.
- **Remedy.** With `makegood` present, the seller offers it first and the buyer MAY refuse it. Without it, or once refused, the remedy is a credit: undelivered units at the agreed rate, or for a rate metric, the missing fraction of delivered units at that rate. There is no "no remedy" option; a line with nothing owed is `non_guaranteed`.
- `guarantee.delivery_type` maps to the Deals API at handoff: programmatic guaranteed when `guaranteed`.

#### 5.5.6 measurement

`measurement` is selectable (§ 3.1) over Measurement options, plus `invoiced_on`.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the line item |
| `measured_by` | String | REQUIRED | `seller`, or the measurer's registrable domain, such as `nielsen.com`, `ias.com` or `geopath.org` |
| `qualifier` | String | OPTIONAL | Such as `C3`, `C7`, `Live+SD`, or a product name |
| `final_after` | String | OPTIONAL | ISO 8601 duration after the flight when the count is final |
| `discrepancy_threshold` | Number | OPTIONAL | The difference between counts the parties accept, as a fraction |
| `invoiced_on` | String | REQUIRED with a commitment | On the selectable: the option whose count the invoice uses and `commitment.amount` is judged on |

- Other fields point to an option by id: `guarantee.metrics[].measurement`, a CPP rating source, a CPA action source, an OOH impression multiplier's source, a print audit body. Under CPP or CPA, `invoiced_on` is that price's source option.
- An option MAY carry a price, such as a buyer's own verification vendor.

#### 5.5.7 cancellation_policy

`cancellation_policy` is selectable (§ 3.1) over CancellationOption. Nothing included means no right to cancel.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the line item |
| `notice_duration` | String | REQUIRED | ISO 8601 duration of notice before the reference date |
| `max_share` | Number | REQUIRED | The most of the commitment that may be cancelled, as a fraction. `0` = non-cancellable |
| `fees[]` | Array[{ `before_reference?`, `calculation`, `share?`, `amount?` }] | OPTIONAL | Fee steps. `calculation` is `none` \| `cancelled` \| `commitment` \| `fixed` |
| `notice_reference` | Enum | OPTIONAL | `flight` (counts to `flight.value.start`) \| `period_start` (counts to each picked period's start: an OOH posting date, a print issue date, a linear broadcast week) |
| `dated_shares[]` | Array[{ `window`, `max_share` }] | OPTIONAL | Shares cancellable in dated windows, such as upfront quarterly options |

- Cancelling a line item cancels its add-ons (§ 4.1.7). A service already delivered is owed.
- Under `sold_as.mode: whole`, cancellation applies to the core line items together.
- Exercise is downstream. A notice records `{ option_id, notice_received_at, requested_effective_at, cancelled_share }`; the line item stays `agreed`.

#### 5.5.8 exclusivity

`exclusivity` is selectable (§ 3.1) over ExclusivityOption, priced like any option. Nothing included means no exclusivity.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the line item |
| `scope` | Enum | REQUIRED | `category`: no competitor in the named categories. `sole`: no other advertiser |
| `categories[]` | Array[TaxonomyRef] | REQUIRED with `category` | From the IAB Tech Lab Ad Product Taxonomy |
| `competitors[]` | Array[String] | OPTIONAL | Named competitor domains |
| `separation` | Enum | REQUIRED | `inventory` \| `page` \| `pod` \| `stream` \| `episode` \| `loop` \| `location` \| `paid_zone` |
| `window` | Interval | OPTIONAL | Within `flight.value`. Absent = the whole flight |

- A seller MUST NOT accept two terms that conflict on the same inventory and dates.
- A seller MUST decline a commitment whose advertiser (by `issued_to.advertiser` domain or `categories[]`) an accepted term excludes on the same inventory and dates.
- A domination is one term per line item (`scope: sole`, `separation: location`), committed together by `sold_as.mode: whole`.
- Rules that apply to every advertiser are `property.ad_policy`.

#### 5.5.9 preemption

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `reasons[]` | Array[Enum] | REQUIRED | `exclusivity` (a later exclusivity term) \| `higher_rate` \| `programming` (breaking news, a special, or a programme, game or episode that does not air) |
| `notice_duration` | String | OPTIONAL | ISO 8601 duration of notice the seller gives |

- Absent: nothing preempts the line item. On linear TV that is the non-preemptible spot.
- A seller MUST NOT preempt without `preemption`, or for a reason it does not name.
- Preemption does not excuse a shortfall: preempted delivery not replaced within the flight is a shortfall under `guarantee` (§ 5.5.5).
- A line item naming `exclusivity` yields to a later exclusivity term once its notice has run.
- *Non-normative:* preemption is for line items sold as units (linear, broadcast audio, OOH, live CTV events, podcasts). It is absent on impression-pool line items.

### 5.6 Handoff

How the line item runs, is proven and is billed.

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `transaction_mechanism` | Object | selectable | OPTIONAL. How the deal is executed. Absent = `direct_io`. See § 5.6.1 |
| `reporting` | Object | selectable | The delivery evidence the buyer receives. See § 5.6.2 |
| `external_references[]` | Array[ExternalReference] | derived | Other systems' ids for this line item. See § 5.6.3 |
| `billing` | Object | seller-set | OPTIONAL. How the line item is invoiced. See § 5.6.4 |

#### 5.6.1 transaction_mechanism

- `transaction_mechanism` is selectable (§ 3.1) from `direct_io` \| `programmatic_guaranteed` \| `preferred_deal` \| `private_auction`, with `max_select` 1.
- Absent = `direct_io`: an insertion order, landing in an OpenDirect 2.1 Order and Line or in the seller's own order system (TV traffic, OOH booking, print order systems). Linear TV, print and static OOH line items usually write nothing.
- One promise per line item. `guarantee.delivery_type` stands for the line, and every mechanism offered MUST allow it: `direct_io` any; `programmatic_guaranteed` `guaranteed` or `share_of_voice`; `preferred_deal` and `private_auction` `non_guaranteed`. The same inventory sold both ways is two line items.
- With a deal mechanism, the seller's ad server or SSP mints the deal id at commitment and the seller records it in `external_references[]` with `reference_type: deal`. `commitment.seats[]` says whose seats it is for. Before commitment, the seats in `issued_to` (or `issued_to.route.nodes[]`) say the deal can reach the buyer.
- A seat is always one `{ platform, seat_id }` entry, in `issued_to.buyer.seats[]`, `route.allowed_seats[]` and `commitment.seats[]` alike. At handoff the seller groups the entries by `platform` into the Deals API's and OpenRTB's per-DSP `wseat` lists; nothing is lost either way.

| Mechanism | Hands off to |
| :--- | :--- |
| `direct_io` | OpenDirect 2.1 Order and Line, or the seller's own order system |
| `programmatic_guaranteed` | Deals API 1.0 deal, guaranteed |
| `preferred_deal` | Deals API 1.0 deal, non-guaranteed, fixed price |
| `private_auction` | Deals API 1.0 deal, non-guaranteed, auction |

#### 5.6.2 reporting

`reporting` is selectable (§ 3.1) over ReportingOption. An option MAY carry a price.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | Unique within the line item |
| `report_type` | Enum | REQUIRED | `log_level` \| `aggregate` \| `close_out`, or a channel term: `as_run` (linear), `proof_of_performance` (OOH), `proof_of_publication` (print) |
| `cadence` | String | OPTIONAL | Such as daily or weekly |
| `delivery_method` | Enum | OPTIONAL | `api` \| `s3` |
| `provided_metrics[]` | Array[String] | OPTIONAL | Metrics beyond those every report carries |
| `latency` | String | OPTIONAL | ISO 8601 duration |
| `source` | String | OPTIONAL | A measurement option id. Absent = `measurement.invoiced_on` |
| `evidence[]` | Array[String] | OPTIONAL | The evidence types the seller promises with the report, such as `play_log`, `display_capture`, `posting_photo`, `install_record` (OOH) or `tear_sheet` (print). The channel profile names its types |

- Every report carries the invoiced unit and each `guarantee.metrics[]` value.
- Listing the faces or screens actually assigned, by id, is report content and follows with the `close_out` shape.
- `close_out` is the final report after `final_after`: final counts against `commitment.amount` and each guarantee level, any shortfall, and the makegood or credit applied. Its JSON shape follows after 1.0. Reconciliation stays downstream.

#### 5.6.3 external_references[]

ExternalReference:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `system` | String | REQUIRED | Whose id it is: the system's registrable domain or registered name |
| `namespace` | String | OPTIONAL | A namespace within the system |
| `id` | String | REQUIRED | The id |
| `reference_type` | String | REQUIRED | `order` \| `line` \| `deal` \| `agreement` \| `proposal`, or another term |

- `order`: an IO, OpenDirect Order, traffic order or buyer's estimate. `line`: a line in that order, or an ad server line item. `deal`: the id bid requests carry. `proposal`: another protocol's proposal id for the same deal.
- A receiver MUST ignore a `reference_type` term it does not understand.
- The seller MUST record the `deal` entry once a deal id is minted, and the `order` entry once a `direct_io` line item is booked; on linear TV the traffic order entry is SHOULD. Either party SHOULD record a `proposal` entry when an agent protocol carried the deal.
- The party that learns an id writes the entry. Entries are append-only, are not terms, sit outside `record_digest`, and MAY be added after `agreed`.
- The agreed line item is identified by `proposal_id`, `version` and `line_item_id`. Other systems join through `external_references[]`; a downstream system points back by carrying that baseline.

#### 5.6.4 billing

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `invoicing_party` | Party | OPTIONAL | Who invoices. Absent = the seller |
| `invoice_period` | Enum | OPTIONAL, default `month` | `month` \| `broadcast_month` \| `cycle` (back-to-back cycles, with the length from the channel profile) |
| `over_delivery` | Enum | OPTIONAL, default `not_billable` | `not_billable` \| `billable` |

- Absent: the seller invoices by calendar month and never above `commitment.amount`.
- Month boundaries follow `flight`'s offset.
- Payment terms are account setup and legal terms, outside this specification.

### 5.7 Channel profiles

A profile adds keys to the line item, under the channel's name (in-app keys sit under `app`, because they apply to several channels, § 5.7.9), and says which property id types its properties carry (§ 2.3, § 5.2.1). It adds no keys to the property.

Every profile key has one of three statuses in 1.0:

- **Normative.** Implemented as written by any party that trades the channel under 1.0.
- **Provisional.** Implementers MAY use it. Its name and shape MAY change before it becomes normative in 1.1.
- **Reserved.** The name and meaning are fixed; the shape is settled in 1.1. Parties MAY use it by agreement. A receiver that does not support it MUST ignore it and MUST NOT treat it as a term.

| Profile | `channel` | Status in 1.0 | Section |
| :--- | :--- | :--- | :--- |
| Display | `display` | Provisional | § 5.7.2 |
| Video | `video` | Provisional | § 5.7.3 |
| CTV | `ctv` | Provisional | § 5.7.4 |
| Audio | `audio` | Provisional | § 5.7.5 |
| Out-of-home | `ooh` | Normative; static additions Reserved | § 5.7.6 |
| Linear TV | `linear_tv` | Provisional | § 5.7.7 |
| Print | `print` | Provisional | § 5.7.8 |
| In-app (mobile) | `display`, `video` or `native` on app properties | Provisional | § 5.7.9 |
| Native | `native` | Core fields only; formats in `native/*` | — |
| Service | `service` | Core fields only | § 5.1.2 |

A field that names a core field (such as `formats` or `guarantee`) says how that profile reads the core field. It is not a second field.

#### 5.7.1 Fields shared by several profiles

| Field | Profiles |
| :--- | :--- |
| `environments` | display, video, CTV, streaming audio. Not OOH: a screen's setting is its venue type (§ 5.7.6). Reserved: the shape is settled in 1.1 (OQ-7) |
| `device` | display, video, CTV, streaming audio. Addressable linear TV follows in 1.1 |
| `frequency_cap` | display (`basis` device), video, CTV (`basis` household), streaming audio (`basis` listener), addressable linear TV where the operator can cap. Not OOH: a shared screen has no person to cap |
| `addressable_scale` | Digital profiles. Recomputed against the buyer's selection. Addressable linear TV follows in 1.1 |
| `activation_route` | Digital and addressable profiles. Reserved: the shape is settled in 1.1 |
| `buyer_supplied` | Digital and addressable profiles |
| `third_party_tags` | Digital profiles. In video, the VAST versions accepted. Reserved: the shape is settled in 1.1 |
| `serving_mode` | video (`client_side` \| `ssai` \| `dai`), CTV (`ssai` \| `dai`), audio (`dai` \| `embedded`), digital OOH (`scheduled` \| `dai`, absent = `scheduled`) |
| `break_position` | video, CTV, audio, linear TV. One name across channels |

**Shapes.**

| Field | Marker | Shape |
| :--- | :--- | :--- |
| `frequency_cap` | settable (§ 3.2) | `value` is `{ basis, count, period }`: `basis` `device` \| `household` \| `listener` \| `person`; `count` the most exposures, an integer; `period` an ISO 8601 duration, or `flight`. The seller's `allowed` bounds `count` and `period` |
| `device` | selectable (§ 3.1) | Options are AdCOM Device Type values (List: Device Types), such as `4` phone or `3` connected TV. `included[]` absent = every listed type |

**Buyer-supplied data.** `buyer_supplied` is written by the buyer and holds data the buyer brings to the line item:

| Key | Meaning |
| :--- | :--- |
| `buyer_supplied.segments[]` | The buyer's own audience ids. They narrow the line item's `audiences`, never widen them: the line item reaches only people in both. This holds on every `activation_route` |
| `buyer_supplied.suppression_list` | `{ list_id, match_key }`: the buyer's list of people the line item must not reach, and the identifier it is matched on. It removes people as `audiences.excluded[]` does |

Both are left out of `record_digest` (§ 4.1.5), because the list behind them can change during the flight. `addressable_scale` is recomputed against them.

- **Creative inspection.** In the digital profiles, creative inspection and previews MUST NOT fire production notifications: impression, playback, click, viewability, verification or ad error events, including a check of an event URL. Retrieving creative documents, wrappers and media is allowed.
- `dai`, `scheduled` and `embedded` mean the same in every profile that uses them. An `embedded` audio ad carries no `geo` beyond the property, `device` or `frequency_cap`; its `daypart` bounds air time; it is bought `direct_io`.
- Format ids are namespaced by channel in the IAB Tech Lab format registry (Appendix C): `display/*`, `video/*`, `ctv/*`, `audio/*`, `native/*`, `dooh/*`, `ooh/*`, `linear/*`, `print/*`, and `custom/*` for a built unit (§ 5.1.2). `specs` only tighten a registry entry.

#### 5.7.2 Display profile (Provisional)

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `display.placement` | Object | OPTIONAL | Seller-set. What every impression is, in AdCOM terms: `instl` (interstitial), `reward` (rewarded), `refresh` |

- The guarantee is usually `viewable_rate`. `frequency_cap.basis` is `device`.

#### 5.7.3 Video profile (Provisional)

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `video.placement` | Object | REQUIRED | Seller-set. What every impression is: `plcmt` (AdCOM video placement subtype, REQUIRED), `skip`, `skipafter`, `playbackmethod` |
| `video.break_position` | Object | OPTIONAL | Selectable (§ 3.1). Where in the stream the ad plays: pre-roll, mid-roll, first in pod, as AdCOM `startdelay`, `podseq` and `slotinpod`. An option MAY carry a price |
| `video.programs` | Array[AdCOM Content] | OPTIONAL | Seller-set. The content the line item serves within, with a schedule for live events and what happens when one does not air |

- The guarantee is usually `completion_rate`. `serving_mode` is `client_side`, `ssai` or `dai`.

#### 5.7.4 CTV profile (Provisional)

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `ctv.placement` | Object | OPTIONAL | As `video.placement`. `plcmt` present means the line item sells video |
| `ctv.break_position` | Object | OPTIONAL | As `video.break_position` |
| `ctv.programs` | Array[AdCOM Content] | OPTIONAL | As `video.programs`: shows and live events, with a schedule |

- Properties SHOULD carry an `app` id with `store` (§ 5.2.1); the core domain-or-app rule applies. An app id is checked against app-ads.txt.
- `environments` is `ctv`. `serving_mode` is `ssai` or `dai`. `frequency_cap.basis` is usually `household`. The guarantee is usually `completion_rate`.

#### 5.7.5 Audio profile (Provisional)

`medium` is `streaming`, `podcast` or `broadcast`.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `audio.placement.feed` | Integer | REQUIRED | Seller-set. The feed the ad runs in, from the AdCOM Feed Types list, such as Podcast (3) |
| `audio.episodes` | Enum | REQUIRED for podcast and catch-up feeds | Seller-set. `new` \| `catalog` \| `all` |
| `audio.retention` | String | OPTIONAL | Seller-set. For an `embedded` ad, how long it stays in every copy of the content, as an ISO 8601 duration |
| `audio.break_position` | Object | OPTIONAL | Selectable. Pre-roll, mid-roll or post-roll. An option MAY carry a price |

- `environments`, `device` and `frequency_cap` apply to `streaming` only. Broadcast audio carries none of them.
- The guarantee is usually `completion_rate`. Format ids are `audio/*`, such as `audio/host-read-30s`.

#### 5.7.6 Out-of-home profile (Normative)

`medium` is `static`, `digital` or `both`. Keys marked digital apply when `medium` is `digital` or `both`. A line item mixing static and digital has one pricing basis; otherwise it is two line items (§ 5.1.1).

**Properties.**

- Each face, screen or venue is a property. A set sold together is one property with `units`.
- An OOH property MUST carry a `frame` id (one face or screen) or a `venue` id (a place or group sold as one unit, such as a station). A frame id's `registry` names who issued it, such as `geopath`, `route`, `move` or the owner.
- The kind of place is only in `content_categories[]` (below), never in the id type.
- An OOH property MUST carry exactly one `content_categories[]` entry `{ taxonomy: dooh-venue, version: "1.2", id }`: its venue type, from the AdCOM DOOH venue taxonomy (OpenOOH 1.2).
- `location` is the face's or screen's AdCOM Geo. `lat` and `lon` SHOULD be given; they MAY be left out for moving media and for audience packages that do not disclose screens.
- A network, line, station or area buy is a `venue` property with `ooh.allocation: seller_allocated`. The faces the seller assigns are named by their `frame` ids, in `ooh.frames` and in the `proof_of_performance` report.
- A screen list is never required. Where the seller lists screens, the buyer MAY pick them before booking, in `properties.selected[]`.
- Per-screen time zone, operating hours and loop length follow in 1.1.

**Line item keys.**

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `ooh.allocation` | Enum | OPTIONAL, default `all` | Selectable. `all`: the line runs on every listed unit. `seller_allocated`: the seller assigns units from the properties, and `ooh.framecount` says how many. Static and digital |
| `ooh.framecount` | Settable | REQUIRED with `seller_allocated` | Settable (§ 3.2), `value` an integer. How many faces or screens the line item gets, as OpenDirect `framecount` |
| `ooh.audience_metrics` | Object | OPTIONAL | Derived. Planning figures the seller does not promise: `{ reach?, cover?, frequency?, source? }`. `source` is a measurement option id |
| `ooh.billing_cycle` | String | REQUIRED when `billing.invoice_period` is `cycle` | Seller-set. The cycle length, as an ISO 8601 duration, such as `P28D` |
| `ooh.shareoftime` | Number | OPTIONAL | Static and digital. Seller-set. On a screen, the default share of total time for one advertiser, a decimal from 0 to 1, such as 0.125 with eight advertisers |
| `ooh.sov_basis` | Enum | REQUIRED with `ooh.sov_share` | Digital. Seller-set. What the share is of: `total_time` (every second of the hour, ad and non-ad) \| `advertising_time` (ad time only) \| `loop` \| `impressions` |
| `ooh.sov_share` | Settable | OPTIONAL | Digital. Settable (§ 3.2) `{ allowed, default?, value }`: the share the campaign buys under `ooh.sov_basis`, a decimal from 0 to 1. The line item commits to it and prices on it |
| `ooh.slots_per_loop` | Settable | OPTIONAL | Digital. Settable (§ 3.2), `value` an integer. Slots per loop on each looped screen, used when `ooh.sov_basis` is `loop`. Plays per hour = `slots_per_loop` × 3600 / loop length in seconds |
| `ooh.delivery_counting` | Object | REQUIRED on a digital line | Digital. Seller-set. How plays count: `{ play_tolerance_ms?, partial_play_credit? }`. When the line counts impressions, each screen's multiplier comes from the measurement option `measurement.invoiced_on` names |
| `ooh.frames` | Array[String] | OPTIONAL | Seller-set. The `frame` ids (§ 5.2.1) the seller assigns on a `seller_allocated` line, from a named data source (SPACE, Geopath, Route, MOVE, the owner's list), as OpenDirect `inventory.frames`. Usually written after the deal, outside `record_digest` (§ 4.1.5) |
| `ooh.serving_mode` | Enum | OPTIONAL, default `scheduled` | Digital. Seller-set. `scheduled` (the owner's scheduler pushes plays to the player) \| `dai` |

**How OOH reads core fields.**

- **Impressions, not impacts.** Forecast impressions or plays are `availability` (§ 5.2.3), recomputed over the selected screens and the hours inside `daypart`. On an impression-counted line the impression goal is `commitment.amount`; promised reach or frequency is `guarantee.metrics[]`. The audience source (Geopath, Route, MOVE, a JIC) and any post-campaign study (such as footfall) are `measurement` options.
- **What the buyer commits to.** A CPM line commits impressions. A `per_period` or share line commits a share for the flight, with no impression reporting owed. Impression buys are digital only; on static, impressions are planning guidance.
- **Delivery type.** Loop and rotary buys are `share_of_voice`. A domination is `guaranteed` delivery plus exclusivity with `scope: sole` and `separation: location`, one term per line item, committed together under `sold_as.mode: whole`.
- **Spot duration** is the duration in the `dooh/*` format entry, not a key. A 30-second creative on 15-second spots is one play that takes two spots back to back.
- **Prohibitions** are `property.ad_policy` (§ 5.2.1): prohibited categories, prohibited advertisers, and `except_advertisers[]` for a category barred except named advertisers. A rule for some screens uses `ad_policy.units[]`.
- **Preemption** uses reason `exclusivity` for a later domination. Makegoods are `guarantee.makegood`, usually `same_unit` or `added_time`.
- **Proof.** A `proof_of_performance` reporting option lists its `evidence[]` (§ 5.6.2): `play_log` and `display_capture` (digital), `posting_photo` and `install_record` (static).
- **Production.** Printing and installation are service line items (§ 5.1.2). Material deadlines are `creative_delivery.due`.
- `environments`, `device`, `frequency_cap` and `addressable_scale` are not used on OOH.

**Static additions (Reserved).**

| Key | Meaning |
| :--- | :--- |
| `ooh.unit_count` | How many whole units the line item buys when the unit is not a frame, such as 10 bus wraps |
| `ooh.faces` | On a scroller, how many posters rotate on the face. Seller-set; static `ooh.shareoftime` derives from it (1 on a face held for the period) |
| `ooh.unit_periods` | The period bought and billed, usually 4 weeks, and how many |
| `ooh.posting_schedule` | The posting cycles on offer, each with `cycle_id`, `posting_date`, `takedown_date`, `booking_close` and `materials_close`. The buyer picks cycles |
| `ooh.minflight`, `ooh.maxflight` | The shortest and longest flight the unit is sold for, as OpenDirect Product |
| `ooh.material` | Printed material: type, print size, bleed, and `ship_to` when the agency ships |
| `ooh.removal` | Who removes the material, when, and at what cost |

**Follows in 1.1, no keys yet:** premium or quality class, area coverage, `spotbreaklength`, sync groups, pacing (`distribution`), audit and reference period of audience figures, landlord and local-authority permits as a review step.

#### 5.7.7 Linear TV profile (Provisional)

`medium` is `traditional` or `addressable`. A linear line item is never labelled `video` or `ctv`.

**Properties.** The property is the network or station, with a `network` or `call_sign` id. A local station's market is its `location`. Linear properties are exempt from the domain-or-app rule; `seller_relationship` still applies (rep firms, unwired networks) with no ads.txt check. National or local is `geo`: national, or DMAs. An addressable operator's properties are the networks on its footprint, usually sold as `reseller`.

**Line item keys.**

| Key | Marker | Meaning |
| :--- | :--- | :--- |
| `linear_tv.selling_title_type` | seller-set | `rotator` \| `program` \| `package`. The selling title itself is the line item's `name`, such as "Prime M–Su 8–11p"; one line item per selling title |
| `linear_tv.programs` | seller-set | AdCOM Content with a schedule: one entry for a fixed-position title, the programmes a rotator may run in, or absent with `daypart` used instead. Selectable only for packages where the buyer picks |
| `linear_tv.break_position` | selectable | Selectable position in the break, such as first in pod or A-position. An option MAY carry a price |
| `linear_tv.rotation` | supplied | Buyer-supplied traffic instructions: which spots run, by creative id, in what share, optionally by week or daypart. Usually sent after the deal |

**How linear TV reads core fields.**

- Spot lengths are format ids: `linear/15`, `linear/30`, `linear/60`.
- A demo is an `audiences` entry, such as `A25-54` with provenance `nielsen`.
- The ratings stream is a `measurement` option: `measured_by` (Nielsen or an alternative currency) and `qualifier` (C3, C7, Live+SD). Under `CPP` or an audience guarantee, `measurement.invoiced_on` names it.
- The audience guarantee is `guarantee.metrics[]` (`impressions` or `grps` on the demo). ADUs are `guarantee.makegood { window, type: same_unit }`.
- Availability, commitment and holds are per broadcast week in `weeks[]`, in units by spot length, impressions, or both. A per-spot price is `per_unit`.
- Named dayparts (early morning to overnight) are values of `daypart`. `billing.invoice_period` is usually `broadcast_month`.
- Upfront options cancel a share per quarter with `dated_shares[]`. Preemption is the core term.
- Assets MUST carry `creative_id` and its registrar (ISCI, Ad-ID). The agency's client, product and estimate numbers are buyer-supplied `external_references[]`.
- Traditional linear sells `direct_io`, with the traffic order id in `external_references[]`; it carries no `serving_mode`. Addressable may run `direct_io` through the operator or `programmatic_guaranteed` through a DSP.

**Follows in 1.1:** addressable audience figures (matched households, unique reach, match rate, match data source), test holdouts, network include and exclude, and the mapping to the EDI / TECC flowcharts and invoices.

#### 5.7.8 Print profile (Provisional)

`medium` is `newspaper` or `magazine`.

**Properties.** The publication is the property, with a `publication` id (such as an ISSN), its name and language on the core property.

**Line item keys.**

| Key | Marker | Meaning |
| :--- | :--- | :--- |
| `print.frequency` | seller-set | How often the title publishes |
| `print.insertion_schedule` | selectable | The issues on offer, each with `insertion_id`, `publication_date`, `booking_close` and `materials_close` |
| `print.placement_options` | selectable | Positions such as back cover or first right-hand page, priced as a percentage or flat delta; premium positions MAY be on request |
| `print.run_scope` | selectable | Full run, or named regional or partial editions with their own circulation and price |
| `print.ink` | selectable | `4c` \| `2c` \| `1c` \| black and white, priced per option |
| `print.circulation` | seller-set | Circulation per insertion: basis (printed, distributed, sold), quantity, audit body (AAM, IVW) and date |
| `print.adjustments[]` | seller-set | Ordered rate-card steps on a pricing entry: frequency, volume, client group, agency, early payment, surcharge |
| `print.insert_tiers` | seller-set | Insert pricing per thousand copies by weight, format, folding and attachment |
| `print.exchange_format` | seller-set | Order exchange formats the seller also accepts, such as DBCFM |
| `print.space` | settable | Newspaper: columns and height in millimetres, priced `per_mm` |
| `print.material_reference` | supplied | Magazine: the material hub id (such as DUON) and its status |

- Format ids are `print/*`: page-full, page-half, page-third, page-quarter, page-sixteenth, spread, space-column, insert-loose, insert-bound, insert-glued, special.
- Pricing is `per_insertion`, `per_mm`, or `per_thousand_copies` for inserts. A shortfall is counted in insertions; a missed insertion is made good by a re-run.
- Proof of publication is a `proof_of_publication` reporting option with `evidence[]` such as `tear_sheet`.
- A combination across titles (Kombi) is one line item per title, bundled at the proposal level with `sold_as`.
- Holds are short, expire at booking close and never convert on their own (§ 5.1.3).
- Readership surveys are planning figures, not a guarantee; circulation is.

#### 5.7.9 In-app additions (Provisional)

Mobile is an environment, not a channel (§ 5.1.1). A `display`, `video` or `native` line item whose properties carry `app` ids MAY carry these keys:

| Key | Marker | Meaning |
| :--- | :--- | :--- |
| `app.placement.instl` | seller-set | Interstitial or full-screen placement, as AdCOM `DisplayPlacement.instl` |
| `app.placement.reward` | seller-set | The user gets a reward for watching, as AdCOM `Placement.reward` |
| `app.placement.api` | seller-set | API frameworks the placement supports, such as MRAID and OMID |
| `app.exclusions` | supplied | Apps the buyer will not run on, as `{ platform, bundle }` |

- App identity is the core `app` id with `store` (§ 5.2.1), keyed as the OpenRTB `app` object. Authorisation is checked against app-ads.txt.
- Rules for the `inventory_partner` relationship on apps, and a `channel` id inside an app, follow in 1.1. The relationship itself is in § 4.1.4.

---

## 6. Examples

Runnable copies of every example below live in [`examples/`](../examples/).

### 6.1 Proposal

See [`examples/proposal.yaml`](../examples/proposal.yaml).

### 6.2 Display line item — fully worked

Shows `selectable` audiences with per-option pricing and a collection,
settable `geo` and `flight`, a buyer commitment, a guarantee and the handoff. See
[`examples/line-item-display.yaml`](../examples/line-item-display.yaml).

### 6.3 CTV line item

A non-guaranteed private auction, with CTV profile fields under `ctv:`. See
[`examples/line-item-ctv.yaml`](../examples/line-item-ctv.yaml).

### 6.4 Audio line item

A preferred deal on streaming audio, with a daypart envelope and audio profile
fields under `audio:`. See [`examples/line-item-audio.yaml`](../examples/line-item-audio.yaml).

---

## 7. Why this split

- **No inheritance mechanism to specify or debug.** Fields live at exactly one
  level, so there is no "overridable unless restated" rule to maintain.
- **The proposal reads as a pitch, not a schema dump.** `description`, written
  like a sales deck, and `case_studies[]` are what a model needs to decide
  whether to look further. Everything a buyer agent relies on is a typed field
  (§ 9).
- **Every line item is independently transactable, in exactly one channel.** A
  buying agent can hand a single line item to a downstream system without
  resolving proposal-level defaults or cross-channel ambiguity.
- **Channels are profiles, not forks.** `channel` selects a profile that adds
  keys under its own name (§ 2.3, § 5.7), and the most-channels rule decides
  what is core. The format registry, not OpenProposal, carries what is
  channel-specific about creative shape.
- **Composition resolves without a round trip.** Because the seller declares the
  option set and its pricing up front, a buyer agent performs constraint
  satisfaction rather than negotiation. Only genuinely out-of-envelope asks
  require the counterparty to respond.

---

## 8. Open questions

Draft 1 asked seven questions. Five are answered in 1.0, one is deferred to 1.1
and one stays open. Each
has a tracking issue; see [docs/open-questions.md](../docs/open-questions.md).

1. ~~**Does per-field mutability belong in 3.0?**~~ Answered in 1.0: yes. The
   seller declares the option space and the buyer resolves inside it (§ 3).
2. ~~**Do seller catalogs (`catalog_ref`) belong in 3.0?**~~ Answered in 1.0:
   the per-entry `catalog_ref` is removed. A selectable field may name the
   catalog it draws from, and the entries the buyer selects are written out in
   full in the version the buyer commits to.
3. **Cross-channel guarantee comparability is unsolved.** Once one line item
   guarantees `viewable_rate` and another `completion_rate`, there is no
   normalised way for a buying agent to compare or optimise across them.
   Deferred to 1.1.
4. ~~**The format registry has no entries for `audio/*`, `ctv/*` or `ooh/*`.**~~
   Answered in 1.0: one versioned IAB Tech Lab format registry, namespaced by
   channel and published with this specification.
5. ~~**Is a `min_line_items` field needed**~~ Answered in 1.0 by
   `sold_as.minimum` (§ 4.1.7).
6. ~~**Should `payment_terms` and `invoicing_party` be catalog references?**~~
   Answered in 1.0: no. `payment_terms` leaves OpenProposal (it is account
   setup), and `billing` on the line item keeps only who invoices, the invoice
   period and whether over-delivery is billed.
7. **`environments` needs validation against real inventory.** It is now a
   field of the digital channel profiles, Reserved in 1.0 (§ 5.7.1): its
   shape is settled in 1.1 from implementation experience.

---

## 9. Security considerations

### 9.1 Typed fields govern

Where free text (`name`, `description`, `case_studies[].summary`, `negotiation_history[].message`, any other prose) conflicts with a typed field in the same version, the typed field governs.

### 9.2 Free text is input, not instruction

An agent MUST NOT take an action, change a typed value or relax a check because free text says to. Free text SHOULD NOT address an automated reader. A receiver MAY refuse a proposal or request containing such text, with reason code `instruction_in_free_text`.

*Non-normative:* buyer agents SHOULD check the claims in `description` against typed fields such as `properties`, `channel` and `audiences`.

### 9.3 What assent binds

Assent binds the recorded version's typed values, and any free text that version records as a term.

### 9.4 Agent authentication

Agent authentication, message signing and rate limiting are defined by the OpenProposal Trust Layer.

---

## Appendix A — Field index

Every field in the specification, in document order, with its mutability
marker. Generated from the body of this document; **if the two disagree, the
body is normative.** Channel profile keys (§ 5.7) are listed in their profile, not here.

| Field | Section | Type | Marker |
| :--- | :--- | :--- | :--- |
| `proposal_id` | 4.1 Identity and lifecycle | String | immutable |
| `name` | 4.1 Identity and lifecycle | String | seller-set |
| `version` | 4.1 Identity and lifecycle | Integer | derived |
| `seller` | 4.1 Identity and lifecycle | Party | immutable |
| `issued_to` | 4.1 Identity and lifecycle | Object | immutable |
| `issued_from` | 4.1 Identity and lifecycle | String | immutable |
| `status` | 4.1 Identity and lifecycle | Enum | derived |
| `assent[]` | 4.1 Identity and lifecycle | Array[AssentEntry] | derived |
| `offer_window` | 4.1 Identity and lifecycle | Interval | seller-set |
| `sold_as` | 4.1 Identity and lifecycle | Object | seller-set |
| `negotiation_history[]` | 4.1 Identity and lifecycle | Array[HistoryEntry] | derived |
| `description` | 4.2 Agent comprehension | String | seller-set |
| `case_studies[]` | 4.2 Agent comprehension | Array[CaseStudy] | seller-set |
| `line_item_id` | 5.1 Identity and lifecycle | String | immutable |
| `name` | 5.1 Identity and lifecycle | String | seller-set |
| `status` | 5.1 Identity and lifecycle | Enum | derived |
| `hold` | 5.1 Identity and lifecycle | Hold | derived |
| `channel` | 5.1 Identity and lifecycle | Enum | immutable |
| `medium` | 5.1 Identity and lifecycle | Enum | immutable |
| `service` | 5.1 Identity and lifecycle | Service | seller-set |
| `properties` | 5.2 Inventory | Object | selectable |
| `content_scope` | 5.2 Inventory | ContentScope | seller-set |
| `availability` | 5.2 Inventory | Availability | derived |
| `audiences` | 5.3 Targeting | Object | selectable |
| `geo` | 5.3 Targeting | Object | settable |
| `daypart` | 5.3 Targeting | Object | settable |
| `formats` | 5.4 Creative | Object | selectable |
| `specs` | 5.4 Creative | Array[FormatSpec] | mixed |
| `creative_delivery` | 5.4 Creative | Object | seller-set |
| `assets[]` | 5.4 Creative | Array[Asset] | supplied |
| `pricing[]` | 5.5 Terms | Array[PriceEntry] | mixed |
| `commitment` | 5.5 Terms | Object | mixed |
| `flight` | 5.5 Terms | Object | settable |
| `hold_terms` | 5.5 Terms | Object | seller-set |
| `guarantee` | 5.5 Terms | Object | requestable |
| `measurement` | 5.5 Terms | Object | selectable |
| `cancellation_policy` | 5.5 Terms | Object | selectable |
| `exclusivity` | 5.5 Terms | Object | selectable |
| `preemption` | 5.5 Terms | Object | seller-set |
| `transaction_mechanism` | 5.6 Handoff | Object | selectable |
| `reporting` | 5.6 Handoff | Object | selectable |
| `external_references[]` | 5.6 Handoff | Array[ExternalReference] | derived |
| `billing` | 5.6 Handoff | Object | seller-set |

---

## Appendix B — Fields by marker

| Marker | Count | Meaning | Fields |
| :--- | :--- | :--- | :--- |
| immutable | 7 | Set once at creation. Neither party may change it. | `proposal_id`, `seller`, `issued_to`, `issued_from`, `line_item_id`, `channel`, `medium` |
| seller-set | 12 | Seller sets and may revise while `draft` or `published`. | `name` (proposal), `offer_window`, `sold_as`, `description`, `case_studies[]`, `name` (line item), `service`, `content_scope`, `creative_delivery`, `hold_terms`, `preemption`, `billing` |
| selectable | 8 | Buyer chooses from a declared set. Resolves without assent. | `properties`, `audiences`, `formats`, `measurement`, `cancellation_policy`, `exclusivity`, `transaction_mechanism`, `reporting` |
| settable | 3 | Buyer sets a value within declared bounds. Resolves without assent. | `geo`, `daypart`, `flight` |
| supplied | 1 | Buyer provides data or an artifact. | `assets[]` |
| requestable | 1 | Buyer may ask outside the declared space. Requires seller assent. | `guarantee`. Requestable keys inside other fields: `creative_delivery.due`, `commitment.bounds[]`, `pricing[].gross_rate` |
| derived | 8 | Computed. Neither party sets it directly. | `version`, `status` (proposal), `assent[]`, `negotiation_history[]`, `status` (line item), `hold`, `availability`, `external_references[]` |
| mixed | 3 | Sub-fields carry different markers; see the section. | `specs`, `pricing[]`, `commitment` |

### What the distribution says

Of 43 fields, **13 are touched only by the buyer** — 8 `selectable`, 3 `settable`,
1 `supplied` and 1 `requestable` — and `commitment`, which is `mixed`, also takes
the buyer's writes. The remaining 30 are `seller-set`, `immutable`, `derived` or
`mixed`.

One field, `guarantee`, is requestable as a whole, and three keys inside other
fields are requestable: `creative_delivery.due`, `commitment.bounds[]` and
`pricing[].gross_rate`. Those four are the only things that need the seller's
assent. Everything else the buyer touches resolves against bounds the seller declared up front. That
ratio is the design claim: composition is constraint satisfaction, and
negotiation is the exception.

---

## Appendix C — Format registry 2026.1

The seed of the IAB Tech Lab format registry (§ 5.4.1), published with this specification as registry version `2026.1`. A line item names a format by its id; `specs[].registry_version` records `2026.1` (§ 5.4.2).

- Ids are `<namespace>/<name>`, namespaced by channel: `display/`, `video/`, `ctv/`, `audio/`, `native/`, `dooh/`, `ooh/`, `linear/`, `print/`. `custom/<line_item_id>` names a unit a `custom_unit` service line item builds; it is not in the registry.
- An id never changes meaning. New entries are added in a new registry version, published between releases of this specification; a removed entry is marked retired and stays resolvable.
- Each entry carries the source standard its values come from. Where no IAB standard exists for a channel, the entry names the body whose standard it follows, or the group is left for a later registry version.
- A seller MAY only tighten an entry (§ 5.4.2).

### C.1 display/

Source: IAB New Ad Portfolio, Flexible Size and Fixed Size Ad Specifications (IAB Tech Lab, 2017; fixed-size list updated 2019). Sizes in dp; file weight is initial load / subload in kB.

Flexible units (an aspect ratio with a size range):

| Id | Aspect ratio | Min size | Max size | Max weight (kB) | Replaces |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display/2x1` | 2:1 | 900x450 | 1800x900 | 250 / 500 | Half Page |
| `display/2x1-small` | 2:1 | 300x150 | 450x225 | 100 / 200 | — |
| `display/2x1-xsmall` | 2:1 | 200x100 | 300x150 | 50 / 100 | 120x60 |
| `display/4x1` | 4:1 | 900x225 | 1800x450 | 250 / 500 | 970x250 Billboard |
| `display/6x1` | 6:1 | 300x50 | 450x75 | 50 / 100 | 300x50, 320x50 Smartphone Banner |
| `display/8x1` | 8:1 | 600x75 | 1200x150 | 150 / 300 | 728x90 Leaderboard |
| `display/10x1` | 10:1 | 900x90 | 1800x180 | 200 / 400 | 970x90 Super Leaderboard |
| `display/1x1` | 1:1 | 300x300 | 450x450 | 150 / 300 | 300x250 Medium Rectangle |
| `display/1x2` | 1:2 | 300x600 | 450x900 | 200 / 400 | 300x600 |
| `display/1x3` | 1:3 | 300x900 | 450x1350 | 250 / 500 | 300x1050 Portrait |
| `display/1x4` | 1:4 | 160x640 | 240x960 | 150 / 300 | 160x600 Skyscraper |
| `display/9x16` | 9:16 | 300x540 | 450x800 | 200 / 400 | — |
| `display/full-9x16` | 9:16 | 600x1067 | 900x1600 | 300 / 600 | Full page portrait |
| `display/full-10x16` | 10:16 | 800x1280 | 1200x1920 | 300 / 600 | Full page portrait |
| `display/full-2x3` | 2:3 | 300x450 | 450x675 | 200 / 400 | Full page portrait |
| `display/full-3x4` | 3:4 | 600x800 | 900x1200 | 300 / 600 | Full page portrait |
| `display/full-16x9` | 16:9 | 1067x600 | 1600x900 | 300 / 600 | Full page landscape |
| `display/full-16x10` | 16:10 | 1280x800 | 1920x1200 | 300 / 600 | Full page landscape |
| `display/full-3x2` | 3:2 | 450x300 | 675x450 | 200 / 400 | Full page landscape |
| `display/full-4x3` | 4:3 | 800x600 | 1200x900 | 300 / 600 | Full page landscape |

Fixed sizes (in transition to the flexible units, still widely traded):

| Id | Name | Size (px) | Max weight (kB) |
| :--- | :--- | :--- | :--- |
| `display/970x250` | Billboard | 970x250 | 250 / 500 |
| `display/728x90` | Leaderboard | 728x90 | 150 / 300 |
| `display/300x250` | Medium Rectangle | 300x250 | 150 / 300 |
| `display/300x600` | Half Page | 300x600 | 250 / 500 |
| `display/300x1050` | Portrait | 300x1050 | 250 / 500 |
| `display/160x600` | Skyscraper | 160x600 | 150 / 300 |
| `display/320x50` | Smartphone Banner | 320x50 | 50 / 100 |
| `display/300x50` | Smartphone Banner | 300x50 | 50 / 100 |
| `display/120x60` | 120x60 | 120x60 | 50 / 100 |
| `display/interstitial` | Mobile Phone Interstitial | 640x1136, 750x1334 or 1080x1920 | 300 / 600 |

### C.2 video/ and ctv/

Source: IAB Tech Lab Ad Format Guidelines for Digital Video and CTV (August 2022). Linear in-stream ads, pre-, mid- or post-roll, delivered by VAST. Preferred aspect ratio 16:9; 4:3, 21:9, square and vertical where the player supports them. Each ad supplies high, medium and low renditions; CTV uses the high-definition rendition (up to 1080p, or 4K where the publisher accepts it).

| Id | Format | Duration |
| :--- | :--- | :--- |
| `video/6s`, `ctv/6s` | Linear | 6 seconds |
| `video/15s`, `ctv/15s` | Linear | 15 seconds |
| `video/30s`, `ctv/30s` | Linear | 30 seconds |
| `video/60s`, `ctv/60s` | Linear | 60 seconds (commonly accepted, used sparingly) |
| `video/bumper`, `ctv/bumper` | Linear, short form | 3 to 10 seconds |
| `video/long-form`, `ctv/long-form` | Linear, long form | 1 to 5 minutes |
| `video/nonlinear-overlay`, `ctv/nonlinear-overlay` | Nonlinear overlay over content | Runs alongside content |
| `ctv/picture-in-picture` | Nonlinear: ad and content on screen together (such as double box) | Runs alongside content |
| `video/companion` | Companion to a linear or nonlinear ad, outside the player. Not on CTV except as an end card | — |

- An interactive linear ad's compulsory portion is 15 to 30 seconds.
- Placement type, skippability and playback method are in the video and CTV profiles (§ 5.7.3, § 5.7.4), not in the format id.

### C.3 native/

Source: IAB Tech Lab OpenRTB Native Ads Specification 1.2. The id is the Native `plcmttype`; the assets each placement requires are named in the entry.

| Id | Native placement type | Required assets |
| :--- | :--- | :--- |
| `native/in-feed` | 1: in the feed of content | Title, main image, sponsored-by |
| `native/in-content` | 2: in the atomic unit of the content | Title, main image, sponsored-by |
| `native/outside-content` | 3: outside the core content | Title, main image, sponsored-by |
| `native/recommendation` | 4: recommendation widget | Title, main image, sponsored-by |

### C.4 audio/

Source: IAB Tech Lab VAST 4.x audio ads. No IAB guideline fixes audio lengths; the entries below follow common practice and are confirmed with the audio sub-group in a later registry version.

| Id | Duration |
| :--- | :--- |
| `audio/15s` | 15 seconds |
| `audio/30s` | 30 seconds |
| `audio/60s` | 60 seconds |
| `audio/host-read-30s`, `audio/host-read-60s` | Read by the show's host: 30 or 60 seconds |

### C.5 dooh/

Source: aspect ratios and durations from the IAB Tech Lab Digital Video and CTV guidelines (C.2); screen placement as AdCOM 1.0 `Placement` with `Dooh`; venue type from the OpenOOH venue taxonomy, on the property (§ 5.7.6). The id carries the screen orientation and the spot duration (§ 5.7.6).

| Id | Screen | Spot duration |
| :--- | :--- | :--- |
| `dooh/16x9-6s`, `dooh/16x9-15s`, `dooh/16x9-30s` | Landscape 16:9 | 6, 15 or 30 seconds |
| `dooh/9x16-6s`, `dooh/9x16-15s`, `dooh/9x16-30s` | Portrait 9:16 | 6, 15 or 30 seconds |
| `dooh/1x1-6s`, `dooh/1x1-15s`, `dooh/1x1-30s` | Square 1:1 | 6, 15 or 30 seconds |
| `dooh/custom` | A screen of another shape; resolution and duration in `specs` | — |

- A still image counts as one spot of the format's duration. Other screen-specific durations, such as 10 seconds, are added in a later registry version.

### C.6 ooh/

No IAB standard defines static poster sizes. Static sizes follow the market's own standard (OAAA in the US, SPACE in the UK) and are added in registry version 2026.2 with the OOH working group. Until then a static line item uses `ooh/custom`, with the size, bleed and material in `specs`.

### C.7 linear/

Source: broadcast spot lengths, decided in the linear TV session of 11 December 2026.

| Id | Spot length |
| :--- | :--- |
| `linear/15` | 15 seconds |
| `linear/30` | 30 seconds |
| `linear/60` | 60 seconds |

### C.8 print/

No IAB standard defines print units. These are the print working group's starter ids; trim, bleed, safe area, colour profile and PDF/X standard are each publication's, in `specs`.

| Id | Unit |
| :--- | :--- |
| `print/page-full`, `print/page-half`, `print/page-third`, `print/page-quarter`, `print/page-sixteenth` | Page units |
| `print/spread` | Two facing pages |
| `print/space-column` | Newspaper space, in columns and millimetres, priced `per_mm` |
| `print/insert-loose`, `print/insert-bound`, `print/insert-glued` | Inserts |
| `print/special` | Gatefold, cover wrap, sampling, die-cut |
