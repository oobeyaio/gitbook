# S15 - Unreachable Data Sources

## Why is this a symptom?

This symptom refers to data sources used by the team's analyses that Oobeya cannot connect to. Analyses reading from an unreachable data source stop receiving new data. As a result, team metrics, scorecards, and other symptoms may silently become stale or incomplete.

**Level:** Team Level\
**Default Severity:** Warning\
**Potential Complications:** #data\_gap, #quality\_risk

## Possible Causes

* An expired or revoked access token, password, or app installation
* A changed data source URL, or a tool that has moved or been decommissioned
* Network, firewall, or proxy changes blocking Oobeya's access
* Reduced permissions for the integration account

## Improvement Areas

* Renew the data source credentials and test the connection on the **Data Sources** page
* Update the data source URL if the tool has moved
* Check network connectivity from Oobeya to the connected tool
* Use a dedicated integration account with securely managed credentials and a clear renewal process

## What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                    | Try this                                                                                                                                                                                                                                                |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One data source in the list                                | Ask an administrator to check it. The administrator renews the token or the password, and [tests the connection](https://docs.oobeya.io/integrations/adding-new-integration/updating-and-deleting-data-sources).                                        |
| Several data sources stopped at the same time              | Look at the network first: a firewall, a proxy or an address that changed.                                                                                                                                                                              |
| A tool that nobody uses any more                           | An administrator can disable the data source. Then select the analyses of the new tool in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team.                                                                          |
| The connection works again, but the symptom is still there | Oobeya tests the connection again in the background. This can take up to an hour. Then open the symptoms of the team and click the round arrow (**Refresh**), or wait for the daily check. Only administrators and the leads of the team see the arrow. |

## Detection Method

Oobeya detects this symptom when one or more data sources used by the team's analyses fail the nightly connection check.

**Formula:**

```
(unreachable_datasources) > 0
```

**Example:** A team uses a SonarQube data source for code quality analysis, but Oobeya cannot access the server during the nightly connection check. The team is flagged with **Unreachable Data Sources** until connectivity is restored and the issue is cleared by subsequent checks.
