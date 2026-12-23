---
description: >-
  Create a league in which developers earn points for good habits, such as
  reviewing and helping others.
---

# Gamification for Individuals

In an individual league, developers earn points for themselves. It works well for a group that wants to practice a habit, such as reviewing quickly or helping others. For the concepts and the leaderboard, see [Gamification](https://docs.oobeya.io/gamification/gamification).

{% embed url="https://youtu.be/HobYAGOwSxU" %}

## Is an Individual League Right for You?

{% hint style="warning" %}
**People see their own name in a ranking.** Ask the group first, and agree on the KPIs together. We recommend that you start with a [team league](https://docs.oobeya.io/gamification/gamification-for-teams), and do not use the points for performance reviews.
{% endhint %}

| Works well                              | Better as a team league                                      |
| --------------------------------------- | ------------------------------------------------------------ |
| A group that wants to learn a new habit | Goals that a team reaches together, such as quicker releases |
| KPIs that everyone can influence alone  | KPIs that depend on others, such as lead time for changes    |
| People with similar work                | People with very different roles or projects                 |

## Before You Start

* **Switch the feature on:** an administrator enables **Individual Scorecard** under **Administration > Feature Management**. Without it, Oobeya offers only team leagues. The switch also makes the personal scorecards available, so decide this together.
* **Your role:** Gamification Admin, Admin or Super Admin.
* **Active people:** only active developers can join. Inactive ones are left out, and you see no message.
* **Linked accounts:** Oobeya finds the work of a person through the accounts in their profile. If the Git or Jira account is missing, the KPIs have no data. See [Adding Related Accounts](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile).
* **Referees:** choose one to five people, and tell them. A referee should not score their own points.

A Team Scorecard is not needed.

## How It Differs from a Team League

|                      | Team league                        | Individual league                                              |
| -------------------- | ---------------------------------- | -------------------------------------------------------------- |
| **Step 5**           | Team Selection                     | Individual Selection, with filters for roles and tags          |
| **KPIs**             | All categories                     | A shorter list, see below                                      |
| **What is measured** | The sources in the Team Scorecard  | The work of the person in all analyzed repositories and boards |
| **Who can see it**   | All members and leads of the teams | Only the participants and the leads of their teams             |

Everything else is the same: rounds, points, referees and the leaderboard.

## KPIs You Can Use

| Category               | KPIs                                                                                                                                                                              |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code Review**        | Code Review Cycle Time, Time to Merge, Pull Request Count, Reviewed Pull Request Count, Reviewed Pull Request Ratio, Pull Request Comment Count, Needs Work Count                 |
| **Development**        | Coding Efficiency, Coding Impact Score, Rework Rate, Coding Days per Week, New Work Rate, Refactor Rate, Help Others Rate                                                         |
| **Project Management** | Cycle Time, Lead Time, Closed Work Item Count, Fixed Bug Count, Velocity, Kanban Lead Time, Kanban Cycle Time, Kanban Actual Reaction Time, Kanban Throughput                     |
| **Code Quality**       | Reliability Score, Maintainability Score, Technical Debt, Security Score, Security Severity Blocker, Security Severity High. Each one is available as **Overall** and **Period**. |
| **Manual KPIs**        | Any KPI that a referee scores by hand                                                                                                                                             |

Work item KPIs count the items that are assigned to the person. Delivery (DORA), symptoms, test coverage, performance and test KPIs are not in the list, because they describe a team or an application.

{% hint style="success" %}
**Prefer habits to volume.** Review time, reviewed pull requests and help for others are good choices. A high number of commits or closed items is easy to reach with small or unnecessary work.
{% endhint %}

## Create an Individual League

Go to **Engagement > Gamification > League Management** and click **New League**. Under **Choose a League Type**, click **Create** on the **Individual Leagues** card.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FxgqtDoecVIDUXfU5YWqd%2Fgam-choose-type.png?alt=media&#x26;token=92b440ca-af64-4001-9652-f439ceab3a89" alt="Choose a League Type"><figcaption><p>Choose a League Type</p></figcaption></figure>

### Step 1: League Setup

Enter the name, the referees, the scoring interval and the dates. The fields are the same as in a [team league](https://docs.oobeya.io/gamification/gamification-for-teams#step-1-league-setup).

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FWS9jKUVd5FapntmudV8E%2Fgam-person-setup.png?alt=media&#x26;token=27a68618-aea4-4457-bfa7-570d8feb339d" alt="League Setup of an individual league"><figcaption><p>League Setup of an individual league</p></figcaption></figure>

{% hint style="warning" %}
**You cannot change these later:** league type, scoring interval and start date.
{% endhint %}

### Step 2: Metric Selection

Tick the KPIs and click the **>** arrow. Three to five KPIs are enough for one person.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FNLHna48EMbMaJukUMttE%2Fgam-person-metrics.png?alt=media&#x26;token=5c5fc053-289f-4959-9f5e-e4dc480347ae" alt="Metric Selection: KPIs that can be measured for one person"><figcaption><p>Metric Selection: KPIs that can be measured for one person</p></figcaption></figure>

### Step 3: KPI Scoring

Keep the rules or set your own limits. The rules work as in a [team league](https://docs.oobeya.io/gamification/gamification-for-teams#step-3-kpi-scoring). Choose limits for one person: a team reviews many more pull requests than one developer.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FbWiIDoE1l5ZnKOUKmbdY%2Fgam-person-scoring.png?alt=media&#x26;token=b3f5d769-e300-4521-be5e-df9993c27add" alt="KPI Scoring for the chosen KPIs"><figcaption><p>KPI Scoring for the chosen KPIs</p></figcaption></figure>

### Step 4: Manual KPIs (Optional)

Use a manual KPI for something that no tool measures, for example a talk, a pairing session or a guide for colleagues.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FA6r95p9u8TAdE2qS3EG4%2Fgam-person-manual.png?alt=media&#x26;token=a0a2b03d-abf7-413e-9128-fe71108e0f1a" alt="A manual KPI for sharing knowledge"><figcaption><p>A manual KPI for sharing knowledge</p></figcaption></figure>

### Step 5: Individual Selection

1. Use **Roles** and **Tags** to show only the people you need, for example developers with the tag Backend.
2. Tick single people, or tick a team to take everyone in it that the filter shows.
3. Click the **>** arrow. **Selected** shows how many people are in the league.

People without a team are listed under **Unmapped Developers**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FVJ4Q1zQgtpGl7cBVAigp%2Fgam-person-selection.png?alt=media&#x26;token=7052ede3-e0a0-4b9f-bcfc-de5dc709ee8b" alt="Individual Selection with the filters for roles and tags"><figcaption><p>Individual Selection with the filters for roles and tags</p></figcaption></figure>

### Step 6: Final Review

Check the KPIs and the people with their teams, and click **Done**. After about a minute, the league is **Active**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FcOf5IoMET4Eui9KXV4A8%2Fgam-person-review.png?alt=media&#x26;token=524676c8-5631-4da2-8f5a-bef60221c6cd" alt="Final Review: the KPIs and the developers"><figcaption><p>Final Review: the KPIs and the developers</p></figcaption></figure>

## Read an Individual League

Go to **Engagement > Gamification > Leagues** and click **Open** on the **Individual Leagues** card. The page has the same parts as a team league, see [Read a League](https://docs.oobeya.io/gamification/gamification#read-a-league).

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FZoFY0Lroija86JdnTrza%2Fgam-person-leaderboard.png?alt=media&#x26;token=ba21eae4-540b-4d17-88ed-c75e03f8bba2" alt="Leaderboard of an individual league"><figcaption><p>Leaderboard of an individual league</p></figcaption></figure>

**For participants:** open the last round and click your name. You see every KPI with its value and points. Click **+** to see what the next limit is. Then choose one KPI to work on in the next round.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FT4GG8qiYX9FeIEn6aI0I%2Fgam-person-round.png?alt=media&#x26;token=47c5ea9e-c3aa-48f4-89c6-b51cc36a9cef" alt="One person&#x27;s points in a round"><figcaption><p>One person's points in a round</p></figcaption></figure>

## Check and Approve the Rounds

A referee approves every round. The page is called **Confirm Developer Points** and works as in a team league. See [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds).

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FYXhvXHaeGzWFmUdHwpBt%2Fgam-person-approve.png?alt=media&#x26;token=7eb2f5c8-2ee0-4f53-9ded-fec82078fc48" alt="Confirm Developer Points"><figcaption><p>Confirm Developer Points</p></figcaption></figure>

## Frequently Asked Questions

<details>

<summary>I only see team leagues. Why?</summary>

The Individual Scorecard feature is off. Ask your Oobeya administrator.

</details>

<details>

<summary>Can my colleagues see my points?</summary>

The other participants of the league can. Colleagues in your team who are not in the league cannot. The leads of your team, the referees, the league admins and the Oobeya administrators can.

</details>

<details>

<summary>A person has no points for a KPI. What can I check?</summary>

First check the accounts in the person's profile. If they are correct, open the round and click **+** next to the KPI: the value may be outside the limits.

</details>

<details>

<summary>Can teams and individuals be in the same league?</summary>

No. Create two leagues.

</details>

## Next Steps

* [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds): check and approve the points
* [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams): create a team league
