# Projects & Boards - Metric Definitions

This page explains how the **Projects & Boards** metrics are calculated. For the full list of metrics, see [Projects & Boards metrics](https://docs.oobeya.io/getting-started/metrics/project-analytics). To see where they appear, read [Board Overview](https://docs.oobeya.io/project-analytics/project-analytics/board-overview) and [Sprint Reports](https://docs.oobeya.io/project-analytics/project-analytics/sprint-reports).

{% hint style="info" %}
Use these metrics to find signals in your planning, development, and delivery processes. Do not use them as targets for teams. Oobeya also uses them to detect [Symptoms](https://docs.oobeya.io/getting-started/metrics/engineering-insights-and-symptoms).
{% endhint %}

### Sprint Work

**Board Trends** and **Sprint Review** use almost the same names. The **Last 8 Sprints** table, at the bottom of Board Trends, uses other names for the same work.

| Board Trends and Sprint Review                        | Last 8 Sprints                 | Definition                                                                                                                                                                    |
| ----------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Committed** (Sprint Review: **Committed at Start**) | **Planned**                    | Work items in the sprint at the planning cut-off. Items that are moved out of the sprint later still count. In the Last 8 Sprints table, deleted items count only as Dropped. |
| **Added After Start**                                 | **Pulled in Extra**            | Work items added to the sprint after the planning cut-off.                                                                                                                    |
| **Removed**                                           | **Dropped**                    | Work items taken out of the sprint after the planning cut-off. Added items also count if they are taken out before the sprint ends.                                           |
| -                                                     | **End of Sprint**              | All work items in the sprint at its end, done or not. Removed items do not count.                                                                                             |
| **Delivered**                                         | **Done**                       | Work items completed by the end of the sprint.                                                                                                                                |
| **Delivered · Committed** (Board Trends)              | **Done Planned**               | Planned work items completed by the end of the sprint.                                                                                                                        |
| **Delivered · Added** (Board Trends)                  | -                              | Added work items completed by the end of the sprint. The formulas below call it Done Pulled in Extra.                                                                         |
| **Carried Over**                                      | **Unfinished**                 | Work items in the sprint at its end that are not done: `End of Sprint - Done`.                                                                                                |
| -                                                     | **Unfinished Planned**         | Planned work items that were not completed in the sprint: `Planned - Done Planned`. Dropped items count too.                                                                  |
| -                                                     | **Unfinished Pulled in Extra** | Added work items still in the sprint at its end that are not done.                                                                                                            |
| **Reopened**                                          | -                              | Work items that went back from a done state during the sprint.                                                                                                                |

The **Planning Cut-off Date** row of the table shows the cut-off of each sprint.

On Scrum boards, select **Items** or **Effort** at the top of the page to change the unit. With **Effort**, the table shows the total effort of the same work items, for example **Planned Effort**, **Effort Pulled in Extra**, or **Effort Dropped**.

### Sprint Rates

The **Last 8 Sprints** table shows these rates for each sprint, in percent. With **Effort**, the same formulas use effort instead of the number of items, and the names change: **Predictability Effort**, **Productivity Effort**, **Churn Effort**, **Buffer Effort Rate**, and **Delivered Effort Rate**.

| Metric                   | Formula                                                              | What it tells you                                                |
| ------------------------ | -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Predictability**       | `Done Planned / Planned × 100`                                       | How much of the plan was delivered.                              |
| **Productivity**         | `(Done Planned + Done Pulled in Extra) / Planned × 100`              | All delivered work compared with the plan. It can be above 100%. |
| **Churn**                | `Done Pulled in Extra / (Done Planned + Done Pulled in Extra) × 100` | How much of the delivered work was not in the plan.              |
| **Buffer Count Rate**    | `Pulled in Extra / Planned × 100`                                    | How much work was added compared with the plan.                  |
| **Delivered Count Rate** | `Done / End of Sprint × 100`                                         | How much of the sprint was delivered.                            |

### Board Trends

These values use the completed sprints in the selected period. Predictability uses at most the last 8 of them.

| Metric                         | Definition                                                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Predictability**             | `Done Planned / Planned × 100`, with the totals of the sprints that started with a commitment. Sprints with no commitment are left out. |
| **Delivery Rate**              | `Done / End of Sprint × 100`, with the totals of all completed sprints.                                                                 |
| **Velocity (Items / Sprint)**  | Delivered items divided by the number of sprints.                                                                                       |
| **Velocity (Effort / Sprint)** | Delivered effort divided by the number of sprints.                                                                                      |

### Flow Times

Flow times use completed work items only.

| Metric                           | Definition                                                                                                                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lead Time**                    | Average time from creation to done.                                                                                                                                                 |
| **Cycle Time**                   | Average time from the first In Progress state to done. Items that went to done without an In Progress state are left out.                                                           |
| **Pickup Time**                  | Average time from creation to the start point of Actual Reaction Time. It is not measured when that start point is the creation date.                                               |
| **Actual Reaction Time**         | Average time from the start point to the first In Progress state. You choose the start point in the board settings: the sprint start date, the creation date, or a reference state. |
| **Time in States**               | Average time in a state divided by the sum of the averages of all states before done.                                                                                               |
| **Delivery Pace (Items / Week)** | Completed items divided by the working weeks in the period. For Kanban boards.                                                                                                      |

### Backlog

| Metric                    | Definition                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Backlog Size**          | Work items of the board that are not done. Work in progress is included. For Scrum boards.           |
| **Backlog Age**           | The longest time since the last status change of an item that is not done.                           |
| **Open Bugs**             | Bugs that are not done.                                                                              |
| **Removed from a Sprint** | Items that are not done and were taken out of a sprint. Not shown for GitHub boards.                 |
| **Sprints to Complete**   | Backlog Size divided by Velocity (Items / Sprint). For Scrum boards.                                 |
| **Backlog Runway**        | **Open in Backlog** (all items that are not done) divided by **Closed per Week**. For Kanban boards. |

### Board Settings That Change These Values

You set these in the board analysis. See [Starting a Board Analysis](https://docs.oobeya.io/project-analytics/project-analytics/starting-an-agile-board-analysis).

| Setting                                                                    | Effect                                                                                                                                                                                                                                                               |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ignore sprint scope changes made on planning day** and **Planning Days** | They set the **planning cut-off**. By default, it is the start of the sprint. When the setting is on, it is the end of the last planning day. Work items added or removed after the cut-off count as Pulled in Extra or Dropped. For Jira and Azure DevOps boards.   |
| **Sprint Changeover Days**                                                 | Items done in this number of days after the sprint ends still count as done in that sprint, if they were not moved to the next sprint. Unfinished items moved to the next sprint on the last day count as Unfinished, not Dropped. For Jira and Azure DevOps boards. |
| **Method for Actual Reaction Time**                                        | The start point of Actual Reaction Time: **From Sprint Start Date**, **From Work Item Creation Date**, or **From a Reference State**.                                                                                                                                |
| **Effort Field** (GitHub: **Effort**)                                      | The field that all effort values use.                                                                                                                                                                                                                                |

{% hint style="info" %}
GitHub does not keep sprint history. On GitHub boards, values that need the sprint plan are not shown, for example Committed, Added After Start, Removed, and Predictability. See [GitHub boards](https://docs.oobeya.io/project-analytics/project-analytics#github-boards).
{% endhint %}
