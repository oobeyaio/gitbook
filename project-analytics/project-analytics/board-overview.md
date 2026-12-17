---
description: Board health, flow, and delivery metrics of a Scrum or Kanban board.
---

# Board Overview

The first section of a board analysis gives the health of the board over the selected period. It is called **Board Trends** on Scrum boards and **Overview** on Kanban boards. The **Work Items** section lists the items behind the numbers.

### Board Health

The **Board Health** card sums up the period in one or two sentences and gives it a status: **On Track**, **Watch**, or **Needs Attention**.

* On a Scrum board it looks at how much committed work the sprints delivered, and at work carried over, removed, or added after the start.
* On a Kanban board it compares output and Cycle Time with the previous period, and shows how much of the time work was queued.

### Board Trends (Scrum)

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FvTfaBmYMaxrUxBQjVw9I%2Fboard-trends-scrum.png?alt=media&#x26;token=4c72173a-d1bd-4904-8a54-ca2976311cbf" alt="Board Trends of a Scrum board with Board Health, Predictability, Velocity, Cycle Time, Lead Time, Sprint Delivery, and Delivery Risks"><figcaption><p>Board Trends on a Scrum board. Values are sample data.</p></figcaption></figure>

| Widget                               | What it shows                                                                                                                                               |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Predictability**                   | Committed work that was done, divided by committed work, over the sprints that started with a commitment. **Delivery Rate** counts all work in the sprints. |
| **Velocity**                         | Average work delivered per sprint, in items or effort.                                                                                                      |
| **Cycle Time**                       | Average time from the first In Progress state to done.                                                                                                      |
| **Lead Time**                        | Average time from creation to done.                                                                                                                         |
| **Sprint Delivery**                  | Committed, delivered, carried over, and removed work for each sprint. Select a sprint to open it in **Sprint Review**.                                      |
| **Delivery Risks**                   | Work carried over, removed, added after start, or reopened in each sprint. Select a segment to see its items.                                               |
| **Scope Stability**                  | Work added and removed after the sprint start.                                                                                                              |
| **Current Sprint** / **Last Sprint** | A short summary of the most recent sprint, with a link to **Sprint Review**.                                                                                |
| **Time in States**                   | Share of time in each state, split into working and queued time, with Pickup Time, Actual Reaction Time, Cycle Time, and Lead Time.                         |
| **Backlog Health**                   | Backlog age and size, open bugs, items removed from a sprint, and the number of sprints needed to complete the backlog.                                     |
| **Lead Time Distribution**           | Lead Time of the fastest and slowest items, including items that were closed without being worked on.                                                       |
| **Aging WIP**                        | In Progress items open longer than 5 days.                                                                                                                  |
| **Team Load**                        | Done, working, and queued items per member. Shown when the **Individual Scorecard** feature is on.                                                          |
| **Data Gaps**                        | What the numbers cannot see, such as items with no effort or states with no mapping, with links to the items or the board settings.                         |
| **Estimated / Actual Effort**        | Estimated effort compared with the time spent, per sprint.                                                                                                  |
| **Delivery Trends**                  | Delivery metrics over time, as a chart or a table.                                                                                                          |
| **Allocations**                      | Share of innovation, maintenance, bug fixes, and uncategorized work per sprint.                                                                             |
| **Value Area**                       | Split of work by the Value Area field. Available for Azure DevOps boards.                                                                                   |
| **Last 8 Sprints**                   | Completed and planned work for up to the last 8 completed sprints in the selected period.                                                                   |

{% hint style="info" %}
Some of these values are not available for GitHub Scrum boards. See [GitHub boards](https://docs.oobeya.io/project-analytics/project-analytics#github-boards).
{% endhint %}

### Overview (Kanban)

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FDmapK09EjHB2lhDtHWgw%2Fboard-overview-kanban.png?alt=media&#x26;token=f65235e4-50d3-4eaf-bad3-42777d2f8efc" alt="Overview of a Kanban board with Board Health, Delivery Pace, Cycle Time, Lead Time, Time in States, and Backlog Runway"><figcaption><p>Overview on a Kanban board. Values are sample data.</p></figcaption></figure>

| Widget                           | What it shows                                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Delivery Pace**                | Items completed per working week, compared with the previous period of the same length.            |
| **Cycle Time** and **Lead Time** | Averages for completed items, compared with the previous period.                                   |
| **Time in States**               | Share of time in each state, split into working and queued time.                                   |
| **Backlog Runway**               | How long the backlog takes to clear at the current pace.                                           |
| **Lead Time Distribution**       | Lead Time of the fastest and slowest items.                                                        |
| **Aging WIP**                    | In Progress items open longer than 5 days.                                                         |
| **Team Load**                    | Done, working, and queued items per member. Shown when the **Individual Scorecard** feature is on. |
| **Data Gaps**                    | What the numbers cannot see, with links to the items or the board settings.                        |
| **Delivery Trends**              | Lead Time, Cycle Time, and Throughput over time: daily, weekly, monthly, or quarterly.             |

### Work Items

**Work Items** lists the items behind the metrics in separate tables:

* **Completed:** every completed item with its working and queued time, longest first.
* **In Progress (WIP):** every open item by age, oldest first.
* **Fastest & Slowest:** the slowest and fastest completed items.
* **Team:** items per member and board status, on Kanban boards. Shown when the **Individual Scorecard** feature is on.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FlueAMZ2HMT4jzmqFuBKw%2Fboard-work-items.png?alt=media&#x26;token=507a5fb6-6bb4-4a69-a3d5-1ca30126c026" alt="Work Items section with the Completed table"><figcaption><p>Work Items. Names and values are sample data.</p></figcaption></figure>

Use **Exclude** to leave an item out of the metrics, and **Show Excluded** to list the excluded items.
