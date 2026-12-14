# OpenProposal — Object Model Specification

**AAMP 3.0 · Draft for public comment**

**Version 1.0 · release candidate** · *Draft 1 published for comment 2026-09-22*

> **1.0 in progress.** This version carries the 1.0 decisions made so far on the
> comments filed against draft 1. Sections not yet revised read as in draft 1.

> **Status:** Draft. This document is open for public comment. It is not a
> ratified IAB Tech Lab standard and MUST NOT be treated as one. See
> [CONTRIBUTING.md](../CONTRIBUTING.md) for how to comment and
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
| Programmatic guaranteed | OpenDirect 2.1 + Deals API · `deal_id` |
| PMP deal | Deals API + OpenRTB 2.6 · Deal |
| Open market | OpenRTB 2.6 · open auction, no deal |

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

### 2.1 Summary and full representations

Every line item has two representations.

**Summary Representation** — what a buying agent reads when screening many
sellers' shelves. A catalog response MAY return it. It MUST contain, per line
item:

`line_item_id` · `name` · `channel` · `content_detail` · property names ·
`formats.included[]` · `pricing.cost_method` · `pricing.gross_rate` ·
`min_spend` · `addressable_scale` · `committed_metrics[]` ·
`transaction_mechanism`

plus, from the parent proposal: `proposal_id` · `name` · `seller.legal_name` ·
`seller.domain` · `description` · `offer_window`.

`catalog_ref` values MUST remain unresolved in a summary.

**Full Representation** — every field, with all `catalog_ref` values resolved.
A full fetch MUST return it.

### 2.2 Catalog references

Any field whose value is drawn from a seller-maintained catalog MAY carry a
reference in place of an inline value:

```
catalog_ref: "<seller_namespace>/<collection>/<entry_id>@<version>"
example:     "examplepub/audiences/smb-decision-makers@3"
```

- A field MUST carry either an inline value or a `catalog_ref`, never both.
- A `catalog_ref` is **not inheritance**. There are no override semantics, and
  nothing is implied by a field's position in the document. The no-inheritance
  rule stands.
- References MUST be version-pinned. A catalog entry MUST be immutable once
  referenced; a change creates a new version.
- References MUST resolve during discovery.
- When a proposal reaches status `agreed`, every `catalog_ref` MUST be replaced
  by its resolved value in the stored record, so the committed artifact is
  self-contained and immutable.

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
| Interval | `{ start?, end? }`, each an RFC 3339 date-time with offset |
| TaxonomyRef | `{ taxonomy, version, id }`. `taxonomy` is `iab-content` \| `iab-ad-product` \| `iab-audience` or another name this specification registers. Every category-valued field uses it |

Every timestamp in this specification is an RFC 3339 date-time with offset.

---

## 3. Field mutability

Every field carries exactly one marker.

| Marker | Meaning |
| :--- | :--- |
| `immutable` | Set once at creation. Neither party may change it. |
| `seller-set` | The seller sets it and MAY revise it while status is `draft` or `published`. The buyer cannot change it directly. |
| `selectable` | The buyer chooses from a seller-declared set. Each option MAY carry a price delta. Resolves without seller assent. |
| `settable` | The buyer supplies a value within seller-declared bounds. Resolves without seller assent. |
| `supplied` | The buyer provides data or an artifact. The seller does not pre-populate it. |
| `requestable` | The buyer MAY ask for a value outside the declared space. Requires explicit seller assent. |
| `derived` | Computed from other fields. Neither party sets it directly. |

**Resolution without a round trip.** `selectable`, `settable` and `supplied`
fields MUST resolve without a round trip — everything needed to validate and
price them is declared in the proposal. Only `requestable` fields require the
counterparty to respond.

A field is never silently reverted. An unset `selectable` or `settable` field
takes its declared `included[]` or default, and that default MUST be explicit in
the proposal.

### 3.1 Selectable structure

Every field marked `selectable` MUST declare:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `available[]` | REQUIRED | The options the seller offers |
| `included[]` | REQUIRED | Which options are in the base rate. MAY be empty |
| `pricing` | OPTIONAL | Delta per option beyond those included, as `{ option_id: { delta_cpm \| delta_flat \| delta_pct } }` |
| `max_select` | OPTIONAL | Cap on how many options the buyer may choose |

A field marked `selectable` that carries a bare value and no `available[]` MUST
be treated as `seller-set`.

`audience_pricing` in earlier drafts was the precedent for this pattern — it
expressed "if you change X, the price moves by Y". `pricing` generalises it to
every dimension a seller is willing to vary, and replaces it.

### 3.2 Settable bounds

Every field marked `settable` MUST declare its bounds: either `allowed[]` (an
enumerated set) or `min` / `max` (a numeric or date range).

A field marked `settable` that carries a bare value and no bounds MUST be
treated as `seller-set`.

### 3.3 Re-computation

Because audiences, properties and formats are `selectable`, `addressable_scale`
and `availability` MUST be recomputed against the buyer's actual selection. A
single declared figure is correct only for the default composition.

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
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `agreed` \| `withdrawn` \| `expired`. Rolled up from the line items' statuses. See § 4.3 |
| `assent[]` | Array[AssentEntry] | derived | The agreement record. Only `assent[]` decides `agreed`. Entries MUST NOT be edited or removed. See § 4.1.5 |
| `offer_window` | Interval | seller-set | OPTIONAL. The window the offer holds. **This is the offer window, not the campaign flight** (see `commitment`). See § 4.1.6 |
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
| `record_digest` | String | REQUIRED | Digest of the binding record for those line items at that version |
| `at` | String | REQUIRED | RFC 3339 date-time with offset |

- A line item is `agreed` when a live buyer `commitment` and a matching seller `acceptance` name the same version and `record_digest`.
- A commitment MUST be refused if its `version` is not current or its `record_digest` does not match.
- Messages carrying assent entries SHOULD be signed under the OpenProposal Trust Layer. The current profile is Trust Layer 0.1 (informative).
- Who may assent on a party's behalf, and the legal effect of assent, are set by the parties' agreements and the Trust Layer, outside this specification.

> **Editor's note.** The `record_digest` canonicalisation rules and conformance vectors are taken from #142 and follow in a later commit to this PR.

#### 4.1.6 offer_window

`offer_window` is an Interval (§ 2.4): `{ start?, end? }`.

- `start` defaults to when the proposal is issued. Without `end` the offer holds until withdrawn; sellers SHOULD set `end`.
- Changing `offer_window` is a change to offered terms (§ 4.1.2).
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
| `reason_code` | String | OPTIONAL | From the reason code list |
| `message` | String | OPTIONAL | Explains the entry. Data, never instructions (§ 9) |
| `errors[]` | Array[{ `path`, `code`, `message` }] | OPTIONAL | One per problem |
| `options[]` | Array[{ `changes`: [{ `path`, `value` }] }] | OPTIONAL | Seller-proposed fixes the buyer can request in one step |

- Commitment and acceptance are recorded only in `assent[]`.
- The same list continues after agreement: a change after agreement is a `requested` entry, and a `granted` change creates a new version (§ 4.1.2).
- A routed proposal carries only `published` and `withdrawn` entries.
- *Non-normative:* a mapping to OpenDirect 2.1 `ChangeRequest` follows in a later commit to this PR.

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
| `channels[]` | Array[String] | REQUIRED | `channel` values (§ 5.1) |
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
| `under_review` → `published` | seller | The last open request ends without agreement |
| `under_review` → `agreed` | seller | Accepts a commitment (§ 4.1.5) |
| `published` → `sold_out` | seller | No quantity left |
| `sold_out` → `published` | seller | Quantity returns |
| any open status → `withdrawn` | seller | Withdraws |
| any open status → `expired` | — | `offer_window.end` passes |

- A seller MUST NOT move a line item to `sold_out` or `withdrawn` while a hold on it is held.
- A seller MUST NOT accept a commitment it cannot execute. Acceptance is atomic; there is no partially agreed state.
- After agreement, status stays `agreed` while a change is pending (§ 4.1.2).
- On a routed proposal, line items only show `published`, `withdrawn`, `sold_out` or `expired`.
- Proposal status is the first of these that applies: `draft` if every line item is `draft`; `under_review` if any is; `published` if any is `draft`, `published` or `sold_out`; `agreed` if any is `agreed`; otherwise `expired` or `withdrawn`.

> **Editor's note.** The full transition table from #140 replaces this summary in a later commit to this PR.

---

## 5. Line items

Everything a buying agent needs to transact, per buyable unit, in exactly one
channel.

### 5.1 Identity

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `line_item_id` | String | immutable | Seller-assigned, opaque, URL-safe, at most 64 characters, unique within the proposal. The same line item keeps its id in every version; an id is never reused within a proposal. Not the buyer's DSP line item |
| `name` | String | seller-set | REQUIRED. Short label for the line item as it appears on orders and buyer screens. Plain text, at most 120 characters. Sellers SHOULD keep names distinct within a proposal |
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `agreed` \| `withdrawn` \| `sold_out` \| `expired`. Independent of the proposal's status, so one line item may sell out while the rest of the shelf stays live. See § 4.3 |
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
| `ooh` | Out-of-home ads. `medium`: `static` \| `digital` \| `both` | AdCOM 1.0 (digital); the market's audience currency, such as Geopath or Route |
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

A line item with `channel: service` carries no inventory, audience, creative or targeting fields.

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `brand_lift` \| `sales_lift` \| `footfall` \| `attention` \| `audience_insights` \| `creative_testing` \| `other` |
| `provider` | { `domain`, `name` } | REQUIRED | Who delivers it: a third party or the seller |
| `methodology_ref` | String | OPTIONAL | URI of the method |
| `deliverable` | Enum | REQUIRED | `report` \| `dashboard` \| `data_feed` |
| `delivered_by` | String | REQUIRED | RFC 3339 date-time, or an ISO 8601 duration after the measured line items' flight ends |
| `conditions` | String | OPTIONAL | Conditions for delivery, such as a minimum spend for a readout |
| `applies_to[]` | Array[String] | REQUIRED | The line items it measures |

A service line item is priced like any line item (flat fee or CPM). Bonus insights are a service line item named in `sold_as.unlocks[].add_ons[]` at a price of 0.

### 5.2 Inventory composition

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `properties` | Object | selectable | `available[]` of Property, `included[]`, `pricing`, `max_select`, and OPTIONAL `total_count`. Where the ads run: one Property shape on every channel. The list need not be complete. Absent on `service` line items. See § 5.2.1 |
| `content_detail` | Object | seller-set | Shows, series, sections, network verticals |
| `environments` | Object | selectable | `available[]` from `web_desktop` \| `web_mobile` \| `app_mobile` \| `ctv` \| `dooh` \| `audio_streaming` |

#### 5.2.1 Property

A property is an outlet: a site, app, network, station, publication, show, venue or creator channel. It is not a programme or a daypart (`content_detail`, `daypart`). The property says what the outlet is; what is sold on it is on the line item.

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

PropertyId:

| Key | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `domain` \| `app` \| `network` \| `call_sign` \| `venue` \| `publication` |
| `value` | String | REQUIRED | The identifier: a registrable domain, an app's bundle or store id, a network code, a call sign, a venue or frame id, an ISSN or publication id |
| `registry` | String | OPTIONAL | Who issued the identifier, such as `geopath` or `route` for a venue |
| `store` | String | OPTIONAL, with `app` | The app store, as OpenRTB 2.6 `app` |

- Each channel profile states which id types its properties MUST carry. On `display`, `video`, `native`, `ctv` and `audio` (streaming) line items, a property MUST carry at least one `domain` or `app` id. On `linear_tv`, a `network` or `call_sign`. On `ooh`, a `venue`. On `print`, a `publication`.
- Formats a property supports are stated in the line item's `formats`, not on the property.
- `total_count` is how many properties the line item runs on. A seller lists as many as it chooses to disclose.

### 5.3 Audience reach

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `audiences` | Object | selectable | `available[]` of `{ id, name, taxonomy_ref, provenance, addressable_scale }`, `included[]`, `pricing` as `delta_cpm` per option, `max_select` |
| `addressable_scale` | Integer | derived | Reachable units in the flight, recomputed against the buyer's selection. Not segment size |
| `activation_route` | Object | selectable | `available[]` from `publisher_side` \| `clean_room` \| `id_partner`, `included[]`, `pricing` |
| `buyer_supplied` | Object | supplied | `{ segments_allowed, suppression_allowed, match_rate_expected, segments[], suppression_list }`. `match_rate_expected` is the seller's stated expectation; `segments[]` and `suppression_list` are buyer-populated |

### 5.4 Creative requirements

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `formats` | Object | selectable | `available[]` of registry format ids namespaced by channel (`display/300x250`, `audio/host-read-30s`), `included[]`, `pricing`, `max_select` |
| `specs` | Object | seller-set | As defined by the referenced format registry entry. OpenProposal does not hardcode a shape per channel |
| `third_party_tags` | Object | seller-set | Accepted wrapper types and VAST versions |
| `creative_delivery` | Object | seller-set | `{ method: buyer_hosted \| seller_hosted \| api \| platform_managed, protocol, secure_required, endpoint }` |
| `assets[]` | Array[Object] | supplied | Buyer-delivered. `{ asset_id, format_ref, url_or_tag, submitted_at, approval_status }` |
| `materials_due` | Timestamp/Offset | requestable | Deadline for creative to land. A buyer MAY request a later date |
| `approval` | Object | seller-set | Review SLA and revision policy |
| `production` | Object | selectable | Custom units. `available[]` of build options with `pricing` and `lead_time`; `{ custom_unit, build_owner, lead_time, cost }` |

### 5.5 Targeting envelope

Each field declares bounds, not a value. A bare value means the field is
`seller-set`.

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `geo` | Object | settable | `allowed[]` of geo codes the buyer may select within |
| `device` | Object | settable | `allowed[]` of device categories |
| `daypart` | Object | settable | `allowed[]` of time windows |
| `frequency_cap` | Object | settable | `{ max: { min, max }, period, basis: device \| household \| listener }`. Basis matters: CTV typically caps at household, audio at listener |

### 5.6 Commercial terms

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `pricing[]` | Array[Object] | mixed | See below |
| `pricing[].cost_method` | Enum | seller-set | CPM, CPC, flat, etc. |
| `pricing[].gross_rate` | Number | seller-set | The list rate the buyer pays |
| `pricing[].agreed_rate` | Number | derived | The transacted rate after selections and any agreed request |
| `pricing[].seller_rate` | Number | seller-set | What the publisher receives |
| `pricing[].price_valid_until` | Timestamp | seller-set | How long the posted rate holds. Distinct from the proposal's `offer_window.end` |
| `pricing[].currency` | String | seller-set | ISO-4217 |
| `pricing[].floor` | Number | seller-set | OPTIONAL. The lowest rate the seller will consider. Enables a `requestable` counter to be evaluated without a round trip |
| `availability` | Object | derived | `{ unit, basis, as_of, granularity, type: forecast \| reservable, quantity }`. Recomputed against the buyer's selection |
| `commitment_bounds` | Object | seller-set | The envelope inside which a buyer may commit: `{ min_impressions, max_impressions, min_budget, max_budget }` |
| `commitment` | Object | settable | **The buyer's actual commitment.** See 5.6.1 |
| `hold_status` | Object | requestable | See 5.6.2 |
| `min_spend` | Number | seller-set | Minimum spend for this line item |
| `cancellation_policy` | Object | selectable | `available[]` of cancellation rights with `pricing` per option |
| `exclusivity` | Object | selectable | `available[]` of exclusivity terms with `pricing` |
| `creative_policy` | Object | seller-set | Content and category restrictions on creative |

#### 5.6.1 commitment

Absent until the buyer commits. Populated during composition. Frozen
when status becomes `agreed`.

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `basis` | REQUIRED | `spend` \| `units` |
| `amount` | REQUIRED | The figure committed |
| `currency` | REQUIRED when `basis = spend` | ISO-4217 |
| `flight_start` | REQUIRED | The buyer's campaign start. **Distinct from `offer_window.start`** |
| `flight_end` | REQUIRED | The buyer's campaign end. **Distinct from `offer_window.end`** |
| `derived_units` | derived | Computed from `amount`, `agreed_rate` and `cost_method`. Informative, not binding |
| `idempotency_key` | REQUIRED | Buyer-generated, unique per commitment attempt |

A request carrying an `idempotency_key` already seen MUST return the original
result and MUST NOT create a second commitment.

#### 5.6.2 hold_status

| Key | Meaning |
| :--- | :--- |
| `hold_available` | Whether this line item may be held |
| `hold_duration` | ISO-8601 duration the hold runs for |
| `hold_scope` | `line_item` \| `proposal` |
| `state` | `none` \| `requested` \| `held` \| `expired` \| `released` \| `converted` |
| `hold_expires_at` | Absolute timestamp, set when the hold is granted |

Transitions: `none` → `requested` → `held` → (`expired` | `released` |
`converted`). `converted` is terminal and occurs when the line item reaches
`agreed`.

### 5.7 Guarantees

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `committed_metrics[]` | Array[Object] | requestable | `{ metric, value, basis }` tuples — `viewable_rate` for display, `completion_rate` for video/audio/CTV, an audience-modelled metric for OOH. Seller declares a ceiling; a buyer MAY request above it |
| `measurement_source` | Object | selectable | `available[]` of `{ vendor, attribution_window, qualifier }` with `pricing`. Lets a buyer transact in its own currency |
| `shortfall_remedy` | Object | selectable | `available[]` from `makegood` \| `credit` \| `none`, plus `remedy_terms` |
| `reporting` | Object | selectable | `available[]` of `{ feed_type: log_level \| aggregate \| none, cadence, delivery_mechanism, metrics_provided[], latency }` with `pricing` |

### 5.8 Transaction eligibility

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `visibility` | Enum | seller-set | `public` \| `registry_gated` \| `named` |
| `required_credentials[]` | Array[Object] | seller-set | `{ type: iab_registry \| dsp_seat \| custom, scheme: api_key \| oauth2_client_credentials \| jwt_keypair \| oidc_federated \| none, issuer, id_required }` |
| `eligible_bidders[]` | Array[String] | seller-set | Permitted seat or buyer ids |
| `terms_acceptance_required` | Boolean | seller-set | Whether legal terms must be accepted before assent |

### 5.9 Execution

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `buying_route` | Enum | seller-set | `DIRECT_PUBLISHER` \| `PUBLISHER_AD_SERVER` \| `SSP_PLATFORM` \| `DSP` \| `SEARCH_SOCIAL` |
| `transaction_mechanism` | Object | selectable | `available[]` from `DIRECT_IO` \| `PROGRAMMATIC_GUARANTEED` \| `PREFERRED_DEAL` \| `PRIVATE_AUCTION` \| `OPEN_AUCTION`. A seller MAY offer the same inventory through more than one |
| `serving_mode` | Enum | seller-set | `client_side` \| `ssai` \| `dai` |
| `deal_id_issuance` | String | derived | When and how the deal id is minted. Issued at commitment time |
| `buyer_requirements` | Object | mixed | `{ seat_required, dsp_allowed[] }` are seller-set; `{ dsp_seat_id, dsp_id, seat_owner_entity }` are supplied |
| `serving_platform` | String | seller-set | Where the line item serves |

### 5.10 External references and settlement

| Field | Type | Mutability | Description |
| :--- | :--- | :--- | :--- |
| `external_references[]` | Array[Object] | derived | `{ system, namespace, id, role }`. Replaces platform-specific key names. A buyer-owned reference such as a Prisma `io_id` is supplied |
| `correlation_id` | String | derived | One identity for this line item's commitment, carried across every system it touches |
| `billing` | Object | seller-set | `{ supplier_id, billing_supplier_id, payment_terms, invoicing_party }`. Who delivers is not always who invoices |
| `supported_order_systems[]` | Array[String] | seller-set | Declared up front so the agent knows it will reconcile |

---

## 6. Examples

Runnable copies of every example below live in [`examples/`](../examples/).

### 6.1 Proposal

See [`examples/proposal.yaml`](../examples/proposal.yaml).

### 6.2 Display line item — fully worked

Shows `selectable` audiences with per-option pricing, a catalog reference, a
buyer commitment, and `settable` bounds. See
[`examples/line-item-display.yaml`](../examples/line-item-display.yaml).

### 6.3 CTV line item

See [`examples/line-item-ctv.yaml`](../examples/line-item-ctv.yaml).

### 6.4 Audio line item

See [`examples/line-item-audio.yaml`](../examples/line-item-audio.yaml).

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
- **Channel support cost one new field and one generalisation** — `channel`, and
  `committed_metrics[]` as tuples — rather than a schema fork per channel. The
  format registry, not OpenProposal, carries what is channel-specific about
  creative shape.
- **Composition resolves without a round trip.** Because the seller declares the
  option set and its pricing up front, a buyer agent performs constraint
  satisfaction rather than negotiation. Only genuinely out-of-envelope asks
  require the counterparty to respond.

---

## 8. Open questions

Draft 1 asked seven questions. Six are settled for 1.0; one stays open. Each
has a tracking issue; see [docs/open-questions.md](../docs/open-questions.md).

1. ~~**Does per-field mutability belong in 3.0?**~~ Answered in 1.0: yes. The
   seller declares the option space and the buyer resolves inside it (§ 3).
2. ~~**Do seller catalogs (`catalog_ref`) belong in 3.0?**~~ Answered in 1.0:
   the per-entry `catalog_ref` is removed. A selectable field may name the
   catalog it draws from, and the entries the buyer selects are written out in
   full when the line item reaches `agreed`.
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
7. **`environments[]` needs validation against real inventory.** The enum is
   proposed, not derived from implementation experience.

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
body is normative.**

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
| `line_item_id` | 5.1 Identity | String | immutable |
| `name` | 5.1 Identity | String | seller-set |
| `status` | 5.1 Identity | Enum | derived |
| `channel` | 5.1 Identity | Enum | immutable |
| `service` | 5.1 Identity | Service | seller-set |
| `properties` | 5.2 Inventory composition | Object | selectable |
| `content_detail` | 5.2 Inventory composition | Object | seller-set |
| `environments` | 5.2 Inventory composition | Object | selectable |
| `audiences` | 5.3 Audience reach | Object | selectable |
| `addressable_scale` | 5.3 Audience reach | Integer | derived |
| `activation_route` | 5.3 Audience reach | Object | selectable |
| `buyer_supplied` | 5.3 Audience reach | Object | supplied |
| `formats` | 5.4 Creative requirements | Object | selectable |
| `specs` | 5.4 Creative requirements | Object | seller-set |
| `third_party_tags` | 5.4 Creative requirements | Object | seller-set |
| `creative_delivery` | 5.4 Creative requirements | Object | seller-set |
| `assets[]` | 5.4 Creative requirements | Array[Object] | supplied |
| `materials_due` | 5.4 Creative requirements | Timestamp/Offset | requestable |
| `approval` | 5.4 Creative requirements | Object | seller-set |
| `production` | 5.4 Creative requirements | Object | selectable |
| `geo` | 5.5 Targeting envelope | Object | settable |
| `device` | 5.5 Targeting envelope | Object | settable |
| `daypart` | 5.5 Targeting envelope | Object | settable |
| `frequency_cap` | 5.5 Targeting envelope | Object | settable |
| `pricing[]` | 5.6 Commercial terms | Array[Object] | mixed |
| `pricing[].cost_method` | 5.6 Commercial terms | Enum | seller-set |
| `pricing[].gross_rate` | 5.6 Commercial terms | Number | seller-set |
| `pricing[].agreed_rate` | 5.6 Commercial terms | Number | derived |
| `pricing[].seller_rate` | 5.6 Commercial terms | Number | seller-set |
| `pricing[].price_valid_until` | 5.6 Commercial terms | Timestamp | seller-set |
| `pricing[].currency` | 5.6 Commercial terms | String | seller-set |
| `pricing[].floor` | 5.6 Commercial terms | Number | seller-set |
| `availability` | 5.6 Commercial terms | Object | derived |
| `commitment_bounds` | 5.6 Commercial terms | Object | seller-set |
| `commitment` | 5.6 Commercial terms | Object | settable |
| `hold_status` | 5.6 Commercial terms | Object | requestable |
| `min_spend` | 5.6 Commercial terms | Number | seller-set |
| `cancellation_policy` | 5.6 Commercial terms | Object | selectable |
| `exclusivity` | 5.6 Commercial terms | Object | selectable |
| `creative_policy` | 5.6 Commercial terms | Object | seller-set |
| `committed_metrics[]` | 5.7 Guarantees | Array[Object] | requestable |
| `measurement_source` | 5.7 Guarantees | Object | selectable |
| `shortfall_remedy` | 5.7 Guarantees | Object | selectable |
| `reporting` | 5.7 Guarantees | Object | selectable |
| `visibility` | 5.8 Transaction eligibility | Enum | seller-set |
| `required_credentials[]` | 5.8 Transaction eligibility | Array[Object] | seller-set |
| `eligible_bidders[]` | 5.8 Transaction eligibility | Array[String] | seller-set |
| `terms_acceptance_required` | 5.8 Transaction eligibility | Boolean | seller-set |
| `buying_route` | 5.9 Execution | Enum | seller-set |
| `transaction_mechanism` | 5.9 Execution | Object | selectable |
| `serving_mode` | 5.9 Execution | Enum | seller-set |
| `deal_id_issuance` | 5.9 Execution | String | derived |
| `buyer_requirements` | 5.9 Execution | Object | mixed |
| `serving_platform` | 5.9 Execution | String | seller-set |
| `external_references[]` | 5.10 External references and settlement | Array[Object] | derived |
| `correlation_id` | 5.10 External references and settlement | String | derived |
| `billing` | 5.10 External references and settlement | Object | seller-set |
| `supported_order_systems[]` | 5.10 External references and settlement | Array[String] | seller-set |

---

## Appendix B — Fields by marker

| Marker | Count | Meaning | Fields |
| :--- | :--- | :--- | :--- |
| immutable | 6 | Set once at creation. Neither party may change it. | `proposal_id`, `seller`, `issued_to`, `issued_from`, `line_item_id`, `channel` |
| seller-set | 30 | Seller sets and may revise while `draft` or `published`. | `name` (proposal), `offer_window`, `sold_as`, `description`, `case_studies[]`, `name` (line item), `service`, `content_detail`, `specs`, `third_party_tags`, `creative_delivery`, `approval`, `pricing[].cost_method`, `pricing[].gross_rate`, `pricing[].seller_rate`, `pricing[].price_valid_until`, `pricing[].currency`, `pricing[].floor`, `commitment_bounds`, `min_spend`, `creative_policy`, `visibility`, `required_credentials[]`, `eligible_bidders[]`, `terms_acceptance_required`, `buying_route`, `serving_mode`, `serving_platform`, `billing`, `supported_order_systems[]` |
| selectable | 12 | Buyer chooses from a declared set. Resolves without assent. | `properties`, `environments`, `audiences`, `activation_route`, `formats`, `production`, `cancellation_policy`, `exclusivity`, `measurement_source`, `shortfall_remedy`, `reporting`, `transaction_mechanism` |
| settable | 5 | Buyer sets a value within declared bounds. Resolves without assent. | `geo`, `device`, `daypart`, `frequency_cap`, `commitment` |
| supplied | 2 | Buyer provides data or an artifact. | `buyer_supplied`, `assets[]` |
| requestable | 3 | Buyer may ask outside the declared space. Requires seller assent. | `materials_due`, `hold_status`, `committed_metrics[]` |
| derived | 11 | Computed. Neither party sets it directly. | `version`, `status` (proposal), `assent[]`, `negotiation_history[]`, `status` (line item), `addressable_scale`, `pricing[].agreed_rate`, `availability`, `deal_id_issuance`, `external_references[]`, `correlation_id` |
| mixed | 2 | Sub-fields carry different markers; see the section. | `pricing[]`, `buyer_requirements` |

### What the distribution says

Of 71 fields, **22 are touched by the buyer** — 12 `selectable`, 5 `settable`, 2
`supplied` and 3 `requestable`. The remaining 49 are `seller-set`, `immutable`,
`derived` or `mixed`.

Only the 3 `requestable` fields require a round trip. Everything else the buyer
touches — 19 fields — resolves against bounds the seller declared up front. That
ratio is the design claim: composition is constraint satisfaction, and
negotiation is the exception.
