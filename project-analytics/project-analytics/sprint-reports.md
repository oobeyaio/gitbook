---
description: >-
  Review one sprint at a time and see the delivery of each member on a Scrum
  board.
---

# Sprint Reports

On Scrum boards, **Sprint Review** shows one sprint at a time and **Team** shows the delivery of each member. Open a board in **Analytics** > **Projects & Boards** and select the section at the top of the page. Kanban boards do not have these sections.

### Sprint Review

Select a sprint from the list at the top right, or use the arrows to go to the previous or next sprint. You can also select a sprint in the **Sprint Delivery** chart of [Board Trends](https://docs.oobeya.io/project-analytics/project-analytics/board-overview).

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FqTCI9iUWwZVOWPQ41tec%2Fboard-sprint-review.png?alt=media&#x26;token=4c6f2196-0dc2-4479-b3ce-1e25c5641aa2" alt="Sprint Review section with sprint figures, Burndown, Work Mix, Needs Follow-Up, and Team Delivery"><figcaption><p>Sprint Review. Names and values are sample data.</p></figcaption></figure>

The card at the top shows the sprint dates, the goal, and the result of the sprint:

| Delivered work | Result                   |
| -------------- | ------------------------ |
| 90% or more    | **Delivered as Planned** |
| 60–89%         | **Partially Delivered**  |
| Under 60%      | **Missed**               |

A sprint that is still running shows **On Track**, **Watch**, or **At Risk** instead.

| Widget              | What it shows                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| **Sprint figures**  | Delivered, Committed at Start, Added After Start, Carried Over, Removed, and Reopened work.           |
| **Burndown**        | Remaining work against the ideal line, with scope changes marked.                                     |
| **Work Mix**        | What the sprint was spent on, by work item type and priority.                                         |
| **Needs Follow-Up** | Items carried over for two or more sprints, carried over to the next sprint, removed, or reopened.    |
| **Team Delivery**   | Assigned and delivered work per member. Shown when the **Individual Scorecard** feature is on.        |
| **Sprint Items**    | Every item of the sprint. Switch between all, delivered, carried over, removed, and late-added items. |

{% hint style="info" %}
GitHub does not keep sprint history, so Burndown and the committed, added, carried over, and removed values are not shown for GitHub boards. See [GitHub boards](https://docs.oobeya.io/project-analytics/project-analytics#github-boards).
{% endhint %}

### Team

The **Team** section is shown when the **Individual Scorecard** feature is on.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fzi2ZWh3DrvvVRPqHLwMB%2Fboard-team.png?alt=media&#x26;token=a9307ef5-55b7-438f-9f67-325cb55be647" alt="Team section with the Members table, Delivery by Sprint, and Working Now"><figcaption><p>Team. Names and values are sample data.</p></figcaption></figure>

| Widget                 | What it shows                                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Members**            | Last activity, items, effort, items per board status, average Cycle Time and Lead Time, and carried over items per member. |
| **Delivery by Sprint** | Delivered and assigned work of each member in each sprint.                                                                 |
| **Working Now**        | Items in an In Progress state per member, oldest first.                                                                    |

Select a member to see the items behind the numbers.
