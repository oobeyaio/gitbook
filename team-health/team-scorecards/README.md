---
description: One page that shows how a team works, from planning to production.
---

# Team Scorecard

The Team Scorecard shows how one team works, from planning to production, on a single page. It tells you what is getting better, what is slowing the team down, and where to look next.

To open it, go to **Team Health** and click a team.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FfHSZO17nm7YKA5kopLHp%2Fth-scorecard.png?alt=media&#x26;token=13591f3f-0b59-4f98-879f-0cabc3e47942" alt="Team Scorecard in the Detailed view"><figcaption><p>Team Scorecard in the Detailed view</p></figcaption></figure>

{% embed url="https://youtu.be/rvzpunsGZLo" %}

## Two Views

| View          | Best for                                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| **Detailed**  | Teams and team leads who want to find the cause of a problem. This page describes it.                     |
| **Executive** | Leaders who want a short report. See [Executive View](https://docs.oobeya.io/team-health/executive-view). |

Switch between them at the top right. Oobeya remembers your choice on this browser.

## The Top Bar

| Control         | What it does                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| **Team name**   | Click the arrow next to it to open another team.                                                              |
| **Members**     | Add and remove members. Only administrators, the team's leads and people with this permission see the button. |
| **Excel icon**  | Exports a report, for example **Team Coding Efficiency** or **Development Excellence**.                       |
| **Update**      | Opens the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team.                    |
| **Round arrow** | Checks the symptoms of the team again. You need the permission to edit the team.                              |
| **Date range**  | Sets the period for the page, for example the last 90 days.                                                   |

## The Most Critical Signal

The left side starts with the team: its lead, level, members and tools.

Below it, **Most critical active signal** names the most serious open [symptom](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog) of the team, with possible causes. Click **View symptoms** to see all of them. If the team has no open symptoms, the card says so.

## Key Metrics Overview

The overview shows up to eight metrics, each compared with the previous period. Click one of the first four cards to see its trend in the large chart.

### Choose Your Own Metrics

1. Click **Customize Metrics**.
2. Remove a metric you do not need, then add another one from the list. You can choose up to eight.
3. Drag the metrics into the order you want. The first four become the large cards.
4. Click **Save**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FXXYsYRwcvQtMdc0m9cPN%2Fth-customize.png?alt=media&#x26;token=aace221c-6805-4f5c-952e-ca6b98294c68" alt="Customize Key Metrics"><figcaption><p>Customize Key Metrics</p></figcaption></figure>

Your choice is saved only for you. Your colleagues keep their own. **Reset to Default** brings back the standard selection.

<details>

<summary>All metrics you can choose</summary>

| Group            | Metrics                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **DORA**         | Lead Time for Changes, Change Failure Rate, Deployment Frequency, Mean Time to Restore                                                                                   |
| **Development**  | Coding Efficiency, Coding Impact per Developer, PR Cycle Time, Time to First Review, PR Size (median), Rework Rate                                                       |
| **Code Quality** | Added Technical Debt, Code Quality Issues, Test Coverage, Production Bugs, Security Vulnerabilities                                                                      |
| **Project**      | Sprint Predictability, Critical Symptoms, Sprint Velocity, Issue Cycle Time, Unplanned Work                                                                              |
| **AI Coding**    | AI Share of New Code, Developers Using AI, AI Rework, AI PR Size (median), AI Maturity, Reclaimed Capacity, AI-Assisted PRs, AI Suggestion Acceptance, AI Code Retention |

AI Coding metrics need the AI Usage module. A metric marked **No trend yet** has no trend line. Some of these metrics show only their value, and others are not available yet. The [Metrics List](https://docs.oobeya.io/getting-started/metrics) explains the metrics. See also [AI Coding Impact and AI Maturity](https://docs.oobeya.io/team-health/ai-coding-impact-and-ai-maturity).

</details>

## Delivery Pipeline

The pipeline follows the work through its stages. Each stage shows one main figure and its open symptoms. Click a stage to see its details below.

| Stage                  | The question it answers                                                                                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Adaptation**         | How fast do new developers settle in? See [Developer Onboarding Metrics](https://docs.oobeya.io/team-health/developer-onboarding-metrics-widget).                     |
| **AI Coding Impact**   | What has changed since the team started to code with AI? See [AI Coding Impact and AI Maturity](https://docs.oobeya.io/team-health/ai-coding-impact-and-ai-maturity). |
| **Project Management** | Does the team finish what it plans? See [Scrum and Kanban](https://docs.oobeya.io/team-health/project-analytics-scrum-teams-widget).                                  |
| **Development**        | What is the team working on, and which pull requests are waiting? See [Development Stage](https://docs.oobeya.io/team-health/team-scorecards/development-stage).      |
| **Code Quality**       | Does the code stay easy to maintain? See [Code Quality Stage](https://docs.oobeya.io/team-health/team-scorecards/code-quality-stage).                                 |
| **Security**           | Which vulnerabilities are open? See [Security Stage](https://docs.oobeya.io/team-health/team-scorecards/security-stage).                                              |
| **Test**               | How well is the product tested? See [Test Stage](https://docs.oobeya.io/team-health/team-scorecards/test-stage).                                                      |
| **Delivery**           | How fast and how safely do changes reach production? See [Delivery Stage](https://docs.oobeya.io/team-health/team-scorecards/delivery-stage).                         |
| **Monitoring**         | How does the product behave in production? See [Monitoring Stage](https://docs.oobeya.io/team-health/team-scorecards/monitoring-stage).                               |

**Project Management**, **Development**, **Code Quality** and **Delivery** are always there. They are grey when they have no data. The other stages appear only when the tool or the module behind them is set up.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FhWEUNRUczXY3dFCNJBqP%2Fth-delivery.png?alt=media&#x26;token=2b22c9f5-d2a7-434d-b473-73c99a36847f" alt="The Delivery stage: where the lead time goes"><figcaption><p>The Delivery stage: where the lead time goes</p></figcaption></figure>

## Symptoms

The **Symptoms** panel sits next to the stage you opened and shows the symptoms of that stage. **Show all** lists the symptoms of every stage.

Click a symptom to read why it matters, what can cause it, and what helps. Open **Improvement Areas** for ideas you can try.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F8lfT2IrJXwBpP0NlYtwa%2Fth-symptoms.png?alt=media&#x26;token=62c48288-7eec-4dc5-8814-34ac8f968098" alt="A symptom with its explanation"><figcaption><p>A symptom with its explanation</p></figcaption></figure>

If a symptom does not apply to your team, click **Deactivate**. It moves to the **Deactive** tab and stays there, even when Oobeya finds it again. Click **Activate** to bring it back. You need the permission to edit the team, and you can do this only for a team, not for a unit above teams.

## Units above Teams

Departments and other units have a Team Scorecard too. It combines the teams below:

| Numbers                 | How they are combined                                  |
| ----------------------- | ------------------------------------------------------ |
| **DORA metrics**        | The average of the units directly below.               |
| **Code and AI numbers** | Calculated from all developers and repositories below. |
| **Symptoms**            | Every symptom that a team below has.                   |

These units have no setup of their own.

## A Weekly Routine

Fifteen minutes a week are enough. Use the same period every time.

1. **Direction:** is Lead Time for Changes going up or down?
2. **Delivery:** which part of the lead time is the slowest?
3. **Pull requests:** what is waiting for a review?
4. **Sprint:** did the plan fit?
5. **Symptoms:** choose one improvement for this week.

{% hint style="success" %}
Use the page to start a conversation, not to grade people. There is no single score, because one number would hide the reason behind it.
{% endhint %}

## Common Questions

<details>

<summary>Why are the DORA metrics empty?</summary>

The team has no deployments in its setup. [Add them in the Deployments module](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).

</details>

<details>

<summary>Why is a stage missing?</summary>

The tool behind it is not connected, is not selected in the setup of the team, or is not part of your license. The four stages that are always there turn grey when they have no data.

</details>

<details>

<summary>Why do I not see the Update button?</summary>

You need the permission to edit the team. Units above teams never show the button, because they have no setup.

</details>
