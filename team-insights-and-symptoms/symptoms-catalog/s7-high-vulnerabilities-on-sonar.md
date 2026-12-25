---
description: >-
  This symptom refers to a high level of vulnerabilities as reported by the
  static code analysis tool Sonar.
---

# S7- High vulnerabilities on Sonar

### **Why is this a symptom?**

This symptom refers to a high level of vulnerabilities as reported by the static code analysis tool Sonarqube/SoanrCloud. Vulnerabilities are security weaknesses in the code that can be exploited by attackers to gain unauthorized access or control of the system.&#x20;

High vulnerabilities can be an indication of poor coding practices, lack of attention to security, or lack of time dedicated to addressing vulnerabilities. High vulnerabilities can lead to increased risk of security breaches, decreased system reliability, and decreased trust in the system. It can also lead to decreased code quality, increased risk of defects, and decreased developer productivity.&#x20;

High vulnerabilities can be considered a symptom of the development process, indicating that the team may need to focus on improving their coding practices, increasing time dedicated to addressing vulnerabilities, and paying attention to security best practices.

{% hint style="info" %}
**Level:** Team Level, System Level

**Potential Complications:** #security\_risk
{% endhint %}

### **Possible Causes**

* Lack of attention to security
* Lack of time dedicated to addressing vulnerabilities
* Use of poor secure coding practices
* Lack of training or knowledge on secure coding practices
* Lack of established security review processes

### **Improvement Areas**

* Increase the focus on security
* Prioritize the reduction of vulnerabilities
* Implement tools and processes to identify and track vulnerabilities
* Encourage collaboration and knowledge sharing on secure coding practices
* Encourage and facilitate the use of security testing tools
* Regularly review and update secure coding policies and procedures

### **What to Look For**

Open the **Root Causes** tab of the [symptom](https://docs.oobeya.io/team-insights-and-symptoms/working-with-symptoms). Compare it, and what you know about the work of the team, with this table.

| You see                                         | Try this                                                                                                                                                                                                                                                                                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One project has most of the **Vulnerabilities** | Click the project to open its analysis. Fix the blocker and critical ones first.                                                                                                                                                                                                                                                      |
| Some of them are no real risk                   | Decide this with your security team, and accept them in Sonar with a reason. Accepted issues do not count.                                                                                                                                                                                                                            |
| The number goes up again after a cleanup        | Check new code in the pipeline with a Sonar quality gate, so that a new vulnerability is fixed before the merge.                                                                                                                                                                                                                      |
| Sonar shows more than Oobeya                    | Oobeya counts the ones that were created in the last 12 months, are assigned to a member of the team, and are in the Sonar projects of the team. Older ones are still open, so plan them too. See [Configuring Git Author Tracking in SonarQube](https://docs.oobeya.io/best-practices/configuring-git-author-tracking-in-sonarqube). |

### **Detection Method**

Oobeya detects this symptom if the level of vulnerabilities on Sonar for the selected period exceeds the specified threshold.

**Formula:** (sonar\_vulnerabilities) > (threshold) in the selected period

**Example:** The team has **more than 0** open vulnerabilities on Sonar.

