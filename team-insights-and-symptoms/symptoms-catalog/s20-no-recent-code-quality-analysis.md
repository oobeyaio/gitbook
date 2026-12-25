# S20 - No Recent Code Quality Analysis

### Why is this a symptom?

This symptom refers to a team whose code quality projects have no new analysis for a while. The team's code quality and security metrics become stale when the projects are no longer scanned.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* Code quality scans were removed from the team's pipelines
* The team's projects are scanned under another project or branch that is not selected on its scorecard
* The code quality analyses stopped receiving new data

### Improvement Areas

* Run code quality scans in the team's pipelines
* Select the scanned projects and branches on the team's scorecard
* Check the connection of the code quality data sources

### What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                     | Try this                                                                                                                                                                                                                                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| All dates stop at about the same time                       | The scan was probably removed from the pipeline, or it fails. Check the scan step.                                                                                                                                                                           |
| Sonar has a newer scan than Oobeya shows                    | The scan may belong to another project or branch. Select it in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. If it is the right one, Oobeya has not read the scan yet. Ask an administrator to check the data source. |
| The team fixed the findings, but the symptom is still there | Only a new scan counts. Run the scan again, also when you expect no findings.                                                                                                                                                                                |
| Several projects with an old **Last Analysis**              | One recent scan clears the symptom, and the list disappears. Scan the other projects too: Oobeya does not remind you of them.                                                                                                                                |

### Detection Method

Oobeya detects this symptom if none of the team's SonarQube or SonarCloud projects is analyzed for the specified number of days.

**Formula:**

```
(days_since_last_code_quality_analysis) > (threshold)
```

The date of the scan is used, not the findings: a scan without new findings still counts as recent data. One recently scanned project is enough to keep the team healthy.

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has four SonarQube projects on its scorecard, and the most recent scan of any of them was 15 days ago. With the default threshold, the team is flagged with **No Recent Code Quality Analysis**.
