---
description: See how well the tests catch problems before they reach users.
---

# Test Stage

The **Test** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: do the tests catch problems before they reach users? It brings manual tests, automated tests and the bugs they found together.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Ffg3VFf9HwuwCphd9OsPT%2Fstages-test-stage.png?alt=media&#x26;token=6b7fba3c-a13b-4e33-9f83-d4a21413d6c1" alt="The Test stage with the Efficiency tab"><figcaption><p>The Test stage</p></figcaption></figure>

## When the Stage Appears

The stage appears when test projects or automation coverage modules are selected under **Testing** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard), or when the team uses **Analysis Efficiency**.

Before that, an administrator does three things:

1. Connects a test tool: [Xray](https://docs.oobeya.io/integrations/all-integrations/code-quality-addons/xray-integration) or [Zephyr](https://docs.oobeya.io/integrations/all-integrations/test-addons/zephyr-integration). You can also send the results of automated tests with the [API](https://docs.oobeya.io/api-reference/external-test-data).
2. Creates a test analysis in **Test Management**.
3. Matches the team names in the test tool with the teams in Oobeya.

{% hint style="warning" %}
Step 3 is easy to miss. Without it, Oobeya does not know which tests belong to the team, and the numbers stay at zero.
{% endhint %}

## The Figure on the Stage

The stage shows the number of **test cases created** in the selected period. The label below it says "runs in period", but the number does not count test runs. Automated tests sent with the API are not in it.

## Test Analytics

| Tab                                 | What it shows                                                        |
| ----------------------------------- | -------------------------------------------------------------------- |
| **Efficiency**                      | Test counts, success rates, times and bugs                           |
| **KPIs**                            | Six key figures, compared with your goals                            |
| **KPIs Project Distribution**       | The same key figures for each test project                           |
| **Efficiency Project Distribution** | The efficiency figures for each test project                         |
| **Coverage Project Distribution**   | How much of the code automated tests cover, for each software module |

### Efficiency

Each card shows the selected period, and the overall value below it.

* **Manual Overview** covers tests that people run: the number of tests, the success rate, the execution time, the UAT duration, the bugs and how fast they were resolved.
* **Automation Overview** covers automated tests: created and executed scenarios, success rate, execution time, bugs, escaped defects and coverage.
* **Failure Reason Distribution** shows the most common reasons behind the bugs of the period.

The success rate of manual tests is the share of passed runs among the passed and failed runs. Aborted runs do not count.

### KPIs

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FC2TluBF0vUJ1B3oV8svc%2Fstages-test-kpis-cropped.png?alt=media&#x26;token=7d0307d7-ce42-48b6-8fe4-1b97db4ddf7f" alt="The KPIs tab with green and red figures"><figcaption><p>KPIs: green meets the goal, red does not</p></figcaption></figure>

| Figure                             | How it is calculated                                                                                                                                     | Good is |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| **Test Efficiency Rate**           | Bugs found by tests, as a percentage of these bugs and the defects found in user acceptance testing (UAT). It is 0% when the tests found no bugs.        | High    |
| **Escaped Defects (Leakage) Rate** | Defects found after release, as a percentage of all bugs and defects. These defects come from the API, and count in the period in which they were fixed. | Low     |
| **Automation Coverage Rate**       | Lines covered by automated tests, as a percentage of all lines                                                                                           | High    |
| **Automation Success Rate**        | Passed automated executions, as a percentage of all automated executions                                                                                 | High    |
| **Automation Execution Time**      | The total time of the automated executions                                                                                                               | -       |
| **Manual Execution Time**          | The total time of the manual runs                                                                                                                        | -       |

Green means that the figure meets the goal. Red means that it does not. For the two execution times, read the time itself, not the color: a short time can be red.

Click **Thresholds** to set goals for the team. The **Team** and **Global** switch compares the figures with the goals of the team or with the global goals. If the team has no goals of its own, Oobeya uses the global goals.

## Analysis Efficiency

This panel looks at the work before the test: how well requests are analyzed and accepted. It appears only for teams that use the Analysis Efficiency module.

| Figure                 | Meaning                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **UAT Success Rate**   | Approvals in user acceptance testing, compared with rejections.                                         |
| **Complexity Score**   | The complexity scores of the finished work items, added together. More work items give a higher number. |
| **Request Maturation** | The average time to prepare a request before the work starts.                                           |
| **Request Returns**    | How often requests were sent back for a correction or an explanation.                                   |
| **Review & Support**   | The average effort for finished review and support tasks.                                               |

**Team Distribution** shows the team, and **Member Distribution** shows its members.

## Limits

* The date range at the top of the page sets the period. **Overall** values ignore it.
* The **KPIs** need at least one test project that is linked to a project with user acceptance testing, or that gets its results through the API.
* If all test projects of the team are in Zephyr, you do not see the UAT duration and the failure reasons.
* Units above teams see one row for each team below.

## What to Look For

| You see                                              | Try this                                                           |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| Low **Test Efficiency Rate**                         | Users find the bugs in UAT. Add tests for the cases they reported. |
| **Escaped Defects** go up                            | Look at the areas behind the defects and at their coverage.        |
| High coverage, but a low **Automation Success Rate** | Repair unstable tests first. People ignore tests that often fail.  |

## Related Symptoms

No symptom measures the test numbers. [S16 - Unused Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s16-unused-data-sources) can appear here when test tools are connected but the team uses none of them.

## Common Questions

<details>

<summary>I do not see the stage. Why?</summary>

Nothing is selected under **Testing** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. **Testing** appears there only when Xray is connected, or when a test project gets its results through the API.

</details>

<details>

<summary>The numbers are zero, but the team tests every day. Why?</summary>

The team name in the test tool is probably not matched with the team in Oobeya. Ask your administrator to match them in **Test Management**.

</details>

<details>

<summary>Does the figure on the stage count test runs?</summary>

No. It counts the test cases created in the period. A team that runs the same tests again and again can show zero. Open the **Efficiency** tab to see the runs.

</details>

<details>

<summary>The KPIs tab is empty. Why?</summary>

No test project of the team is linked to a project with user acceptance testing, and none gets its results through the API.

</details>
