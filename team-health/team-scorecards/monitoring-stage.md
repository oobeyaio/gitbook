---
description: See whether the applications of the team are healthy and fast in production.
---

# Monitoring Stage

The **Monitoring** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: are the applications healthy and fast for their users? The data comes from Dynatrace or Azure Application Insights.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FD5zIc1SqFASWOK3Ry5Qp%2Fstages-monitoring-stage.png?alt=media&#x26;token=9f442761-9db6-43b6-8872-46a7d33536e4" alt="The Monitoring stage with Dynatrace Performance"><figcaption><p>The Monitoring stage</p></figcaption></figure>

## When the Stage Appears

The stage appears when both of these are in place:

1. [Dynatrace](https://docs.oobeya.io/integrations/all-integrations/apm-monitoring-addons/dynatrace-integration) or [Azure Application Insights](https://docs.oobeya.io/integrations/all-integrations/apm-monitoring-addons/azure-application-insights-integration) is connected.
2. The applications of the team are selected under **Monitoring** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).

## Three Numbers to Know

| Number            | Meaning                                                                                 | Good is |
| ----------------- | --------------------------------------------------------------------------------------- | ------- |
| **Apdex Score**   | How satisfied users are with the speed. It combines fast, acceptable and slow requests. | High    |
| **Error Rate**    | The share of requests that failed.                                                      | Low     |
| **Response Time** | How long the application takes to answer, in milliseconds.                              | Low     |

See [Application Performance Metrics](https://docs.oobeya.io/getting-started/metrics/application-performance-metrics).

## The Figure on the Stage

With Azure Application Insights, the stage shows the **Apdex Score** and the error rate. If you see a dash, change the date range at the top of the page once.

With Dynatrace only, the stage shows a dash. The numbers are inside: click the stage to see them.

The color does not follow these numbers. It shows the open [symptoms](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog) of the stage, and no symptom measures performance. So a green stage can still have a low Apdex score: always read the number.

## Azure Application Insights

* **Chart** shows the three numbers over time. Point to a month to see each application. You can switch between bars and lines.
* **Table** shows the three numbers for each application. The figures above it are for all applications together.

This panel shows the last six months, month by month. The dates next to its title are the date range of the page. They do not change the numbers in the panel.

The figures are **medians**, so one slow application does not change them much. Look at each application to find it.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FvJSxCBadYDCNakRxQ4nE%2Fstages-monitoring-app-insights.png?alt=media&#x26;token=012628db-2fb5-40fa-91f7-68fb5615e724" alt="Azure Application Insights: response time, error rate and Apdex over time"><figcaption><p>Azure Application Insights over time</p></figcaption></figure>

<details>

<summary>How the Apdex Score is calculated</summary>

Oobeya calculates it from the requests in Azure Application Insights:

* A request that takes up to 100 ms counts fully.
* A request that takes between 100 ms and 400 ms counts half.
* A slower request does not count.

The sum is divided by the number of all requests. A score of 100% means that every request was fast. Requests that end with "404 Not Found" do not count as errors.

</details>

## Dynatrace Performance

| Tab                     | What it shows                                                        |
| ----------------------- | -------------------------------------------------------------------- |
| **Applications**        | Response time, error rate and Apdex score of web applications        |
| **Mobile Applications** | Error rate and Apdex score of mobile applications                    |
| **Services**            | Response time and error rate of the services behind the applications |

Each tab shows the figures for all selected items together, as medians, and a table with each of them. The table also shows the number of requests. Sort it to find the slowest one, or export it to Excel.

A pink row is an item without requests in the period. It is left out of the figures at the top.

Dynatrace gives the Apdex score as a number between 0 and 1. In Azure Application Insights it is a percentage. A score of 0.9 is the same as 90%.

## Limits

* The date range at the top of the page sets the period for the figure on the stage and for **Dynatrace Performance**. The **Azure Application Insights** panel shows the last six months, so its numbers can differ from the figure on the stage.
* Units above teams see Dynatrace, but not Azure Application Insights. If the teams below use only Azure Application Insights, the unit does not have this stage.
* Oobeya reads the numbers from your monitoring tool when you open the stage. A long period can take a little longer.
* Oobeya does not send alerts from this stage. Use your monitoring tool for that.

## What to Look For

| You see                                        | Try this                                                                 |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| The error rate jumps in one month              | Compare it with the deployments of that month in the **Delivery** stage. |
| The response time grows slowly over the months | Plan time for performance before users complain.                         |
| A low Apdex score, but few errors              | The application works, but it is slow. Start with the slowest service.   |

## Related Symptoms

No symptom measures the performance of an application. Two symptoms can show a problem with the tool itself:

* [S15 - Unreachable Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s15-unreachable-data-sources): Oobeya cannot connect to a tool of the team.
* [S16 - Unused Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s16-unused-data-sources): Oobeya is connected to tools of one kind, for example monitoring tools, but the team uses none of them.

## Common Questions

<details>

<summary>I do not see the stage. Why?</summary>

No monitoring tool is connected, or no application is selected under **Monitoring** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. A unit above teams has the stage only when a team below uses Dynatrace.

</details>

<details>

<summary>The stage shows a dash. Why?</summary>

With Dynatrace only, the stage has no figure. Click it to see the numbers. With Azure Application Insights, change the date range once. If the dash stays, there were no requests in the period.

</details>

<details>

<summary>An application is in the setup, but not in the table. Why?</summary>

Azure Application Insights has no requests for it in the last six months.

</details>
