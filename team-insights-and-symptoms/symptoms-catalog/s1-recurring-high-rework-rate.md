---
description: >-
  This symptom refers to a high rate of coding that needs to be redone or
  corrected. This could be due to a lack of clear requirements, inadequate
  testing, or a failure to follow established processes.
---

# S1- Recurring high rework rate

### **Why is this a symptom?**

This symptom refers to a high rate of coding that needs to be redone or corrected. This could be due to a lack of clear requirements, inadequate testing, or a failure to follow established processes.&#x20;

Rework, by definition, wastes time and resources. A high rework rate is costly, time-consuming, and can cause delays, leading to frustration among team members.

{% hint style="info" %}
**Level:** Team Level

**Potential Complications:** #low\_efficiency, #slow\_delivery, #dissatisfaction
{% endhint %}

### **Possible Causes**

* Lack of clear requirements
* User stories with no clear Definition of Done
* High technical debt & complexity, low-quality code
* Lack of domain knowledge
* Lack of knowledge-sharing culture
* Inadequate testing
* Failure to follow established processes

### **Improvement Areas**

* Clarify requirements/user stories
* Improve testing processes at the development level
* Establish clear processes for analysis, development, and review
* Provide additional training as needed
* Review past instances of rework to identify patterns and root causes
* Improve knowledge-sharing culture and practices within the team

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                                     | Try this                                                                                                                      |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| One repository has a much higher **Rework** than the others | Start there. Look at its last few tasks with the team, and ask what was unclear when the work began.                          |
| **Rework** is high in every repository                      | Look at how work starts. Agree on clear acceptance criteria before the first line of code.                                    |
| The team also cleans up a lot of old code                   | This is not rework. Rework is code that a person changes again within three weeks of writing it. Keep improving the old code. |
| The team rework rate falls from period to period            | The change works. The symptom clears when the rate of one period is below the threshold, usually the latest one.              |

### **Detection Method**

Oobeya detects this symptom if the rework rate is at or above the specified threshold for recurring periods.

**Formula:** (churn% >= \[churn\_threshold]%) x\[specified\_period] recurring periods

**Default settings:** period 3 months, threshold 10%. Administrators can change these values in **Administration → Symptoms**.

**Example:** During each of the **last 3 months**, the team had a **rework rate** of **10% or more**.

