# History, Baselines, and Monitoring

## Scan history

Completed reports are persisted to SQLite with normalized assets, components, dependency edges, findings, evidence, remediations, and policy decisions.

```bash
hooray history list
hooray history show 'run:UUID'
hooray history diff 'run:new' 'run:baseline'
hooray inventory --run-id 'run:UUID' --format yaml
```

Diffs partition stable finding IDs into introduced, resolved, and unchanged sets. First-seen and last-seen timestamps survive compatible baselines.

## Baselines

```bash
hooray scan project . --baseline 'run:UUID' --new-findings-only
hooray scan project . --new-findings-only
```

An explicit baseline must belong to the same asset identity as the current inventory. An implicit baseline selects the latest run for that asset only. Cross-asset reports are never used to suppress matching stable IDs.

## Monitoring

```bash
hooray monitor --once
hooray monitor
```

Monitoring persists targets, source/advisory/policy cursors, alert events, retries, dead letters, and retention state. A source fingerprint includes bounded scanner-relevant paths and contents, so source-only secret, SAST, or IaC changes trigger evaluation. Evaluation uses the same full engine pipeline as normal scans.

OSV does not expose a single global feed digest. Hooray therefore persists a conservative periodic advisory refresh generation that guarantees reevaluation instead of falsely claiming an unchanged advisory state.

## Delivery correctness

Due alert events are claimed atomically in an SQLite immediate transaction before notification. Concurrent monitor processes cannot both deliver the same successfully claimed event. Failed delivery uses bounded exponential backoff and eventually dead-letters the event according to the retry policy.

Continuous mode survives transient cycle failures and applies bounded backoff rather than terminating the daemon. Individual target failures are rescheduled.

## Registration boundary

The current CLI does not provide a monitor-target registration command. Targets must be provisioned through the supported persistence/application integration layer. This limitation is intentional and must be accounted for operationally.
