---
description: >-
  For referees: check the points of a round, score manual KPIs, correct mistakes
  and approve.
---

# Manage Rounds

Points count only after a referee approves the round. This page is for referees: check the round, score the manual KPIs, correct what is wrong, and approve. It works the same way in team and individual leagues.

{% hint style="info" %}
**Nobody receives a notification** when a round is waiting. Agree on a fixed day, for example the Monday after the round ends.
{% endhint %}

## Open the Round

1. Go to **Engagement > Gamification > League Management**.
2. Click **Rounds** next to the league. The list shows the rounds with the state **Pending Approval**.
3. Click **View Scores**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FgMG4y1R0geZ7vdBZ1zPh%2Fgam-rounds-pending.png?alt=media&#x26;token=324ba099-e4d6-4006-b13d-4a27f8195e09" alt="Rounds that wait for approval: only the oldest one has View Scores"><figcaption><p>Rounds that wait for approval: only the oldest one has View Scores</p></figcaption></figure>

Rounds are approved in order. Only the oldest waiting round has **View Scores**. When you approve it, the next one gets the button.

## Check the Points

Choose a team or a developer on the left. The table shows one row for each KPI.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FCfpU2Sc9qiksJrdBpg6f%2Fgam-rounds-check.png?alt=media&#x26;token=6e2d8eb0-daf9-40d8-a261-923350321190" alt="Confirm Team Points: every KPI with its value and points"><figcaption><p>Confirm Team Points: every KPI with its value and points</p></figcaption></figure>

| Column                | Meaning                                                                 |
| --------------------- | ----------------------------------------------------------------------- |
| **Metric Value**      | The measured value.                                                     |
| **Calculated Points** | What the scoring rules gave. It never changes when you correct a score. |
| **Points**            | What counts. You can change it.                                         |
| **Scoring**           | Automated or manual, with the period that was measured.                 |

Click **+** to see the scoring rules of a KPI. This explains most zeros: the value is outside the limits, or no rule covers it.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F4wVRUKIqYu51xJaLcxRt%2Fgam-rounds-why.png?alt=media&#x26;token=0a28f881-ad8d-423b-b40a-4c36070b9a5c" alt="Why zero points: the review time is above the last limit"><figcaption><p>Why zero points: the review time is above the last limit</p></figcaption></figure>

## Score the Manual KPIs

Type the points in the row of the manual KPI, and click **Update**. You cannot give more than the maximum points of that KPI. Without your points, a manual KPI counts as 0.

## Correct a Score

Sometimes the data is wrong, for example because a tool was not connected for some days. Change the **Points** and click **Update** in that row. **Calculated Points** stays next to it, so the change is easy to see.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FrJB4xQooIYrlWK36Zeui%2Fgam-rounds-correct.png?alt=media&#x26;token=22a795a9-66f7-45ae-8d87-1738c17522ca" alt="A corrected score: Points and Calculated Points are different"><figcaption><p>A corrected score: Points and Calculated Points are different</p></figcaption></figure>

Oobeya does not ask for a reason. Write it down and tell the team.

## Recalculate a Round

Did you repair missing data? Click **Recalculate** first. Oobeya calculates the whole round again.

{% hint style="warning" %}
**Recalculate removes your corrections in this round.** So recalculate first and correct afterwards. Check the points of the manual KPIs again, too.
{% endhint %}

## Approve the Round

When everything is checked, click **Approve** and confirm. The points are now in the leaderboard.

## Change an Approved Round

1. In **Rounds**, choose **Approved** in the **State** filter.
2. Click **Edit Round** and confirm. The message warns that all values can be calculated again, so note your manual points and corrections first. The round goes back to **Pending Approval**, and its points leave the leaderboard until you approve it again.
3. Open it with **View Scores**, correct the points, and approve it once more.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FXB0ZkvJtR8w9lPMrtlRa%2Fgam-rounds-edit.png?alt=media&#x26;token=b4e9a370-79b4-4dbe-90ec-6a038c0a751d" alt="Approved rounds with Edit Round"><figcaption><p>Approved rounds with Edit Round</p></figcaption></figure>

## Round States

| State                            | Meaning                                                                                                          |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Scheduled for the next round** | The round has not ended yet.                                                                                     |
| **In Progress**                  | Oobeya is calculating the points.                                                                                |
| **Pending Approval**             | The points are ready. A referee needs to check them.                                                             |
| **Approved**                     | The points are in the leaderboard.                                                                               |
| **Failed**                       | The calculation did not work. The **Message** column shows the reason. Oobeya tries again a few times by itself. |
| **Cancelled**                    | The round is not used, for example because the league was deleted.                                               |

## Who Can Do What

| Action                   | Referee of the league | Admin, Super Admin | Gamification Admin |
| ------------------------ | --------------------- | ------------------ | ------------------ |
| Give or change points    | Yes                   | Only as a referee  | Only as a referee  |
| Recalculate and approve  | Yes                   | Yes                | Only as a referee  |
| Reopen an approved round | Yes                   | Yes                | Only as a referee  |

A referee does not need a special role.

## Frequently Asked Questions

<details>

<summary>I cannot open the latest round. Why?</summary>

An older round is still waiting. Approve the oldest one first.

</details>

<details>

<summary>I approved the round. Can I still change a score?</summary>

Yes, with **Edit Round**. See [Change an Approved Round](https://docs.oobeya.io/gamification/manage-rounds#change-an-approved-round).

</details>

<details>

<summary>The round list is empty. Is something wrong?</summary>

Probably not. The list first shows only rounds that wait for approval. Choose **Approved** or **Scheduled for the next round** in the **State** filter to see the others.

</details>

## Next Steps

* [Gamification](https://docs.oobeya.io/gamification/gamification#read-a-league): read the leaderboard with your teams
* [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams) and [Gamification for Individuals](https://docs.oobeya.io/gamification/gamification-for-individuals): change the rules of a league
