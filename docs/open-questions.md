# Open questions

Draft 1 asked seven questions it did not answer. For 1.0, OQ-1, OQ-2, OQ-4,
OQ-5 and OQ-6 are answered, OQ-3 is deferred to 1.1, and OQ-7 stays open. Each
entry below says where it landed.

Each has its own tracking issue, labelled
[`open-question`](https://github.com/IABTechLab/OpenProposal/issues?q=label%3Aopen-question).
Answer on the issue.

---

### OQ-1 — Does per-field mutability belong in 3.0?

**Issue:** [#2](https://github.com/IABTechLab/OpenProposal/issues/2)  ·  **Spec:** § 3, § 5

Sections 3 and 5 make composition part of the object: the seller declares an
option space, and the buyer resolves inside it without a round trip. The
alternative is a catalog format where a buyer selects whole line items and
everything else is a round trip.

**What would settle it:** evidence from a seller about whether their inventory
can actually be expressed as a declared option space, and from a buyer about
whether resolving inside one is worth the modelling cost.


**1.0:** answered, yes. Per-field mutability stays: the seller declares the option space and the buyer resolves inside it (§ 3).

---

### OQ-2 — Do seller catalogs (`catalog_ref`) belong in 3.0?

**Issue:** [#3](https://github.com/IABTechLab/OpenProposal/issues/3)  ·  **Spec:** § 2.2

Or should the object stay fully inline until a later version? `catalog_ref`
buys compactness across a large shelf at the cost of a resolution step during
discovery and a versioning regime sellers must operate.

**What would settle it:** how large a real shelf gets, and whether sellers
already maintain versioned, immutable catalog entries or would have to build
that.


**1.0:** answered. The per-entry `catalog_ref` is removed. A selectable field may name the catalog it draws from, and the entries the buyer selects are written out in full when the line item reaches `agreed`.

---

### OQ-3 — Cross-channel guarantee comparability is unsolved

**Issue:** [#4](https://github.com/IABTechLab/OpenProposal/issues/4)  ·  **Spec:** § 5.7

Once one line item guarantees `viewable_rate` and another `completion_rate`,
there is no normalised way for a buying agent to compare or optimise across
them. The draft states it rather than pretending 3.0 covers it.

**What would settle it:** whether anyone has a normalisation that survives
contact with a real cross-channel plan — or confirmation that this is correctly
deferred.


**1.0:** deferred to 1.1.

---

### OQ-4 — The format registry has no entries for `audio/*`, `ctv/*` or `dooh/*`

**Issue:** [#5](https://github.com/IABTechLab/OpenProposal/issues/5)  ·  **Spec:** § 5.4

`specs` delegates to a registry that cannot currently answer for half the
declared channels. Either the registry is extended before 3.0 ratifies, or the
spec has to say what an agent does when a format id has no registry entry.

**What would settle it:** a commitment and timeline on registry coverage, or a
proposed fallback behaviour.


**1.0:** answered. One versioned IAB Tech Lab format registry, namespaced by channel and published with the specification.

---

### OQ-5 — Is a `min_line_items` field needed?

**Issue:** [#6](https://github.com/IABTechLab/OpenProposal/issues/6)  ·  **Spec:** § 2, § 4

The draft makes proposals subsettable unless binding terms mandate linked
execution. Does the proposal need an explicit `min_line_items` to require a
bundle purchase, or is that left to buyer discretion and the binding terms?

**What would settle it:** whether sellers actually merchandise bundles that must
be bought whole, and whether "binding terms" is a precise enough hook.


**1.0:** answered by `sold_as.minimum` (§ 4.1.7).

---

### OQ-6 — Should `payment_terms` and `invoicing_party` be catalog references?

**Issue:** [#7](https://github.com/IABTechLab/OpenProposal/issues/7)  ·  **Spec:** § 5.10

Rather than repeated on every line item, given they are usually identical across
a seller's shelf. Note this is in tension with the no-inheritance rule (§ 2) —
a `catalog_ref` is explicitly not inheritance, but the ergonomics are similar.

**What would settle it:** whether `billing` genuinely varies per line item in
practice (different supplier of record, different invoicing entity per
property).


**1.0:** answered, no. `payment_terms` leaves OpenProposal (it is account setup). `billing` on the line item keeps only who invoices, the invoice period and whether over-delivery is billed.

---

### OQ-7 — `environments[]` needs validation against real inventory

**Issue:** [#8](https://github.com/IABTechLab/OpenProposal/issues/8)  ·  **Spec:** § 5.2

The enum — `web_desktop`, `web_mobile`, `app_mobile`, `ctv`, `dooh`,
`audio_streaming` — is proposed, not derived from implementation experience.

**What would settle it:** sellers mapping their real inventory onto the enum and
reporting what does not fit.


**1.0:** still open.

---

## Not on this list but worth saying

If you think the draft has a problem it has not asked about, file it as a
[Comment](https://github.com/IABTechLab/OpenProposal/issues/new?template=comment.yml) or a
[Change request](https://github.com/IABTechLab/OpenProposal/issues/new?template=change-request.yml). The questions
above are where we were undecided, not the limit of what we will consider.
