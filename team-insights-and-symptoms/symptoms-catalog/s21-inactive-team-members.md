# S21 - Inactive Team Members

### Why is this a symptom?

This symptom refers to active team members who produce no engineering activity in the sources Oobeya tracks for a while. Either they work in repositories or boards that are not linked to the team, their accounts are not matched, or they are no longer part of the team.

This symptom points to a gap in data coverage. It is not a measure of individual performance.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* The member works in repositories or boards that are not selected on the team's scorecard
* The member's commit emails or board accounts are not matched to the developer profile
* The member left the team or is on leave

### Improvement Areas

* Match the member's accounts to the developer profile
* Select the member's repositories and boards on the team's scorecard
* Remove members who left the team

### What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                   | Try this                                                                                                                                                                                                                          |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A "-" under **Last Commit** and **Last Project Activity** | The accounts of the member are probably missing. Add them to the profile: [match the accounts](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/merging-contributor-accounts).                           |
| The dates stop, but the member works every day            | The member uses a new email address, or works in a repository or on a board that is not selected. Match the account, or select the source in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. |
| The member mostly reviews pull requests                   | Reviews and pull requests are not counted here. This is not a problem of the member.                                                                                                                                              |
| The member is on leave                                    | There is nothing to do. The member leaves the list after the next commit or work item change.                                                                                                                                     |
| The member left the team                                  | Remove the member from the team.                                                                                                                                                                                                  |

### Detection Method

Oobeya detects this symptom if at least one active team member has no commit and no work item change for the specified number of days.

**Formula:**

```
(inactive_team_members) > 0

inactive_team_member: days_since_last_commit_or_work_item_change > (threshold)
```

Commits are read from the team's repositories. Work item changes are the changes the member made to tracked fields, such as status, assignee, sprint, and effort, on the team's boards. Disabled developers and members whose company role is excluded from metrics are not evaluated.

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has eight active members. One of them has had no commit and no work item change for 14 days because their new email address is not matched to the developer profile. With the default threshold, the team is flagged with **Inactive Team Members**.
