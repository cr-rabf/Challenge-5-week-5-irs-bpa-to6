# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.3 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017 (0.017 4XX + 0 5XX) | per second |
| Latency P50 (chart: Latency, p50) | 8 | ms |
| Latency P99 (chart: Latency, p99) | 44 | ms |

Failures I caused on purpose: 3 of my 20 calls: call 4 (a wrong token, 401 refused), call 11 (a required field, agi_amt, left out, 400 bad request) and call 17 (a timeout far too short, 0.001 s, no answer in time, so no status code). Each returned "no score now", as get_score should.

Share of my unbroken calls that failed: 0% (0 of 17; cell 11 printed 0.0).

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: All 17 of my unbroken calls returned 200 with a score, so 0% failed, well under the 15% limit, and P99 latency was 44 ms, far under the 30,000 ms limit. The 0.017 per second error rate is my own call 11, a bad request I broke on purpose (the 401 and the timeout don't show on the charts), so it says nothing against the endpoint.
