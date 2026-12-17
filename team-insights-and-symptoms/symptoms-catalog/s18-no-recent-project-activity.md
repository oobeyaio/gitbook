# S18 - No Recent Project Activity

### Why is this a symptom?

This symptom refers to a team whose project management boards have no new work item activity for a while. The team's agile and delivery metrics become stale when its boards stop receiving updates.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* The team moved to another board or project that is not selected on its scorecard
* The board analyses stopped receiving new data
* The team does not keep its work items up to date

### Improvement Areas

* Select the boards the team works on in its scorecard
* Check the board analyses and the connection of their data sources
* Keep the status of work items up to date

### Detection Method

Oobeya detects this symptom if no work item on the team's boards is updated for the specified number of days.

**Formula:**

```
(days_since_last_work_item_update) > (threshold)
```

Work items excluded from the analysis are not counted. One board with a recent update is enough to keep the team healthy. Teams without a board on their scorecard are not evaluated by this symptom; see [S22 - Incomplete Team Data Coverage](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s22-incomplete-team-data-coverage).

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has two boards on its scorecard. The most recent work item update on either board was 9 days ago. With the default threshold, the team is flagged with **No Recent Project Activity**.
