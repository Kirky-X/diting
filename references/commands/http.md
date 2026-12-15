# HTTP defensive design review

Use `review http` for a read-only Engine A review of the agreed local files or diff. This is an API submode, not a `parallel_review.py --agents` dimension. An explicit security scan goes to Tiangang’s local, static security workflow; do not run it as a second pass by default. Do not send requests, probe targets, reproduce vulnerabilities, generate load, or provide attack strings.

| Review area | Evidence to confirm in the local source |
| --- | --- |
| Input and boundaries | Trace each relevant path, query, header, cookie or body field from parsing through type, length, size and value checks. Confirm limits act before expensive parsing or queuing where applicable and that malformed inputs stop processing. Identify defaults from checked-in configuration; mark deployment-only values unverified. |
| Rendering and storage | Follow the data through validation and transformation to templates/API output or storage; include later rendering of stored text if it is in scope. Check context-appropriate output encoding or framework escaping at the rendering point and parameter binding for values at the storage call. Review allowed choices for dynamic identifiers and distinguish input validation from output encoding. |
| Authentication and authorization | Confirm identity is established before protected processing and authorization is enforced server-side for the requested action, resource and tenant as applicable. Check missing or stale identity and denied access before storage changes or work is enqueued. |
| Work limits and failure paths | Verify configured body limits, timeouts, bounded queues or concurrency, and what happens on rejection, cancellation, saturation or dependency failure as applicable. Look for predictable status codes, no partial writes or orphan work, and redacted diagnostics that do not expose sensitive context. |

Report each finding as **input → guard → destination or failure branch**, with file and line evidence, consequence, and a defensive recommendation. Distinguish inspected, missing in the reviewed path, and unverified beyond it. Do not claim runtime or external coverage based on source inspection.

Ordinary regressions belong to the project’s unit and local integration tests. Recommend plain valid inputs, missing required fields, benign boundary values, denied roles using synthetic fixtures, and mocked cancellation or queue-full conditions. Do not request attack inputs, live probes or generated traffic. Tests can verify ordinary behavior; they do not replace the source evidence or establish security coverage.
