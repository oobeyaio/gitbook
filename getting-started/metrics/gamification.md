---
description: The points and positions that Oobeya calculates from your engineering KPIs.
---

# Gamification

Gamification turns engineering KPIs into points, rounds and leagues for teams or individuals. **Automated KPIs** come from your connected tools: Project Management, Development, Code Review, Delivery (DORA), Code Quality, Security, Performance, Symptoms, and Test & QA. **Manual KPIs** are scored by a referee.

An individual league uses a shorter list, see [KPIs You Can Use](https://docs.oobeya.io/gamification/gamification-for-individuals#kpis-you-can-use). For the concepts and the leaderboard, see [Gamification](https://docs.oobeya.io/gamification/gamification).

### Gamification Outputs

| Output                       | What it means                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Metric Value**             | The measured value of a KPI in a round, in the unit of that KPI.                                                   |
| **Scoring rule**             | A limit and its points. For example: Code Review Cycle Time below 1 day gives 5 points.                            |
| **Calculated Points**        | The points that the scoring rules gave for the metric value.                                                       |
| **Points**                   | The points that count for a KPI. A referee gives the points of a manual KPI and can correct the calculated points. |
| **Points of a round**        | The sum of the points of all KPIs of one team or developer. They count after a referee approves the round.         |
| **Point** in the Leaderboard | The sum of the points of all approved rounds.                                                                      |
| **Last Points**              | The points of up to five recent rounds. The arrows compare each round with the one before.                         |
| **Position**                 | The place in the leaderboard, by the total points.                                                                 |
| **Position Over Time**       | The place in each round, by the points of that round only.                                                         |

{% hint style="info" %}
Points do not change the KPIs behind them. Each metric keeps its own definition and unit, see the [Metrics List](https://docs.oobeya.io/getting-started/metrics).
{% endhint %}

### Related Pages

* [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams)
* [Gamification for Individuals](https://docs.oobeya.io/gamification/gamification-for-individuals)
* [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds)
