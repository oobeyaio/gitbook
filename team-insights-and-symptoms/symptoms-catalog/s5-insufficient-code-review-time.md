# S5 - Insufficient Code Review Time

### Why is this a symptom?

This symptom refers to pull requests that are merged in less time than their size calls for. Oobeya calculates an expected review time for each pull request. It grows with the number of changed lines, so a large pull request is expected to stay open longer than a small one.

Reviewing changes faster than their size allows raises the risk that defects, design problems, and security issues reach the main branch unnoticed. It also turns code review into a formality and reduces knowledge sharing within the team.

**Level:** Team Level, System Level\
**Default Severity:** Warning\
**Potential Complications:** #quality\_risk

### Possible Causes

* High pressure to meet deadlines
* Large pull requests that are hard to review thoroughly
* Approvals given without reading the changes
* Too few reviewers for the amount of incoming changes
* No shared review checklist or guidelines
* Pull requests merged before the reviewers finish

### Improvement Areas

* Keep pull requests small so they can be reviewed properly
* Set aside dedicated time for code review
* Agree on a review checklist for the team
* Require at least one approval before merging with branch protection rules
* Track review time against change size and discuss outliers in retrospectives

### What to Look For

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                                   | Try this                                                                                                                       |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Many **Changed Lines**                                                    | Make pull requests smaller. A small one needs less time and gets a better review.                                              |
| A **Review Time** of a few minutes, although approval is required         | An approval rule is not enough: a fast approval is still a fast review. Agree on what a reviewer checks, and plan time for it. |
| The team looked at the change together before the pull request was opened | Oobeya sees only the time from the opening to the merge. Open the pull request first, and review it there.                     |
| No new rows, but the symptom is still there                               | This is normal. A pull request leaves the list 6 months after it was opened (the default).                                     |

### Detection Method

Oobeya detects this symptom if the number of pull requests merged in less than their expected review time exceeds the specified threshold for the selected period.

**Formula:**

```
(number of pull requests with PR_review_time < expected_review_time) > (threshold) in the selected period

PR_review_time = PR_merged - PR_open
expected_review_time (minutes) = 1 + (changed_lines / coefficient)
```

Changed lines are the added, modified, and deleted lines of the pull request. Pull requests without changed lines are not evaluated.

**Default settings:** period 6 months, threshold 0 pull requests, coefficient 20. Administrators can change these values in **Administration → Symptoms**.

**Example:** With a coefficient of 20, a pull request with 200 changed lines has an expected review time of 11 minutes (1 + 200 / 20). If it was merged 4 minutes after it was opened, it counts as insufficiently reviewed. With the default threshold, one such pull request in the past **6 months** is enough to detect the symptom.

See also [S4 - High Code Review Time](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s4-high-code-review-time), [S9 - Unreviewed Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s9-unreviewed-pull-requests), and [S10 - Lightning Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s10-lightning-pull-requests).
