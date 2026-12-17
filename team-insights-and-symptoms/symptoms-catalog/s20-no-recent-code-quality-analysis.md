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

### Detection Method

Oobeya detects this symptom if none of the team's SonarQube or SonarCloud projects is analyzed for the specified number of days.

**Formula:**

```
(days_since_last_code_quality_analysis) > (threshold)
```

The date of the scan is used, not the findings: a scan without new findings still counts as recent data. One recently scanned project is enough to keep the team healthy.

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** A team has four SonarQube projects on its scorecard, and the most recent scan of any of them was 15 days ago. With the default threshold, the team is flagged with **No Recent Code Quality Analysis**.
