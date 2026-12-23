---
description: >-
  See how sprints and flow are going for a team, a department or the whole
  organization.
---

# Scrum and Kanban on the Team Scorecard

The **Project Management** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) brings all boards of a team together. Scrum teams see their sprints, and Kanban teams see their flow. A team that works with both sees both.

## Before You Start

The board has a [board analysis](https://docs.oobeya.io/project-analytics/project-analytics/starting-an-agile-board-analysis), and it is selected under **Agile Boards** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).

Then open the Team Scorecard and click **Project Management** in the Delivery Pipeline.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FGg27ZwsAYT6vb7ElWDef%2Fth-scrum.png?alt=media&#x26;token=8be7e4b4-eb72-4076-8f36-f420d3d152cb" alt="Project Management: a Scrum team"><figcaption><p>Project Management: a Scrum team</p></figcaption></figure>

## Scrum Teams

{% embed url="https://youtu.be/dLMTP1TDwN0" %}

### Tabs

| Tab                        | What it tells you                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Summary**                | How the last sprints went: completed sprints, velocity, predictability, productivity and average times for each board |
| **Delivery Report**        | How velocity, predictability, productivity, lead time and cycle time change from sprint to sprint                     |
| **Backlog Health**         | How old and how large the backlog is, the open bugs, and the items removed from a sprint                              |
| **Allocations**            | How the work splits into innovation, maintenance and bug fixes                                                        |
| **Value Area Report**      | How the work splits into business and technical work                                                                  |
| **Work Item Report**       | How many items of each type the team worked on, and their status                                                      |
| **Resolution Time Report** | How long it takes to resolve items, by priority                                                                       |

The last tabs can be hidden behind the three dots.

### Choose What You See

* **Sprints:** the last 5, 10 or 20 sprints. The date range at the top of the page does not change these numbers.
* **Item Count** or **Effort:** count the items, or add up their estimates.
* **Work item types:** show only some types, for example bugs. Backlog numbers are not filtered.

### Metrics

| Metric                  | Meaning                                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Velocity per Sprint** | The average amount of work finished in a sprint.                                                                      |
| **Predictability**      | Finished planned work, as a percentage of the planned work.                                                           |
| **Productivity**        | All finished work, including work added during the sprint, as a percentage of the planned work. It can be above 100%. |
| **Avg Lead Time**       | From creating an item to finishing it.                                                                                |
| **Avg Cycle Time**      | From starting an item to finishing it.                                                                                |
| **Backlog Age**         | How long items have been waiting in the backlog.                                                                      |
| **Backlog Size**        | Open items that nobody has started yet.                                                                               |
| **Innovation Rate**     | The share of work that goes into new things rather than maintenance and bug fixes.                                    |

### What to Look For

| You see                        | Try this                                        |
| ------------------------------ | ----------------------------------------------- |
| Low predictability             | Plan less, or protect the sprint from new work. |
| Productivity far above 100%    | Find out where the unplanned work comes from.   |
| Many sprints full of bug fixes | Look at the **Code Quality** stage.             |

## Kanban Teams

{% embed url="https://www.youtube.com/watch?v=0dbjOxIWWO4" %}

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FL74hncJcUUlY4pvrvB9h%2Fth-kanban.png?alt=media&#x26;token=f9c28ea2-61a3-493f-92f2-e45fe5f15016" alt="Project Analytics for Kanban teams"><figcaption><p>Project Analytics for Kanban teams</p></figcaption></figure>

### Tabs

| Tab                 | What it tells you                                                                      |
| ------------------- | -------------------------------------------------------------------------------------- |
| **Summary**         | The backlog, the work in progress, the throughput and the average times for each board |
| **Delivery Report** | How lead time, cycle time and throughput change by day, week, month or quarter         |

Here, the date range at the top of the page sets the period. You can also show only some work item types.

### Metrics

| Metric               | Meaning                                         |
| -------------------- | ----------------------------------------------- |
| **Backlog Issues**   | Items on the board that are not finished.       |
| **Work In Progress** | Items the team is working on now.               |
| **Throughput**       | The average number of items finished in a week. |
| **Avg Lead Time**    | From creating an item to finishing it.          |
| **Avg Cycle Time**   | From starting an item to finishing it.          |

If a team has several boards, the average times are the average of its boards. Boards that finished nothing in the period do not count.

### What to Look For

| You see                                    | Try this                                                           |
| ------------------------------------------ | ------------------------------------------------------------------ |
| Backlog and work in progress grow together | Limit new work, and finish what is open.                           |
| Lead time far above cycle time             | Work waits before it starts. Look at how you choose the next item. |

## Units above Teams

For a department or another unit, the tables list every team below it. If one team stands out, open its Team Scorecard. A board that several teams share is counted once in the Kanban totals.

## Export and Share

Every table can be exported to Excel, and every chart can be saved as an image.

## Common Questions

<details>

<summary>Why do I not see the Scrum or Kanban panel?</summary>

No board of that type is selected for the team, or the board has no data yet. Check **Agile Boards** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).

</details>

<details>

<summary>Why do some sprints show "-" when I filter by work item type?</summary>

These sprints were analyzed before Oobeya stored the types. They fill in when the board is analyzed again.

</details>
