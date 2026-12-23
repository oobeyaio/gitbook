---
description: Pull request volume, review responsiveness, flow time, size, and review risks.
---

# Pull Request Analytics

Pull Request Analytics shows review responsiveness, collaboration, flow efficiency, pull request size, and review risks. Several metrics compare pull requests against configured goals and thresholds.

### Pull Request Volume

| Metric                           | What it measures                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| **Total Pull Requests**          | Total number of pull requests included in the selected period.                     |
| **Open PRs**                     | Number of pull requests currently open and awaiting review, approval, or merge.    |
| **Merged PRs**                   | Number of pull requests successfully merged.                                       |
| **Closed PRs**                   | Number of pull requests closed without being merged.                               |
| **PRs Created**                  | Number of pull requests created during the selected period.                        |
| **PRs per Contributor**          | Average number of pull requests created per active contributor.                    |
| **Reviewed PRs**                 | Number of pull requests reviewed by the selected reviewer, developer, or team.     |
| **Reviewed PRs / Total PRs (%)** | Percentage of pull requests reviewed by the selected reviewer, developer, or team. |

### Pull Request Time Metrics

| Metric                                   | What it measures                                                                                       |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Coding Time**                          | Time between the first commit and the opening of the pull request.                                     |
| **Code Review Cycle Time**               | Time between the pull request opening and merge.                                                       |
| **Time to Merge**                        | Time between the first commit and merge.                                                               |
| **Average Review Time**                  | Average time taken by reviewers to complete a pull request review.                                     |
| **Coding Time Over Goal (%)**            | Percentage of pull requests whose Coding Time exceeds the configured goal.                             |
| **Code Review Cycle Time Over Goal (%)** | Percentage of pull requests whose review cycle exceeds the configured goal.                            |
| **Time to Merge Over Goal (%)**          | Percentage of pull requests whose Time to Merge exceeds the configured goal.                           |
| **PRs Merged Within Goal (%)**           | Percentage of merged pull requests completed within the configured target time.                        |
| **PR Cycle Time**                        | On the Team Scorecard: average time between the first commit and the merge, over merged pull requests. |

### Pull Request Size and Review Metrics

| Metric                              | What it measures                                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Pull Request Size**               | Total number of lines added, removed, and changed in a pull request.                                          |
| **Average Pull Request Size**       | Average size of pull requests during the selected period.                                                     |
| **Pull Request Size Over Goal (%)** | Percentage of pull requests exceeding the configured size goal.                                               |
| **Number of PR Reviewers**          | Number of reviewers assigned to or participating in pull requests.                                            |
| **Review Comment Count**            | Number of review comments added to pull requests.                                                             |
| **PR Approvals**                    | Number of pull request approvals.                                                                             |
| **PR Needs Work**                   | Number of pull requests returned for changes.                                                                 |
| **PR Revert Rate (%)**              | Percentage of merged pull requests whose changes were later reverted.                                         |
| **PR Size (median)**                | On the Team Scorecard: median size of merged pull requests. A few very large pull requests do not distort it. |

### Pull Request Risk Indicators

| Metric                   | What it measures                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------- |
| **Oversized PRs**        | Number of pull requests exceeding the configured size threshold.                      |
| **Overdue PRs**          | Number of pull requests exceeding the configured completion or review-time threshold. |
| **Stale PRs**            | Number of open pull requests without meaningful activity for the configured period.   |
| **Pull Request Risks**   | Combined count of Oversized, Overdue, or Stale pull requests.                         |
| **PR Risk Distribution** | Distribution of pull requests by identified risk type.                                |

### Pull Request Tables

Pull requests are listed in a table in the pull request analytics of a repository, in the **Development** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards), and in the organization's pull request report.

* **List PRs by:** in the team and organization tables, choose which role a team member must have for a pull request to be listed: **Opened By (Author)**, **Merged By**, **Commit Contributors**, **Approved By**, **Reviewers**, or **Commenters**. You can select more than one role. The default is **Opened By (Author)**. Select **Commit Contributors** to include pull requests that a team member added commits to, even when someone outside the team opened or merged them. The selection applies to the table only.
* **Commit Contributors:** this column shows who added commits to the pull request, and you can filter by it. Columns with names are shown when the **Individual Scorecard** feature is on.
* **Branch filters:** search in the **Source Branch** and **Target Branch** filters to find a branch. **Select All** selects every option in the list.
* **Created Date:** the creation date has its own column, and you can sort by it.
