---
description: >-
  This symptom refers to a high number of pull requests that have not been
  reviewed by other team members.
---

# S9 - Unreviewed Pull Requests

### **Why is this a symptom?**

This symptom refers to a high number of pull requests that have not been reviewed by other team members.&#x20;

Pull requests are a way for developers to submit their changes for review and merge them into the main codebase. Unreviewed pull requests can be an indication of a lack of established code review processes, lack of time dedicated to code review, or lack of team cohesion.&#x20;

Unreviewed pull requests can lead to poor-quality code being merged into the main codebase, increased risk of defects, and decreased code quality and maintainability. It can also lead to decreased developer productivity and a lack of accountability among the team.&#x20;

Unreviewed pull requests can be considered a symptom of the development process, indicating that the team may need to focus on improving their code review processes and increasing time dedicated to code review.

{% hint style="info" %}
**Level:** Team Level, System Level

**Potential Complications:** #quality\_risk
{% endhint %}

### **Possible Causes**

* Lack of established code review process
* Lack of time dedicated to code review
* Lack of team cohesion
* Lack of clear communication of the code review process
* Lack of team accountability
* The high workload on the team

### **Improvement Areas**

* Establish a clear code review process
* Prioritize code review
* Encourage collaboration and knowledge sharing
* Regularly review and update the code review process
* Encourage the team to work together
* Provide training or knowledge on the code review process

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                     | Try this                                                                                                                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Most rows are in one **Repository**         | Turn on a rule in your Git tool: at least one approval from another person before the merge.                                                                               |
| A pull request with comments is in the list | The list shows pull requests that nobody except the author approved or merged. A comment is not an approval. Ask reviewers to approve the pull request when they are done. |
| Nobody in the team can review the change    | Agree on a review partner from another team. An approval from another team counts.                                                                                         |
| No new rows, but the symptom is still there | This is normal. A pull request leaves the list 6 months after it was opened (the default). Make sure that the next ones are approved before the merge.                     |

### **Detection Method**

Oobeya detects this symptom if the number of unreviewed pull requests for the selected period exceeds the specified threshold.

**Formula:** (unreviewed\_pr) > (threshold) in the selected period

**Default settings:** period 6 months, threshold 0 pull requests, minimum changed lines 0. Administrators can change these values in **Administration → Symptoms**.

**Example:** In the past **6 months**, the team has merged **more than 0** unreviewed pull requests. One is enough to detect the symptom.
