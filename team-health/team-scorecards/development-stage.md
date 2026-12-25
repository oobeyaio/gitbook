---
description: >-
  See who builds what, how much of the work is new code, and which pull requests
  wait.
---

# Development Stage

The **Development** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: who builds what, and how much of the work is new code rather than rework?

The stage is always in the Delivery Pipeline. It is grey when the team has no commits in the selected period.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Foo9XyoNErQeakI49qb9v%2Fstages-development-stage.png?alt=media&#x26;token=f566e7a4-d017-4ae8-baee-ac1495c6f3a3" alt="The Development stage with Development Analytics"><figcaption><p>The Development stage</p></figcaption></figure>

## Before You Start

* The repositories of the team have a [Git analysis](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics), and they are selected under **Analyses** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).
* The Git accounts of the members are [linked to their profiles](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile). Work from an account that is not linked does not count for the team.

## The Figure on the Stage

The stage shows the number of **commits** in the selected period and the number of **repositories** they went to.

## Summary

The box at the top puts the numbers into words: the activity in the period, the biggest improvement and the biggest setback compared with three months ago, **Coding Efficiency**, the share of pull requests merged within your goal, and the open symptoms of the stage.

## Development Analytics

This panel shows how the work splits by person, by repository and by type.

| Tab                                     | What it tells you                                                                  |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| **Work Type by Members**                | How much of each member's code is new work, refactoring, help for others or rework |
| **Code Changes by Members**             | Commits and added, edited and deleted lines for each member                        |
| **Coding Efficiency**                   | How the share of code that lasts changes over the last 52 weeks                    |
| **Coding Impact**                       | How large and how complex the changes of each developer are, week by week          |
| **Commit Distribution by Repositories** | Which repositories the team works in, and how many days a week it codes            |

The tabs by member, **Coding Efficiency** and **Coding Impact** appear only when individual data is switched on in your Oobeya. A **Pipeline Analytics** tab can appear too. It shows the success rate and the average duration of Azure DevOps pipelines, and an administrator has to switch it on.

### Read the Work Type

Every changed line belongs to one of four types. The colored bar shows how they split. The limit between old and recent code is three weeks by default.

| Type                    | Meaning                                                                           |
| ----------------------- | --------------------------------------------------------------------------------- |
| **New Work**            | New lines that do not replace old code.                                           |
| **Refactor**            | Changes to code that is older than three weeks.                                   |
| **Help Others**         | Changes to code that another developer wrote less than three weeks ago.           |
| **Code Churn (Rework)** | Code that a developer rewrites or deletes less than three weeks after writing it. |

**Coding Efficiency** is the share of the code that is not churn. **Coding Impact** and **Impact Ratio** show the size and complexity of the changes. An impact ratio of 1x is the average of the active contributors. See [Git Analytics metric definitions](https://docs.oobeya.io/gitwiser-repo-analytics/git-analytics-metric-definitions) and [Coding Impact Score](https://docs.oobeya.io/gitwiser-repo-analytics/git-analytics-metric-definitions/coding-impact-score).

* Click **Statistics** to see the impact and the four types as columns.
* Turn on **Show Count** to see lines instead of percentages.
* Click a name to open the profile of the developer.

If AI coding data is available, the tables also show the AI share, the AI rework and the AI commits.

## Development Activities

This panel lists the work itself: every pull request, commit and file.

| Tab                 | What it lists                                                      |
| ------------------- | ------------------------------------------------------------------ |
| **Pull Requests**   | Pull requests with their status, risks and review times            |
| **Code Changes**    | Commits with the number of changed files and lines                 |
| **Work Type**       | Commits with their efficiency, impact score and four types of work |
| **File Statistics** | Changed files with their language, refactoring and churn           |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F4wdyEtliQ1lYYfG123mJ%2Fstages-development-pull-requests.png?alt=media&#x26;token=85af6ae7-7f35-40bc-a56c-2826ff970c1c" alt="The Pull Requests tab of Development Activities"><figcaption><p>Pull Requests: the times at the top, the risks in the table</p></figcaption></figure>

### Pull Requests

The figures at the top cover the pull requests **opened** in the selected period.

| Figure                   | Meaning                                                                                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Total PRs**            | Pull requests opened in the period.                                                                                                             |
| **Merged PRs**           | How many of them are merged.                                                                                                                    |
| **Coding Time (avg)**    | From the first commit to opening the pull request.                                                                                              |
| **PR Review Time (avg)** | From opening to merging. Pull requests without a review are left out.                                                                           |
| **Time To Merge**        | From the first commit to merging.                                                                                                               |
| **PR Revert Rate**       | The share of merged pull requests that undo an earlier change. Oobeya looks for the word "revert" in the title, the branch and the description. |

The times are averages of the merged pull requests.

The **PR Risks** column marks the ones to look at first:

| Risk          | Meaning                                    |
| ------------- | ------------------------------------------ |
| **Oversized** | The pull request is larger than your goal. |
| **Overdue**   | The coding time is longer than your goal.  |

Use **List PRs by** to choose how a pull request belongs to the team: a member opened it, merged it, committed to it, approved it, reviewed it or commented on it. The choice changes this table and the figures above it. Oobeya remembers it on this browser.

If a merged pull request distorts the averages, for example a large automatic change, click **Exclude**. It stays in the list and in the totals, but not in the averages. Click **Include** to bring it back.

## Limits

* The date range at the top of the page sets the period. **Coding Efficiency** and **Coding Impact** are the exception: they always show the last 52 weeks.
* Members with a role that your administrator has excluded from the metrics do not count.
* Files and commits that match your [exclusions](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/git-analytics-exclusions) do not count.
* Units above teams also see tabs by team. They do not see **Coding Efficiency**, **Coding Impact** and the **Development Activities** panel. Open the scorecard of a team to see its pull requests.

## What to Look For

| You see                                         | Try this                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------- |
| Churn goes up for the whole team                | Check whether the requirements are clear before the work starts.          |
| One member has a much higher impact than others | Share the knowledge and the load. The team depends on one person.         |
| A long **PR Review Time**                       | Agree on a time for reviews, and make pull requests smaller.              |
| Almost no **Help Others**                       | Review and pair more often, so that more than one person knows each part. |

## Related Symptoms

* [S1 - Recurring High Rework Rate](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s1-recurring-high-rework-rate)
* [S2 - Recurring High Cognitive Load](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s2-recurring-high-cognitive-load)
* [S3 - High Weekend Activity](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s3-high-weekend-activity)
* [S4 - High Code Review Time](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s4-high-code-review-time)
* [S5 - Insufficient Code Review Time](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s5-insufficient-code-review-time)
* [S9 - Unreviewed Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s9-unreviewed-pull-requests)
* [S10 - Lightning Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s10-lightning-pull-requests)
* [S11 - Oversize Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s11-oversize-pull-requests)

[S17 - No Recent VCS Data](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s17-no-recent-vcs-data) tells you that the data behind this stage has stopped. If you do not see it here, click **Show all** in the **Symptoms** panel.

## Common Questions

<details>

<summary>The stage is grey. Why?</summary>

The team has no commits in the period. Check that the repositories are selected in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard), and that the Git accounts of the members are linked to their profiles. Then try a longer period.

</details>

<details>

<summary>A member committed, but is not in the table. Why?</summary>

The Git account is not linked to the profile, the repository is not in the setup of the team, or the role of the member is excluded from the metrics.

</details>

<details>

<summary>I do not see names, the tabs by member or Coding Efficiency. Why?</summary>

Individual data is switched off in your Oobeya. The other figures stay the same.

</details>

<details>

<summary>I changed the dates, but Coding Efficiency did not change. Why?</summary>

**Coding Efficiency** and **Coding Impact** always show the last 52 weeks, so that you can see the direction.

</details>

<details>

<summary>A pull request merged this week is missing. Why?</summary>

The list goes by the date on which a pull request was opened. Choose a period that includes that date.

</details>
