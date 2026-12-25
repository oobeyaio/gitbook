---
description: How long it takes to fix a failure in production.
icon: circle-exclamation-check
---

# Mean Time To Restore Service (MTTR)

Mean Time To Restore Service answers one question: when a deployment breaks something, how long does it take until it is fixed? On the screens, its name is **Time to Restore Service**.

## Formula

```
Time to Restore Service = average of ([Fix Deployed] - [Failed Deployment])
```

The time starts when the failed deployment finished, and ends when the deployment with the fix finished. It does not start when somebody noticed the problem.

**Example:** A deployment on Tuesday at 10:00 causes a failure. The hotfix is deployed at 13:00. The time to restore is three hours. If the only other failure in the period took one hour, the average is two hours.

## Which Deployment Is the Fix

* If a hotfix or an incident was detected, the fix is the next deployment.
* If a person sets the status by hand, they can choose the **Fix Deployment**. If they leave it empty, Oobeya takes the next deployment with the status **Success**.
* If your own tool sends the failure with the API, the start and the end come from that tool.

## Levels

| Elite        | High        | Medium        | Low               |
| ------------ | ----------- | ------------- | ----------------- |
| Up to 1 hour | Up to 1 day | Up to 1 month | More than 1 month |

## What to Look For

| You see                                                     | Try this                                                                                               |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| A long time to restore and a long **Lead Time For Changes** | A fix goes the same slow way as every change. Prepare a fast way for hotfixes.                         |
| A long time to restore, but a short lead time               | The fix is fast, but the problem is noticed late. Look at monitoring and alerts.                       |
| One very long value                                         | A wrong **Fix Deployment** can be the reason. Check the row in **Deployments Leading To An Incident**. |
| 0                                                           | There was no fixed failure in the period, or Oobeya cannot detect failures.                            |

## Limits

* A failure counts only when it is fixed, in the period in which it was fixed.
* If several deployments fail one after the other, they count as one failure. The time runs from the first one to its saved fix, which is normally the next deployment.
* If you repair a problem without a deployment, for example with a restart, Oobeya does not see it. The time then runs until the next deployment.

## Learn More

* [Failure Detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr)
* [Change Failure Rate](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/change-failure-rate-cfr)
