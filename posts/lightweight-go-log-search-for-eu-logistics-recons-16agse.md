# Lightweight Go Log Search for EU Logistics (Reconstructing the Missed Alert)

Reconstruct the customer's shipment history with a small structured log ingestion and search contract, keeping the evidence needed to connect an accepted update to its eventual outcome. Start with the page: in the hypothetical exercise below, the responder sees a shipment update that has exceeded its completion deadline, a shipment reference, and the last recorded transition. A green dashboard does not answer the customer's question.

TL;DR: For a lightweight API to store and search application logs in the EU, choose by whether it can recover a shipment's complete incident timeline within an explicit retention window. Require structured correlation fields, bounded searches, visible ingestion failures, and documented EU processing boundaries. Then test the page against delayed, duplicated, and missing updates. A successful log write alone proves very little.

## What page fired, and which shipment can it explain?

Use a hypothetical logistics service written in Go: it accepts carrier updates and processes them asynchronously before making a delivery status visible to a customer. The exercise is to reconstruct one disputed update. Its example events are `update_accepted`, `update_started`, and `update_completed`, all connected by an opaque shipment reference and a distinct update reference. These are proposed event names, not a claim about a deployed service.

The proposed page says that an accepted update has no recorded terminal outcome after a configured deadline. Its payload carries the update reference, elapsed time, deployment identifier, and a bounded search window. That is enough to begin an investigation without putting a customer address into an alert. It is not enough to pronounce the worker dead: a missing completion record can also mean that the evidence pipeline is late.

Find the gap.

A postmortem should ask what page fired before asking which dashboard someone opened. If the page cannot identify a specific update, or its query returns only an aggregate count, the responder has to rebuild context while the customer waits; if it identifies an update but omits the evidence freshness boundary, the responder may mistake delayed logs for an unfinished shipment transition. A useful alert makes both uncertainties visible.

Treat the deadline as a business decision in this exercise. No supplied measurement establishes a safe production threshold, so the article's example must not quietly turn into one.

## Work backward from the complaint to the missing signal

The earlier signal to design is aging accepted work with no terminal outcome. An error counter alone cannot establish that condition: the proposed worker might never start the update, leaving no processing exception to count. Keep the accepted timestamp and expected deadline in durable application state, and have a reconciliation check look for overdue work. Send its result into the alerting path; use logs to explain the result.

Do not make a sampled log stream the sole ledger of pending work.

For the reconstruction exercise, require a search for one update to return acceptance, each processing attempt, and the terminal outcome, including the deployment associated with each attempt. A retry needs an attempt identifier because two starts attached to the same update could otherwise look like two separate customer operations. Preserve an event's occurrence timestamp separately from the time the collector observed it; the OpenTelemetry Logs Data Model defines Timestamp and ObservedTimestamp for that distinction. Those fields help describe delayed evidence, but they do not establish a total ordering across clocks.

This is where distrust of dashboards earns its keep. A chart can make a useful starting point, but the acceptance criterion here is whether the responder can retrieve the underlying transitions and explain which evidence is absent. In a postmortem, record the gap as precisely as the failure: missing application transition, missing instrumentation, rejected ingestion, or evidence expired before the complaint arrived. Each calls for a different correction.

## Change the evidence before changing the chart

Start with a versioned event shape. The following Go code defines the application fields for the exercise and constructs a synthetic record; it is not a collector implementation or an implementation of a telemetry standard. The opaque references are illustrative and should not encode names, addresses, or carrier credentials.

```go
package evidence

import "time"

type Event struct {
    SchemaVersion int       `json:"schema_version"`
    OccurredAt    time.Time `json:"occurred_at"`
    EventID       string    `json:"event_id"`
    ShipmentRef   string    `json:"shipment_ref"`
    UpdateRef     string    `json:"update_ref"`
    AttemptRef    string    `json:"attempt_ref"`
    Name          string    `json:"name"`
    Deployment    string    `json:"deployment"`
}

func Acceptance(now time.Time) Event {
    return Event{
        SchemaVersion: 1,
        OccurredAt:    now.UTC(),
        EventID:       "evt-example-17",
        ShipmentRef:   "shipment-example-42",
        UpdateRef:     "update-example-9",
        Name:          "update_accepted",
        Deployment:    "dispatch-example-b",
    }
}
```

Generate unique event identifiers in the actual emitter; these fixed strings belong only to the synthetic example. Set an attempt reference when processing begins, and carry the update reference across retries. Add trace correlation where available, following the W3C Trace Context specification for propagation, while keeping the business reference available for incidents that outlast a single trace.

The instrumentation change has a harder boundary than adding fields. Specify what happens if acceptance commits but writing its log fails. One possible design is a transactional outbox in the application database, with delivery retried outside the request; another is bounded buffering with explicit loss accounting when the business transaction does not require durable telemetry. The outbox adds operational work and storage. Buffering makes a weaker reconstruction promise. Choose that trade-off explicitly, and keep alert reconciliation tied to durable business state.

Protect the request path.

An ingestion outage should have a defined buffer limit, retry budget, and observable rejection path. Require an acknowledgment contract that says whether data has merely been accepted for processing or has reached the durability boundary the application needs. If retries are possible, specify how duplicate event identifiers are handled. Otherwise a retry can inflate the apparent number of shipment attempts, which is exactly the kind of ambiguity a postmortem does not need.

## How should a lightweight API store and search application logs in the EU?

For this job, lightweight means that the team can understand and operate the ingestion and retrieval contract. A search API should support exact filtering by update or shipment reference, a bounded time window, stable pagination, and an export of matching records. Require deterministic ordering with a documented tie-breaker, and document how late arrivals affect pagination. A response limit without a way to retrieve the remainder is an evidence boundary.

An API's region selector is only one question. Ask where ingestion, retained data, backups, recovery copies, and administrative access are processed, and what contractual and technical controls apply. GDPR Article 5 addresses data minimisation and storage limitation, while Chapter V addresses transfers to third countries; those provisions do not turn an EU endpoint into a complete assessment of the processing arrangement. Opaque identifiers also need review if the organization can link them back to a person.

Set retention from the customer investigation window, then check its interaction with deletion requirements and backup handling. Longer retention provides a wider reconstruction window but also retains more data to govern and search. Keep the necessary transition fields; avoid logging whole carrier payloads merely because they are available. Pricing should not decide which evidence the incident requires.

Before selecting a service or an internal implementation, run a synthetic replay with explicit acceptance criteria:

- Ingest one accepted update, two processing attempts, and one terminal outcome. Search by update reference and verify that all four records are retrievable.
- Deliver the completion record late. Verify that the documented occurrence and observation times explain its position and that pagination can recover it.
- Retry an identical event identifier. Verify the stated duplicate handling without confusing an ingestion retry with another processing attempt.
- Interrupt ingestion, then exhaust the configured buffer. Verify that the responder can identify the resulting evidence gap.
- Exercise retention and access restrictions using synthetic records, including whether another tenant's shipment reference can retrieve anything.

These are proposed tests, not benchmark results. Run them through the application emitter as well as directly against ingestion, because an API can pass a contract test while a deployment emits the wrong update reference. Keep a representative replay in release validation, and treat schema changes as changes to the investigation workflow: the on-call must still be able to follow evidence written before the deployment.

## Close the postmortem with the cost of the threshold

The alert-to-action chain is now concrete: durable accepted work produces an overdue signal; the page names the affected update and evidence freshness; a bounded search reconstructs attempts and outcomes; missing evidence has an identifiable boundary. A candidate passes this selection exercise when the team can perform that reconstruction and explain the EU processing arrangement. A polished dashboard does not establish either result.

The last test is the false-positive cost. With a deadline that is shorter than the delays the operation is willing to tolerate, an otherwise expected late completion can generate an interruption; with a longer deadline, the customer may encounter the stale status before the page fires. Replay representative operational delays and compare the proposed page with the agreed customer deadline before routing it to a pager. No universal number resolves that trade-off.

Count actionable updates and repeated notifications separately. Define recovery and deduplication behavior, and distinguish evidence-pipeline health from shipment-processing health so that a log delay does not silently become a claim about the shipment. The closing postmortem question is blunt: did this threshold buy the responder enough time to act, and what did the unnecessary pages cost the people carrying the pager?

## References

The OpenTelemetry Logs Data Model supports the distinction between event time and observation time. W3C Trace Context specifies trace-context propagation. The GDPR text supplies the data minimisation, storage limitation, and international-transfer provisions discussed above. The event contract, replay dataset, and alert policy are proposed engineering choices, not reported production results.

## Further reading

- https://opentelemetry.io/docs/specs/otel/logs/data-model/
- https://www.w3.org/TR/trace-context/
- https://eur-lex.europa.eu/eli/reg/2016/679/oj
