---
description: >-
  See which vulnerabilities are open in the applications of the team, and how
  severe they are.
---

# Security Stage

The **Security** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) answers one question: which vulnerabilities put the product at risk, and are they being fixed? The data comes from Fortify or Veracode.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FKW1WyTxsl9GTKFFtyOzD%2Fstages-security-stage.png?alt=media&#x26;token=4c29c0a8-c7be-4483-8c25-f92d6dac9b97" alt="The Security stage with Fortify"><figcaption><p>The Security stage</p></figcaption></figure>

## When the Stage Appears

The stage appears when both of these are in place:

1. [Fortify](https://docs.oobeya.io/integrations/all-integrations/code-quality-addons/fortify-integration) or [Veracode](https://docs.oobeya.io/integrations/all-integrations/code-quality-addons/veracode-integration) is connected.
2. The applications of the team are selected under **Security** in the [Team Scorecard setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard).

Vulnerabilities from SonarQube are not here. You find them in the [Code Quality stage](https://docs.oobeya.io/team-health/team-scorecards/code-quality-stage).

## The Figure on the Stage

| Your tool    | What the stage shows                                                                     |
| ------------ | ---------------------------------------------------------------------------------------- |
| **Veracode** | The **policy compliance rate**: the average security score of the selected applications. |
| **Fortify**  | The number of **critical issues**.                                                       |

If the team uses both tools, the stage shows Veracode.

The color does not follow these numbers. It shows the open [symptoms](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog) of the stage, and no symptom measures vulnerabilities from Fortify or Veracode. So a green stage can still have critical issues: always read the number.

## Security Analytics

You see only the tabs of the tools that the team uses.

### Fortify

* The figures at the top show the number of project versions and the open issues by priority: **Critical**, **High**, **Medium** and **Low**.
* The bar shows how the issues split.
* The table shows the same numbers for each project version. Click a name to open it in Fortify.

A red icon next to a project version means that Oobeya could not read it. Point to the icon to see the error and the time of the last successful update. The numbers in this row can be old.

### Veracode Security Overview

The table shows one row for each application:

| Column                | Meaning                                                 |
| --------------------- | ------------------------------------------------------- |
| **Security Score**    | The score that Veracode gave to the last scan.          |
| **Security Rating**   | The rating of the application in Veracode.              |
| **Policy Name**       | The security policy that the application has to follow. |
| **Veracode Level**    | The level that the application has reached.             |
| **Policy Compliance** | Whether the application meets its policy.               |
| **Last Scan (UTC)**   | When the last scan was published.                       |
| **Total Flaws**       | How many flaws the scan found.                          |
| **Fix Rating**        | How many flaws were fixed.                              |

An application without a completed scan is not in the average.

### Veracode Security Flaws

This tab counts the flaws by severity, starting with very high. **New Flaws** are the ones that Veracode marks as new. Choose one or more projects at the top to see only their flaws.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FyTkoQUTzea8gqUEUQ9cx%2Fstages-security-veracode-flaws.png?alt=media&#x26;token=6fb22973-64ee-48d0-98d0-87dc53986c53" alt="Veracode flaws by severity"><figcaption><p>Veracode flaws by severity</p></figcaption></figure>

## Limits

* The stage shows the **current state** of your security tool. The date range at the top of the page does not change the numbers.
* Applications belong to the team because they are selected in the setup. It does not matter who wrote the code.
* Units above teams see Veracode, but not Fortify. If the teams below use only Fortify, the unit does not have this stage.

## What to Look For

| You see                                | Try this                                                      |
| -------------------------------------- | ------------------------------------------------------------- |
| Critical or very high issues           | Fix these first, and add them to the next sprint.             |
| An old date under **Last Scan**        | Add the scan to the pipeline. Old results hide new problems.  |
| **New Flaws** close to **Total Flaws** | Many problems are recent. Check new code before you merge it. |

## Related Symptoms

No symptom measures the numbers of Fortify or Veracode. These can help you find a gap:

* [S15 - Unreachable Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s15-unreachable-data-sources): Oobeya cannot connect to a tool of the team.
* [S16 - Unused Data Sources](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s16-unused-data-sources): Oobeya is connected to tools of one kind, for example security tools, but the team uses none of them.

[S7 - High Vulnerabilities on Sonar](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s7-high-vulnerabilities-on-sonar) belongs to the **Code Quality** stage.

## Common Questions

<details>

<summary>I do not see the stage. Why?</summary>

Fortify or Veracode is not connected, or no application is selected under **Security** in the [setup](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of the team. A unit above teams has the stage only when a team below uses Veracode.

</details>

<details>

<summary>The stage is grey and shows 0 or a dash. Why?</summary>

With Fortify, there are no critical issues, or Oobeya could not read the project versions. Open the stage and look for a red icon in the table. With Veracode, no selected application has a completed scan, or the connection failed.

</details>

<details>

<summary>I changed the dates, but the numbers stay the same. Why?</summary>

Security tools report the current state, not the history. The numbers change after the next scan.

</details>
