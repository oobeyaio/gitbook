---
description: >-
  Board health, flow, sprint, backlog, and work-mix metrics from Jira, Azure
  Boards, GitHub Projects, and other project management tools.
---

# Projects & Boards

Projects & Boards analyzes work items from Jira, Azure Boards, GitHub Projects, and other project management tools. Depending on the board, metrics are calculated by work-item count, effort, story points, or time estimation.

To see where each metric appears, read [Board Overview](https://docs.oobeya.io/project-analytics/project-analytics/board-overview) and [Sprint Reports](https://docs.oobeya.io/project-analytics/project-analytics/sprint-reports). For the formulas, see [Projects & Boards - Metric Definitions](https://docs.oobeya.io/project-analytics/project-analytics-metric-definitions).

### Board Health

Every board opens with a status that sums up the selected period.

| Output           | What it means                                                                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Board Health** | **On Track**, **Watch**, or **Needs Attention**, with the reasons. Scrum boards are judged by delivered commitments, carried over work, and scope changes. Kanban boards are judged by output and Cycle Time against the previous period. |
| **Data Gaps**    | What the numbers cannot see, such as items with no effort, items with no assignee, or statuses with no mapping.                                                                                                                           |

### Board-Level Metrics

| Metric                           | What it measures                                                                                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Predictability (%)**           | Committed work that was done, divided by committed work, over the sprints that started with a commitment. Uses at most the last 8 completed sprints of the period. |
| **Delivery Rate (%)**            | Delivered work divided by all work in the sprints.                                                                                                                 |
| **Velocity (Items / Sprint)**    | Average number of work items delivered per sprint.                                                                                                                 |
| **Velocity (Effort / Sprint)**   | Average effort delivered per sprint.                                                                                                                               |
| **Delivery Pace (Items / Week)** | Average number of work items completed per working week. Also called Throughput.                                                                                   |
| **Lead Time**                    | Average time from work-item creation to done.                                                                                                                      |
| **Cycle Time**                   | Average time from the first In Progress state to done.                                                                                                             |
| **Completed Sprints**            | Number of sprints started and completed during the selected period.                                                                                                |
| **Completed Work Items**         | Number of work items completed during the selected period.                                                                                                         |

### Flow and Reaction Time Metrics

| Metric                     | What it measures                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Pickup Time**            | Average time from creation to the start point of Actual Reaction Time.                                                                |
| **Actual Reaction Time**   | Average time from the configured start point (sprint start date, creation date, or a reference state) to the first In Progress state. |
| **Total Reaction Time**    | Average time from creation to the first work state: Pickup Time plus Actual Reaction Time.                                            |
| **Time in States**         | Share of time that work items spent in each workflow state.                                                                           |
| **Working Time (%)**       | Share of the time in which work items were in a working state.                                                                        |
| **Queued Time (%)**        | Share of the time in which work items waited in a queue.                                                                              |
| **Lead Time Breakdown**    | Lead Time split into reaction, development, waiting, and other configured phases.                                                     |
| **Lead Time Distribution** | Lead Time of the fastest and slowest items, including items that were closed without being worked on.                                 |
| **Backflow**               | Number of times that items moved back in the workflow, for example from Test to Development.                                          |

### Sprint Planning Metrics

A work item counts as planned when it is in the sprint at the planning cut-off date. Board Trends and Sprint Review use shorter names for the same values:

| Metric                         | On the board pages            | What it measures                                             |
| ------------------------------ | ----------------------------- | ------------------------------------------------------------ |
| **Planned**                    | Committed, Committed at Start | Work items in the sprint at the planning cut-off date.       |
| **Pulled in Extra**            | Added After Start             | Work items added after the cut-off date.                     |
| **Dropped**                    | Removed                       | Work items removed from the sprint after the cut-off date.   |
| **Done**                       | Delivered                     | Work items completed by the end of the sprint.               |
| **Done Planned**               | Delivered · Committed         | Planned work items completed by the end of the sprint.       |
| **Done Pulled in Extra**       | Delivered · Added             | Added work items completed by the end of the sprint.         |
| **Unfinished**                 | Carried Over                  | Work items that were not done when the sprint ended.         |
| **Unfinished Planned**         | -                             | Planned work items that were not done when the sprint ended. |
| **Unfinished Pulled in Extra** | -                             | Added work items that were not done when the sprint ended.   |
| **End of Sprint**              | -                             | All work items in the sprint at its end, done or not.        |

Each of these metrics is also available by effort, for example **Planned Effort** or **Effort Dropped**.

{% hint style="info" %}
**Sprint Changeover Days** gives a team 0 to 5 days after the end of a sprint to close its last items. Items done in that time count as completed in that sprint. With 1 day or more, unfinished items that move to the next sprint on the last day count as Incomplete, not Removed. The setting is available for Jira and Azure DevOps boards, and the default is 0.
{% endhint %}

### Sprint Performance Metrics

| Metric                           | What it measures                                                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Predictability (%)**           | `Done Planned / Planned × 100`                                                                                                                                                 |
| **Productivity (%)**             | `(Done Planned + Done Pulled in Extra) / Planned × 100`. It can be above 100%.                                                                                                 |
| **Churn (%)**                    | `Done Pulled in Extra / (Done Planned + Done Pulled in Extra) × 100`                                                                                                           |
| **Sprint Delivery Rate (%)**     | Done work divided by all work at the end of the sprint, by count or effort.                                                                                                    |
| **Sprint Planning Accuracy (%)** | Done work divided by planned work, by count or effort.                                                                                                                         |
| **Sprint Result**                | **Delivered as Planned** (90% or more delivered), **Partially Delivered** (60-89%), or **Missed** (under 60%). A running sprint shows **On Track**, **Watch**, or **At Risk**. |
| **Scope Stability**              | Work added and removed after the sprint start.                                                                                                                                 |
| **Reopened**                     | Work items reopened during the sprint.                                                                                                                                         |
| **Chronic Carry-Over**           | Items that were carried over two or more times.                                                                                                                                |
| **Burndown**                     | Remaining work per day against the ideal line.                                                                                                                                 |
| **Estimated / Actual Effort**    | Estimated effort compared with the time spent, per sprint.                                                                                                                     |

### Backlog and Work in Progress Metrics

| Metric                     | What it measures                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| **Backlog Size**           | Work items of the board that are not done, with the work in progress.                       |
| **Backlog Age**            | The longest time since the last status change of an item that is not done.                  |
| **Open Bugs**              | Bugs that are not done.                                                                     |
| **Removed from a Sprint**  | Items taken out of a sprint after it started.                                               |
| **Sprints to Complete**    | Backlog Size divided by the average velocity. For Scrum boards.                             |
| **Backlog Runway**         | Time to clear all items that are not done, at the current Delivery Pace. For Kanban boards. |
| **Work in Progress**       | Items currently in an active workflow state.                                                |
| **Aging WIP**              | In Progress items open longer than 5 days.                                                  |
| **Work Item Reopen Count** | Number of times that items were reopened after completion.                                  |

### Work Mix and Distribution Metrics

| Metric                              | What it measures                                                                                   |
| ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Innovation Rate (%)**             | Share of innovation or new product work, by count or effort.                                       |
| **Allocations**                     | Share of innovation, maintenance, bug fixes, and uncategorized work per sprint.                    |
| **Value Area**                      | Split of work by the Value Area field. For Azure DevOps boards.                                    |
| **Work Item Type Distribution**     | Work items by type.                                                                                |
| **Work Item Priority Distribution** | Work items by priority.                                                                            |
| **Work Item Status Distribution**   | Work items by workflow status.                                                                     |
| **Work Type by Member**             | Work of each team member by category.                                                              |
| **Project Contribution**            | Completed work or effort by contributor and team.                                                  |
| **Team Load**                       | Done, working, and queued items per member. Needs the Individual Scorecard feature.                |
| **Delivery by Sprint**              | Delivered and assigned work of each member in each sprint. Needs the Individual Scorecard feature. |

{% hint style="info" %}
GitHub shares only the current iteration of an item, not its sprint history. On GitHub Scrum boards, metrics that need this history are not shown, for example Predictability, Scope Stability, and Burndown. See [GitHub boards](https://docs.oobeya.io/project-analytics/project-analytics#github-boards).
{% endhint %}
