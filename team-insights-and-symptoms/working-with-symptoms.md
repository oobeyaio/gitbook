# Working with Symptoms

Oobeya checks every symptom for every team once a day. This page shows where to find the symptoms of a team, how to read one symptom, and how to switch off a symptom that does not apply to the team.

For the list of symptoms and what each one means, see the [Symptoms Catalog](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog).

## Open the symptoms of a team

1. Go to **Team Health** and open the scorecard of the team.
2. Click **View symptoms** in the **Delivery Pipeline** section.

The **Symptoms** panel on the right lists the symptoms of the team in three tabs:

<table><thead><tr><th width="185.9554443359375">Tab</th><th>What it lists</th></tr></thead><tbody><tr><td><strong>Detected</strong></td><td>Active symptoms that the latest check found in the team</td></tr><tr><td><strong>Deactive</strong></td><td>Symptoms that are switched off for this team</td></tr><tr><td><strong>All</strong></td><td>Every symptom in the catalog</td></tr></tbody></table>

Each card shows the symptom ID and name, its category, and its severity. Click a card to open the symptom on the left. The arrows next to the symptom name move to the previous and the next symptom.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FnpKkSHVUzZDFUFiXbMq7%2Fsymptom-detail-history.png?alt=media&#x26;token=d1c04a96-72fb-4b9f-9873-1f6ab0e768a0" alt="A detected symptom with its History tab, and the Symptoms panel on the right"><figcaption><p>A detected symptom with its History tab, and the Symptoms panel on the right</p></figcaption></figure>

## Read a symptom

A symptom has three tabs.

### Overview

The Overview tab explains the symptom:

* **Level** and **Potential Complications**
* **Why is this a symptom?**
* **Possible Causes**
* **Improvement Areas**
* **Detection Method**, with the formula and the thresholds

The symptom ID in the top right corner opens the page of the symptom in this documentation.

### Root Causes

The Root Causes tab lists what triggers the symptom for this team right now. The first lines summarize the finding, with the period and the thresholds in use. The table below lists each item behind it, for example every pull request that was merged too fast.

* Click a pull request, repository, or other item to open it in its own tool.
* Use the filter and sort icons in the column headers to narrow the list. The columns depend on the symptom.
* Click **+** at the start of a row to read the full text of a long row.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FAZJK46URFUaaBSXBwhsZ%2Fsymptom-root-causes.png?alt=media&#x26;token=7c775635-c3ee-4fd2-ab4a-557fafc82de1" alt="Root causes of the Lightning Pull Requests symptom"><figcaption><p>Root causes of the Lightning Pull Requests symptom</p></figcaption></figure>

For a team that has sub-teams, this tab is named **Detected Teams**. It lists the sub-teams in which the symptom was detected, with the number of root causes in each.

### History

The History tab shows how the symptom behaved in this team over the last 12 months.

<table><thead><tr><th width="200.46636962890625">Card</th><th>Meaning</th></tr></thead><tbody><tr><td><strong>First Detected</strong></td><td>The day the current detection began. It is never earlier than the "Recorded since" date. Shows "-" while the symptom is not detected.</td></tr><tr><td><strong>Current Run</strong></td><td>Detected days in a row up to the latest check. Days without a check do not break the run.</td></tr><tr><td><strong>Detection Rate</strong></td><td>Detected days out of the days the symptom was checked.</td></tr><tr><td><strong>Root Causes Now</strong></td><td>Rows in the root causes list on the latest checked day, and the highest number so far.</td></tr></tbody></table>

Below the cards:

* **Daily Detection** shows one cell per day: **No check**, **Not detected**, or **Detected**. Click a checked day to see the root causes of that day.
* **Root Cause Trend** shows the number of root causes per day, the rows that were added and removed, and the days on which the symptom settings or the team changed.
* **Events** lists the larger changes, newest first: when the detection started and ended, settings and team changes, and days without a check.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FMBHPhjXTj5UMahyIGZVq%2Fsymptom-root-cause-trend-events.png?alt=media&#x26;token=f4962340-697b-4c21-8cab-79e3616ebab5" alt="Root Cause Trend and Events on the History tab"><figcaption><p>Root Cause Trend and Events on the History tab</p></figcaption></figure>

To compare all symptoms of the team over time, click **Symptom History** at the right of the tabs. See [Symptom History](https://docs.oobeya.io/team-insights-and-symptoms/symptom-history).

## Deactivate a symptom for a team

Some symptoms do not apply to every team. A team that works on call, for example, may not want to see High Weekend Activity. You can switch a symptom off for one team.

1. Open the symptom of the team.
2. Click **Deactivate** on the card of the symptom, or **Not A Symptom** at the bottom of the **Overview** tab.

The symptom is switched off at once. Oobeya does not ask for a confirmation.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FAolc8TzU1O4HrdprUk1G%2Fsymptom-overview-not-a-symptom.png?alt=media&#x26;token=553747f1-3458-4ea1-b772-8d99ef4c523c" alt="Not A Symptom at the bottom of the Overview tab, and Deactivate on each card"><figcaption><p>Not A Symptom at the bottom of the Overview tab, and Deactivate on each card</p></figcaption></figure>

What changes:

* The symptom moves from the **Detected** tab to the **Deactive** tab.
* It no longer counts in the symptom numbers of the team, on the scorecard, on the home page, or in the numbers of its parent teams.
* The Symptom History page leaves it out.
* Oobeya keeps checking it every day, so its **History** tab stays complete.

The setting applies to one symptom of one team. Other teams are not affected. To switch a symptom off for a group of teams, deactivate it in each of the teams. A team that has sub-teams has no Deactivate button.

To switch the symptom on again, open the **Deactive** tab and click **Activate** on the card, or **Activate Symptom** on the Overview tab.

{% hint style="info" %}
Only administrators and the leads of the team can deactivate and activate symptoms. Other users do not see these buttons.
{% endhint %}
