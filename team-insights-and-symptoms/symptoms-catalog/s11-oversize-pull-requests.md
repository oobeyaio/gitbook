---
description: >-
  This symptom refers to a high number of pull requests that are large in size
  and contain a lot of changes.
---

# S11 - Oversize Pull Requests

### **Why is this a symptom?**

This symptom refers to a high number of pull requests that are large in size and contain a lot of changes.&#x20;

Oversize pull requests can be an indication of a lack of established processes for breaking down large changes into smaller chunks. Oversized pull requests are more difficult to review and have more risk.

Oversized pull requests can lead to poor-quality code being merged into the main codebase, an increased risk of defects, and reviewer bottlenecks. They can also lead to decreased developer productivity, long code review times, slow delivery cycles, a reduction in code review depth, and difficulty reviewing and testing the changes.

Oversize pull requests can be considered a symptom of the development process, indicating that the team may need to focus on breaking down large changes into smaller chunks, and paying attention to code review best practices.

{% hint style="info" %}
**Level:** Team Level, System Level

**Potential Complications:** #quality\_risk, #bottleneck, #large\_deploy\_risk
{% endhint %}

### **Possible Causes**

* Lack of established processes for breaking down large changes
* Lack of experience in working in smaller chunks
* Lack of planning and estimation
* Lack of attention to code review best practices
* Insufficient training or knowledge of the code review process

### **Improvement Areas**

* Establish clear processes for breaking down large changes
* Regularly review and update the code review process (set and review an oversized PR limit)
* Provide training or knowledge on the code review process
* Improve planning and estimation skills

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                               | Try this                                                                                                                                                                                                                                            |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A very large **PR Size**                              | Split the work before the coding starts: one pull request for each step.                                                                                                                                                                            |
| A large **PR Size** and a long **Review Time**        | Large changes wait for a reviewer. Smaller ones are read sooner.                                                                                                                                                                                    |
| Generated files make up most of the size              | You can [exclude them](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/git-analytics-exclusions) from the Git analysis. Oobeya then analyzes the repository again, and deployment statuses that you set by hand are lost. |
| A pull request that looks small to you is in the list | Added, changed and deleted lines all count. The limit is the **Pull Request Size** goal of the repository, 250 changed lines by default. Change the goal only if the team agrees on another size, not to clear the symptom.                         |
| No new rows, but the symptom is still there           | This is normal. A pull request leaves the list 6 months after it was opened (the default).                                                                                                                                                          |

### **Detection Method**

Oobeya detects this symptom if the number of oversized pull requests for the selected period exceeds the specified threshold.

**Formula:** (oversize\_pr) > (threshold) in the selected period

**Default settings:** period 6 months, threshold 0 pull requests. Administrators can change these values in **Administration → Symptoms**.

**Example:** In the past **6 months**, the team has merged **more than 0** oversized pull requests. One is enough to detect the symptom.
