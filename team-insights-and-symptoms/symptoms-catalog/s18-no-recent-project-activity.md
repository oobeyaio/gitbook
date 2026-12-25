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

### What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                 | Try this                                                                                                                                                                                                                                           |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Old dates, but the team works on a board every day      | The team works on another board. Select it in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team.                                                                                                                 |
| Work is done, but nobody moves the work items           | Update the status in the daily meeting, for example.                                                                                                                                                                                               |
| The board in your tool has newer changes than Oobeya    | The analysis may have stopped. Check the board analysis, and ask an administrator to check the data source. See [S15 - Unreachable Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s15-unreachable-data-sources). |
| You corrected the setup, but the symptom is still there | A new analysis needs time to read its data. Wait until it is finished. Then open the symptoms of the team and click the round arrow (**Refresh**), or wait for the daily check. Only administrators and the leads of the team see the arrow.       |

### Detection Method

Oobeya detects this symptom if no work item on the team's boards is updated for the specified number of days.

**Formula:**

```
(days_since_last_work_item_update) > (threshold)
```

Work items excluded from the analysis are not counted. One board with a recent update is enough to keep the team healthy. Teams without a board on their scorecard are not evaluated by this symptom; see [S22 - Incomplete Team Data Coverage](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s22-incomplete-team-data-coverage).

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has two boards on its scorecard. The most recent work item update on either board was 9 days ago. With the default threshold, the team is flagged with **No Recent Project Activity**.
