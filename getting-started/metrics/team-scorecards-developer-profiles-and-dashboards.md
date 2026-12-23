---
description: >-
  Which module metrics Team Scorecards, Developer Profiles, and Custom
  Dashboards present and aggregate.
---

# Team Scorecards, Developer Profiles, and Dashboards

Team Scorecards, Developer Profiles, and Custom Dashboards bring the metrics of the other modules together. This page lists what you see on each of them and where the metric is explained.

### Team Scorecard: Key Metrics

You can place up to eight of these metrics at the top of a [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards).

| Group                                                                                      | Metrics                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [DORA](https://docs.oobeya.io/getting-started/metrics/delivery-analytics-and-dora-metrics) | Lead Time for Changes, Change Failure Rate, Deployment Frequency, Mean Time to Restore                                                                                   |
| [Development](https://docs.oobeya.io/getting-started/metrics/development-analytics)        | Coding Efficiency, Coding Impact per Developer, Rework Rate                                                                                                              |
| [Pull requests](https://docs.oobeya.io/getting-started/metrics/pull-request-analytics)     | PR Cycle Time, PR Size (median), Time to First Review\*                                                                                                                  |
| [Code Quality](https://docs.oobeya.io/getting-started/metrics/code-quality-analytics)      | Added Technical Debt, Code Quality Issues, Test Coverage, Security Vulnerabilities, Production Bugs\*                                                                    |
| [Project](https://docs.oobeya.io/getting-started/metrics/project-analytics)                | Sprint Predictability, Critical Symptoms, Sprint Velocity\*, Issue Cycle Time\*, Unplanned Work\*                                                                        |
| [AI Coding](https://docs.oobeya.io/getting-started/metrics/ai-coding-assistant-impact)     | AI Share of New Code, Developers Using AI, AI Rework, AI PR Size (median), AI Maturity, Reclaimed Capacity, AI-Assisted PRs, AI Suggestion Acceptance, AI Code Retention |

\* Listed in Oobeya, but shown as **Not available yet**.

AI Coding metrics need the AI Usage module.

### Team Scorecard: Executive View

The [Executive View](https://docs.oobeya.io/team-health/executive-view) turns the metrics into a status for each area.

| Output                   | What it means                                                                                                                                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Area status**          | **Improving**, **Stable**, or **Worsening** for Delivery Speed, Quality, Predictability, and AI Adoption, based on the last three months. **Not Active** means that there is not enough monthly data. |
| **Team Health**          | **Healthy**, **Watch**, or **At Risk**, based on the open symptoms.                                                                                                                                   |
| **Trends**               | Lead Time for Changes, Change Failure Rate, and AI Share of New Code over the last 12 months.                                                                                                         |
| **Wins, Watch, Act Now** | The changes to share, to follow, and to give an owner.                                                                                                                                                |
| **Team groups**          | **Leading**, **Steady**, or **Needs Attention** for each team below a department or another unit.                                                                                                     |

### Team Scorecard: Stages

The Delivery Pipeline groups the other metrics of a team by stage: Adaptation, AI Coding Impact, Project Management, Development, Code Quality, Security, Test, Delivery, and Monitoring. The metrics cover the repositories, boards, integrations, and members in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team.

### Developer Profiles

Developer Profiles can include:

* Coding Impact, Coding Efficiency, Work Type, and Code Churn
* Commit activity and repository contribution
* Pull requests and code reviews
* Code quality contribution
* Project activity
* AI usage and engagement, where available

Developer-level metrics need correct account matching across the connected tools.

### Custom Dashboards

Custom Dashboards show the metrics of the other modules in widgets that you choose. See [Widgets](https://docs.oobeya.io/dashboards/widgets).
