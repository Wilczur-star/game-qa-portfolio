# Server QA: Evidence notes

These are selected observations from a Spark capture summary, a server log and a separate shutdown log, not raw logs.

- **Profiling capture:** Snapshot from roughly one hour of play. 20.00 TPS at 1, 5 and 15 minutes; 19.6 ms median, 26.8 ms p95, 129 ms maximum in that capture. These describe the captured workload, not peak capacity or the result of an A/B test.
- **Backlog warning in a separate log:** `Running 8084ms or 161 ticks behind`.
- **Startup compatibility:** The log recorded a recipe parser error referring to an unknown item. That is a compatibility finding, not proof of the cause of the backlog.
- **Shutdown sequence:** The log recorded `All dimensions are saved` and later `Thread Query Listener stopped`. The process still needed a forced close according to the operator's observation. That sequence does not identify a blocking thread.

Server addresses, player identifiers and full logs are not published here.
