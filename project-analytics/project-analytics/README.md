# Project Analytics

**Project Analytics** analyzes how a team plans and delivers work on its Scrum or Kanban board. It shows where work waits, how predictable sprints are, and how scope changes, so that the team and its Product Owner can use the data in sprint planning and sprint reviews.

Open it with **Analytics** > **Projects & Boards** in the left menu, then select a board. Board metrics also appear in the **Project Management** stage of each [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards).

### Before you start

Connect your project management tool on the [Integrations](https://docs.oobeya.io/integrations/adding-new-integration) page: [Jira Cloud](https://docs.oobeya.io/integrations/all-integrations/project-management-addons/jira-cloud-integration), [Jira Server / Data Center](https://docs.oobeya.io/integrations/all-integrations/project-management-addons/jira-server-integration), [Azure DevOps](https://docs.oobeya.io/integrations/all-integrations/scm-addons/azure-devops-integration) (Azure Boards), [GitHub](https://docs.oobeya.io/integrations/all-integrations/scm-addons/github-integrations) (GitHub Projects), or [ServiceNow](https://docs.oobeya.io/integrations/all-integrations/project-management-addons/servicenow-integration). Then [start a board analysis](https://docs.oobeya.io/project-analytics/project-analytics/starting-an-agile-board-analysis).

### Sections of a board analysis

The sections depend on the board type.

| Section           | Board type       | What it shows                                                                                                                 |
| ----------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Board Trends**  | Scrum            | Board Health, Predictability, Velocity, and flow metrics over the selected period.                                            |
| **Overview**      | Kanban           | Board Health, Delivery Pace, and flow metrics over the selected period, compared with the previous period of the same length. |
| **Sprint Review** | Scrum            | One sprint in detail: what was committed, delivered, added, carried over, and removed.                                        |
| **Team**          | Scrum            | Items, effort, and delivery per member. Shown when the **Individual Scorecard** feature is on.                                |
| **Work Items**    | Scrum and Kanban | The work items behind the numbers: completed, in progress, and the fastest and slowest items.                                 |

**Board Trends**, **Overview**, and **Work Items** are described in [Board Overview](https://docs.oobeya.io/project-analytics/project-analytics/board-overview). **Sprint Review** and **Team** are described in [Sprint Reports](https://docs.oobeya.io/project-analytics/project-analytics/sprint-reports).

### Filters and actions

| Control                | What it does                                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| **All Tasks**          | Shows all tasks, only main tasks, or only subtasks. Not shown for Azure DevOps boards.                   |
| **All Types**          | Limits the page to the work item types you select. It changes only your view, not the analysis settings. |
| **Items** / **Effort** | Switches the Scrum widgets between work item count and effort.                                           |
| **Date range**         | Sets the period. The default is the last 90 days. In **Sprint Review** you select a sprint instead.      |
| **Reanalyse**          | Runs the analysis again with the same settings.                                                          |

Select **Why?** on a card to see what is behind its number, for example the work items that stretched the Cycle Time.

### GitHub boards

Oobeya analyzes GitHub Projects boards as Scrum or Kanban. On a Scrum board, the sprints come from the **Iteration** field of the project.

GitHub does not keep the sprint history of work items. These values are therefore not shown for GitHub Scrum boards:

* Predictability
* Burndown
* Delivery Risks and Scope Stability
* Committed, added after start, carried over, and removed work

Velocity, Cycle Time, Lead Time, and the other flow metrics are available.

### Update or delete a board analysis

Select the settings button at the top of the board analysis and choose an action:

* **Update Analysis:** change the settings. Every setting except the **Data Source** and the **Board** can be changed; go through the steps and update the board analysis at the last step.
* **Reset Analysis:** clear the results and analyze the board from scratch. Results are not available until the analysis is complete.
* **Delete Analysis:** delete the analysis and its results for all users. This cannot be undone.
* **Reanalyse:** get the latest data and run the analysis again with the same settings.

### Metric definitions

Every Project Analytics metric is defined in [Project Analytics - Metric Definitions](https://docs.oobeya.io/project-analytics/project-analytics-metric-definitions) and in the [Metrics List](https://docs.oobeya.io/getting-started/metrics/project-analytics).

### Related

* [Starting an Agile Board Analysis](https://docs.oobeya.io/project-analytics/project-analytics/starting-an-agile-board-analysis)
* [Best practices for integrating Oobeya with Azure DevOps Scrum Boards](https://docs.oobeya.io/project-analytics/best-practices-for-integrating-oobeya-with-azure-devops-scrum-boards)
