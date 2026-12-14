# RFC-0073: One Reference Notation for All Bitol Standards

> **Status: early draft.** Open for discussion; not ready for a TSC vote.

Champion: Jean-Georges Perrin.

Authors: Jean-Georges Perrin.

Slack: *to be created*.

GitHub issue: *to be created*.

Applies to:
* [x] ODCS - Open Data Contract Standard
* [x] ODPS - Open Data Product Standard
* [x] OORS - Open Observability Results Standard
* [x] OOCS - Open Orchestration and Control Standard
* [x] OMMS - Open Maturity Model Standard
* [x] OMDS - Open Metadata Difference Standard
* [x] OSDS - Open Semantic Definition Standard

## Summary

Define one notation, `locator@version#fragment`, for every reference from one Bitol document to another or to an element inside one. The `locator` says where the document is, the optional `@version` pins which version it must be, and the optional `#fragment` names an element in it. All Bitol standards, current and proposed, use it instead of defining their own.

## Motivation

Each standard, and each open RFC, references other documents its own way:

| Where | Today |
| --- | --- |
| ODCS ([References](https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/references.md)) | `file#/path`; no version. |
| ODPS ports | `contractId` plus a separate `version` field. |
| [RFC-0044](0044-osds.md) OSDS, [RFC-0032](0032-imports.md) Option C | `locator@version#fragment`; floating allowed with a warning. |
| [RFC-0054](0054-odts.md) ODTS | `authoritativeDefinitions` entry with a version-specific URL; no fragment. |
| [RFC-0068](0068-odms.md) ODMS | `url` per policy. |

The same reference, written for different standards, therefore parses, pins and fails differently. As more of the family moves into shared documents (taxonomies, semantic definitions, use cases, access agreements), a chain such as contract → concept → taxonomy term must resolve under one set of rules.

## Design and examples

### Grammar

```text
reference ::= locator [ "@" version ] [ "#" fragment ]
locator   ::= url          ; contains "://", e.g. https://, file://
            | path         ; ends in .yaml, .yml or .json; relative to the referencing document
            | identifier   ; a document id, resolved by the consumer's resolver
version   ::= [ "v" ] semver
fragment  ::= "/" segment *( "/" segment )
```

### Rules

1. **Locator.** The three forms are those of RFC-0044. How an identifier becomes bytes (catalog, registry, index) is out of scope.
2. **Version.** `@version` matches the target document's `version` field. `@1.2.0` and `@v1.2.0` are equal. It is an assertion, not a lookup: the resolver removes `@version` before fetching, then checks the fetched document's `version`. A mismatch is an error.
3. **Parsing `@`.** Only an `@` in the last path segment of the locator, before `#`, starts a version. An `@` before the host is URL user information (RFC 3986) and is not a version.
4. **No version.** A reference without `@version` is floating. A resolver SHOULD warn.
5. **Fragment.** The fragment is the Bitol id path already defined by ODCS: segments are section names and element `id`s, not array positions. It is not a JSON Pointer. A reference without a fragment names the whole document.
6. **Same document.** Within one document, the locator and `@version` may be omitted, as ODCS allows today.
7. **Ids.** `id` values already exclude `.`, `#`, `/`, `\`, `@`, `!`, `%`, `&`, `^` (ODCS, RFC-0047), so an id can never be mistaken for a delimiter. This RFC extends that rule to every Bitol standard.

### Example 1: minimal

```yaml
authoritativeDefinitions:
  - type: semanticDefinition
    url: acme.crm.semantics@1.3.0#/definitions/customer-email
```

### Example 2: structured

```yaml
# Same document, by id
- schema/customers_tbl/properties/email_field

# File, pinned, element
- ../contracts/customers.odcs.yaml@2.1.0#/schema/customers_tbl/properties/email_field

# URL, pinned, whole document
- https://gov.acme.com/taxonomies/sensitivity.yaml@1.0.0

# URL with user information: the first @ is not a version
- https://reader@gov.acme.com/taxonomies/sensitivity.yaml@1.0.0

# Identifier, floating: resolver warns
- acme.crm.semantics#/definitions/customer-email
```

### Open questions

1. **`latest`.** RFC-0044 accepts `@latest`. Keep it, or let "no version" be the only floating form?
2. **Floating references.** Allowed with a warning (RFC-0044), or invalid (RFC-0054)?
3. **Unresolved references.** Does the document become invalid (RFC-0054), or does it only lose what it would have inherited (RFC-0032 Option C)? Possibly a per-use decision.
4. **Structured fields.** ODPS `contractId` + `version`: keep as an equivalent form, or deprecate in favour of one string?
5. **Integrity.** Allow a content digest (`@sha256:…`) next to a version, for [RFC-0062](0062-signatures.md) signatures and [RFC-0063](0063-single-artifact.md) bundles?
6. **Version ranges.** Out of scope, or `@^1.2`?

## Alternatives

### Version in the file name only

Rejected as the only mechanism. `sensitivity_v1_0_0.yaml` works (it is a locator without `@version`), but nothing checks it against the document.

### A separate `version` field next to each reference

Rejected. It doubles every reference field and cannot be used where a reference is a single string, such as `authoritativeDefinitions[].url`.

### JSON Pointer fragments

Rejected. Array positions break when entries are reordered; ODCS chose ids for that reason.

### Package URL (purl) or URNs

Rejected for now. Either adds a scheme and a registry model that Bitol does not need. See [Appendix A](#appendix-a-prior-art).

## Decision

> The decision made by the TSC.

## Consequences

- Existing ODCS references stay valid: `file#/path` is this notation without `@version`.
- Version-specific URLs (RFC-0054) stay valid; they become checkable by adding `@version`.
- RFC-0044, RFC-0032, RFC-0054 and RFC-0068 cite this RFC instead of defining a grammar.
- Resolvers gain one parser and one version check for the whole family.

## References

- [RFC 3986: URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 6901: JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901)
- [Package URL specification](https://github.com/package-url/purl-spec)
- [ODCS References](https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/references.md)
- [RFC-0032: Imports](0032-imports.md), [RFC-0044: OSDS](0044-osds.md), [RFC-0047: Relationship id](approved/odcs-v3.2.0/0047-relationship-id.md), [RFC-0054: ODTS](0054-odts.md), [RFC-0062: Signatures](0062-signatures.md), [RFC-0063: Single artifact](0063-single-artifact.md), [RFC-0068: ODMS](0068-odms.md)

## Appendix A: Prior art

`#fragment` is URI syntax (RFC 3986). `@version` is not: no URI standard gives `@` a version meaning, which is why rules 2 and 3 define it. It is a common convention in package tools:

| Tool | Form |
| --- | --- |
| npm | `lodash@4.17.21` |
| Go modules | `golang.org/x/text@v0.14.0` |
| Package URL | `pkg:npm/lodash@4.17.21` |
| Docker | `image@sha256:…` (digest, not version) |
