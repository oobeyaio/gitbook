---
description: How many of 100 production deployments cause a failure.
icon: circle-exclamation
---

# Change Failure Rate (CFR)

Change Failure Rate answers one question: how often does a deployment break something in production? It shows the quality of what you deliver, not the speed.

## Formula

```
Change Failure Rate = [Failures] / [Production Deployments] * 100
```

**Example:** 50 deployments in the period, and 4 of them caused a failure that was fixed later. The Change Failure Rate is 8%.

## What Counts as a Failure

A deployment has a **Health Status**: **Success**, **Failure** or **Excluded**. A new deployment normally starts as **Success**. It changes to **Failure** in one of these ways:

* A person sets it by hand.
* The next deployment is a hotfix.
* New Relic reports a critical incident after the deployment.
* Another tool reports the failure with the API.

See [Failure Detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr) for the setup. Without it, the rate stays at 0%.

A pipeline run that fails is not a change failure. The change did not reach production.

## Levels

| Elite     | High      | Medium    | Low           |
| --------- | --------- | --------- | ------------- |
| Up to 15% | Up to 30% | Up to 45% | More than 45% |

**High** means high performance, not many failures. The metric can have no level when it is 0.

## What to Look For

| You see                          | Try this                                                                                                                                                                                                                                                                                      |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0% for a long time               | Check the failure detection first. Then be happy.                                                                                                                                                                                                                                             |
| A rate that goes up              | Open **Deployments Leading To An Incident** and read the reasons. Look for the same area, repository or kind of change.                                                                                                                                                                       |
| Failures after large deployments | Deploy smaller changes.                                                                                                                                                                                                                                                                       |
| Failures after quick merges      | Look at the reviews. See [S9 - Unreviewed Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s9-unreviewed-pull-requests) and [S10 - Lightning Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s10-lightning-pull-requests). |

## Limits

* A failure counts when it is fixed, in the period in which it was fixed. A failure that is still open is not in the rate yet.
* If several deployments fail one after the other, they count as one failure.
* With few deployments, one failure changes the rate a lot. One failure in four deployments is 25%. Choose a longer period.

## Related Symptom

[S14 - High Change Failure Rate (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s14-high-change-failure-rate-dora) opens for a team when the rate of the last three months is more than 16% (the defaults).

## Learn More

* [How to Effectively Detect Production Failures](https://oobeya.io/blog/dora-metrics-tracking-how-to-effectively-detect-production-failures/) (blog)
