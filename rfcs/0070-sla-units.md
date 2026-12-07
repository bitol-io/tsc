# RFC-0070: Units for SLA properties

Champion: Jean-Georges Perrin.

Authors: Varun Bhandary.

Slack: *to be created*.

GitHub issue: https://github.com/bitol-io/tsc/issues/153.

Applies to:
* [x] ODCS - Open Data Contract Standard
* [ ] ODPS - Open Data Product Standard
* [ ] OORS - Open Observability Results Standard
* [ ] OOCS - Open Orchestration and Control Standard
* [ ] OMMS - Open Maturity Model Standard
* [ ] OMDS - Open Metadata Difference Standard
* [ ] OSDS - Open Semantic Definition Standard

## Summary

`slaProperties[].unit` uses the same default unit list as schema properties ([RFC-0069](https://github.com/bitol-io/tsc/pull/151)): SI and ISO 80000-3 units written as UCUM codes. For time that's `s`, `min`, `h`, `d`, `wk`, `mo` and `a`. The current spellings `day`, `days`, `y`, `yr` and `years` are deprecated in favour of `d` and `a`, and removed in ODCS v4.0.0.

## Motivation

The SLA docs say the unit is "**d**, day, days for days; **y**, yr, years for years, etc. Units use the ISO standard", but don't say which ISO standard or list the units. Tools that turn SLAs into checks have to guess:

- `m` could be minutes or months.
- Hours, minutes and weeks aren't listed, so each tool accepts its own spellings, and a contract checked by one tool may be skipped by another.
- The v3.2.0 SLA extensions example (`docs/examples/sla/sla-extensions.odcs.yaml`, from RFC 0046) uses `ms`, a unit the list doesn't mention.

RFC-0069 already proposes a default unit list for schema properties, based on SI and UCUM. Using the same list for SLA units gives ODCS one unit vocabulary.

## Design and examples

`slaProperties[].unit` keeps its shape: a string, required when the property needs a unit. Its recommended values are the codes of the ODCS default unit list (RFC-0069). For the time units SLAs use:

| Unit | Code | Length |
|---|---|---|
| millisecond | `ms` | 0.001 s |
| second | `s` | 1 s |
| minute | `min` | 60 s |
| hour | `h` | 3,600 s |
| day | `d` | 86,400 s |
| week | `wk` | 7 d |
| month | `mo` | 30.4375 d (UCUM's mean Julian month) |
| year | `a` | 365.25 d (UCUM's mean Julian year) |

- Codes are case-sensitive, as in UCUM. In UCUM, `m` is the metre, so it isn't a time unit.
- `mo` and `a` are fixed lengths, not calendar months or years. A calendar commitment ("this month's data by the 5th") isn't a duration and is out of scope here.
- `day`, `days`, `y`, `yr` and `years` stay valid in v3.x and are deprecated; tools should read them as `d` and `a`. They're removed in v4.0.0.
- No JSON schema change: `unit` stays a free string, as other units may apply to other properties (`%` for `availability`, for example).

Minimal example:

```yaml
slaProperties:
  - property: latency
    value: 4
    unit: d
    element: tab1.txn_ref_dt
```

Structured example:

```yaml
slaProperties:
  - id: latency_4_hours
    property: latency
    value: 4
    unit: h
    element: tab1.txn_ref_dt
    driver: operational
  - id: retention_7_years
    property: retention
    value: 7
    unit: a
    element: tab1.txn_ref_dt
    driver: regulatory
  - id: api_latency
    property: latency
    value: 100
    unit: ms
```

## Alternatives

- **ISO 8601 durations in `value`** (`P4D`, `PT4H`): unambiguous and calendar-aware, but they change the shape of `value`, need a second form during migration, and would differ from RFC-0069's unit list.
- **A separate SLA unit list**: two unit vocabularies in one standard, which is what this RFC avoids.
- **Keep the current text**: tools keep guessing.

## Decision

> The decision made by the TSC.

## Consequences

- Non-breaking in v3.x: the deprecated spellings stay valid.
- Depends on RFC-0069's default unit list. If that RFC changes the time rows, this RFC follows them.

## References

- [RFC-0069: `unit` field for schema properties](https://github.com/bitol-io/tsc/pull/151)
- [RFC 0025: Scheduling SLA checks](approved/odcs-v3.1.0/0025-scheduling-sla-checks.md)
- [UCUM: The Unified Code for Units of Measure](https://ucum.org/ucum)
- ISO 80000-3: Quantities and units, space and time
