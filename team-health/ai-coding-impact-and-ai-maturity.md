---
description: See who uses AI tools, where the AI code goes, and how it affects delivery.
---

# AI Coding Impact and AI Maturity

**AI Coding Impact** shows what has changed since your team started to code with AI. It compares speed and quality before and after, and tells you how mature the team is in its use of AI. You find it at the start of the Delivery Pipeline on the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards).

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fn2off0NEZdtKNCu1NoaZ%2Fth-ai-summary.png?alt=media&#x26;token=2ab51e09-ac63-4ecf-ade7-9b5d296832f4" alt="AI Coding Impact: the summary and the trends"><figcaption><p>AI Coding Impact: the summary and the trends</p></figcaption></figure>

## What You Need

* The AI Usage module in your license.
* The Git analyses of the team, selected in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).
* [Blamely](https://blamely.ai/docs/welcome) on the repositories of the team. It gives the AI share, the adoption date, the comparisons and the maturity level.
* Optional: an AI assistant connected to Oobeya, such as GitHub Copilot. It adds seats, acceptance rate and cost.

{% hint style="info" %}
The numbers show trends that happen at the same time. They do not prove that AI is the cause.
{% endhint %}

## Terms to Know

| Term                      | Meaning                                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------------------------- |
| **AI share of new code**  | How much of the new code was written with AI.                                                            |
| **Adoption date**         | The first month in which the AI share reached 20%. Oobeya compares the time before and after this month. |
| **AI-heavy pull request** | A pull request in which at least half of the lines were written with AI.                                 |

## The Four Tabs

### Trends

See how your metrics move month by month, with the adoption date marked in every chart. Choose the metrics yourself or use a quick selection: **Recommended**, **Improved**, **Worsened** or **All**.

### AI Usage

See who uses AI and which tools fit the team.

* **Seats in Use**, **Acceptance Rate**, **AI Code Churn** and **Cost per Assistant User**
* **Adoption Over Time:** how many developers use AI a lot, a little or not at all
* **Tool Fit:** which assistant works best for this team
* **Who Needs What:** champions who can help others, people who slowed down, idle seats, and people without a seat

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fym8deMsGvLm3BteHcx7s%2Fth-ai-usage.png?alt=media&#x26;token=b838c5cd-7312-4bf1-a3d6-1e428142c2f9" alt="AI Usage: seats, tools and who needs what"><figcaption><p>AI Usage: seats, tools and who needs what</p></figcaption></figure>

Developer names appear only for people who are allowed to see individual data. Units above teams see their sub-teams instead of developers.

### Comparisons

| Comparison                              | What it compares                                                   |
| --------------------------------------- | ------------------------------------------------------------------ |
| **Before vs After AI**                  | The three months before the adoption date with the selected period |
| **AI Users vs Non-Users**               | Two groups of developers in the same period                        |
| **Higher vs Lower Adoption Developers** | Developers with a high and a low AI share                          |
| **High vs Low Adoption Teams**          | Teams with a high and a low AI share, for units above teams        |

Each metric gets a verdict: **Improved**, **No change** or **Worsened**. Small changes count as No change: less than 1 point for percentages and less than 5% for other metrics.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FMMZuTL0chFyIPZALGrje%2Fth-ai-comparison.png?alt=media&#x26;token=43b547ae-8dd9-499d-91e1-c05be8e86777" alt="Before vs After AI for one organization"><figcaption><p>Before vs After AI for one organization</p></figcaption></figure>

### AI Maturity

A level from 1 to 5 shows how far the team has come, and what the next step is.

| Level | Name       |
| ----- | ---------- |
| 1     | Exploring  |
| 2     | Adopting   |
| 3     | Scaling    |
| 4     | Integrated |
| 5     | AI-native  |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FykgV5sQEYOySLAtPCzgy%2Fth-ai-maturity.png?alt=media&#x26;token=ba7beed1-2c88-43c5-8af6-993f745197ab" alt="AI Maturity: the level, the five scores and the next step"><figcaption><p>AI Maturity: the level, the five scores and the next step</p></figcaption></figure>

The level comes from five scores between 1 and 5:

| Score                  | The question behind it                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| **Adoption breadth**   | How many of the active developers use AI?                                                |
| **Usage depth**        | Do they work with chat and agents, or only with code completion?                         |
| **Flow impact**        | Did coding, merging and lead time get faster since the adoption date?                    |
| **Quality guardrails** | Is AI code reworked more often than the code before AI, and do pull requests stay small? |
| **Value**              | How much coding time does the team get back?                                             |

<details>

<summary>How the level is calculated</summary>

The level is the average of the measured scores, rounded down. Each level also has its own requirements:

| Level | Requirement                                                 |
| ----- | ----------------------------------------------------------- |
| 2     | Adoption breadth 3 or higher                                |
| 3     | Usage depth 3 or higher                                     |
| 4     | Usage depth 4 or higher, and quality guardrails 3 or higher |
| 5     | Flow impact 4 or higher, and value 3 or higher              |

A higher level also needs the requirements of the levels below it. A team stays at level 1 until it has an adoption date and at least three measured scores.

</details>

## AI Insights

The panel on the right collects the most important findings from all tabs. Filter them by **Positive** or **Needs Attention**, and click **View** to open the numbers behind a finding.

## Common Questions

<details>

<summary>The stage says "AI Coding Not Configured". What is missing?</summary>

First check that repositories are selected under **Analyses** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. If they are, Oobeya has no AI data yet. Set up [Blamely](https://blamely.ai/docs/welcome) for these repositories.

</details>

<details>

<summary>I do not see the stage at all. Why?</summary>

The AI Usage module is not part of your license. Ask your Oobeya administrator.

</details>

<details>

<summary>The page says "Still calculating". What should I do?</summary>

Wait a few minutes and reload the page. Large teams take longer the first time.

</details>
