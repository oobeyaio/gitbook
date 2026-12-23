---
description: >-
  Connect a team's repositories, deployments, boards and code quality to its
  scorecard.
---

# Set Up a Team Scorecard

A Team Scorecard gets its numbers from what the team owns: its repositories, pipelines, boards and code quality projects. You connect them once and change them when the team changes.

{% embed url="https://youtu.be/yDqUf-99-xs" %}

## Before You Start

* The [team exists](https://docs.oobeya.io/team-health/adding-a-team) and has members.
* Your tools are [connected](https://docs.oobeya.io/integrations/adding-new-integration), and their repositories, pipelines and boards have been analyzed in Oobeya.
* You can edit the team. The setup is only for teams at the lowest level. Units above them combine the teams below.

## Create the Team Scorecard

1. Open **Team Health** and click the name of a team that has no Team Scorecard yet. The setup opens and shows **New Setup**.
2. Start with **Analyses**. Oobeya has already selected the repositories the team committed to in the last six months.
3. To add a repository, tick it in **Source** and click the right arrow. To remove one, tick it in **Target** and click the left arrow.
4. Open the other modules you need.
5. Click **Save**. It saves all modules at once and opens the Team Scorecard.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FedmIMajU92JuXtRpLX69%2Fth-setup-analyses.png?alt=media&#x26;token=c0feccc0-211a-4896-9549-78690ee55823" alt="Setup: the repositories of the team are in Target"><figcaption><p>Setup: the repositories of the team are in Target</p></figcaption></figure>

The numbers appear right away. You do not need to run the analyses again.

## Add Deployments, Boards and Code Quality

{% embed url="https://youtu.be/coRdZ3IWD4c" %}

### Deployments for DORA Metrics

1. Open **Deployments**.
2. Click **Suggestions**, the light bulb between the lists. Oobeya selects the pipelines of the repositories you chose in **Analyses**.
3. Check the list and click **Save**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FTip5ScOTdYDm1qGxcIh0%2Fth-setup-deployments.png?alt=media&#x26;token=8c32ad97-4473-43e6-a64b-842e1d4cb050" alt="Suggestions selects the pipelines of the team"><figcaption><p>Suggestions selects the pipelines of the team</p></figcaption></figure>

If the list is empty, the pipelines have not been analyzed yet. See [Setting Up DORA Metrics](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics).

### Agile Boards

Oobeya has already selected the boards the team worked on in the last three months. Add or remove boards in the same way as repositories.

### Code Quality

1. Open **Code Quality** and choose your SonarQube data source.
2. Choose the projects of the team.
3. Choose one branch for each project.
4. For test coverage, open **Unit Test Coverage** and click **Suggestions**. It copies your choices.

## All Modules

| Module                                    | What you select                                      | What it adds                                                                                                    |
| ----------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Analyses**                              | Git repositories                                     | Commits, pull requests and work type                                                                            |
| **Deployments**                           | Pipelines and environments                           | DORA metrics                                                                                                    |
| **Agile Boards**                          | Scrum and Kanban boards                              | Sprint and flow metrics                                                                                         |
| **Code Quality** > **Code Quality**       | SonarQube projects and branches                      | Code quality and technical debt                                                                                 |
| **Code Quality** > **Unit Test Coverage** | SonarQube projects and branches                      | Test coverage                                                                                                   |
| **Code Quality** > **TCQI Projects**      | SonarQube projects                                   | [Total Code Quality Index](https://docs.oobeya.io/quality-analytics/total-code-quality-index-tcqi)              |
| **Testing**                               | Test projects and automation coverage modules        | Test metrics                                                                                                    |
| **Security**                              | Applications in your security tool                   | Open vulnerabilities                                                                                            |
| **Monitoring**                            | Dynatrace or Azure Application Insights applications | Performance and error rate                                                                                      |
| **Working Branch**                        | Branches                                             | The branches used to find symptoms and measure pull request size. If you choose none, Oobeya uses all branches. |

You see only the modules of tools that are connected.

## Change the Setup Later

Open the Team Scorecard, click **Update**, make your changes and click **Save**. Do this when the team gets a new repository, a new board or a different pipeline.

* **Reset Tab** discards the changes in the module you are in.
* The footer tells you whether you have unsaved changes.

## Set It Up with Your AI Assistant

You can ask your AI assistant to do this through [Oobeya MCP](https://docs.oobeya.io/mcp/oobeya-mcp). It shows the change first and saves it when you say yes.

> Set up a Team Scorecard for the Checkout Team with the repositories it works in. Then add its pipelines and its Jira board.

## Next Step

[Read the Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) together with the team.
