# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.3 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017 | per second |
| Latency P50 (chart: Latency, p50) | 8 | ms |
| Latency P99 (chart: Latency, p99) | 44 | ms |

Failures I caused on purpose: 3 of my twenty calls, broken by cell 11 — call 4 (a wrong token, 401), call 11 (a required field left out, 400) and call 17 (a timeout far too short).

Share of my unbroken calls that failed: 0% (cell 11 printed 0.0; all seventeen unbroken calls returned a score).

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: the numbers that decide it are my own: 0% of my unbroken calls failed, well under the 15% limit, and the chart's P99 latency of 44 ms is far under 30,000 ms. My three broken calls don't count against the endpoint: the 401 was refused before it reached the model and the too-short timeout never got an answer, and only my broken 400 shows in the chart's 4XX error rate.
