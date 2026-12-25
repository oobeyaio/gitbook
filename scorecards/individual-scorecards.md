---
description: >-
  See your own code, quality and commits in one place, and find what to improve
  next.
---

# Developer Scorecard

The Developer Scorecard shows the work of one person: how much of the code lasts, how large the changes are, and which quality issues are still open. It is a mirror, not a ranking. Compare the figures with your own past, and use them to start a conversation.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FoaoUdMiOY6SVFwzeaaFX%2Fdeveloper-scorecard.png?alt=media&#x26;token=09cc147e-74ee-4148-bff7-a686961dca0a" alt="The top of a Developer Scorecard with the profile, four figures and the Work Type tab"><figcaption><p>The Developer Scorecard</p></figcaption></figure>

## Before You Start

* **The feature is on.** An administrator switches on **Individual Scorecard** under **Administration** > **Feature Management**. When it is off, nobody can open a Developer Scorecard.
* **The accounts are linked.** Oobeya finds the work through the accounts in the profile. Add every Git username and email that the person uses. See [Adding Related Accounts](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile).
* **The repositories are analyzed.** The Git figures come from repositories that have a [Git analysis](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics).
* **The SonarQube projects are analyzed.** Technical debt and quality issues come from projects that have an analysis in **Quality Analytics**. SonarQube also has to know who wrote the code. See [Configuring Git Author Tracking in SonarQube](https://docs.oobeya.io/best-practices/configuring-git-author-tracking-in-sonarqube).

You do not create a Developer Scorecard. Every profile has one.

## Open a Developer Scorecard

* **Your own:** click **My Scorecard** on the Home page. If your administrator limits the access by role, use **Profile** in the left menu.
* **Someone else's:** click the name of the person, for example in **Team Health** or in a Team Scorecard.

| Who             | Can open                                                         |
| --------------- | ---------------------------------------------------------------- |
| Everyone        | Their own scorecard                                              |
| Leads of a team | The scorecards of the people in that team and the teams below it |
| Administrators  | All scorecards                                                   |

An administrator can also give a role the permission to see all scorecards.

## The Top of the Page

* **The arrow next to the name** opens the scorecard of another person in your teams. Leads, managers and administrators have it. For a person in a team below yours, click the name in **Team Health**.
* **The date range** sets the period. It starts with the last 90 days. Oobeya remembers your choice in this browser and uses it on other pages too.
* **Update** opens the profile. On your own scorecard you see your teams, role and accounts there. Only your lead or an administrator can change them.
* **The Excel button** > **Developer Commit List** opens a window. Click **Generate New Report**, wait until the report is in the list, and download it.

The box on the left shows the role, the teams, the linked accounts, the repositories and the tags. Point at the number under **Accounts** to see which accounts are linked. Click the number under **Repositories** to see how the commits split.

## The Four Figures

Click a figure to open its tab below.

| Figure                        | What it tells you                                                                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Added Technical Debt**      | The time it takes to fix the code smells that were added in the period and are still open. **Overall** is the time for all open code smells up to the end of the period. |
| **Code Quality Issues**       | The SonarQube issues that were created in the period and are still open. **Overall** is the number of all open issues.                                                   |
| **Coding Efficiency**         | The share of the code that is not rework. The line below it compares the person with their own previous period of the same length, not with other people.                |
| **Total Coding Impact Score** | The size and complexity of all changes in the period. A high score is not good or bad by itself.                                                                         |

One day of technical debt is eight hours of work.

## Read the Work Type

Every changed line belongs to one of four types.

| Type                    | Meaning                                                                           |
| ----------------------- | --------------------------------------------------------------------------------- |
| **New Work**            | New lines that do not replace old code.                                           |
| **Refactor**            | Changes to code that is older than three weeks.                                   |
| **Help Others**         | Changes to code that another developer wrote less than three weeks ago.           |
| **Code Churn (Rework)** | Code that a developer rewrites or deletes less than three weeks after writing it. |

Three weeks is the default. An administrator can change it.

The thin mark on each bar is the average of your company over the last year. It helps you read the bar. It is not a target: a person who starts a new service and a person who looks after an old one have different bars.

Some churn is normal, because people try things out. Look at it when it stays high. To check, choose a short period, for example two weeks, and compare it with the weeks before.

## The Other Tabs

| Tab                     | What it shows                                                                                                              |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Code Changes**        | Added, edited and deleted lines. If AI coding data is available, also the lines written by AI.                             |
| **Coding Efficiency**   | How the efficiency develops over the last 52 weeks. Each point covers all weeks up to that date, so the line moves slowly. |
| **Coding Impact**       | The impact week by week, over the last 52 weeks                                                                            |
| **Commit Distribution** | The number of repositories and commits, the coding days per week, and the share of each repository                         |
| **Technical Debt**      | The debt in each SonarQube project                                                                                         |
| **Code Quality Issues** | Bugs, vulnerabilities and code smells, in the period and overall                                                           |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FxMG6auKYrdnq0sxtQHll%2Fdeveloper-scorecard-commit-distribution.png?alt=media&#x26;token=ac5a59da-2416-4ba7-8a7d-7530cbcbcc7c" alt="The Commit Distribution tab with three repositories"><figcaption><p>Commit Distribution: where the commits go</p></figcaption></figure>

## Contributions Graph

Each square is a day, and a darker square means more commits. The graph always shows the last year. The dates at the top of the page do not change it.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FKjXv0OD7Ag5pOWyWee1Q%2Fdeveloper-scorecard-contributions.png?alt=media&#x26;token=de943e0b-8a43-438f-883d-e1765e1f664e" alt="The Contributions Graph over one year"><figcaption><p>The Contributions Graph</p></figcaption></figure>

Use it to see the rhythm: long breaks, busy weeks and work at the weekend. An empty day is not a day without work. Reviews, meetings and design do not appear here.

The graph is there only when the person on the scorecard has one of the chosen company roles. The default is Developer and Team Lead. An administrator can change this in **Administration** > **Title & Tags** > **Contribution Calendar Roles**.

## Development Activities

This panel lists the work behind the figures.

| Tab                 | What it lists                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Code Changes**    | Commits with the number of changed files and lines. If AI coding data is available, also the lines written by people and by AI. |
| **Work Type**       | Commits with their efficiency, impact score and four types of work                                                              |
| **File Activities** | Changed files with their language, refactoring and churn                                                                        |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FVXAGNfzIP6gkhOBkxio9%2Fdeveloper-scorecard-activities.png?alt=media&#x26;token=5f302397-c7da-408f-86e5-6f7f5b1153b6" alt="The Code Changes tab with a list of commits"><figcaption><p>Development Activities: every commit in the period</p></figcaption></figure>

If a figure surprises you, start here. Sort **Work Type** by impact or churn to find the commits behind it. The **Excluded** column shows commits that do not count in the metrics, for example a large automatic change. See [Git Analytics Exclusions](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/git-analytics-exclusions).

Pull requests are not on this page. You find them in the [Development stage](https://docs.oobeya.io/team-health/team-scorecards/development-stage) of the Team Scorecard.

Below this panel you can also see **Test Details**, if Oobeya reads tests from Xray, and the analysis efficiency panel, if your administrator has switched it on.

## What to Look For

| You see                                | Try this                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| Churn stays high for several weeks     | Check whether the requirements are clear before you start. Ask for an early review.     |
| Technical debt goes up in every period | Open the **Technical Debt** tab, and fix the project with the most added debt first.    |
| The impact is much higher than usual   | Ask whether the workload is right. Share the work or split the task.                    |
| Commits go to many repositories        | Agree with your lead on fewer topics at the same time.                                  |
| Almost no **Help Others**              | This is often normal. If you are the only one who knows a part, show it to a colleague. |
| Many dark squares at the weekend       | Talk about the workload in your next one-to-one.                                        |

## For Team Leads

* Start with the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards). Most problems belong to the way the team works, not to one person.
* Look at the scorecard together with the person. Ask what is behind a figure before you draw a conclusion.
* Do not compare people by commits, lines or impact. Roles, projects and tasks are different, and these figures are easy to raise without better work.

## Common Questions

<details>

<summary>The figures are empty. Why?</summary>

There are three common reasons: the Git account is not linked to the profile, the repository has no Git analysis, or there are no commits in the period.

If only some tabs are empty, for example **Work Type** and **Commit Distribution**, your administrator has probably excluded the role of the person from the metrics.

</details>

<details>

<summary>I committed, but some commits are missing. Why?</summary>

You probably used another email address or username for them. Point at the number under **Accounts** to see the linked accounts, and ask your lead or an administrator to add the missing one.

</details>

<details>

<summary>The Git figures are there, but the quality figures are empty. Why?</summary>

There are three common reasons: SonarQube is not connected, the project has no analysis in **Quality Analytics**, or SonarQube does not know the author. The author has to be one of the accounts in the profile.

</details>

<details>

<summary>I do not see My Scorecard, or I cannot click a name. Why?</summary>

**Individual Scorecard** is switched off in your Oobeya, or your user is not linked to a profile. You can click a name only if you may open the scorecard of that person. Ask your administrator.

</details>

<details>

<summary>A commit has no work type. Why?</summary>

Oobeya marks a commit as **SKIPPED** when it has too many lines, a very large file or a binary file. Only its added and deleted lines are shown.

</details>

<details>

<summary>I changed the dates, but the graph did not change. Why?</summary>

The Contributions Graph always shows the last year. **Coding Efficiency** and **Coding Impact** always show the last 52 weeks.

</details>

## Related Pages

* [Adding A Profile](https://docs.oobeya.io/scorecards/adding-a-profile)
* [Merging Contributor Accounts](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/merging-contributor-accounts)
* [Git Analytics metric definitions](https://docs.oobeya.io/gitwiser-repo-analytics/git-analytics-metric-definitions)
* [Coding Impact Score](https://docs.oobeya.io/gitwiser-repo-analytics/git-analytics-metric-definitions/coding-impact-score)
* [Development Stage](https://docs.oobeya.io/team-health/team-scorecards/development-stage)
* [Oobeya MCP](https://docs.oobeya.io/mcp/oobeya-mcp): ask about your own work from your AI tool
