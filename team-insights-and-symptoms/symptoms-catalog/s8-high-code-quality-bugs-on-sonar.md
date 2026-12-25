---
description: >-
  This symptom refers to a high level of code quality bugs as reported by the
  static code analysis tool Sonar.
---

# S8- High code quality bugs on Sonar

### **Why is this a symptom?**

This symptom refers to a high level of code quality bugs as reported by the static code analysis tool Sonarqube/SonarCloud.&#x20;

Code quality bugs are issues in the code that can negatively impact the maintainability, performance, or functionality of the system.&#x20;

High code quality bugs can be an indication of poor coding practices, lack of attention to code quality, or lack of time dedicated to code review and maintenance.&#x20;

High code quality bugs can lead to increased maintenance costs, reduced code maintainability, and decreased ability to add new features in the future. It can also lead to decreased code quality, increased risk of defects, and decreased developer productivity.&#x20;

High code quality bugs can be considered a symptom of the development process, indicating that the team may need to focus on improving their coding practices, increasing time dedicated to code review and maintenance, and paying attention to code quality best practices.

{% hint style="info" %}
**Level:** Team Level, System Level

**Potential Complications:** #quality\_risk
{% endhint %}

### **Possible Causes**

* Lack of attention to code quality
* Lack of time dedicated to code review and maintenance
* Use of poor coding practices
* Lack of training or knowledge on good coding practices
* Lack of established code review processes

### **Improvement Areas**

* Increase the focus on code quality
* Prioritize the reduction of code-quality bugs
* Implement tools and processes to identify and track vulnerabilities
* Encourage collaboration and knowledge sharing on secure coding practices
* Encourage and facilitate automated testing

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                          | Try this                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One project has most of the **Bugs**             | Click the project to open its analysis, and plan a fixed time for it, for example one hour every week.                                                                                                                                                                                                                                |
| The number goes up again after a cleanup         | Check new code in the pipeline with a Sonar quality gate, so that a new bug is fixed before the merge.                                                                                                                                                                                                                                |
| The number does not match the bugs on your board | These are bugs that Sonar finds in the code. Bug work items on your board are not counted.                                                                                                                                                                                                                                            |
| Sonar shows more than Oobeya                     | Oobeya counts the ones that were created in the last 12 months, are assigned to a member of the team, and are in the Sonar projects of the team. Older ones are still open, so plan them too. See [Configuring Git Author Tracking in SonarQube](https://docs.oobeya.io/best-practices/configuring-git-author-tracking-in-sonarqube). |

### **Detection Method**

Oobeya detects this symptom if the level of bugs on Sonar for the selected period exceeds the specified threshold.

**Formula:** (sonar\_bugs) > (threshold) in the selected period

**Example:** The team has **more than 0** open code quality bugs on Sonar.
