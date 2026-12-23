# Symptom History

The Symptom History page shows how the symptoms of a team changed over time. Use it to see when a symptom appeared, whether it is getting better or worse, and what caused it on a given day.

Oobeya checks the symptoms of every team once a day and keeps one record per team, symptom, and day. The history starts on the day your Oobeya version began to keep these records, and it is kept for 365 days by default.

## Open the page

1. Go to **Team Health** and open the scorecard of the team.
2. Click **View symptoms**, then open a symptom.
3. Click **Symptom History** at the right of the symptom tabs.

The page opens in a new browser tab. To look at another team, pick it from the team name at the top of the page.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fvi1lf8U8aHie9ASfSIGv%2Fsymptom-history-page.png?alt=media&#x26;token=cb3b114f-173b-4c6e-8280-2f1240aec591" alt="Symptom History of a team, grouped by week"><figcaption><p>Symptom History of a team, grouped by week, last 90 days</p></figcaption></figure>

## Choose the period

Use the controls in the top right corner.

<table><thead><tr><th width="239.793701171875">Control</th><th>Options</th></tr></thead><tbody><tr><td><strong>Daily / Weekly / Monthly</strong></td><td>The length of one period in the chart and in the table. Weekly is the default.</td></tr><tr><td><strong>Date range</strong></td><td>The time span on the page. The default is the last 30 days.</td></tr></tbody></table>

The longest range depends on the grouping: about 3 months for Daily, 2 years for Weekly, and 5 years for Monthly. If you pick a longer range, Oobeya shortens it from the start.

In the Weekly and Monthly views, a symptom counts as detected in a period if it was detected on at least one day of that period. The number of root causes is the number on the last recorded day of the period. Weeks start on Monday.

## Choose the symptoms

The left side lists the symptoms in two groups.

<table><thead><tr><th width="256.4483642578125">Group</th><th>Symptoms</th></tr></thead><tbody><tr><td><strong>Process Symptoms</strong></td><td>S1 to S14: symptoms in how the team delivers work</td></tr><tr><td><strong>Data Coverage Symptoms</strong></td><td>S15 to S22: symptoms in the data the checks rely on</td></tr></tbody></table>

The tag next to the group name shows how many of its symptoms are detected now. In each group you can:

* Search by symptom ID or name.
* Filter by severity.
* Turn on **Only Detected** to hide the symptoms that are not detected now.
* Tick or clear a symptom to show or hide it in the chart and in the table.

Symptoms that were never detected in the selected range are listed under **Not detected**. Symptoms that are deactivated for the team are not on this page.

## Read the trend

The four cards at the top show the current state of the team.

<table><thead><tr><th width="239.98834228515625">Card</th><th>Meaning</th></tr></thead><tbody><tr><td><strong>Process Symptoms</strong></td><td>Process symptoms detected now</td></tr><tr><td><strong>Data Coverage Symptoms</strong></td><td>Data coverage symptoms detected now</td></tr><tr><td><strong>Critical Symptoms</strong></td><td>Detected symptoms with Critical severity</td></tr><tr><td><strong>New / Resolved</strong></td><td>Symptoms that appeared in the latest period, and symptoms that were detected in the period before but not in the latest one</td></tr></tbody></table>

The chart draws one line per ticked symptom. Each point is the number of root causes in that period. For a team that has sub-teams, each point is the number of sub-teams in which the symptom was detected. A gap in a line means that the symptom was not checked in that period.

The table below the chart has one row per detected symptom and period, newest first, with the severity and the number of root causes.

## See the root causes of a period

Click a row in the table, or a point in the chart. A panel opens on the right with the root causes of that symptom in that period.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fqlo2vj3gVdozOuqdeXdf%2Fsymptom-history-day-panel.png?alt=media&#x26;token=5cc0e81d-c28e-43f5-aca0-d269c1afd576" alt="Root causes of one symptom in the selected week"><figcaption><p>Root causes of one symptom in the selected week</p></figcaption></figure>

* The buttons at the top switch between the selected period and the two periods before it.
* The arrows next to the symptom name move to the previous and the next symptom.
* The line above the table shows the number of root causes, and how many are new or resolved.
* The **Change** column marks the rows that were added on that day.

Changes you make in your tools, such as merging or closing a pull request, appear here after the next daily check.

For a team that has sub-teams, the table shows in how many of the checked sub-teams the symptom was detected. The panel lists the sub-teams, with the number of detected days and the last detected day of each.
