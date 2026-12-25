---
description: >-
  The four DORA metrics in Oobeya: what they tell you, how to read them, and
  where to find them.
---

# DORA Metrics Introduction

The DORA metrics answer one question: how fast and how safely do changes reach production? Two metrics are about speed, and two are about stability. Always read them together: speed without stability is not progress.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FNCj3eTuoofbpjgpa6kwb%2Fstages-delivery-metrics.png?alt=media&#x26;token=97a820f6-5611-4582-8dea-09a079d16f94" alt="The four DORA metrics, each with its level and its change"><figcaption><p>The four DORA metrics</p></figcaption></figure>

## The Four Metrics

| Metric                                                                                                                             | Question it answers                                              | Good is |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------- |
| [Lead Time For Changes](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/lead-time-for-changes-ltc)           | How long does a change need from the first commit to production? | Low     |
| [Deployment Frequency](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/deployment-frequency-df)              | How often do we deploy to production?                            | High    |
| [Change Failure Rate](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/change-failure-rate-cfr)               | How many of our deployments cause a failure?                     | Low     |
| [Time to Restore Service](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/mean-time-to-restore-service-mttr) | How long does it take to fix a failure?                          | Low     |

DORA stands for DevOps Research and Assessment, the research program that defined these metrics.

## Before You Start

* The repositories are analyzed in **Coding, Review & Delivery**, together with their deployment pipelines. See [Setting Up DORA Metrics](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics).
* If the repository is already analyzed, add the pipelines to it. See [How To Start Deployment Analytics For An Existing Git Analysis](https://docs.oobeya.io/gitwiser-repo-analytics/deployment-analytics-dora-metrics/how-to-start-deployment-analytics-dora-metrics-for-an-existing-gitwiser-analysis).
* Oobeya can detect failures. Without [failure detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr), the two stability metrics stay at zero.

You do not have to change your pipelines. Oobeya reads the commits, the pull requests and the pipeline runs from the tools you already use. You can combine different tools, for example GitHub with Jenkins.

## What Elite, High, Medium and Low Mean

| Level      | Lead Time For Changes | Deployment Frequency      | Change Failure Rate | Time to Restore Service |
| ---------- | --------------------- | ------------------------- | ------------------- | ----------------------- |
| **Elite**  | Up to 1 day           | More than once a day      | Up to 15%           | Up to 1 hour            |
| **High**   | Up to 7 days          | More than once a week     | Up to 30%           | Up to 1 day             |
| **Medium** | Up to 30 days         | More than once in 30 days | Up to 45%           | Up to 1 month           |
| **Low**    | More than 30 days     | Once in 30 days or less   | More than 45%       | More than 1 month       |

The level rates the performance. **High** next to the Change Failure Rate is good: it means high performance, not many failures. A metric can have no level when its value is 0.

## Where to Find Them

| You want to see                  | Go to                                                                                                                                                                                                                                                                                                                                               |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One repository and its pipelines | [Deployments (DORA) tab](https://docs.oobeya.io/gitwiser-repo-analytics/deployment-analytics-dora-metrics) of the analysis                                                                                                                                                                                                                          |
| One team or department           | [Delivery stage](https://docs.oobeya.io/team-health/team-scorecards/delivery-stage) of the Team Scorecard                                                                                                                                                                                                                                           |
| The warnings for a team          | Symptoms [S12](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s12-high-lead-time-for-changes-dora), [S13](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s13-low-deployment-frequency-dora) and [S14](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s14-high-change-failure-rate-dora) |

## How to Read Them Together

| You see                                                       | It can mean                                                                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| A short lead time and frequent deployments, but many failures | The team is fast, but the tests or the reviews do not catch the problems.                                    |
| Few failures, but a long lead time and rare deployments       | The team is careful, but finished work waits. Each deployment gets large, and large deployments are riskier. |
| Few failures, but a long time to restore                      | Problems are rare, but the way to fix them in production is slow.                                            |
| All four are good                                             | Keep going, and check that all failures are really detected.                                                 |

Compare a team with its own past, not with other teams. A mobile app and a web service do not deploy in the same way.

## What Is Counted

* Only successful pipeline runs are deployments. A run that fails does not reach production, so it does not count as a change failure either.
* A deployment without a new commit does not count, for example a second run of the same version.
* Deployments that you exclude do not count. Oobeya also excludes very large or very old ones: more than 200 pull requests, more than 2,000 commits, or a lead time of more than 24 weeks.
* The metrics are shown for **production** first. Pipelines of a development environment have their own numbers.

## Common Questions

<details>

<summary>The Change Failure Rate is 0%. Is that true?</summary>

Only if Oobeya can detect failures. Check the [failure detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr) of the pipelines. A failure that is not fixed yet is not in the number.

</details>

<details>

<summary>Is a merged pull request a deployment?</summary>

Not if you connect a pipeline: then Oobeya measures up to the end of the production deployment. If you have no pipeline, you can use merged pull requests as deployments. The lead time then ends at the merge.

</details>

<details>

<summary>Can I send deployments from a tool that Oobeya does not support?</summary>

Yes. Use the [Deployments API](https://docs.oobeya.io/api-reference/deployments).

</details>

## Learn More

* [How To Calculate DORA Metrics for GitHub](https://docs.oobeya.io/deployment-analytics/how-to-calculate-dora-metrics-for-github)
* [How To Calculate DORA Metrics for Azure DevOps](https://docs.oobeya.io/deployment-analytics/how-to-calculate-dora-metrics-for-azure-devops)
* [How to Measure DORA Metrics Accurately?](https://oobeya.io/blog/how-to-measure-dora-metrics-accurately/) (blog)
