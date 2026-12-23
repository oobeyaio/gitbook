---
description: >-
  Leagues for teams and individuals: how rounds and points work, how to read the
  leaderboard, and who can do what.
icon: trophy
---

# Gamification

Gamification turns engineering KPIs into a friendly league. Teams or individuals earn points in every round, everybody sees the same rules, and progress is easy to celebrate.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fu8xR4ItCHDMYgo7LW23K%2Fgam-leaderboard.png?alt=media&#x26;token=9e79ba01-3917-45bb-b193-72a3f0cba6cc" alt="A league: Leaderboard with the points of the last rounds"><figcaption><p>A league: Leaderboard with the points of the last rounds</p></figcaption></figure>

## Choose Your League Type

|                         | **Team league**                                                                       | **Individual league**                                                                                                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Who earns points**    | Teams                                                                                 | Developers                                                                                                                                                                                                                           |
| **What you need first** | A [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) for every team | The [Individual Scorecard](https://docs.oobeya.io/scorecards/individual-scorecards) feature switched on, and people with [linked accounts](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile) |
| **KPIs**                | All KPI categories, including delivery (DORA) and symptoms                            | KPIs that can be measured for one person, such as reviews, coding and assigned work items                                                                                                                                            |
| **Who can see it**      | Members and leads of the teams in the league                                          | The participants and the leads of their teams                                                                                                                                                                                        |
| **A good fit when**     | You want to improve how a team delivers together                                      | A group wants to practice a habit, such as reviewing or helping others                                                                                                                                                               |
| **Set it up**           | [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams)  | [Gamification for Individuals](https://docs.oobeya.io/gamification/gamification-for-individuals)                                                                                                                                     |

{% hint style="success" %}
**Not sure?** Start with a team league. Good delivery is teamwork, and a team can act on its result together.
{% endhint %}

## Key Concepts

| Term             | Meaning                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| **League**       | A competition with its own name, participants, KPIs and dates.                                        |
| **Round**        | One scoring period: a week, two weeks or a month.                                                     |
| **KPI**          | What is measured. Automated KPIs come from your connected tools. Manual KPIs are scored by a referee. |
| **Scoring rule** | A limit and its points. For example: Code Review Cycle Time below 1 day gives 5 points.               |
| **Referee**      | A person who checks each round, scores the manual KPIs and approves the points.                       |
| **League Admin** | A person who manages the settings of the league.                                                      |

## How It Works

1. A Gamification Admin creates the league: KPIs, scoring rules, participants and referees.
2. Oobeya creates the rounds and calculates the points soon after each round ends.
3. A referee checks the round and approves it.
4. The approved points appear in the leaderboard.

**The points of a round** are the sum of the points of all its KPIs. **The points of a league** are the sum of all approved rounds.

{% hint style="info" %}
**Most KPIs look at the last 30 days up to the end of the round,** also in a weekly league. An improvement therefore shows up step by step: over four or five rounds in a weekly league, and two or three in a bi-weekly league. Some KPIs use the last 5 sprints or the current overall value instead. Referees see the period of each KPI in the **Scoring** column when they check a round.
{% endhint %}

**What if there is no data?**

* The KPI has no data source for this participant: it is left out of the score. It does not count as zero.
* The source is connected, but nothing happened: some KPIs that count activity, such as Pull Request Count, get the points of their lowest rule.

## Read a League

Open **Engagement > Gamification > Leagues**. If individual leagues are available, choose **Team Leagues** or **Individual Leagues** first. The tabs at the top show the leagues that you can see.

### Position Over Time

The place of each participant in each round. It uses the points of that round only, so the order can differ from the leaderboard.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FYZvgmDaFvSRBU71MWpsd%2Fgam-position.png?alt=media&#x26;token=1ca9ffe5-7073-467d-94e9-53b478c071c2" alt="Position Over Time: the place in each round"><figcaption><p>Position Over Time: the place in each round</p></figcaption></figure>

### Leaderboard

* **Point** is the total of all approved rounds.
* **Last Points** shows up to five recent rounds, the oldest on the left. The arrows compare each round with the one before.

{% hint style="success" %}
**Look at the arrows, not only at the first place.** A team that improves in every round deserves the applause too.
{% endhint %}

### KPI Trend

Points by round. Select a KPI and switch **Show Points** off to see the real values, for example the review time in hours. You can change to a chart or export to Excel.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FmhpcWbMjZJIVRqCw5eK6%2Fgam-kpi-trend.png?alt=media&#x26;token=0a7b0e44-dc1b-4f50-8e29-ed77152cd162" alt="KPI Trend with Show Points off: the real review times"><figcaption><p>KPI Trend with Show Points off: the real review times</p></figcaption></figure>

### KPIs Applied in This League

The rule book. Click **+** next to a KPI to see its limits and points.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FegJDOzyNWNF14VrqNoOL%2Fgam-kpis-applied.png?alt=media&#x26;token=c2e9aa68-534b-4ab1-8c52-802c2e30ac5f" alt="KPIs applied in this league, with the limits and points"><figcaption><p>KPIs applied in this league, with the limits and points</p></figcaption></figure>

### Last 10 Rounds

**Approved** rounds count in the leaderboard. Rounds under **Pending Approvals** do not count yet. Click a round to see why a participant got its points: the value, the calculated score and the final score of every KPI.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FyW3ypCZ7Swm5t9pLZAHn%2Fgam-round-detail.png?alt=media&#x26;token=3ee42004-c42e-4c3e-9dd8-165c3920a3b7" alt="A round: values, scores and the limits of one KPI"><figcaption><p>A round: values, scores and the limits of one KPI</p></figcaption></figure>

## Round Management

Points count only after a referee approves the round. Nobody receives a notification when a round is waiting, so agree on a fixed day to check it.

### Update Scores

A referee can score manual KPIs, correct a calculated score and recalculate a round. See [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds).

## Authorization

| Action                                                   | Who                                                                                                        |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Create a league                                          | Gamification Admin, Admin, Super Admin                                                                     |
| Update or delete a league                                | Its League Admins and its creator (with the Gamification Admin role), Admin, Super Admin                   |
| Give or change points                                    | The referees of the league                                                                                 |
| Approve or recalculate a round, reopen an approved round | The referees of the league, Admin, Super Admin                                                             |
| See a team league                                        | Members and leads of its teams, its referees, League Admins and creator, Admin, Super Admin                |
| See an individual league                                 | Its participants and the leads of their teams, its referees, League Admins and creator, Admin, Super Admin |

{% hint style="info" %}
The **Gamification Admin** role does not include approving. If the same person should also approve, add them as a referee of the league.
{% endhint %}

Roles are given on the user's page, see [Understanding Roles in Oobeya](https://docs.oobeya.io/administration/user-management-single-sign-on-auth-settings/understanding-roles-in-oobeya).

## Tips for a Healthy League

* **Choose one habit.** Four to six KPIs are enough for a team league, and three to five for an individual league. With more, nobody knows what to work on.
* **Reward habits, not volume.** Quick reviews and reliable tests are better goals than a high number of commits.
* **Set limits that most can reach.** Put the middle rule near today's values, and make the top rule a stretch.
* **Share the rules first.** Explain the KPIs, the limits and the referees before round 1.
* **Celebrate progress.** Mention the most improved, not only the winner.
* **Keep it a game.** Do not use league points for salaries or performance reviews.

## Frequently Asked Questions

<details>

<summary>Why is my league empty?</summary>

The leaderboard fills after the first round is approved. Open **League Management > Rounds** and check whether a round has the state **Pending Approval**.

</details>

<details>

<summary>Why did my points not change after we improved?</summary>

Most KPIs look at the last 30 days. Older results are still part of the value. The effect grows in the next rounds.

</details>

<details>

<summary>Can Oobeya MCP help?</summary>

Yes, for reading. Ask your AI assistant for example "Which rounds are waiting for approval in our leagues?". It reads leagues, standings, rounds and KPI trends. It cannot create a league, give points or approve a round.

</details>

## Next Steps

* [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams): create a team league
* [Gamification for Individuals](https://docs.oobeya.io/gamification/gamification-for-individuals): create an individual league
* [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds): check and approve the points
