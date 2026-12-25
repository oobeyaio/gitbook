# S19 - No Recent Deployment Data

### Why is this a symptom?

This symptom refers to a team whose deployment analyses have no new deployment for a while. The team's DORA metrics become stale when no deployment data is received.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap

### Possible Causes

* The team deploys with a pipeline that is not selected on its scorecard
* The deployment analyses stopped receiving new data
* The team did not deploy in this period

### Improvement Areas

* Select the deployment analyses of the team's pipelines on its scorecard
* Check the deployment analyses and the connection of their data sources

### What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                           | Try this                                                                                                                                                                                                                                           |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The team deployed, but **Last Deployment** is old | Check the [deployment analyses on the scorecard](https://docs.oobeya.io/team-health/updating-team-scorecard-configuration-to-display-dora-metrics). The pipeline may be missing, or the deployment may be under **Excluded Deployments**.          |
| A "-" under **Last Deployment**                   | Oobeya has no deployment for this analysis. Check the pipeline in its settings.                                                                                                                                                                    |
| The team did not deploy                           | Look at the work that waits. See [S13 - Low Deployment Frequency](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s13-low-deployment-frequency-dora).                                                                           |
| The team deploys only every few weeks             | The threshold is too short for this team. An administrator can raise it for all teams, or you can [deactivate](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms#deactivate-a-symptom-for-a-team) the symptom for this team. |

### Detection Method

Oobeya detects this symptom if none of the team's deployment analyses has a deployment for the specified number of days.

**Formula:**

```
(days_since_last_deployment) > (threshold)
```

Excluded deployments are not counted. One deployment analysis with a recent deployment is enough to keep the team healthy. If the team deploys less often than the threshold, for example once a month, increase the threshold. The setting applies to all teams.

**Default settings:** threshold 7 days. Administrators can change this value in **Administration → Symptoms**.

**Example:** The last deployment in any of the team's deployment analyses was 12 days ago. With the default threshold, the team is flagged with **No Recent Deployment Data**.
