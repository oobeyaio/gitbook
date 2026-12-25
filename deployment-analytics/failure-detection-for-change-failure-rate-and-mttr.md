---
description: Four ways to tell Oobeya which deployments caused a failure in production.
icon: octagon-exclamation
---

# Failure Detection (For Change Failure Rate & MTTR)

**Change Failure Rate** and **Time to Restore Service** need one piece of information: which deployment caused a problem, and which one fixed it. This page shows the four ways to give it to Oobeya. Without any of them, both metrics stay at zero.

## Choose a Way

| Way                                                                                                                                                 | Choose it when                                                     | Work for you                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------- |
| [Hotfix patterns](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr#hotfix-patterns)                   | Your fixes have a name you can recognize, for example `hotfix/...` | Set up once                   |
| [Incidents from New Relic](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr#incidents-from-new-relic) | You monitor the application with New Relic                         | Set up once                   |
| [By hand](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr#by-hand)                                   | You have few failures, or you want to correct the result           | A few clicks for each failure |
| [API](https://docs.oobeya.io/deployment-analytics/failure-detection-for-change-failure-rate-and-mttr#api)                                           | You use another incident tool or your own scripts                  | A small integration           |

You can use hotfix patterns, New Relic and the manual way together. Oobeya looks for an incident first. If there is none, it looks for a hotfix.

## How It Works

Each deployment has a **Health Status**: **Success**, **Failure** or **Excluded**. A new deployment starts as **Success**. Very large or very old deployments start as **Excluded**: more than 200 pull requests, more than 2,000 commits, or a lead time of more than 24 weeks.

When Oobeya finds a hotfix or an incident, it does not mark the hotfix. It marks the deployment **before** it as **Failure**, and saves the new deployment as the fix.

**Example:** Version 41 is deployed on Monday. On Tuesday, version 42 is deployed with a pull request from the branch `hotfix/login`. Version 41 becomes **Failure**, and version 42 is its fix.

{% hint style="warning" %}
If you update the settings of the pipeline or of the Git analysis, Oobeya calculates the deployments again. Statuses that you set by hand and failures that you sent with the API are lost.
{% endhint %}

## Hotfix Patterns

A hotfix pattern is a word that shows that a change is a fix. You set it for each pipeline:

1. Go to **Coding, Review & Delivery** and open the analysis.
2. Open the **Deployments (DORA)** tab and click **Select a pipeline**.
3. Click the pencil icon next to the pipeline. The **Update Deployment Analytics** window opens.
4. Under **Hotfix Patterns**, select **hotfix**, **incident** or **error**, or type your own.
5. Click **Update Analysis**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FDBZ9drWZKiPvtIeMbCZK%2Fdora-hotfix-patterns.png?alt=media&#x26;token=b4828309-e9b6-4355-ba3a-ab95f7bae187" alt="The Update Deployment Analytics window with three hotfix patterns"><figcaption><p>Hotfix patterns of a pipeline</p></figcaption></figure>

You can also enter the patterns when you create the analysis, in the **Advanced Settings** step.

How a pattern matches:

* Upper and lower case are the same.
* The pattern can be anywhere in the text. `fix` also matches `prefix`, so use a clear word.
* Use `*` for any text in between. `release*hotfix` matches `release-4.2-hotfix`.

An administrator chooses where Oobeya looks, under **Hotfix Detection Type** in **Administration > Coding, Review & Delivery > Deployment Analytics**:

| Type                   | Oobeya looks at                                          |
| ---------------------- | -------------------------------------------------------- |
| **Branch Name**        | The source branch of the pull requests in the deployment |
| **Commit Message**     | The messages of the commits in the deployment            |
| **Pull Request Title** | The titles of the pull requests in the deployment        |

You can select more than one. Select the types and save them once, so that you know which ones are used. The setting is the same for all analyses, and a change applies only to new deployments. Oobeya usually checks the title of the deployment too.

## Incidents from New Relic

1. Add New Relic as a data source.
2. Open the same **Update Deployment Analytics** window, and select **New Relic** as the **Incident Source**.
3. Select the data source and the application, and click **Update Analysis**.

Oobeya checks the time between two deployments. If New Relic has a **critical** incident for the application that was opened and closed in this time, the earlier deployment becomes **Failure**. The name of the incident and a link to it are in the comment.

An incident that is still open when the next deployment runs is not found. Set the status by hand in this case.

## By Hand

<figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FYBts1V1mA9Xdf2gZQrZF%2Fimage.png?alt=media&#x26;token=75c8556d-aa97-484b-b54d-584aa7e3aa30" alt="The Deployment Health Status window with Failure selected, a comment and a Fix Deployment"><figcaption><p>Deployment Health Status</p></figcaption></figure>

1. Open the **Deployments (DORA)** tab of the analysis and go to the **All Deployments** table.
2. Click the gear icon in the **Health Status** column.
3. Select **Failure** and write a comment. The comment is required.
4. Under **Fix Deployment**, select the deployment that fixed the problem. If you leave it empty, Oobeya takes the next deployment with the status **Success**.
5. Click **Save**.

You can also correct a wrong result here. Select **Success** if the deployment was fine, or **Excluded** to leave it out of the metrics, for example for a test run.

## API

There are two ways to use the API:

| You want to                    | Use                                                                                                                                                                                     |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Send your deployments yourself | The [Deployments API](https://docs.oobeya.io/api-reference/deployments). If a deployment is a fix, send it with the type `HOTFIX`. The deployment before it becomes **Failure**.        |
| Send only the failures         | The [Defect Detection API](https://docs.oobeya.io/api-reference/defect-detection). Send the time of the failure and the time of the fix. You can send a failure only after it is fixed. |

If you send only the failures, select **Oobeya APM** as the **Incident Source** of the pipeline. Oobeya then takes the failures only from the API: hotfix patterns and a **Failure** set by hand do not change the metrics. **Excluded** still does. Without **Oobeya APM**, the next analysis removes the failures you sent.

Use only one of the two APIs for a pipeline. Each new deployment that you send removes the failures you sent before. For these deployments, only the type `HOTFIX` marks a failure automatically.

**Oobeya APM** is in the list only when an administrator has activated it on the **Integrations** page.

## Check the Result

After the next analysis, open the **Deployments (DORA)** tab:

* **Deployments Leading To An Incident** lists each failure with its reason, its fix and the time to restore. Point to a reason to read all of it.
* In **All Deployments**, a failed deployment has a red **Failure** status. Click the gear icon to read why.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FiTcehMnYFqnVoEK1oR7q%2Fdora-incidents.png?alt=media&#x26;token=1ff1cb36-caad-46e2-8b82-017a61553f03" alt="The Deployments Leading To An Incident table with the reason of a failure"><figcaption><p>Deployments Leading To An Incident</p></figcaption></figure>

## Common Questions

<details>

<summary>I had a failure, but the rate did not change. Why?</summary>

A failure counts when it is fixed. If there is no later successful deployment, it is not in the numbers yet. Also check the period: the failure counts on the day of the fix.

</details>

<details>

<summary>A normal deployment was marked as Failure. Why?</summary>

The next deployment matched a hotfix pattern. Open the status to see what matched. Then choose a clearer pattern, and set the status back to **Success**.

</details>

<details>

<summary>Two deployments failed one after the other. Why do I see only one failure?</summary>

Oobeya counts them as one failure. The time runs from the first failed deployment to its saved fix, which is normally the next deployment.

</details>

<details>

<summary>Can I use Datadog, PagerDuty or another incident tool?</summary>

Not as an **Incident Source**. Send the failures with the [Defect Detection API](https://docs.oobeya.io/api-reference/defect-detection).

</details>

## Learn More

* [How to Effectively Detect Production Failures](https://oobeya.io/blog/dora-metrics-tracking-how-to-effectively-detect-production-failures/) (blog)
