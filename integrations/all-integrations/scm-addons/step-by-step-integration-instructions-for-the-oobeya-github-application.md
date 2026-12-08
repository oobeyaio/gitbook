---
icon: github
cover: ../../../.gitbook/assets/Screen Shot 2024-02-09 at 14.25.07.png
coverY: -83.01866666666666
layout:
  width: default
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Step-by-Step Integration Instructions for the Oobeya GitHub Application

### **Option 1:** Using the Official Oobeya GitHub App

Utilize the[ official Oobeya GitHub App ](https://github.com/marketplace/oobeya-dora-metrics)available on the GitHub Marketplace to seamlessly integrate [Oobeya](https://oobeya.io) with your GitHub repositories and workflows. Simply install the application from the GitHub App Marketplace, grant the necessary permissions, and select the Oobeya GitHub App option when [creating a data source](https://docs.oobeya.io/integrations/adding-new-integration/adding-a-new-data-source) within Oobeya. This straightforward approach ensures smooth integration and access to [Oobeya's features](https://oobeya.io/oobeya-metric-definitions/). See the step-by-step integration guide below:

#### Step 1: Install the Oobeya GitHub App

1. Go to the [Oobeya DORA Metrics GitHub App Marketplace page ](https://github.com/marketplace/oobeya-dora-metrics)and install the application.
2. You will be prompted to choose which repositories to integrate with Oobeya. You can select all repositories or choose specific ones.
3.  After selecting the repositories, grant the necessary permissions requested by Oobeya.<br>

    <figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FZjf4xjpY115618pitdEp%2Fimage.png?alt=media&#x26;token=a3748751-d70c-4514-a48a-16bc37fee897" alt=""><figcaption><p>Oobeya DORA Metrics GitHub Application<br></p></figcaption></figure>

#### Step 2: Create a Data Source in Oobeya

1. In Oobeya, select **Integrations** in the **Administration** section of the left menu and click the **GitHub** card. If GitHub already has data sources, click **+ New Data Source**.
2.  When [adding the data source](https://docs.oobeya.io/integrations/adding-new-integration/adding-a-new-data-source) in Oobeya, select **GitHub Oobeya GitHub App** as the version.<br>

    <figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FpE9swylilIS5xtExUsIw%2Fimage.png?alt=media&#x26;token=3c3a52d2-dd32-4060-994e-15a5d88227f2" alt="" width="334"><figcaption><p>Select Oobeya GitHub App</p></figcaption></figure>
3. Enter the name of the data source.
4. Click the "Request GitHub Permission" button.
5.  Grant the required permissions on the GitHub website. Then you'll be redirected to the Oobeya screen.<br>

    <figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FtqlwNJUd96bXoCB2mw4P%2Fimage.png?alt=media&#x26;token=43b059ba-754d-4c41-a94e-eb0d1ef00663" alt="" width="563"><figcaption></figcaption></figure>
6.  Select the newly created data source from the list and click the "Test Connection" button to see if it works properly.<br>

    <figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fd1jsskEcZb0brVHq4BHk%2Fimage.png?alt=media&#x26;token=deeb0ab2-f7c0-44e0-bb7c-c4ffd2386bed" alt="" width="332"><figcaption><p>Test Connection</p></figcaption></figure>


7.  Open the "Permissions & events" tab and select the following permissions as "Read-only":\
    Repository permissions: Actions, Administration, Contents, Deployments, Issues, Metadata, Pull Requests\
    Organization permissions: Administration, Events, Members, Projects, Issue Types, Issue Fields

    Projects, Issues, Issue Types and Issue Fields are required for GitHub Issues board analysis. If you add them to an existing app, an organization owner must accept the new permissions under Organization Settings > GitHub Apps > Review request.

***

### **Option 2:** Registering Your Own GitHub Application

Register your own GitHub Application to integrate with Oobeya for more flexibility and customization. By creating your own GitHub App, you can tailor the integration to suit your specific requirements and preferences. Navigate to your GitHub account settings, register a new GitHub App, configure the required permissions, and specify the Client ID and Client Secret within the Oobeya data source settings. This option offers greater control over the integration process, allowing you to manage the connection between Oobeya and GitHub according to your needs. See the step-by-step integration guide below:

#### Step 1: Create a New GitHub App

1. Navigate to the **Settings** page on GitHub.
   * To register an application for a **personal account**, click on the "Developer settings" tab.
   * To register an application for an **Organization**, go to the "Organizations" tab from the left menu, then click on the "Settings" button next to the organization name.
2. On the left menu, click on "Developer settings".
3. On the left menu, click on "GitHub Apps".
4. Click on the "New GitHub App" button.
5. Fill in the required fields (GitHub App name, Homepage URL, Callback URL) with your information.
   * For the **Callback URL** field, enter the following URL: {OOBEYA\_DOMAIN}/api/platform/datasources/github\
     (e.g., https://customer.oobeya.io/api/platform/datasources/github).
6. Click the "Save Changes" button to save your changes.
7.  Open the "Permissions & events" tab from the left menu and select the following permissions as **"Read-only"** for the Actions, Administration, Code, Deployments, Issues, Members, Metadata, Organization Administration, Organization Events, Organization Projects, and Pull Requests.<br>

    <figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fo3LtPbSn8woMfnoLR9i7%2Fimage.png?alt=media&#x26;token=349fd54c-29de-4753-9956-eef461e3ec11" alt=""><figcaption><p>Permissions for your own GitHub App</p></figcaption></figure>

#### Step 2: Integrate the GitHub App with Oobeya

1. In Oobeya, select **Integrations** in the **Administration** section of the left menu and click the **GitHub** card. If GitHub already has data sources, click **+ New Data Source**.
2. When [adding the data source](https://docs.oobeya.io/integrations/adding-new-integration/adding-a-new-data-source) for GitHub, select **"GitHub Own GitHub App"** as the "version".
3. Enter the **GitHub App Client ID** and **Client Secret** of the newly registered GitHub application.
4. Finally, click the "Request GitHub Permission" button to add the new data source.<br>

<figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FLnaO6I3RvqdCZcS2rGtB%2Fimage.png?alt=media&#x26;token=d64decfc-fe80-4d62-8798-f812d1f5e84e" alt="" width="329"><figcaption><p>Create your own application on GitHub and register it to Oobeya</p></figcaption></figure>

***

### **Option 3:** Using a GitHub App Installation Token

Integrate Oobeya with GitHub by using an **Installation Token** generated from your own GitHub App. With this option, Oobeya authenticates as the GitHub App installation itself — using the **App ID**, the **Installation ID**, and the App's **private key (.pem)** — instead of an OAuth flow or a user-based Personal Access Token.

This option is recommended when:

* You do not want the integration to depend on a personal user account or a user's Personal Access Token.
* You prefer server-to-server authentication with short-lived tokens that are refreshed automatically.
* Your organization restricts OAuth callback URLs, or your Oobeya instance is not publicly reachable from GitHub.

{% hint style="info" %}
You can use an existing GitHub App or register a new one. If you have already registered your own GitHub App by following [**Option 2**](https://docs.oobeya.io/integrations/all-integrations/scm-addons/step-by-step-integration-instructions-for-the-oobeya-github-application#option-2-registering-your-own-github-application), you can reuse the same application here — you only need the App ID, the Installation ID, and a private key file.
{% endhint %}

See the step-by-step integration guide below:

***

**Step 1: Create a New GitHub App (or use an existing one)**

1. For this step, follow the same steps mentioned [here](https://docs.oobeya.io/integrations/all-integrations/scm-addons/step-by-step-integration-instructions-for-the-oobeya-github-application#step-1-create-a-new-github-app).

***

**Step 2: Get the Application ID**

1. Open your GitHub App settings page.
   * Organization app example: `https://github.com/organizations/{ORGANIZATION}/settings/apps/{APP_NAME}`\
     (e.g., [https://github.com/organizations/oobeyaio/settings/apps/oobeya-dora-metrics](https://github.com/organizations/oobeyaio/settings/apps/oobeya-dora-metrics)).
   * Personal account app: **Settings > Developer settings > GitHub Apps >** click "Edit" next to your app.
2. On the "General" tab, find the **"App ID"** value in the "About" section (e.g., `123456`).,
3. Copy this value; you will enter it into the **Application ID** field in Oobeya.

<figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FevXZk4zL6m3aYEtgioX9%2Fimage.png?alt=media&#x26;token=a409fd52-6749-48ba-98b7-269f3d7dde6e" alt="" width="563"><figcaption></figcaption></figure>

{% hint style="warning" %}
The **App ID** and the **Client ID** are different values. For the Installation Token integration, Oobeya requires the numeric **App ID**, not the Client ID (`Iv1.xxxxxxxx` / `Iv23xxxxxxxx`).
{% endhint %}

***

**Step 3: Generate a Private Key (.pem)**

1. On the GitHub App "General" tab, scroll down to the **"Private keys"** section.
2. Click the "Generate a private key" button.
3. GitHub will automatically download a `.pem` file to your computer. Store this file securely; you will upload it to Oobeya in Step 5.

<figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FubciYmB2oZbAiQ2G3icl%2Fimage.png?alt=media&#x26;token=45cdf182-83e2-4e5b-a393-e8d9da73ff7d" alt="" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
GitHub shows the private key only once, at the moment it is generated. If the `.pem` file is lost, you cannot download it again — generate a new private key instead. Each generated key is listed with its SHA256 fingerprint and remains valid until you delete it, so it is a good practice to delete the keys you no longer use.
{% endhint %}

***

**Step 4: Install the GitHub App and Get the Installation ID**

1. On your GitHub App settings page, click "Install App" from the left menu, then install the application on your organization or personal account.
2. You will be prompted to choose which repositories to integrate with Oobeya. You can select all repositories or choose specific ones.
3. Open the installation configuration page to read the **Installation ID**:
   * For an **Organization**: **Organization Settings > GitHub Apps >** click "Configure" next to the app.
   * For a **personal account**: **Settings > Applications > Installed GitHub Apps >** click "Configure" next to the app.
4. Check the browser address bar. The last number in the URL is your **Installation ID**:\
   `https://github.com/organizations/{ORGANIZATION}/settings/installations/98765432`\
   In this example, the Installation ID is `98765432`.

***

**Step 5: Create the Data Source in Oobeya**

1. In Oobeya, select **Integrations** in the **Administration** section of the left menu and click the **GitHub** card. If GitHub already has data sources, click **+ New Data Source**.
2. When adding the data source for GitHub, select **"GitHub Installation Token"** as the "version".
3. Fill in the following fields:
   * **Data Source Name:** A descriptive name for the data source (e.g., `GitHub - Oobeya Org`).
   * **Application ID:** The App ID you copied in Step 2 (e.g., `123456`).
   * **Installation ID:** The Installation ID you copied in Step 4 (e.g., `98765432`).
   * **Private Key (.pem):** Drag and drop the `.pem` file you downloaded in Step 3 into the upload area, or click the area to select the file.
4. Click the "Test Connection" button to verify that the credentials are valid.
5. Once the connection test is successful, click the "Add" button to save the data source.

<figure><img src="https://3582076375-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FYAZWzkxWikmGc0ovXyEE%2Fimage.png?alt=media&#x26;token=45eccb81-fa0b-4d15-a79c-27e1dc7b54e8" alt="" width="338"><figcaption></figcaption></figure>

{% hint style="info" %}
Oobeya uses the App ID and the private key to generate a short-lived installation access token for the given Installation ID, and refreshes it automatically. You do not need to renew any token manually.
{% endhint %}

***

### Troubleshooting

* If you encounter issues with the integration, check the permissions granted during the installation process. Ensure Oobeya has access to the necessary data.
* Consult the Oobeya support documentation or contact the Oobeya support team or your assigned Customer Success Engineer for specific issues related to the Oobeya platform.

***

### **What's Next? 🎯**

By following these instructions, you will be able to effortlessly integrate the Oobeya GitHub Application into your Oobeya account. This integration will greatly enhance your development workflow by providing you with valuable metrics and data, including [DORA metrics](https://oobeya.io/dora-metrics-four-key/) and [pull request metrics](https://oobeya.io/oobeya-metric-definitions/).

If you are not using Oobeya, feel free to [contact us](https://oobeya.io/contact/) to learn more about Oobeya GitHub integration and explore Oobeya's powerful DORA Metrics tool.

### **Next Steps**

* [Network Access Requirements](https://docs.oobeya.io/integrations/network-access-requirements)
* [Create a new Gitwiser Analysis](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics)
