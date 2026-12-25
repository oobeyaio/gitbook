---
description: >-
  How long a change needs from the first commit to production, and where the
  time goes.
icon: clock
---

# Lead Time For Changes (LTC)

Lead Time For Changes answers one question: how long does a change need to reach the users? It starts at the first commit in the deployment and ends when the deployment is finished.

## Formula

```
Lead Time For Changes = [Deployment Finished] - [First Commit in the Deployment]
```

Oobeya calculates it for each deployment. The number on the screen is the average for the deployments in the period.

## Where the Time Goes

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FIdQvqgrwBHoB4lKLnRbz%2Fdora-lead-time-parts.png?alt=media&#x26;token=cd461883-94e0-4b6c-a91c-0c5a6d66b6ca" alt="The three parts of the lead time: Development Time, Waiting For Deploy and Deployment Time"><figcaption><p>The three parts of the lead time</p></figcaption></figure>

| Part                   | From                               | To                                 |
| ---------------------- | ---------------------------------- | ---------------------------------- |
| **Development Time**   | The first commit in the deployment | The merge of the last pull request |
| **Waiting For Deploy** | The merge of the last pull request | The start of the deployment        |
| **Deployment Time**    | The start of the deployment        | The end of the deployment          |

The review is part of the **Development Time**. If the team works without pull requests, the last commit takes the place of the merge.

A green check means that the part is within the goal. An amber mark means that it takes longer. By default the goals are three days, one day and 30 minutes. An administrator can change them in **Administration > Coding, Review & Delivery > Deployment Analytics**. The goals in this picture are stricter than the defaults.

**Example:** The first commit is on Monday at 09:00. The last pull request is merged on Wednesday at 09:00. The deployment starts at 15:00 on the same day and ends at 15:20.

| Part                      | Time                               |
| ------------------------- | ---------------------------------- |
| Development Time          | 2 days                             |
| Waiting For Deploy        | 6 hours                            |
| Deployment Time           | 20 minutes                         |
| **Lead Time For Changes** | **2 days, 6 hours and 20 minutes** |

## Levels

| Elite       | High         | Medium        | Low               |
| ----------- | ------------ | ------------- | ----------------- |
| Up to 1 day | Up to 7 days | Up to 30 days | More than 30 days |

## What to Look For

| You see                       | Try this                                                                                         |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| A long **Development Time**   | Make changes smaller, and review them sooner.                                                    |
| A long **Waiting For Deploy** | Finished work waits. Deploy more often, or automate the steps before the deployment.             |
| A long **Deployment Time**    | Look for slow steps in the pipeline, and run them at the same time where you can.                |
| A sudden jump                 | One old commit can do it. Open the table of deployments and look for the longest **LTFC** value. |

## Limits

* Weekends and holidays are included in the time.
* Oobeya excludes very large or very old deployments: more than 200 pull requests, more than 2,000 commits, or a lead time of more than 24 weeks.
* If the deployments come from merged pull requests instead of a pipeline, **Waiting For Deploy** and **Deployment Time** show 0. The lead time then ends at the merge.

## Related Symptom

[S12 - High Lead Time For Changes (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s12-high-lead-time-for-changes-dora) opens for a team when the lead time of the last three months is more than seven days (the defaults).

## Learn More

* [Delivery stage](https://docs.oobeya.io/team-health/team-scorecards/delivery-stage) of the Team Scorecard
* [How To Reduce Lead Time For Changes](https://oobeya.io/blog/how-to-reduce-lead-time-for-changes-dora-metrics/) (blog)
