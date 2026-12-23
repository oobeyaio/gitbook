---
description: >-
  This guide explains how to start a board analysis in Projects & Boards using
  an existing Agile data source.
---

# Starting a Board Analysis

**Step 0 – Create a New Analysis**

To start a board analysis:

1. Open **Analytics** from the left-hand menu.
2. Select **Projects & Boards**.
3. Click **+ Analysis** in the top-right corner.
4. Select your project management tool: Azure DevOps, GitHub, Jira, or ServiceNow.

This opens the board analysis wizard.

<figure><img src="../../.gitbook/assets/pb-board-list.png" alt=""><figcaption></figcaption></figure>

***

**Step 1 – General Settings**

In this step, you define the main context of the analysis.

**Required fields**

* **Data Source**: Select one of the previously configured Agile data sources\
  _(e.g. Jira Cloud, Jira Data Center, Azure DevOps, GitHub, ServiceNow)_
* **Board**: Select the Agile board to analyze. For Azure DevOps, select the Project and the Team instead
* **Board Type**: Scrum or Kanban

{% hint style="info" %}
For GitHub, select a GitHub Projects board. Scrum sprints come from the **Iteration** field of the project. See [GitHub boards](https://docs.oobeya.io/project-analytics/project-analytics#github-boards) for the metrics that are not available.
{% endhint %}

**Optional fields**

* **Area:** For Azure DevOps boards, select one or more Areas. If no Area is selected, all Areas will be included in the calculations.
* **Product Owner**: Select the responsible Product Owner
* **Scrum Master**: Select the Scrum Master
* **Oobeya Team(s)**: Associate one or more teams with this analysis
* **Analysis Date Range**: Time period to analyze (default: Last 24 Months)

Click **Next** to continue.

<figure><img src="../../.gitbook/assets/pb-wizard-general.png" alt=""><figcaption></figcaption></figure>

***

**Step 2 – State Mapping**

Map workflow states to Oobeya’s standard flow categories. By default, Oobeya automatically maps states using the selected board’s workflow configuration.

**Required mappings**

* **To Do**: States representing work that has not started\
  _(e.g. Backlog, To Do, Open, Analysis, Blocked)_
* **In Progress**: States representing active work\
  _(e.g. Development, Code Review)_
* **Done**: Final states\
  _(e.g. Done, Cancelled)_

**Additional settings**

* **Method for Actual Reaction Time**\
  Defines when the reaction time calculation starts (e.g. _From Work Item Creation Date_).
* **Flow Efficiency – Active States**\
  Select the In Progress states that should be considered in Cycle Time and Flow Efficiency calculations. If no state is selected, all In Progress states will be included by default.

Click **Next** to continue.

<figure><img src="../../.gitbook/assets/pb-wizard-state-mapping.png" alt=""><figcaption></figcaption></figure>

***

**Step 3 – Field Mapping**

Configure how effort and sprint planning behavior are interpreted.

**Required**

* **Effort Field**: Field used to calculate effort\
  _(commonly Story Points)_

**Optional**

* **Ignore sprint scope changes made on planning day**\
  Excludes scope changes occurring on the sprint planning day.
* **Planning Days**\
  Number of days considered as sprint planning (default: 1).
* **Sprint Changeover Days**\
  Number of days after a sprint ends during which finished items still count as Completed in that sprint, from 0 to 5 (default: 0). Available for Jira and Azure DevOps boards.

{% hint style="info" %}
Use **Sprint Changeover Days** if your team closes its last items a day or two after the sprint ends.

* The days are calendar days. With 2 days, a sprint completed on a Friday includes the items done until the end of Sunday. In Jira, the days start when you complete the sprint.
* An item must still be in the sprint when it is done. If it is already in the next sprint, it counts there. In Jira, this includes the open items that you move to the next sprint when you complete the sprint.
* With 1 day or more, unfinished items that move straight to the next sprint on the last day count as Incomplete, not Removed.
* If you change this setting on an existing board, Oobeya calculates the past sprints again.
{% endhint %}

Click **Next** to proceed.

<figure><img src="../../.gitbook/assets/pb-wizard-field-mapping.png" alt=""><figcaption></figcaption></figure>

***

**Step 4 – Finish**

Review the configuration and complete the setup. Once finished, Oobeya starts analyzing historical data for the selected board and date range.
