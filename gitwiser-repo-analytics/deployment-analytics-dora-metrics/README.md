---
description: >-
  Read the Deployments (DORA) tab: the delivery of one repository, from the four
  metrics down to each deployment.
---

# Deployment Analytics (DORA Metrics)

The **Deployments (DORA)** tab shows how the changes of one repository reach production. For a whole team, use the [Delivery stage](https://docs.oobeya.io/team-health/team-scorecards/delivery-stage) of the Team Scorecard.

To open it, go to **Coding, Review & Delivery**, click the repository, and open the **Deployments (DORA)** tab.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FBXN9P5F9zFhUAUlz0uJY%2Fdora-deployments-tab.png?alt=media&#x26;token=0a62a81b-1497-45d6-8535-7a6a116b3402" alt="The top of the Deployments (DORA) tab: the parts of the lead time, the four metrics and the deployment frequency chart"><figcaption><p>The top of the Deployments (DORA) tab</p></figcaption></figure>

## Before You Start

The analysis needs a deployment pipeline. If the tab shows only the **Start Deployment Analytics** button, there is none yet. See [How To Start Deployment Analytics For An Existing Git Analysis](https://docs.oobeya.io/gitwiser-repo-analytics/deployment-analytics-dora-metrics/how-to-start-deployment-analytics-dora-metrics-for-an-existing-gitwiser-analysis).

## Choose What You See

* **Select a pipeline:** if the repository has several pipelines, choose one or more. Without a choice, the tab shows all of them.
* **Date range:** choose the period at the top right.
* **Production / Development:** switch between the environments, if you have pipelines for both.

## The Metrics

The top of the tab has three parts:

* **Lead Time For Changes (Breakdown):** where the time goes, in three steps. A green check is within the goal, an amber mark is over it. An administrator can change the goals. In this picture they are stricter than the defaults.
* **The four metrics:** each with its level and its change from the time before.
* **Deployment Frequency:** the number of deployments over time.

What each metric means and how it is calculated:

* [Lead Time For Changes](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/lead-time-for-changes-ltc)
* [Deployment Frequency](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/deployment-frequency-df)
* [Change Failure Rate](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/change-failure-rate-cfr)
* [Time to Restore Service](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction/mean-time-to-restore-service-mttr)

## DORA Metrics Trends

One chart for each metric, each on its own tab, always for the last 12 months. The date range at the top does not change these charts. Each point shows the value from the start of the 12 months up to that week, not the value of the week alone. The lines therefore move slowly. For the current situation, look at the metrics at the top.

## The Tables

The three tables are tabs at the bottom.

| Table                                  | What it is for                                                                                                                           |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **All Deployments**                    | Every deployment in the period that is not excluded, with its size, its lead time (**LTFC**), its contributors and its **Health Status** |
| **Deployments Leading To An Incident** | Each failure, with the reason, the fix and the time to restore                                                                           |
| **Excluded Deployments**               | Deployments that are left out of the metrics, with the person and the comment                                                            |

In **All Deployments**, open a row to see the parts of its lead time. Click the gear icon in the **Health Status** column to mark a deployment as **Failure** or to exclude it. See [Failure Detection](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr).

## What to Look For

| You see                      | Try this                                                                                                                                            |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| A long lead time             | Find the part with the amber mark. Then look for the deployments with the longest **LTFC** in **All Deployments**.                                  |
| A failure rate that goes up  | Read the reasons in **Deployments Leading To An Incident**.                                                                                         |
| Large deployments            | Deploy smaller changes more often.                                                                                                                  |
| Deployments that are missing | Check the selected pipeline and the period. Look in **Excluded Deployments** too. Runs that fail and runs without a new commit are not deployments. |

## Learn More

* [DORA Metrics Introduction](https://docs.oobeya.io/deployment-analytics/dora-metrics-introduction): the four metrics, their levels and how to read them together
