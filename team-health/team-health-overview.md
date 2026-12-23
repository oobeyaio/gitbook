---
description: See how your teams work, and manage who belongs to them.
---

# Team Health

**Team Health** is where you see how your teams work and where you manage who belongs to them. Open it from **Teams & Organization** in the left menu.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F9LC8MNMa3oV7x9g8r8Qo%2Fth-teams.png?alt=media&#x26;token=0f065044-d1e4-4961-aa08-5fefda7b65b8" alt="Team Health: the Teams tab shows your organization as a tree"><figcaption><p>Team Health: the Teams tab shows your organization as a tree</p></figcaption></figure>

## The Three Tabs

| Tab          | What you do there                                                                                                                                                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Teams**    | Open a [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards), and [create or change teams](https://docs.oobeya.io/team-health/adding-a-team).                                                                                       |
| **Profiles** | Manage the people in your teams: their status, company role, teams and tags. See [Adding a Profile](https://docs.oobeya.io/scorecards/adding-a-profile).                                                                                           |
| **Accounts** | Match Git, board and other tool accounts to people, so that everyone's work counts for the right team. See [Merging Contributor Accounts](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/merging-contributor-accounts). |

Administrators see all accounts, and team leads see the accounts of their teams. A warning badge on **Accounts** means that some of them still need your attention. If you do not see this tab, you do not have access to it.

## Where to Start

| Your goal                                                     | Go to                                                                                                             |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Add a team to Oobeya                                          | [Create and Manage Teams](https://docs.oobeya.io/team-health/adding-a-team)                                       |
| Connect a team to its repositories, pipelines and boards      | [Set Up a Team Scorecard](https://docs.oobeya.io/team-health/set-up-a-team-scorecard)                             |
| Understand how a team is doing                                | [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards)                                              |
| Get a short report for a department or the whole organization | [Executive View](https://docs.oobeya.io/team-health/executive-view)                                               |
| Look at sprints and flow                                      | [Scrum and Kanban on the Team Scorecard](https://docs.oobeya.io/team-health/project-analytics-scrum-teams-widget) |
| Follow how new developers settle in                           | [Developer Onboarding Metrics](https://docs.oobeya.io/team-health/developer-onboarding-metrics-widget)            |

## The Teams Tab

Each row is a team or a unit above it, such as a department. The tree follows your [organizational chart](https://docs.oobeya.io/administration/administration-settings#organization).

| Column           | What it shows                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Team**         | The name and the organization level. Click the name to open the Team Scorecard.                                                                                                           |
| **External Key** | The key of the team in another system. The column appears only when at least one team has a key, which you set with the [REST API](https://docs.oobeya.io/api-reference/oobeya-rest-api). |
| **Lead(s)**      | The people who lead the team.                                                                                                                                                             |
| **Members**      | The number of active members. Point at the icon to see their names.                                                                                                                       |
| **Repositories** | The number of repositories selected in the Team Scorecard.                                                                                                                                |
| **Tools**        | The connected tools that feed the team's numbers.                                                                                                                                         |
| **Action**       | Edit or delete the team, if you are allowed to.                                                                                                                                           |

You can search for a team, filter the columns, choose which columns you see, and export the list to Excel.

## What Happens When You Click a Team

| The team                                             | What opens                                                               |
| ---------------------------------------------------- | ------------------------------------------------------------------------ |
| Has a Team Scorecard                                 | The Team Scorecard.                                                      |
| Has no Team Scorecard yet, and you can edit the team | The [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard). |
| Is a unit above teams, but has no teams in it yet    | A message that asks you to add teams to it.                              |

If a team name is not a link, you do not have access to that team's scorecard. Ask your Oobeya administrator.
