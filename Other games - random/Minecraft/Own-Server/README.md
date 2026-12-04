# Modded Minecraft Server: Performance and Stability QA

**Project:** My Minecraft Java 1.20.1 server (Forge 47.4.23) for equestrian roleplay, built around SWEM.  
**My role:** Server setup, profiling and configuration changes. This case study is separate from my findings on the third-party server BFSMC.PL.

## Question

Players could experience intermittent delay. I wanted to distinguish sustained server load from occasional tick stalls without removing the horse-related features the server was built for.

## What I collected and what it showed

| Evidence | Observation | Interpretation |
| --- | --- | --- |
| Spark dashboard snapshot from roughly one hour of play | 20.00 TPS at 1, 5 and 15 minutes; 19.6 ms median tick time, 26.8 ms p95, and a 129 ms maximum in the displayed window | The typical tick in that capture was healthy. The maximum was above the 50 ms tick budget; a normal average did not rule out spikes. |
| Separate server log | A warning recorded an 8,084 ms / 161-tick backlog. Startup logs also reported invalid item references in data files. | Occasional backlog and startup data errors are different signals. The warning alone did not identify a root cause. |
| Shutdown log and operator observation | The server logged that all dimensions had saved, but the process did not exit and I had to terminate it manually. | The log places the symptom after the reported chunk saves. It does not show which component prevented shutdown or verify world integrity after the forced stop. |

## Spark evidence

![Cropped Spark metrics: 20 TPS, 19.6 ms median, 26.8 ms p95, 129 ms maximum](evidence/spark-tps-mspt.png)

![Cropped graph from the same Spark profile, showing TPS and milliseconds per tick over time](evidence/spark-profile-graph.png)

*Both are crops from the original capture. The chart and summary belong to the same profile: they are not a performance comparison. The username and unrelated host metrics were left out.*

## Follow-up case: Startup errors did not block this boot

The same Forge server's startup log reported three different content-loading errors: a tag with missing entries, a loot table that could not be parsed, and a recipe referencing an unknown item. I kept these separate from the intermittent stalls and shutdown symptom. The log still reached the server-ready message and recorded an owner connection, so the errors were not a total startup failure in that run. It does not show that affected content worked.

**Proposed verification:** After any pack change, check whether those three error categories recur, then exercise the specific affected content and confirm that a player can join. A clean post-change log and content retest were not available for this write-up.

## Configuration changes

I kept view distance at 8 and reduced simulation distance from 8 to 6. I also removed nonessential additions, including Stellarity, Tidal Towns, create_ltab and Player Health Indicator, while keeping SWEM as the core of the pack. Those changes are documented; their individual performance effect is not.

## What I would verify next

1. Capture the same play route and a comparable number of players before and after each individual change. Compare median and p95 tick time, spike frequency and what players experienced.
2. Keep the compatibility check separate: inspect startup warnings, verify joins, and smoke-test horse interactions and world transitions.
3. On a copied instance with a backup, test a normal stop after the same workload. Verify process exit and successful restart; do not treat “all dimensions saved” as proof of a clean shutdown.

**Result:** I established that the sampled workload was usually healthy, documented separate backlog and shutdown symptoms, and applied configuration changes. A like-for-like post-change benchmark and a verified shutdown fix are not part of this case study.

[Selected evidence and its limits](evidence.md).
