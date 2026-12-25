---
description: See how fast and how safely the changes of the team reach production.
---

# Delivery Stage

The **Delivery** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: how fast and how safely do changes reach production? It shows the four [DORA metrics](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction): two for speed (lead time and deployment frequency) and two for stability (failure rate and restore time).

The stage is always in the Delivery Pipeline. It is grey when no deployments are set up for the team.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FXViCR00gTLD0iF7m3YjF%2Fstages-delivery-pipeline.png?alt=media&#x26;token=dd444848-0834-45f4-b3ed-ddb71eede88e" alt="The Delivery stage at the end of the Delivery Pipeline"><figcaption><p>The Delivery stage in the pipeline</p></figcaption></figure>

## Before You Start

* The deployments of the team are analyzed in Oobeya. See [Setting Up DORA Metrics](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics).
* The pipelines of the team are selected under **Deployments** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).
* Oobeya knows which deployments caused a problem in production. Without [failure detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr), **Change Failure Rate** and **Time to Restore Service** stay at zero.

## The Figure on the Stage

The stage shows the **deployment frequency**: the average number of production deployments per day in the selected period. For example, 0.21/day is about one deployment every five days.

The color shows the most serious open symptom of the stage: red for critical, amber for a warning, green for none. It does not follow the figure.

## Where the Lead Time Goes

The top of the panel splits the lead time into three parts:

| Part                   | From                               | To                                 |
| ---------------------- | ---------------------------------- | ---------------------------------- |
| **Development Time**   | The first commit in the deployment | The merge of the last pull request |
| **Waiting For Deploy** | The merge of the last pull request | The start of the deployment        |
| **Deployment Time**    | The start of the deployment        | The end of the deployment          |

The review is part of the **Development Time**. If the team works without pull requests, the last commit takes the place of the merge.

A green check means that the part is within the goal. An amber mark means that it takes longer. The goals are the same for all teams. By default they are three days, one day and 30 minutes. An administrator can change them under **Deployment Analytics Default Goals**.

Point to the **i** icon next to **Lead Time For Changes (Breakdown)** to see which Git analyses the numbers come from. Click a name to open the analysis.

## The Four Metrics

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FNCj3eTuoofbpjgpa6kwb%2Fstages-delivery-metrics.png?alt=media&#x26;token=97a820f6-5611-4582-8dea-09a079d16f94" alt="The four DORA metrics, each with its level and its change"><figcaption><p>The four metrics</p></figcaption></figure>

| Metric                              | What it tells you                                                            | Good is |
| ----------------------------------- | ---------------------------------------------------------------------------- | ------- |
| **Lead Time For Changes (Average)** | How long a change needs from the first commit to production                  | Low     |
| **Deployment Frequency**            | How many deployments reach production per day                                | High    |
| **Change Failure Rate**             | How many of 100 deployments cause a failure in production                    | Low     |
| **Time to Restore Service**         | How long it takes from the failed deployment to the deployment that fixes it | Low     |

The label next to a metric rates the performance: **Elite**, **High**, **Medium** or **Low**. **High** next to the Change Failure Rate is good: it means high performance, not many failures. A metric can have no label when its value is 0.

The arrow compares the metric with the time before the period. The comparison works best when the period ends today. Green is better, red is worse. A dash means that there is nothing to compare.

The **Deployment Frequency** chart shows the number of deployments over time. If the period starts more than a month ago, each bar is one month. Months without deployments are not in the chart.

<details>

<summary>What Elite, High, Medium and Low mean</summary>

| Level      | Lead Time For Changes | Deployment Frequency      | Change Failure Rate | Time to Restore Service |
| ---------- | --------------------- | ------------------------- | ------------------- | ----------------------- |
| **Elite**  | Up to 1 day           | More than once a day      | Up to 15%           | Up to 1 hour            |
| **High**   | Up to 7 days          | More than once a week     | Up to 30%           | Up to 1 day             |
| **Medium** | Up to 30 days         | More than once in 30 days | Up to 45%           | Up to 1 month           |
| **Low**    | More than 30 days     | Once in 30 days or less   | More than 45%       | More than 1 month       |

The level shows a direction. Compare a team with its own past, not with other teams.

</details>

## Production and Development

The numbers are for **production**. The team can also have pipelines for a development environment. If they were used in the period, a **Production** / **Development** switch appears at the top of the panel. The figure on the stage always stays with production.

## Units above Teams

A unit above teams, for example a department, shows one more table: **DORA Metrics (by Teams)**. It has one row for each unit directly below. Click a metric to sort by it, and click the link next to a name to open that scorecard. A dash means that there is no data.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FM3lGV5jKZrebmPvNEM4J%2Fstages-delivery-by-teams.png?alt=media&#x26;token=fc71984b-03ce-4d93-b875-e87ab1e176f1" alt="DORA Metrics by Teams: one row for each team"><figcaption><p>DORA Metrics (by Teams)</p></figcaption></figure>

The four metrics at the top are the average of the units directly below that deployed in the period. A small team counts as much as a large one. A unit without failures counts as 0 in **Time to Restore Service**. An average can hide a slow team, so look at the table too.

The three parts of the lead time and the chart use all deployments of these units together.

In a unit with two or more units below, the four metrics always show production. To see the development numbers, use the switch of the table.

## Limits

* The date range at the top of the page sets the period. The symptoms S12, S13 and S14 use a period of their own: three months by default.
* A pipeline run that fails is not a deployment. It does not count as a failure either.
* A failure counts when it is fixed, in the period in which it was fixed. A failure that is still open is not in the numbers yet.
* If several deployments fail one after the other, they count as one failure.
* Deployments that you exclude in the Git analysis do not count. Oobeya also leaves out deployments without a new commit, and very large or very old ones: more than 200 pull requests, more than 2,000 commits, or a lead time of more than 24 weeks.
* For new pipelines, the deployment frequency starts at the first deployment, not at the start of the period.
* If the deployments come from merged pull requests instead of a pipeline, **Waiting For Deploy** and **Deployment Time** show 0, without a check or an amber mark. The lead time then ends at the merge.

## What to Look For

| You see                                                  | Try this                                                                                                                                         |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| A long **Development Time**                              | Make changes smaller, and review them sooner. See the [Development stage](https://docs.oobeya.io/team-health/team-scorecards/development-stage). |
| A long **Waiting For Deploy**                            | Finished work waits. Deploy more often, or automate the steps before the deployment.                                                             |
| Frequent deployments, but a high **Change Failure Rate** | Look at the tests before you deploy faster. See the [Test stage](https://docs.oobeya.io/team-health/team-scorecards/test-stage).                 |

## Related Symptoms

* [S12 - High Lead Time For Changes (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s12-high-lead-time-for-changes-dora)
* [S13 - Low Deployment Frequency (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s13-low-deployment-frequency-dora)
* [S14 - High Change Failure Rate (DORA)](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s14-high-change-failure-rate-dora)

[S19 - No Recent Deployment Data](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s19-no-recent-deployment-data) opens when there was no deployment for seven days (the default). Either the team did not deploy, or the data has stopped. It is not listed under this stage: click **Show all** in the **Symptoms** panel.

## Common Questions

<details>

<summary>The stage is grey. Why?</summary>

No pipeline is selected under **Deployments** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team, or the team has no members. If the list of pipelines is empty, they have not been analyzed yet. In a unit above teams, no team below has a pipeline.

</details>

<details>

<summary>The stage shows 0/day, but the team deploys. Why?</summary>

There are no production deployments in the period for the selected pipelines. Check that the right pipelines are selected, and that they are not set up as development pipelines. Then try a longer period.

A deployment without new commits, for example a second run of the same version, does not count. The green check next to a 0 means nothing in this case.

</details>

<details>

<summary>The Change Failure Rate is 0%. Is that true?</summary>

Only if Oobeya can detect failures. Check the [failure detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr) of the pipelines. A failure that is not fixed yet is also not in the number.

</details>

<details>

<summary>In a department, the three parts do not add up to the lead time. Why?</summary>

The lead time is the average of the units below. The three parts are the average of all deployments together.

</details>
