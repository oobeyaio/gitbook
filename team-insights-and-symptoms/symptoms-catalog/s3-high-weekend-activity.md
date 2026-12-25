---
description: >-
  This symptom refers to a consistently high level of activity on weekends,
  indicating that team members are working outside of regular work hours.
---

# S3- High weekend activity

### **Why is this a symptom?**

This symptom refers to a consistently high level of activity on weekends, indicating that team members are working outside of regular work hours. This could be due to pressure to meet deadlines, an excessively demanding workload, or a lack of support from management. High weekend activity can lead to burnout, reduced productivity, and decreased job satisfaction.

If team members have coding and review activities over the weekend, it can be considered a symptom of the development process.&#x20;

{% hint style="info" %}
**Level:** Team Level

**Potential Complications:** #burnout, #low\_productivity, #low\_job\_satisfaction
{% endhint %}

### **Possible Causes**

* Lack of resources
* Pressure to meet deadlines
* Excessively demanding workload
* Lack of support from management
* Poor planning process

### **Improvement Areas**

* Review and redistribute workloads as needed
* Set clear deadlines and expectations
* Ensure team members have sufficient support and resources to complete their tasks during regular work hours
* Review past instances of high weekend activity to identify patterns and root causes

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                             | Try this                                                                                                     |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Most activities are on the same weekends            | Look at what happened then, for example a release or a deadline. Move planned releases to a weekday.         |
| The same **Owner** in most rows                     | Talk about the workload with this person, and share the work in the team.                                    |
| **Pull Request Reviewed** under **Type**            | This is a pull request that the person merged on the weekend. Check whether the merge could wait for Monday. |
| A normal working day of your company is in the list | An administrator can correct the working days in **Administration > Time Settings**.                         |
| No new rows, but the symptom is still there         | This is normal. It clears when the last weekend activity is older than the period, 3 months by default.      |
| The table has no names                              | Individual data is switched off in your Oobeya. Talk about the numbers with the whole team.                  |

### **Detection Method**

Oobeya detects this symptom if the level of activity on weekends for the selected period exceeds the specified threshold.

**Formula:** (weekend\_commits, weekend\_PRs) > 0 in selected period

**Default settings:** period 3 months, threshold 0 activities. Administrators can change these values in **Administration → Symptoms**.

**Example:** In the past **3 months**, the team had **more than 0** commits and pull request activities on weekends. One activity is enough to detect the symptom.

