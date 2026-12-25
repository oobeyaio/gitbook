---
description: See whether the code gets healthier, or whether technical debt builds up.
---

# Code Quality Stage

The **Code Quality** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: is the code getting healthier, or is technical debt building up? The data comes from SonarQube.

The stage is always in the Delivery Pipeline. It is grey when there is no data.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FXMIm235U1jyvMJ3XB8bS%2Fstages-code-quality-stage.png?alt=media&#x26;token=caee5a0e-0ce1-437b-96f5-e8e96c52f330" alt="The Code Quality stage with the Technical Debt tab"><figcaption><p>The Code Quality stage</p></figcaption></figure>

## Before You Start

* [SonarQube](https://docs.oobeya.io/integrations/all-integrations/code-quality-addons/sonarqube-integration) or [SonarQube Cloud](https://docs.oobeya.io/integrations/all-integrations/code-quality-addons/sonarqube-cloud-integration) is connected.
* The projects of the team, with one branch each, are selected under **Code Quality** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).
* The SonarQube accounts of the members are [linked to their profiles](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile), and SonarQube [knows the authors of the code](https://docs.oobeya.io/best-practices/configuring-git-author-tracking-in-sonarqube).

{% hint style="info" %}
Issues and technical debt count only what SonarQube assigns to **members of the team**. The numbers in SonarQube itself are for the whole project, so they are usually higher.
{% endhint %}

## The Figure on the Stage

The stage shows the number of **open issues** today. The color shows the most serious open symptom of the stage: red for critical, amber for a warning, green for none.

## Quality Analytics

The panel has four tabs.

### Technical Debt

Technical debt is the time that SonarQube estimates to fix the open maintainability issues. One day is eight hours.

* **Added Technical Debt** is the debt from issues created in the selected period. **Overall** is all of it up to the end of the period.
* The chart shows how the debt adds up over time.
* The table splits the debt by project. Click a figure to open the issues in SonarQube.

Use the language filter to look at one part of the code.

### Code Quality Issues

This tab counts the open issues in three groups: **Security (Vulnerabilities)**, **Reliability (Bugs)** and **Maintainability (Code Smells)**.

* **New Issues** were created in the selected period. **Overall Issues** are all open issues.
* The rating goes from **A** (best) to **E** (worst). For security and reliability, it depends on the most severe open issue. For maintainability, it depends on the technical debt compared with the size of the code.
* The light is red when there is a blocker or critical issue, and amber when there is a major one.

You can filter by language and by type of issue. In new versions of SonarQube, one issue can belong to more than one group. It then counts in each of them.

### Code Quality

This tab shows the [Total Code Quality Index (TCQI)](https://docs.oobeya.io/quality-analytics/total-code-quality-index-tcqi), one score for the health of the code.

* **Total Code Quality Index** shows the score over the selected period, and its parts: security, reliability, maintainability, unit test coverage, duplication and complexity. Click a part to hide it.
* **TCQI Breakdown** shows the score of each project over the last three months. The line in both charts is your goal.

The score covers whole projects, not only the code of the members. If projects are selected under **TCQI Projects** in the setup, only they count.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F1YUZLCCsRvByKRtQrnlX%2Fstages-code-quality-tcqi.png?alt=media&#x26;token=f091cb22-4430-4944-8bd4-f5e7a09748b2" alt="The Total Code Quality Index of a team"><figcaption><p>The Total Code Quality Index and its parts</p></figcaption></figure>

### Issues & Metrics

This tab shows how the issues change and where they come from.

| Tab                               | What it shows                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Overview**                      | Vulnerabilities, bugs, code smells and security hotspots side by side                               |
| **Security (Vulnerability)**      | Vulnerabilities by severity                                                                         |
| **Reliability (Bugs)**            | Bugs by severity                                                                                    |
| **Maintainability (Code Smells)** | Code smells by severity                                                                             |
| **Metrics**                       | Technical debt, unmapped technical debt, duplications, complexity, unit test coverage and functions |

The issue tabs use the same five columns:

| Column       | Meaning                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **Overall**  | All open issues today.                                                                                                        |
| **Period**   | Issues created in the period that are still open.                                                                             |
| **Added**    | Issues created in the period, open or not.                                                                                    |
| **Resolved** | All issues that were closed up to the end of the period, including the ones closed before it.                                 |
| **Delta**    | The difference between added and resolved. The arrow points up when more issues were resolved, and down when more were added. |

For **security hotspots**, read only **Overall**. SonarQube gives one total for the whole project.

In the tabs by severity you can switch between teams, projects and developers, and between a chart and a table. Developers appear only when individual data is switched on, and only as a table. Critical issues are called **High** here.

**Unmapped Technical Debt** comes from issues without an author, or with an author who is not linked to a profile in Oobeya. If this number is high, link the accounts first. The other numbers are too low until then.

## Limits

* Oobeya reads the results of your SonarQube scans. A project that is not scanned does not change.
* The date range does not change the **Overall** number of issues, which is always from today, and the **Metrics** tab, which always shows the latest scan.
* Units above teams see three tabs: **SonarQube Server Code Quality**, **Issues** and **Metrics**. They combine the teams below.

## What to Look For

| You see                               | Try this                                                 |
| ------------------------------------- | -------------------------------------------------------- |
| **Period** stays high in every period | Fix the issues in new code before you merge it.          |
| A red light for **Security**          | Start with the blocker and critical vulnerabilities.     |
| The debt sits in one project          | Plan time for this project instead of a general cleanup. |

## Related Symptoms

* [S6 - High Technical Debt on Sonar](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s6-high-technical-debt-on-sonar)
* [S7 - High Vulnerabilities on Sonar](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s7-high-vulnerabilities-on-sonar)
* [S8 - High Code Quality Bugs on Sonar](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s8-high-code-quality-bugs-on-sonar)

[S20 - No Recent Code Quality Analysis](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s20-no-recent-code-quality-analysis) tells you that the scans have stopped. If you do not see it here, click **Show all** in the **Symptoms** panel.

## Common Questions

<details>

<summary>The stage is grey. Why?</summary>

No SonarQube project is selected for the team, or the SonarQube accounts of the members are not linked to their profiles. If both are in place, the members have no open issues.

</details>

<details>

<summary>SonarQube shows more issues than Oobeya. Why?</summary>

Oobeya counts only the issues assigned to members of the team. Issues of other people, and issues without an assignee, are left out. Look at **Unmapped Technical Debt** in the **Metrics** tab to see a part of the difference.

</details>

<details>

<summary>Unit test coverage is empty. Why?</summary>

Coverage has its own list in the setup. Open **Code Quality** > **Unit Test Coverage** and click **Suggestions** to copy the projects.

</details>

<details>

<summary>Technical debt is zero, but the TCQI is low. How can that be?</summary>

The TCQI covers whole projects. Technical debt covers only the members of the team. Other people work in the same projects, or the accounts of the members are not linked.

</details>
