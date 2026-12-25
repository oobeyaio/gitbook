---
description: >-
  This symptom occurs when the review time of pull requests exceeds a predefined
  threshold, signaling potential inefficiencies in the code review process.
---

# S4 - High Code Review Time

### **Why is this a symptom?**

High Code Review Time is considered a symptom because it indicates potential bottlenecks and inefficiencies within the code review process, impacting the overall productivity and effectiveness of a development team. Extended code review periods may result in merging outdated or insufficiently reviewed code into the main branch, potentially leading to bugs and stability issues. Moreover, it can disrupt the rhythm of continuous integration and continuous deployment (CI/CD) practices, essential for agile and efficient software delivery.

{% hint style="info" %}
**Level:** Team Level, System Level

**Potential Complications:** #quality\_risk, #slow\_delivery, #delay\_in\_delivery, #low\_deploy\_frequency
{% endhint %}

### **Possible Causes**

* **Complex Code:** Pull requests that contain complex or large amounts of code may take longer to review thoroughly.
* **Lack of Automation:** Inadequate use of automated tools for static code analysis, testing, and style checks can increase the manual workload during reviews.
* **Insufficient Resources:** A lack of available reviewers or overburdened team members can significantly delay the review process.
* **Poor Communication:** Ineffective communication among team members can lead to misunderstandings and repeated review cycles.
* **Skill Discrepancies:** Variability in skill levels among developers and reviewers can result in slower review times, as less experienced members might require more time to understand or evaluate the code.

### **Improvement Areas**

* **Review Efficiency:** Focus on streamlining the review process through better guidelines, checklists, and pre-review preparations.
* **Automation Integration:** Implement or enhance the use of automated tools that can assist in identifying issues early and reduce the reliance on manual review.
* **Resource Allocation:** Ensure adequate allocation of human resources to handle the review workload effectively.
* **Feedback Mechanisms:** Establish robust feedback mechanisms to facilitate quick resolution of issues and continuous improvement in the review process.
* **Training and Development:** Regular training sessions and workshops to improve coding and review skills across the team.

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                                                                                                                          | Try this                                                                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The same name under **Merged By** in most rows                                                                                                                   | The merges wait for one person. Let more people review and merge.                                                                                                            |
| Most rows are in one **Repository**                                                                                                                              | Check who may approve there, and agree on a second reviewer.                                                                                                                 |
| The same pull requests are also in [S11 - Oversize Pull Requests](https://docs.oobeya.io/team-insights-and-symptoms/symptoms-catalog/s11-oversize-pull-requests) | They are too large for a quick review. Split the next ones.                                                                                                                  |
| A long **Review Time**, but the review itself was short                                                                                                          | The time runs from the opening to the merge, nights and weekends included. Open a pull request when it is ready for review, and agree on a fixed time for reviews every day. |
| No new rows, but the symptom is still there                                                                                                                      | This is normal. A pull request leaves the list 6 months after it was opened (the default). If you merge an old open pull request now, it can be a new row.                   |
| The table has no names                                                                                                                                           | Individual data is switched off in your Oobeya. Talk about the numbers with the whole team.                                                                                  |

### **Detection Method**

Oobeya detects this symptom if the number of stale pull requests for the selected period exceeds the specified threshold.

**Formula:** (number\_of\_stale\_pr) > (threshold) in the selected period

PR\_review\_time = PR\_merged - PR\_open

Stale PR: PR\_review\_time > stale\_threshold -> Stale PR detected

**Example:** In the past **6 months**, the team has merged **more than 0 stale pull requests** that have been reviewed **more than 3 days**.
