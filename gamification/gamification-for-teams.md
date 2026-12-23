---
description: >-
  Create a team league in six steps: choose KPIs, set the scoring rules and
  select the teams.
---

# Gamification for Teams

In a team league, teams earn points together. This page shows how to create one in six steps. For the concepts and the leaderboard, see [Gamification](https://docs.oobeya.io/gamification/gamification).

{% embed url="https://youtu.be/85ZBuUeJudk" %}

## Before You Start

* **Your role:** Gamification Admin, Admin or Super Admin.
* **Team Scorecards:** every team needs one. A team without a scorecard is left out of the league, and you see no message. See [Team Scorecards](https://docs.oobeya.io/team-health/team-scorecards).
* **One goal:** decide which habit you want to grow, for example quicker reviews or smaller releases.
* **Referees:** choose one to five people, and tell them. Oobeya does not send them a message.

## Create a Team League

Go to **Engagement > Gamification > League Management** and click **New League**. If you see **Choose a League Type**, click **Create** on the **Team Leagues** card. If you do not see it, your league is a team league automatically. Click **Next Step** after each step.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FxgqtDoecVIDUXfU5YWqd%2Fgam-choose-type.png?alt=media&#x26;token=92b440ca-af64-4001-9652-f439ceab3a89" alt="Choose a League Type"><figcaption><p>Choose a League Type</p></figcaption></figure>

### Step 1: League Setup

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FcRN4c6q5IrIE2x5cLsW4%2Fgam-team-setup.png?alt=media&#x26;token=44840f71-9e56-4560-8427-03355a8d8ea2" alt="League Setup"><figcaption><p>League Setup</p></figcaption></figure>

| Field                           | What to enter                                                                                                                                                                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **League Name** (required)      | At least 3 characters. Every league needs a different name.                                                                                                                          |
| **Description**                 | Optional. One sentence about the goal helps the teams.                                                                                                                               |
| **League Referees** (required)  | One to five people. Any Oobeya user can be a referee.                                                                                                                                |
| **League Admins**               | Optional. Users with the Gamification Admin role. If you leave it empty, you become the admin.                                                                                       |
| **Scoring Interval** (required) | **Weekly**, **Bi-Weekly** or **Monthly**.                                                                                                                                            |
| **Start Date** (required)       | Choose it before the End Date, because a new start date clears the end date. You can go back up to 90 days. The past rounds are then calculated at once, and each needs an approval. |
| **End Date**                    | Optional. At least 28 and at most 365 days after the start. Without it, the league continues.                                                                                        |
| **League Logo**                 | Optional. Choose an emoji.                                                                                                                                                           |

{% hint style="warning" %}
**You cannot change these later:** league type, scoring interval and start date.
{% endhint %}

### Step 2: Metric Selection

Tick the KPIs on the left, then click the **>** arrow to move them to the right. A tick alone is not enough. Four to six KPIs are a good number.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F3KGUSWk7R539mYJL46Xh%2Fgam-team-metrics.png?alt=media&#x26;token=e6f6acd8-fbde-4861-a826-f48728336a1b" alt="Metric Selection: the chosen KPIs are on the right"><figcaption><p>Metric Selection: the chosen KPIs are on the right</p></figcaption></figure>

A team league can use every category: Project Management, Development, Code Review, Delivery (DORA), Code Quality, Security, Performance, Symptoms, and Test & QA. See [Metrics List](https://docs.oobeya.io/getting-started/metrics) for the definitions.

### Step 3: KPI Scoring

Every KPI already has scoring rules. You can keep them or set your own. Choose a KPI on the left, and change its **Condition**, **Value** and **Points** on the right.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FLkG8BUAb5VuuPAWHyx8z%2Fgam-team-scoring.png?alt=media&#x26;token=f9a81f99-1306-4b35-b22d-278422bf7a6e" alt="KPI Scoring: your own limits for Code Review Cycle Time"><figcaption><p>KPI Scoring: your own limits for Code Review Cycle Time</p></figcaption></figure>

Example for Code Review Cycle Time:

| Condition    | Value        | Points |
| ------------ | ------------ | ------ |
| Less than    | 1 day        | 5      |
| Between      | 1 and 3 days | 3      |
| Greater than | 3 days       | 0      |

Check your rules with care, because Oobeya does not check their logic:

* **No gaps.** A value that no rule covers gets 0 points.
* **No overlaps.** If two rules cover a value, the last one in the list counts. **Between** includes both ends.
* **The right direction.** For times, lower is better. For ratios, higher is better.
* **Use Day or Hour for times.** Do not use the unit **Month**, because the round then fails.
* **One to five rules** for each KPI. Click **+ Scoring Rule** to add one, or **Remove** to delete one.
* **Symptoms** have two fixed rules, **Exists** and **Not Exists**. You only set the points.

{% embed url="https://youtu.be/QUsbgjcuzjA" %}

### Step 4: Manual KPIs (Optional)

Add a KPI that Oobeya cannot measure, for example knowledge sharing. A referee scores it in every round. Until then, it has 0 points.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FzYqlMgYLQbtKXgpfDrz3%2Fgam-team-manual.png?alt=media&#x26;token=f0853012-1c86-45c6-a549-3250ad385d90" alt="A manual KPI that a referee scores in every round"><figcaption><p>A manual KPI that a referee scores in every round</p></figcaption></figure>

Click **+ Manual KPI** and fill in **Category**, **KPI Name**, **Max Points** and **Description (Scoring Criteria)**. All four are required, and **Max Points** must be at least 1. Describe clearly when a team gets full points, so that every referee scores in the same way.

### Step 5: Team Selection

Tick the teams, or tick a department to take all teams below it. Then click the **>** arrow.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FtQI1HIDtWaDTfLgfbRcD%2Fgam-team-selection.png?alt=media&#x26;token=9dac163e-72c8-41c8-ba70-80a19aba726f" alt="Team Selection: eight teams are in the league"><figcaption><p>Team Selection: eight teams are in the league</p></figcaption></figure>

### Step 6: Final Review

Check the KPIs and the teams, and click **Done**. After about a minute, the status changes from **Waiting for generate round** to **Active**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F5XzaWijFo9iIETZs4Ez1%2Fgam-team-active.png?alt=media&#x26;token=99728fbd-ca8b-40a4-a73b-75b51ce48e62" alt="The league is active"><figcaption><p>The league is active</p></figcaption></figure>

{% hint style="info" %}
**Check Total Teams** on the league page. If the number is lower than you expect, a team has no Team Scorecard.
{% endhint %}

You do not need to finish in one go. Oobeya keeps a draft in your browser, and **New League** offers to continue it. The draft is not visible in another browser or to a colleague.

## Rounds of the League

| Scoring Interval | A round ends                 |
| ---------------- | ---------------------------- |
| **Weekly**       | Every Sunday                 |
| **Bi-Weekly**    | Every second Sunday          |
| **Monthly**      | On the last day of the month |

To see the plan, click **Rounds** in League Management and choose **Scheduled for the next round** in the **State** filter. The list first shows only the rounds that wait for approval, so it is empty in a new league.

## Update a League

Click the pencil in League Management. You can change the name, referees, admins, end date, KPIs, scoring rules and teams.

{% hint style="warning" %}
**Approve the waiting rounds first.** When you save, Oobeya calculates the rounds that are pending or failed again, and the points that a referee gave by hand are lost. Approved rounds keep their points.
{% endhint %}

## End or Delete a League

* **End it:** a league ends after its **End Date**, when its last round is approved. Set this date when you create the league. If you add it later, the rounds that are already scheduled stay in the list. The results of an ended league stay visible.
* **Delete it:** click the bin. The league disappears and its open rounds are cancelled. You cannot undo this.

## Frequently Asked Questions

<details>

<summary>A team is missing in the league. Why?</summary>

It has no Team Scorecard. Create the scorecard, then update the league and add the team again.

</details>

<details>

<summary>Why is Next Step grey?</summary>

A required field is empty, you ticked KPIs or teams without clicking the **>** arrow, or a manual KPI is not complete (for example, **Max Points** is 0).

</details>

<details>

<summary>Can a department compete as one team?</summary>

No. When you tick a department, Oobeya adds the teams below it.

</details>

## Next Steps

* [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds): check and approve the points
* [Gamification](https://docs.oobeya.io/gamification/gamification): read the leaderboard with your teams
