---
description: >-
  Analytical outputs that combine several metrics to flag significant patterns,
  risks, improvements, and anti-patterns.
---

# Engineering Insights and Symptoms

Engineering insights and symptoms combine several metrics to show patterns, risks, and improvements. They are not separate raw metrics.

### Symptoms

Oobeya checks 22 symptoms for every team once a day. The [Symptoms Catalog](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog) explains each one.

| Group             | Symptoms                                                                                                                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Coding**        | Recurring high rework rate, Recurring high cognitive load, High weekend activity                                                                                                                                |
| **Code review**   | High Code Review Time, Insufficient Code Review Time, Unreviewed Pull Requests, Lightning Pull Requests, Oversize Pull Requests                                                                                 |
| **Code quality**  | High technical debt, High vulnerabilities, High code quality bugs                                                                                                                                               |
| **Delivery**      | High Lead Time For Changes, Low Deployment Frequency, High Change Failure Rate                                                                                                                                  |
| **Data coverage** | Unreachable Data Sources, Unused Data Sources, No Recent VCS Data, No Recent Project Activity, No Recent Deployment Data, No Recent Code Quality Analysis, Inactive Team Members, Incomplete Team Data Coverage |

Data coverage symptoms are not about how the team works. They tell you that data is missing or out of date, so other metrics of the team may be wrong.

### Symptom History Metrics

| Metric                 | What it measures                                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Severity**           | **Critical**, **Warning**, or **Info**.                                                                         |
| **Root Causes**        | Number of items behind the symptom, for example pull requests, repositories, or members.                        |
| **First Detected**     | The day on which the current detection began.                                                                   |
| **Current Run**        | Detected days in a row, up to the latest check.                                                                 |
| **Detection Rate (%)** | Detected days divided by the days on which the symptom was checked.                                             |
| **New / Resolved**     | Symptoms that appeared or disappeared in the latest period. On one day: root causes that were added or removed. |

The history starts on the day you install the release of 22 December 2026 or a later one. See [Symptom History](https://docs.oobeya.io/team-insights-and-symptoms/symptom-history).

### Insight Indicators

| Indicator                 | What it measures                                                                                                                                    |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Current Value**         | Metric value for the selected period.                                                                                                               |
| **Previous Period Value** | Metric value for the comparison period.                                                                                                             |
| **Change (%)**            | Percentage change between the periods.                                                                                                              |
| **Benchmark Value**       | Engineering benchmark or configured target. See [Engineering Benchmarks](https://docs.oobeya.io/team-insights-and-symptoms/engineering-benchmarks). |
| **Primary Contributor**   | Repository, team member, project, service, or pipeline that contributes most to the result.                                                         |
