---
description: >-
  This symptom refers to a consistently high level of cognitive effort among
  team members. This could be due to a lack of resources, or a lack of
  knowledge-sharing culture and practices.
---

# S2- Recurring high cognitive load

### **Why is this a symptom?**

This symptom refers to a consistently high level of cognitive effort among team members. This could be due to a lack of resources, or a lack of knowledge-sharing culture and practices.&#x20;

If there is a recurring high cognitive load on team members, it can be considered a symptom of the development process. A recurring high cognitive load can lead to burnout, reduced productivity, and decreased job satisfaction.

{% hint style="info" %}
**Level:** Team Level, Individual Level

**Potential Complications:** #burnout, #low\_productivity, #low\_job\_satisfaction, #knowledge\_silo
{% endhint %}

### **Possible Causes**

* Lack of resources
* Poor planning process
* Lack of knowledge-sharing culture
* Operating as a knowledge silo
* Excessive workload

### **Improvement Areas**

* Provide additional resources or support as needed
* Improve knowledge-sharing culture and practices
* Identify and break down the knowledge silos within the team
* Improve planning processes
* Ensure team members have the necessary support and resources to complete their tasks
* Review past instances of high cognitive load to identify patterns and root causes

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                            | Try this                                                                                                                                                                                                                                                                                                                               |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One member stays far above the average             | The team depends on one person. Let a second person work on the same code, and plan it in the next sprint.                                                                                                                                                                                                                             |
| A very high **Coding Impact** in only one period   | Look at the largest commits of the member in this period. If they contain generated files, [exclude them](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/git-analytics-exclusions) from the Git analysis. Oobeya then analyzes the repository again, and deployment statuses that you set by hand are lost. |
| The member also does many reviews or meetings      | The impact score does not include this work, so the real load is higher. Talk about it with the member.                                                                                                                                                                                                                                |
| **Team Avg vs. Member** falls in the latest period | The balance gets better. The symptom clears when the latest period is at 2 times the average or less (the default).                                                                                                                                                                                                                    |
| The table has no names                             | Individual data is switched off in your Oobeya. Talk about the numbers with the whole team.                                                                                                                                                                                                                                            |

### **Detection Method**

Oobeya detects this symptom if the impact score of an individual is significantly more than the average team impact for recurring periods.

**Formula:** (ind\_impact > 2(avg\_team\_impact)) x\[specified\_period] recurring period

**Default settings:** period 2 months, threshold 2 times the team average. Administrators can change these values in **Administration → Symptoms**.

**Example:** During each of the **last 2 months**, the same team member had an **impact score** of **more than 2 times** the team average.

