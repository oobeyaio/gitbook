---
description: Follow how new developers settle in, and connect your HR and ticketing data.
---

# Developer Onboarding Metrics

This widget shows how new developers settle in: how soon they make their first commit, how their first tasks go, and how much support they need. You find it in the **Adaptation** stage of the [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards).

{% hint style="info" %}
The widget needs data from your HR and ticketing systems. You send it once with the [REST API](https://docs.oobeya.io/api-reference/oobeya-rest-api), and then keep it up to date. The steps below are for the person who sets this up.
{% endhint %}

## What You See

The widget lists the developers of the team who were **hired in the selected period**.

| Metric                    | Meaning                                                                                                                                                                       |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hires**                 | Developers hired in the period.                                                                                                                                               |
| **Avg. Commit Days**      | Average number of days from the hire date to the first commit.                                                                                                                |
| **Avg. Effort Fit (%)**   | Estimated effort compared with actual effort for the first four tasks with logged time. Below 100% means that the tasks took longer than estimated.                           |
| **Avg. Support Requests** | Average number of support requests before the first commit.                                                                                                                   |
| **Avg. Total Requests**   | Average number of support requests and incidents before the first commit.                                                                                                     |
| **Terminations**          | How many of these new developers have a termination date.                                                                                                                     |
| **Terminated**            | Of the developers who left, the percentage who left early: within half the length of the selected period after they were hired. For a period of one year, that is six months. |

Below the summary, a table shows the same data for each developer. You can export it to Excel. A dash means that Oobeya has no data. Averages leave these developers out.

## Where the Data Comes From

| Data                           | Source                                 |
| ------------------------------ | -------------------------------------- |
| Hire and termination dates     | You send them (step 1)                 |
| First commit                   | Oobeya finds it in your Git analyses   |
| Effort of the first tasks      | Oobeya finds it in your board analyses |
| Support requests and incidents | You send them (step 3)                 |

## Before You Start

* An administrator has switched on **Show Team Member Onboarding Metrics on Team Scorecard** in the feature settings.
* You have an Oobeya API key. Send it in the `Oobeya-API-Key` header of every request.
* Every new developer has a profile in Oobeya and is a member of a team.
* The Git and board accounts of the developer are [linked to the profile](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile).

## Step 1: Send the Hire Date

Add `hireDate` when you create a user:

```http
POST /apis/v1/users
Content-Type: application/json
Oobeya-API-Key: <your-key>
```

```json
{
  "name": "Jane",
  "surname": "Doe",
  "username": "jane.doe",
  "email": "jane.doe@example.com",
  "password": "<initial-password>",
  "userType": "DB",
  "companyRole": "DEVELOPER",
  "hireDate": "2026-08-17T00:00:00+03:00"
}
```

For a user who already exists, send the same body with the `id` of the user:

```http
PUT /apis/v1/users
Content-Type: application/json
Oobeya-API-Key: <your-key>
```

| Field             | What to send                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `id`              | The id of the user. Only for updates. `GET /apis/v1/users?username=jane.doe` returns it. |
| `companyRole`     | The code of a [company role](https://docs.oobeya.io/api-reference/company-roles).        |
| `hireDate`        | The hire date with the time zone. The widget shows only developers with a hire date.     |
| `terminationDate` | The last day, in the same format. Leave it out while the developer works for you.        |

{% hint style="warning" %}
When you update a user, always send `hireDate` again, even if you only add `terminationDate`. A date that you leave out is deleted. `password` is required in the request, but an update does not change it.
{% endhint %}

## Step 2: Get the First Commits

Oobeya finds the first commit of every developer. You need this date to count the support tickets before it.

```http
GET /apis/v1/reports/onboarding/first-commits?hireDateFrom=2026-08-17
Oobeya-API-Key: <your-key>
```

`hireDateFrom` returns the people hired from that date on. Without it, you get the people hired in the last 12 months.

Each entry in the response looks like this:

```json
{
  "userId": "60a1b2c3d4e5f6a7b8c9d0e1",
  "developerId": "60a1b2c3d4e5f6a7b8c9d0e2",
  "username": "jane.doe",
  "userEmail": "jane.doe@example.com",
  "fullName": "Jane Doe",
  "hireDate": "2026-08-17T00:00:00",
  "firstCommitDate": "2026-08-24T09:14:33",
  "firstCommitSha": "a3f9d1e2b7c04"
}
```

## Step 3: Send the Support Numbers

In your ticketing system, count the tickets that the developer opened between the hire date and the first commit. Then send the numbers for several developers at once:

```http
POST /apis/v1/reports/onboarding/metrics/bulk
Content-Type: application/json
Oobeya-API-Key: <your-key>
```

```json
{
  "items": [
    { "username": "jane.doe", "email": "jane.doe@example.com", "type": "REQUEST", "count": 3 },
    { "username": "jane.doe", "email": "jane.doe@example.com", "type": "INCIDENT", "count": 1 }
  ]
}
```

To send a single number, use `POST /apis/v1/reports/onboarding/metrics` with one of these items as the body.

| Field      | What to send                                              |
| ---------- | --------------------------------------------------------- |
| `username` | Oobeya looks for the user by this name first.             |
| `email`    | Used if no user has that name.                            |
| `type`     | `REQUEST` for support requests, `INCIDENT` for incidents. |
| `count`    | The number of tickets. A new number replaces the old one. |

If Oobeya does not find one of the users, it does not save the entries after it. Correct the entry and send the request again.

## Step 4: Check the Result

```http
GET /apis/v1/reports/onboarding/metrics/report?hireDateFrom=2026-08-17
Oobeya-API-Key: <your-key>
```

The report lists the developers for whom you sent support numbers, with their hire date, first commit and numbers. Then open the Team Scorecard and choose a period that includes the hire dates.

## Common Questions

<details>

<summary>A developer is missing from the widget. Why?</summary>

Check that the user has a hire date in the selected period, and that the developer is a member of the team.

</details>

<details>

<summary>First Commit Date shows a dash. Why?</summary>

The Git account is not linked to the profile, or the repository has no Git analysis yet.

</details>

<details>

<summary>Effort Fit shows a dash. Why?</summary>

The first tasks have no estimated or no actual effort, or the board account is not linked to the profile.

</details>
