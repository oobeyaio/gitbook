---
description: How are the teams of a unit doing? One page for managers and directors.
---

# Executive View

The Executive view turns a Team Scorecard into a short report. You see what changed, what needs an owner, and which teams need help. It works for a single team, a department and the whole organization.

{% embed url="https://youtu.be/mfIkF9dFDRE" %}

## Open the Executive View

1. Open **Team Health** and click a team or a unit. To see the whole organization, click the unit at the top.
2. Click **Executive** at the top right.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FY6zheJ0bYjECK4dA33ec%2Fth-exec-top.png?alt=media&#x26;token=eac30d29-1130-48b1-8412-65618ce4fe4c" alt="Executive view: the summary, the areas and the trends"><figcaption><p>Executive view: the summary, the areas and the trends</p></figcaption></figure>

## Read It from Top to Bottom

### Summary

A few sentences tell you how many areas are improving, the biggest win, the main risk and the number of critical symptoms. Click **Look into it** to open the details.

### Areas

| Area               | What it looks at                        |
| ------------------ | --------------------------------------- |
| **Delivery Speed** | Lead time and deployment frequency      |
| **Quality**        | Change failure rate and rework          |
| **Predictability** | Finished sprint work and unplanned work |
| **AI Adoption**    | How much new code is written with AI    |
| **Team Health**    | Open symptoms                           |

The first four areas show **Improving**, **Stable** or **Worsening**, based on the last three months. **Not Active** means that Oobeya does not have enough monthly data for that area yet. **AI Adoption** appears only with the AI Usage module.

**Team Health** uses its own words:

| State       | Meaning                                               |
| ----------- | ----------------------------------------------------- |
| **Healthy** | No critical symptom and no warning                    |
| **Watch**   | One or two critical symptoms, or at least one warning |
| **At Risk** | Three or more critical symptoms                       |

### Trends

Three charts show the last 12 months: lead time, change failure rate, and AI share of new code. The AI chart needs the AI Usage module. The charts tell you whether this month is an exception or a direction.

### Wins, Watch and Act Now

| List        | What to do with it                   |
| ----------- | ------------------------------------ |
| **Wins**    | Share what works, and say thank you. |
| **Watch**   | Keep an eye on it.                   |
| **Act Now** | Give it an owner.                    |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FkiLBWsu75ERM6WGMNI9F%2Fth-exec-teams.png?alt=media&#x26;token=1574c1c3-70e2-41f5-b5eb-a3000eae14df" alt="Wins, Watch, Act Now and the three groups of teams"><figcaption><p>Wins, Watch, Act Now and the three groups of teams</p></figcaption></figure>

### Teams

For a unit above teams, the last part sorts the units directly below into three groups. Click a name to open that unit in the same view.

| Group               | Meaning                                           |
| ------------------- | ------------------------------------------------- |
| **Leading**         | Improving in most areas. A good example to share. |
| **Steady**          | No big change either way.                         |
| **Needs Attention** | Slowing down, or with critical symptoms.          |

<details>

<summary>How Oobeya chooses the group</summary>

Each unit gets or loses points:

| Signal                                        | Up                                                        | Down                       |
| --------------------------------------------- | --------------------------------------------------------- | -------------------------- |
| **Lead time**, compared with three months ago | At least 8% shorter: +1                                   | At least 10% longer: -1    |
| **Predictability** of the last sprints        | 80% or higher: +1                                         | Below 65%: -1              |
| **AI share of new code**                      | More than 2 points higher than in the previous period: +1 |                            |
| **Critical symptoms**                         |                                                           | Two: -1. Three or more: -2 |

Two points or more is **Leading**. Minus one or less is **Needs Attention**. Everything else is **Steady**. A signal without data does not count.

</details>

## From the Report to the Reason

A good average can hide a team that needs help. Go down step by step:

1. In **Needs Attention**, click the unit.
2. Repeat this until you reach a team.
3. Switch to **Detailed** and open the stage with the problem.
4. Open the symptom and read **Improvement Areas**.
5. Agree on one step with the team lead, and check the same trend next month.

{% hint style="success" %}
Start with a question, not with a verdict. What slows this team down? What have you already tried? What decision do you need from me?
{% endhint %}

## Common Questions

<details>

<summary>Why is there no single score?</summary>

One number hides the reason. The areas, trends and symptoms show you where to act.

</details>

<details>

<summary>Why is an area Not Active?</summary>

The area compares months, so it needs about four months of data. First check that the data is there: Delivery Speed, for example, needs deployments in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the teams.

**Predictability** is Not Active for now, even for teams with a Scrum board. You find it on the Scrum panel of the [Team Scorecard](https://docs.oobeya.io/team-health/project-analytics-scrum-teams-widget).

</details>
