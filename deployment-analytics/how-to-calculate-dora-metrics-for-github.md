---
description: >-
  Oobeya tracks deployment pipelines and calculates accurate DORA Metrics from
  commit to prod deployment (not PR Merged). No changes required to pipelines;
  effortlessly integrates with current tools.
icon: github
---

# How To Calculate DORA Metrics for GitHub

{% hint style="info" %}
Oobeya integrates seamlessly with GitLab + GitHub + Jira + Sonar + GitLab CI + GitHub Actions + Jenkins + TeamCity + Azure DevOps + NewRelic, and many more…
{% endhint %}

You can calculate DORA Metrics with cross-platform analysis as well:

* GitHub x GitHub Actions
* GitHub x Jenkins
* GitHub x Azure DevOps Pipelines
* GitHub x Azure DevOps Releases
* GitHub x TeamCity
* and more...

Learn below how to calculate DORA Metrics for **GitHub + GitHub Actions**.

### How To Calculate DORA Metrics for GitHub

**1. Go to Coding, Review & Delivery (Analytics section of the left menu) and click "+ Analysis".**

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FdiwgwpMHOSrnM3TwlMpR%2Fcra-analysis-list.png?alt=media&#x26;token=6099ac23-9583-4f32-b50b-cc440ba8116a" alt="Oobeya&#x27;s Coding, Review &#x26; Delivery home page"><figcaption><p>Oobeya's Coding, Review &#x26; Delivery home page</p></figcaption></figure>

**2. Click on "GitHub"**

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FBS83uHPbLVaP48KjVKTI%2Fcra-select-addon.png?alt=media&#x26;token=f5445e2e-acdc-4d4e-b720-8af39205b950" alt="Select Addon"><figcaption><p>Select Addon</p></figcaption></figure>

**3. The "Initialize Development Analytics" wizard opens. Click "Next" on the Start step.**

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FTgC8XQBOuwdkCGqIL2Nu%2Fcra-wizard-start.png?alt=media&#x26;token=6dfaa6f2-f2df-4ede-8779-d7344c510303" alt="The Initialize Development Analytics wizard"><figcaption><p>The Initialize Development Analytics wizard</p></figcaption></figure>

**4. Repository: select the Data Source you added** [**before**](https://docs.oobeya.io/integrations/adding-new-integration/adding-a-new-data-source)**, your GitHub Organization, and your coding repositories**

Select your deployment branch (master, main, release, prod, etc.). Keep **Analyze Pull Requests** selected to analyze pull requests as well.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FIIvUc2iYuqVdylDLE68m%2Fcra-wizard-repository-github.png?alt=media&#x26;token=e47189da-6b2e-4b17-b0d0-10284a4d49cc" alt="Repository step for GitHub"><figcaption><p>Repository step for GitHub</p></figcaption></figure>

**5. CI/CD Flow: choose how you build and deploy**

To calculate DORA Metrics, choose one of the two options that have a pipeline:

* We have a single pipeline for both CI and CD deployments
* We have separate pipelines for CI and CD deployments

**6. Deployment: select your CI/CD tool from the list**

For GitHub Actions, select Data Source, Organization, Repository, and Workflow for your Deployment Pipelines.

For the fields of each CI/CD tool, see [How To Start Deployment Analytics (DORA Metrics) For An Existing Git Analysis](https://docs.oobeya.io/gitwiser-repo-analytics/deployment-analytics-dora-metrics/how-to-start-deployment-analytics-dora-metrics-for-an-existing-gitwiser-analysis).

**7. Incident Detection: select your incident source (New Relic or Oobeya APM) to automatically detect production failures**

This step appears only when New Relic is activated in Oobeya. Select **New Relic** to find failures from its incidents. Select **Oobeya APM** only if you send the failures yourself with the [Defect Detection API](https://docs.oobeya.io/api-reference/defect-detection): Oobeya then does not use hotfix patterns. It is in the list only when an administrator activated it.

Without an incident source, Oobeya finds failures with the hotfix patterns that you enter in the next step, **Advanced Settings**.

Learn more: [How to Effectively Detect Production Failures](https://oobeya.io/blog/dora-metrics-tracking-how-to-effectively-detect-production-failures/)

**8. Advanced Settings: select the related teams and the date range of the analysis**

**9. Finish: review the summary and click "Finish" to start the analysis**

**10. When the analysis is completed, open the repository, click on the "Deployments (DORA)" tab, and see the DORA Metrics**

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FJ5ysxVtwEr2skNAQmzpg%2Fcra-deployments-dora-tab.png?alt=media&#x26;token=3946b7e8-c315-483f-9561-861e340b869f" alt="Oobeya GitHub DORA Metrics"><figcaption><p>Oobeya GitHub DORA Metrics</p></figcaption></figure>

For the details of each step, see [Setting Up Coding, Review & Delivery and DORA Metrics](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics).
