# RFC-0071: Latency and freshness in SLA properties

Champion: Jean-Georges Perrin.

Authors: Varun Bhandary.

Slack: *to be created*.

GitHub issue: https://github.com/bitol-io/tsc/issues/154.

Applies to:
* [x] ODCS - Open Data Contract Standard
* [ ] ODPS - Open Data Product Standard
* [ ] OORS - Open Observability Results Standard
* [ ] OOCS - Open Orchestration and Control Standard
* [ ] OMMS - Open Maturity Model Standard
* [ ] OMDS - Open Metadata Difference Standard
* [ ] OSDS - Open Semantic Definition Standard

## Summary

Add `freshness` (synonym `fr`) to the recommended SLA properties for how old the newest data may be. Also say how `freshness` and `latency` are measured, so tools turn a contract into the same checks. `latency` keeps the meaning [RFC 0025](approved/odcs-v3.1.0/0025-scheduling-sla-checks.md) gave it: the time each record takes to become available. The change is non-breaking and needs no JSON schema change.

## Motivation

ODCS uses `latency` for two different promises:

- RFC 0025 defines latency per data element: "the elapsed time between the generation of a data element and the point at which it becomes available for consumption by downstream systems or users". [RFC 0022](approved/odcs-v3.1.0/0022-add-description-to-sla.md) describes the docs' example, `latency` of 4 days on `tab1.txn_ref_dt`, the same way: "Data must be available for analytics within 4 business days after transaction date."
- The docs list `latency` as "preferred to freshness", following the [Data QoS article](https://medium.com/data-mesh-learning/what-is-data-qos-and-why-is-it-critical-c524b81e3cc1) ("latency and freshness are often interchanged; let's go for latency"). So contracts also use `latency` for freshness: how old the newest data is.

That worked while SLAs were documentation. Now tools turn them into checks, and the two need different checks. A tool checking a table at rest can't see when each row became available. It either checks each row's age, and every historical row fails, or the newest row's age, which is freshness. Tools differ, so the same contract passes in one and fails in another. [ODCS #248](https://github.com/bitol-io/open-data-contract-standard/issues/248) raised this and was closed without a change.

Three more gaps:
- The standard doesn't say which time `element` holds, when the age is measured, or what happens when there's no data.
- `latency` is also used for a response time: the v3.2.0 SLA extensions example has `latency` of `100 ms` with no `element`.
- Bitol's own drafts use both: RFC 0044 names a "Gold Layer Freshness" SLA `property: latency`, while RFC 0040 lists freshness and latency as separate SLA measures.

## Design and examples

The TSC is asked to choose Option A or B, and whether to take Option C now or later. Option A is the authors' preference.

### Option A: add `freshness`, scope `latency` (preferred)

Add `freshness` to the recommended SLA properties, and give both properties a definition:

- **`freshness`** (synonym `fr`): the age of the newest value of `element` is at most `value` `unit`.
  - Age is the reference time minus the latest non-null value of `element`. The reference time is when the SLA is evaluated, or the scheduled time when the entry has a `schedule`.
  - `element` is required and is a `date` or `timestamp` property. A `date` is aged in whole days. A timestamp without a time zone is read in its `defaultTimezone` (UTC by default).
  - If `element` has no non-null value, the SLA isn't met.
- **`latency`** (synonym `ly`), with an `element`: for every record, the time from the value of `element` to when the record becomes available to consumers is at most `value` `unit`.
  - The availability time isn't in the data, so latency is checked as records arrive: their age at the time of the check is an upper bound. On a dataset at rest it can't be checked from the data, and tools shouldn't check it as the age of every row.
  - Without an `element`, `latency` keeps its current meaning, such as the response time of an access point in the v3.2.0 example. This RFC doesn't define how that's measured.

Changes to `docs/service-level-agreement.md`:

- Replace "`latency` (synonym `ly`) - preferred to freshness." with "`latency` (synonym `ly`) - time for each record to become available." Add "`freshness` (synonym `fr`) - age of the newest data."
- Change "Recommend SLA properties follow the Data QoS periodic table" to "Recommended SLA properties are based on the Data QoS periodic table".
- Add the two definitions above.
- Add a `freshness` entry to the example, and keep the `latency` entry with RFC 0022's description. Fix the example's cron, `0 30 * * *`, which has no hour 30. Apply the same changes in `docs/examples/all/full-example.odcs.yaml` and `docs/examples/sla/database-table-sla.odcs.yaml`.

Units follow [RFC-0070](0070-sla-units.md).

Minimal example. It passes when the newest `order_date` is today or yesterday:

```yaml
slaProperties:
  - property: freshness
    value: 1
    unit: d
    element: orders.order_date
```

Structured example, an order feed. `freshness` catches a feed that has stopped. `latency` catches slow orders while the feed still flows.

```yaml
slaProperties:
  - id: orders_latency
    property: latency
    value: 30
    unit: min
    element: orders.order_ts
    driver: operational
    description: Each order is available within 30 minutes of being placed.
  - id: orders_freshness
    property: freshness
    value: 2
    unit: h
    element: orders.order_ts
    driver: analytics
    description: The newest order is at most 2 hours old, checked hourly.
    scheduler: cron
    schedule: 0 * * * *
```

### Option B: one property

Keep only `latency`, and measure it on the newest value of `element` (that is, freshness). It's the smallest change, but it replaces RFC 0025's definition, contradicts RFC 0022's description of the docs' example, and leaves no way to state a per-record SLA.

### Option C: name the availability time (an add-on to Option A)

Let a `latency` entry name the element that records when each record became available. Latency is then the difference of two elements per record, and it can be checked on a dataset at rest. There are two forms:

- A second element, using the comma list `element` already allows: `element: orders.order_ts, orders.loaded_at`. No schema change, but it gives the list a positional meaning.
- A new field, such as `availabilityElement`. It's clearer, but it changes the JSON schema.

The Data Contract Specification has the same split (`sourceTimestampField` and `processedTimestampField`). The authors suggest a follow-up RFC for Option C, to keep this one small.

## Alternatives

- **Leave it to tools**: contracts stay ambiguous, and the same contract passes in one tool and fails in another.
- **Make `freshness` a synonym of `latency`**: this is Option B under another name.
- **Use `frequency` or `timeOfAvailability`**: `frequency` is "the regular interval at which the dataset is refreshed or updated ..., including the scheduled time of availability where applicable", and `timeOfAvailability` is a deadline. Both are about the pipeline running on time. A pipeline can run on time and load stale data. Freshness is the only one of the three that can be checked from the data alone.
- **A quality `library` metric** (dimension `timeliness`), as RFC 0060's example uses: possible, but freshness is a provider promise like `latency` and `frequency`, and contracts already state it in `slaProperties`. If a `freshness` metric is added later, it should use this definition.
- **Freshness from the dataset's last update time** when there's no `element`: many platforms offer this, but it depends on platform metadata, and a job that rewrites old data passes it. It's left out, and could be added later as `freshness` without an `element`.

## Decision

> The decision made by the TSC.

## Consequences

- Non-breaking. It adds one recommended value, `property` stays a free string, and the JSON schema doesn't change. Target: the next ODCS minor version.
- `latency` with an `element` keeps RFC 0025's meaning. Contracts that use `latency` to mean freshness should switch to `freshness`. Tools that check `latency` as the newest row's age should move that check to `freshness`.
- OORS needs no change. Results can use the dimension `timeliness`, as RFC 0018's freshness example does.

## References

- [RFC 0025: Scheduling SLA checks](approved/odcs-v3.1.0/0025-scheduling-sla-checks.md)
- [RFC 0022: Add description to SLA](approved/odcs-v3.1.0/0022-add-description-to-sla.md)
- [RFC 0046: SLA custom properties and authoritative definitions](approved/odcs-v3.2.0/0046-sla-custom-properties-and-authoritative-definitions.md)
- [RFC-0060: Open data quality dimensions](0060-dq-dimensions.md), [RFC 0018: OORS](approved/oors-v0.8.0/0018-oors.md)
- [RFC-0070: Units for SLA properties](0070-sla-units.md)
- [ODCS #248: SLO related inconsistencies](https://github.com/bitol-io/open-data-contract-standard/issues/248)
- [What is Data QoS, and why is it critical?](https://medium.com/data-mesh-learning/what-is-data-qos-and-why-is-it-critical-c524b81e3cc1)
- ISO/IEC 25012:2008, Data quality model (currentness)
- [DAMA NL, Dictionary of Dimensions of Data Quality v1.2](https://www.dama-nl.org/wp-content/uploads/2020/11/3DQ-Dictionary-of-Dimensions-of-Data-Quality-version-1.2-d.d.-14-Nov-2020.pdf)
- [SDMX Glossary v2.1](https://sdmx.org/wp-content/uploads/SDMX_Glossary_Version_2_1_December_2020.htm) (timeliness, punctuality)
- [Google SRE Workbook, Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Data Contract Specification](https://github.com/datacontract/datacontract-specification) (latency and freshness objects)
- [DQX #1770](https://github.com/databrickslabs/dqx/issues/1770), which maps ODCS SLAs to checks

## Appendix A: how other standards use the terms

| Source | Latency | Freshness / currency |
|---|---|---|
| ISO/IEC 25012 | none | Currentness: "the degree to which data has attributes that are of the right age in a specific context of use" |
| DAMA-DMBOK2 | "the time between when the data was created and when it was made available for use" | Currency: "whether data values are the most up-to-date version of the information" |
| SDMX / Eurostat | Timeliness: "length of time between data availability and the event or phenomenon they describe" | none. Punctuality, "time lag between the actual delivery of the data and the target date", matches `timeOfAvailability` |
| Google SRE | Request latency: "how long it takes to return a response to a request" | Pipeline freshness: "the proportion of the data that was updated more recently than some time threshold" |
| Data Contract Specification | "the maximum amount of time from the source to its destination", between a source and a processed timestamp | "the maximum age of the youngest entry" |
| Data platforms and observability tools | rarely checked. When it is, it uses an event and a load timestamp | the age of the newest value of a timestamp column. Without a column, the time since the table was last written |

Every source that defines both terms keeps them apart. The second meaning of freshness, the time since the last write, is why Option A requires `element`.

## Appendix B: measurement notes

- **How the two relate.** If every record meets a latency of L and records are generated continuously, freshness stays at about L. Freshness can't see a late record behind a newer one, and latency can't see a feed that has stopped. For a batch loaded every interval I, freshness just before the next load is about I + L. So a freshness threshold below that fails on schedule.
- **Reference time.** Using the scheduled time when there's a `schedule` means a delayed run gives the same result as an on-time one. At least one data platform already does this.
- **Dates.** Aging a `date` in hours fails daily data every morning: yesterday's date is 34 hours old at 10:00. Whole days avoid that.
- **No data.** An empty or all-NULL `element` gives no newest value, so freshness can't be shown and the SLA isn't met. A dataset that is legitimately empty for a while needs a threshold that covers that period.
- **Backfills and future dates.** Loading old records doesn't improve freshness. A value later than the reference time gives an age of zero or less and can hide stale data. Catching that is a quality rule, not part of this SLA.
