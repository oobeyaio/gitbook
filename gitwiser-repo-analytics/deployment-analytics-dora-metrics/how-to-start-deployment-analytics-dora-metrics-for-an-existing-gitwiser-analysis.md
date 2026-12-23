# How To Start Deployment Analytics (DORA Metrics) For An Existing Git Analysis

#### 1. Navigate to the analysis to calculate DORA Metrics

Go to **Coding, Review & Delivery** in the **Analytics** section of the left menu and open the analysis.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FdiwgwpMHOSrnM3TwlMpR%2Fcra-analysis-list.png?alt=media&#x26;token=6099ac23-9583-4f32-b50b-cc440ba8116a" alt="The analysis list in Coding, Review and Delivery"><figcaption><p>The analysis list in Coding, Review &#x26; Delivery</p></figcaption></figure>

#### 2. Open the "Deployments (DORA)" tab, click the gear icon, and select "Deployment Analysis"

The gear menu offers "Deployment Analysis" only on this tab. If the analysis has no deployment data yet, click "Start Deployment Analytics" on the tab instead.

The gear icon is in the top right corner of the analysis page.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fg10JvVRtpMIVFbfK4cJO%2Fcra-gear-deployment-analysis.png?alt=media&#x26;token=0f2947ab-bf70-42c4-9f00-d08e58de070f" alt="Deployment Analysis in the gear menu"><figcaption><p>Deployment Analysis in the gear menu</p></figcaption></figure>

#### 3. Select your CI/CD addon from the list

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FEGpVPoJHNY2742LAUe4D%2Fcra-deployment-addon-list.png?alt=media&#x26;token=379037b5-65e9-4bdc-b8d1-7f6a579b27a3" alt="The CI/CD Addon list"><figcaption><p>The CI/CD Addon list</p></figcaption></figure>

#### 4. Fill in the fields of your CI/CD tool and click "Start Analysis"

The fields depend on the CI/CD addon. For Azure DevOps Pipelines & Releases, select the CI/CD DataSource, CI/CD Project, Deployment Type, Release / Pipeline, Environment / Stage, Analysis Type, and Release Strategy.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2F2tkZzxd9ODVdPUf4uis4%2Fcra-deployment-form-azure.png?alt=media&#x26;token=d0c98973-39a7-4961-a616-d7a2534e48ea" alt="Fields for Azure DevOps Pipelines and Releases"><figcaption><p>Fields for Azure DevOps Pipelines &#x26; Releases</p></figcaption></figure>

For GitHub Actions, select the Datasource, CD Organization, CD Repository, CD Workflow, Release Strategy, and Analysis Type.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FHby5bh86YzL3piMeQBFB%2Fcra-deployment-form-github-actions.png?alt=media&#x26;token=dbd6cb31-eacd-454a-acd4-5beceaa69687" alt="Fields for GitHub Actions"><figcaption><p>Fields for GitHub Actions</p></figcaption></figure>

For Jenkins, select the CI DataSource, CI Job Name, CD DataSource, and CD Job Name. If one job does both, select the same job in both places. Then select the Release Strategy and Analysis Type.

Two optional fields help you count only real production deployments:

* **CD Stage**: a run counts as a deployment only if this stage succeeded, even if a later stage failed. Without a stage, a run counts only if the whole run succeeded. If one job does both CI and CD, use **CI Stage** instead. The list shows the stages of the last run, so it is empty for freestyle jobs and for pipelines that have not run yet. For multibranch pipelines, it shows the stages of all branches.
* **Parameter**: if your deployment job deploys to several environments, filter its runs by a build parameter, for example `ENV=production`. To use more than one parameter, separate them with commas, for example `ENV=production,REGION=eu`. A run must match all of them. Do not put spaces after the commas. If one job does both CI and CD, a value also matches longer values that contain it.

If you change these fields later, Oobeya calculates the deployments again. Deployment statuses that you changed by hand are lost.

**Incident Source** and **Hotfix Patterns** are optional. Oobeya uses them to detect production failures automatically.

Congrats! You have successfully started "Deployment Analytics" for your existing analysis. Let's start tracking [DORA Metrics](https://oobeya.io/dora-metrics-four-key/) to create a high-performing team together!
