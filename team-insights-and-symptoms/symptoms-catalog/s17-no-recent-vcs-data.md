# S17 - No Recent VCS Data

### Why is this a symptom?

This symptom refers to a team whose members have no new commit or pull request in any of the team's repositories for a while. Either the team works in repositories that are not linked to it, or the repositories stopped receiving data. As a result, the team's development and code review metrics become stale.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* The team works in repositories that are not selected on its scorecard
* The repository analyses stopped receiving new data
* Commits are made with email addresses that are not matched to team members

### Improvement Areas

* Select the repositories the team works in on its scorecard
* Check the Git analyses and the connection of their data sources
* Match the commit emails and usernames of team members to their developer profiles

### Detection Method

Oobeya detects this symptom if no team member has a commit or a pull request in any of the team's repositories for the specified number of days.

**Formula:**

```
(days_since_last_commit_or_pull_request) > (threshold)
```

Activity of people outside the team is not counted, and neither are commits excluded from the analysis. One repository with recent activity from a team member is enough to keep the team healthy. Teams without a repository on their scorecard are not evaluated by this symptom; see [S22 - Incomplete Team Data Coverage](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s22-incomplete-team-data-coverage).

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has three repositories on its scorecard. The last commit or pull request of a team member in any of them was 10 days ago. With the default threshold, the team is flagged with **No Recent VCS Data**.
