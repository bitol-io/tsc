# RFC-0072: Contract-Wide Conformance Declarations

Champion: Jean-Georges Perrin.

Authors: Jean-Georges Perrin.

Slack: *to be created*.

GitHub issue: https://github.com/bitol-io/tsc/issues/169.

Target versions: ODCS v3.3.0, ODPS v1.2.0, OORS v0.9.0.

Applies to:
* [x] ODCS - Open Data Contract Standard
* [x] ODPS - Open Data Product Standard
* [x] OORS - Open Observability Results Standard
* [ ] OOCS - Open Orchestration and Control Standard
* [ ] OMMS - Open Maturity Model Standard
* [ ] OMDS - Open Metadata Difference Standard
* [ ] OSDS - Open Semantic Definition Standard

## Summary

Add an optional top-level `conformance` object to ODCS, ODPS and OORS. It declares, once for the whole document, which named conventions the document follows. Four parameters ship first: `temporal` (ISO 8601, RFC 3339, or RFC 9557), `qualityDimensions` (the vocabulary used in `quality[].dimension` and `results[].dimension`), `slaProperties` (the vocabulary used in `slaProperties[].property`), and `numbers` (decimal separator). Each parameter takes exactly one value; there are no per-object overrides and no arrays. When the block is absent, the conventions the document's `apiVersion` already implies apply. The change is additive and non-breaking.

## Motivation

The standard leaves two classes of convention implicit today:

- **Dates.** The documentation says ISO 8601 is the default, while the JSON schema asserts `format: date-time`, which is RFC 3339. Neither statement tells a reader which grammar the literals in a given document actually follow, so tools guess, and two tools can guess differently. RFC 9557 is now also on the table.
- **Data quality dimensions.** `dimension` is a closed seven-value enum. [RFC-0060](0060-dq-dimensions.md) proposes opening it to any identifier. That trades one problem for another: values become valid but not interpretable, and two consumers can read the same rule differently.

A contract that declares one convention for the whole document is checkable. A contract that leaves it implicit relies on the defaults of its `apiVersion` (see [Defaults](#defaults)). The block also keeps the standard small: one declaration replaces the alternative of adding a format field to every temporal property and a vocabulary field to every dimension.

Alignment with the guiding values:

- **Small standard over large**: one optional object, no new per-field syntax.
- **Interoperability over readability**: a tool can validate the claim instead of inferring it.
- **Readability**: one line at the top says how to read the rest of the document.

## Design and examples

### The block

`conformance` is an optional top-level object. It holds one string per convention. The block is global: it applies to the whole document or not at all.

Rules:

1. **Closed names and values.** The parameter names and their values are defined by the standard. Adding either requires an RFC (see [Appendix B](#appendix-b-adding-a-parameter)).
2. **One value per parameter.** Arrays, comma-separated values, and per-object overrides are not allowed. Mixing conventions inside one document is non-conforming, even when the values are mutually compatible.
3. **Absence means the defaults of the document's `apiVersion`.** A v3.2.0 document keeps meaning what it meant, even after a later version changes a default. The optional block and the pinned defaults coexist; declaring the block is how a producer pins a convention explicitly. The defaults are in [Defaults](#defaults).
4. **Unknown means unsupported.** A reader that does not know a parameter name or a value MUST report the document as unsupported and MUST NOT validate it under a guessed convention. It may still read the parts it understands, but it cannot claim conformance.

### Defaults

When the block, or one of its parameters, is absent, these values apply. They reproduce what the documentation of ODCS v3.2.0, ODPS v1.1.0 and OORS v0.8.1 states; where the documentation and the JSON schema disagree, the documentation wins.

| Parameter | Default | Source in ODCS v3.2.0 / ODPS v1.1.0 / OORS v0.8.1 |
| --- | --- | --- |
| `temporal` | `iso8601` | `contractCreatedTs` and `productCreatedTs` are documented as "Timestamp in UTC […], using ISO 8601"; OORS `observedAt` and `run.startedAt` as ISO 8601. |
| `qualityDimensions` | `dataQoS` | ODCS "Valid Values for Dimension": the seven dimensions and their synonyms. OORS `results[].dimension` is documented as "following ODCS data quality dimensions". ODPS has no dimension field. |
| `slaProperties` | `undefined` | ODCS "Valid Values for SLA Properties" *recommends* the Data QoS list, and `slaProperties` allows "no limit on the type of properties". ODPS and OORS have no SLA properties. |
| `numbers` | `dot` | Not stated; every example in the three standards uses a period. |

### Scope

The block governs the **document** (contract, product or results), not the data it describes:

| Governed | Where |
| --- | --- |
| Document metadata timestamps and dates | `contractCreatedTs` (ODCS), `productCreatedTs` (ODPS), `team.members[].dateIn` and `team.members[].dateOut`, `observedAt` and `run.startedAt` (OORS) |
| Temporal literals in examples | `examples` of properties whose `logicalType` is `date`, `timestamp` or `time` |
| Data quality dimensions | `quality[].dimension` (ODCS), `results[].dimension` (OORS) |
| SLA properties | `slaProperties[].property` (ODCS) |
| Numbers written as text | descriptions, `customProperties`, and `examples` |

Not governed:

- the physical or serialized format of the underlying data — that stays in `logicalTypeOptions.format`, which wins when present;
- SQL queries and implementation blocks;
- YAML numeric literals, whose grammar YAML fixes regardless of locale.

### `temporal`

| Value | Declares | Default |
| --- | --- | --- |
| `iso8601` | ISO 8601-1:2019 calendar date, time of day, date-time, durations and intervals, in extended or basic representation | **yes** |
| `rfc3339` | RFC 3339 `full-date`, `full-time` and `date-time`; a `date-time` carries a mandatory offset | no |
| `rfc9557` | RFC 3339 plus the `[TimeZone]` suffix and `;key=value` extension parameters | no |

Every temporal literal in a governed location MUST validate under the declared grammar. The declaration is a floor, not a menu: a value valid under a narrower grammar is still valid under a wider one, but a document may not declare one grammar and use another. The grammars and their relations are in [Appendix A](#appendix-a-temporal-grammars-and-relations).

`iso8601` is the default because the documentation of ODCS v3.2.0, ODPS v1.1.0 and OORS v0.8.1 says ISO 8601. Their JSON schemas assert `format: date-time`, which is RFC 3339 and narrower; that is a schema defect, tracked in [ODCS#383](https://github.com/bitol-io/open-data-contract-standard/issues/383), [ODPS#59](https://github.com/bitol-io/open-data-product-standard/issues/59) and [OORS#22](https://github.com/bitol-io/open-observability-results-standard/issues/22), and the documentation wins. A document may therefore carry `20261210T090000Z` or `2026-344`. Tools that assert `format` must validate against the declared profile instead (see [Validation](#validation)).

The documentation also describes metadata timestamps as UTC. The block does not change that: `contractCreatedTs` and `productCreatedTs` stay in UTC whatever grammar is declared.

### `qualityDimensions`

| Value | Vocabulary | Default |
| --- | --- | --- |
| `dataQoS` | The seven dimensions ODCS v3.2.0 documents: `accuracy`, `completeness`, `conformity`, `consistency`, `coverage`, `timeliness`, `uniqueness`, with their short synonyms (`ac`, `cp`, `cf`, `cs`, `cv`, `tm`, `uq`). This is also the vocabulary OMMS cites. | **yes** |
| `dama` | DAMA-DMBOK data quality dimensions, including `validity`. | no |
| `edm` | EDM Council data quality dimensions. | no |
| `omms` | Defer to the vocabulary owned by the Open Maturity Model Standard. Today it is the same seven; the model may extend it without an ODCS revision. | no |
| `undefined` | No vocabulary asserted. Identifiers are open, as [RFC-0060](0060-dq-dimensions.md) proposes. | no |

`dataQoS` is the default. The ODCS v3.2.0 JSON schema enumerates the seven full names but not the synonyms; that is a schema defect, tracked in [ODCS#384](https://github.com/bitol-io/open-data-contract-standard/issues/384), and the documentation wins. OORS v0.8.1 examples use `volume` and `validity`, which are not in `dataQoS`; they are fixed in [OORS#23](https://github.com/bitol-io/open-observability-results-standard/issues/23). When a vocabulary is declared, every `quality[].dimension` and `results[].dimension` value MUST belong to it; an unknown value makes the document non-conforming. `undefined` makes RFC-0060's openness an explicit decision rather than an omission.

RFC-0060 is amended accordingly, not superseded: its array of open strings stays, and the declared vocabulary closes the values when a producer asks for closure.

### `slaProperties`

| Value | Vocabulary | Default |
| --- | --- | --- |
| `dataQoS` | The SLA properties ODCS v3.2.0 recommends, with their synonyms: `availability` (`av`), `throughput` (`th`), `errorRate` (`er`), `generalAvailability` (`ga`), `endOfSupport` (`es`), `endOfLife` (`el`), `retention` (`re`), `frequency` (`fy`), `latency` (`ly`), `timeToDetect` (`td`), `timeToNotify` (`tn`), `timeToRepair` (`tr`). | no |
| `undefined` | No vocabulary asserted. Any property name is allowed, as in ODCS v3.2.0. | **yes** |

`undefined` is the default because ODCS v3.2.0 only recommends the list and allows any other property. A producer that wants the list enforced declares `dataQoS`; every `slaProperties[].property` value MUST then belong to it. As the documentation states, values are case-insensitive.

The list is append-only, like every value list here (see [Appendix B](#appendix-b-adding-a-parameter)). If [RFC-0071](0071-sla-latency-freshness.md) is approved, `freshness` (`fr`) is added to `dataQoS`. The parameter governs only the property name; values and units stay as the SLA section and [RFC-0070](0070-sla-units.md) define them.

**No conflict with OMMS.** OMMS owns no SLA vocabulary, so there is no `omms` value. The ODCS maturity models published with OMMS count `slaProperties` entries (for example "at least 3 operational aspects") and check that `scheduler` and `schedule` are present. They never test the property name against a list. Declaring `dataQoS` therefore leaves every OMMS score unchanged. A future OMMS criterion may restrict a count to the declared vocabulary with `arguments.in`, as it already does for dimensions.

### `numbers`

| Value | Decimal separator | Example | Default |
| --- | --- | --- | --- |
| `dot` | period, no grouping | `1234.56` | **yes** |
| `comma` | comma, no grouping | `1234,56` | no |

`dot` is the default. ODCS v3.2.0, ODPS v1.1.0 and OORS v0.8.1 do not state a decimal separator, but every example in them uses a period. The parameter governs numbers written as text. Digit grouping and other numeric conventions are future parameters, not properties of this one.

### Example 1: minimal

```yaml
apiVersion: v3.3.0
kind: DataContract
id: sales-turnover
version: 1.0.0
status: active
conformance:
  temporal: rfc3339
contractCreatedTs: 2026-12-10T14:00:00Z
```

### Example 2: structured

```yaml
apiVersion: v3.3.0
kind: DataContract
id: sales-turnover
version: 1.0.0
status: active
conformance:
  temporal: rfc9557
  qualityDimensions: dama
  numbers: comma
contractCreatedTs: 2026-12-10T14:00:00Z
schema:
  - name: turnover
    properties:
      - name: turnover_ts
        logicalType: timestamp
        logicalTypeOptions:
          timezone: true
          defaultTimezone: America/New_York
        examples:
          - 2026-12-10T09:00:00-05:00[America/New_York]
      - name: net_amount
        logicalType: number
        examples:
          - "1234,56"
quality:
  - name: Duplicate rows
    metric: duplicateValues
    mustBe: 0
    dimension: uniqueness
```

The property's `logicalTypeOptions.format`, when present, still describes how the underlying data is written. It is a different statement from the document's convention and is not affected by the block.

## Validation

Two layers:

1. **The declaration.** The JSON schema validates `conformance` itself: an object with `additionalProperties: false`, `minProperties: 1`, and a closed `enum` per parameter. Arrays are rejected by the type; a per-object override is rejected wherever the enclosing object is closed.
2. **The governed literals.** JSON Schema cannot validate one part of a document against a grammar selected by another part, so the standard publishes a profile-aware check and a fixture per parameter value. Implementations SHOULD run it; the fixtures are the shared definition of "validates under this grammar".

Each registered parameter value ships at least one positive and one negative fixture. Two negative examples, which is how the no-mixing rule is enforced mechanically:

```yaml
# Rejected: basic-format ISO 8601, declared RFC 3339
conformance:
  temporal: rfc3339
contractCreatedTs: 20261210T090000Z
```

```yaml
# Rejected: freshness is not a DAMA-DMBOK dimension
conformance:
  qualityDimensions: dama
quality:
  - metric: freshness
    mustBeLessThan: 3600
    dimension: freshness
```

In JSON Schema 2020-12, `format` is an annotation by default. The block formalizes what tools already do in practice and gives them something determinate to assert.

## Open question: name of the block

**Context.** The object needs a name that reads as a claim about the document, not a setting passed to a tool. `conformance` is the working name in this RFC; if the TSC picks another, only the property name changes, not the design.

**Question.** Which name should the block use?

- `conformance` — states what the document conforms to.
- `parameters` — what the working draft calls it; reads as parser configuration.
- `profile` — common in standards bodies for a named set of choices; also used by FHIR.
- `dialect` — common in JSON Schema and HTML for the grammar used to read a document.

## Alternatives

### Per-property declarations only

Rejected. It puts the same field on every temporal property and every quality rule, invites mixing within one document, and leaves no place to state the document-wide convention.

### Open string values for the parameters

Rejected. It moves the choice from a closed list to free text, which is the problem this RFC exists to solve. New conventions are added by an RFC, not by a producer's spelling.

### A single URI pointing to a dialect document

Rejected. It adds a network dependency and a trust question to reading a contract, and the common cases are few enough to name in the standard.

### Extend the `context` block

Rejected. `context` ([RFC-0038](0038-context.md)) is AI guidance, may be a plain string, and applies at several levels in the document. A declaration that must be global and single does not fit there.

### Parser configuration or environment variables

Rejected. The contract must be self-describing. [RFC-0036](archive/0036-environment-variables.md) was archived for the same reason: a document whose meaning depends on the reader's environment is not portable.

### Rely on `apiVersion` alone

Rejected. A version pins the whole standard, not one convention, and cannot express a deliberate choice that differs from the version's default.

## Decision

> The decision made by the TSC.

## Consequences

- Every existing document remains valid: the block is optional, and the defaults reproduce the documented behaviour of ODCS v3.2.0, ODPS v1.1.0 and OORS v0.8.1. The exception is the OORS v0.8.1 examples that use `volume` or `validity` ([OORS#23](https://github.com/bitol-io/open-observability-results-standard/issues/23)), which already contradict the OORS documentation.
- A new parameter or value is a reader-breaking change, even though the schema stays additive: readers that do not understand it must report the document as unsupported. Parameter and value lists are append-only within a major version; values are deprecated, never removed.
- The block makes a document interpretable, not the data correct. It constrains the literals in the contract; it says nothing about whether the values in the source system are right.
- Validators gain a profile-aware check. Editors offer the values as autocomplete, one choice per parameter.
- [RFC-0060](0060-dq-dimensions.md) gains the closure it lacks: declared when a producer wants it, open only by explicit `undefined`.
- [RFC-0017](approved/odcs-v3.1.0/0017-new-date-types.md) is unchanged. Logical types, `timezone` and `defaultTimezone` still describe the property; the block sets the document's default grammar for temporal literals.
- OMMS may reference `conformance.qualityDimensions` instead of repeating a dimension list in its criteria. The block does not go against OMMS: it constrains which values a document may use, while OMMS scores what a document contains. No OMMS criterion changes meaning, and no maturity score changes.
- OORS v0.9.0 carries the same block. `results[].dimension` follows the declared vocabulary, so a results document can state the vocabulary of the contract it reports on.

## References

- [RFC 3339: Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339)
- [RFC 9557: Date and Time on the Internet: Timestamps with Additional Information](https://www.rfc-editor.org/rfc/rfc9557)
- [ISO 8601-1:2019: Date and time — Representations for information interchange — Basic rules](https://www.iso.org/standard/70907.html)
- [ISO 8601-2:2019: Date and time — Representations for information interchange — Extensions](https://www.iso.org/standard/70908.html)
- [JSON Schema 2020-12: Defined Formats](https://json-schema.org/draft/2020-12/json-schema-validation#name-defined-formats)
- [RFC-0060: Open Data Quality Dimensions](0060-dq-dimensions.md)
- [RFC-0017: New Date Types](approved/odcs-v3.1.0/0017-new-date-types.md)
- [RFC-0038: Context Block for AI and Semantic Interoperability](approved/odcs-v3.2.0/0038-context.md)
- [Open Maturity Model Standard](https://github.com/bitol-io/open-maturity-model-standard)
- [DAMA-DMBOK: Data Management Body of Knowledge](https://www.dama.org/content/body-knowledge)

## Appendix A: Temporal grammars and relations

The three values are not peers. RFC 3339 is the internet profile of ISO 8601, and RFC 9557 extends RFC 3339.

| Value | Accepts | Does not accept | Relation |
| --- | --- | --- | --- |
| `iso8601` | `2026-12-10`, `2026-12-10T10:00:00`, `2026-12-10T10:00:00Z`, `20261210T100000Z`, `2026-W50-4`, `2026-344`, `10:00:00`, `P1D`, `2026-12-10/2026-12-12` | `[America/New_York]` suffixes (ISO 8601-2 territory) | Widest core grammar; accepts every RFC 3339 date and date-time |
| `rfc3339` | `2026-12-10`, `10:00:00Z`, `2026-12-10T10:00:00Z`, `2026-12-10T10:00:00-05:00` | week and ordinal dates, durations, intervals, a `date-time` without an offset | Subset of the ISO 8601 core representations |
| `rfc9557` | everything RFC 3339 accepts, plus `2026-12-10T10:00:00-05:00[America/New_York]` and `2026-12-10T10:00:00Z;key=value` | week and ordinal dates, durations, intervals | Superset of RFC 3339; not plain ISO 8601 |

Notes:

- "ISO 8601" is not a single grammar. ISO 8601-1:2019 defines the basic and extended representations; ISO 8601-2:2019 adds extensions. The documentation's `'YYYY-MM-DDTHH:mm:ss.SSSZ'` is the default of `logicalTypeOptions.format`, written as a JDK `DateTimeFormatter` pattern. It describes the underlying data, which this RFC does not govern, so it is unchanged.
- `iso8601` is defined as ISO 8601-1:2019. ISO 8601-2 extensions, which overlap with RFC 9557's brackets, are not part of it. A document that needs them declares `rfc9557`.
- The declared value is a floor. A reader validates each governed literal against that grammar; it does not compute a lattice across values.

## Appendix B: Adding a parameter

1. A new parameter, or a new value for an existing parameter, requires an RFC.
2. Lists are append-only within a major version of the standard. Values are deprecated, never removed, so an old contract keeps its meaning.
3. Each value ships positive and negative fixtures, and the fixtures are the definition of conformance.
4. The parameter name describes the concern (`temporal`, `qualityDimensions`, `numbers`), not a vendor or a document.

Candidate parameters for later RFCs, deliberately out of scope here: identifier and naming convention, representation of null or absent values, numeric digit grouping, and Unicode normalization for identifiers.
