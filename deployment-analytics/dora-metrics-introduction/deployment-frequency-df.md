---
description: How often the team deploys to production.
icon: box-check
---

# Deployment Frequency (DF)

Deployment Frequency answers one question: how often do our changes reach production? Teams that deploy often have small changes. Small changes are easier to review, to test and to repair.

## Formula

```
Deployment Frequency = [Production Deployments] / [Days in the Selected Period]
```

Only successful deployments with at least one new commit count. For new pipelines, the days start at the first deployment, not at the start of the period.

**Example:** 18 deployments in the last 90 days are 0.2 deployments per day. That is one deployment every five days.

## How to Read the Number

| Deployments per day | About                | Level  |
| ------------------- | -------------------- | ------ |
| More than 1         | More than once a day | Elite  |
| 0.2                 | Once every five days | High   |
| 0.05                | Once every 20 days   | Medium |
| 0.03                | Once a month         | Low    |

The limits of the levels:

| Elite                | High                  | Medium                    | Low                     |
| -------------------- | --------------------- | ------------------------- | ----------------------- |
| More than once a day | More than once a week | More than once in 30 days | Once in 30 days or less |

## What to Look For

| You see                                             | Try this                                                                                 |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| A low frequency and large deployments               | Deliver the work in smaller parts.                                                       |
| A low frequency and a long **Waiting For Deploy**   | The work is ready, but it waits. Look for manual steps, approvals or fixed release days. |
| A frequency that drops                              | Check for a release freeze or holidays. Then check that the pipeline still sends data.   |
| A high frequency and a high **Change Failure Rate** | Strengthen the tests before you go faster.                                               |

## Limits

* The days of the period include weekends and holidays.
* A pipeline run that fails is not a deployment.
* Make sure that the right pipeline is selected. If a pipeline deploys to several environments, count only the production runs. For Jenkins, see the **CD Stage** and **Parameter** fields in [this guide](https://docs.oobeya.io/gitwiser-repo-analytics/deployment-analytics-dora-metrics/how-to-start-deployment-analytics-dora-metrics-for-an-existing-gitwiser-analysis).

## Related Symptoms

* [S13 - Low Deployment Frequency (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s13-low-deployment-frequency-dora) opens for a team when there are fewer than 0.03 deployments per day in the last three months (the defaults). That is less than about one deployment a month. If there is no deployment at all, S13 does not open. Look at S19.
* [S19 - No Recent Deployment Data](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s19-no-recent-deployment-data) opens when there was no deployment for seven days (the default).
