# S22 - Incomplete Team Data Coverage

### Why is this a symptom?

This symptom refers to a team whose expected engineering data sources are missing or not up to date. When the team's commits, pull requests, work items, deployments, or code quality analyses are not received, the team's metrics and other symptoms are incomplete.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* Repositories, boards, deployment analyses, or code quality projects are not selected on the team's scorecard
* A selected source stopped receiving new data

### Improvement Areas

* Select the team's sources on its scorecard
* Check the analyses and data sources that stopped receiving data

### Detection Method

Oobeya checks five sources for each team: commits, pull requests, project boards, deployments, and code quality. It detects this symptom if the number of sources that are not mapped to the team or have no new data exceeds the specified threshold.

**Formula:**

```
(sources_requiring_attention) > (threshold)
```

* **Not mapped to the team:** nothing is selected for this source on the team's scorecard. It is reported only when a data source of its kind is defined in Oobeya.
* **No new data:** the source is mapped, but its last data is older than the number of days set on its own symptom: [S17](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s17-no-recent-vcs-data) for commits and pull requests, [S18](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s18-no-recent-project-activity) for project boards, [S19](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s19-no-recent-deployment-data) for deployments, and [S20](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s20-no-recent-code-quality-analysis) for code quality.

**Default settings:** threshold 0 sources, so one source that requires attention is enough.

**Example:** A team has repositories and a board with recent data, but no deployment analysis on its scorecard, although a CI/CD data source is defined in Oobeya. One source requires attention, so with the default threshold the team is flagged with **Incomplete Team Data Coverage**.
