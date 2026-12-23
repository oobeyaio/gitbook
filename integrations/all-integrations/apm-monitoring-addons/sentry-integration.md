---
description: Learn about Sentry & Oobeya Integration.
---

# Sentry Integration

### 1. Generate Sentry Auth Token

Use a separate Sentry user, and add it to the teams that own your projects. Oobeya lists only the projects of these teams.

1. Sign in to Sentry with that user. Open the account menu, click **Settings**, and open **Developer Settings** > **Personal Tokens**. In older versions, this page is called **User Auth Tokens**.
2. Click **Create New Token** and enter a name.
3. Under **Permissions**, set **Project** to **Read** and **Issue & Event** to **Read**. Leave everything else at **No Access**.
4. Click **Create Token**. Copy the token now, because Sentry shows it only once.

### 2. Connect Sentry in Oobeya

1. Sign in to Oobeya with an **Administrator** account and select **Integrations** in the **Administration** section of the left menu.
2. In the **Monitoring/APM** section, click the **Sentry** card. If Sentry already has data sources, click **+ New Data Source** in the window that opens.
3. Select the version **Sentry v0** and fill in the form (see the fields below).
4. Click **Test Connection** to verify the connection, then click **Add**.

| Field                | Value                                                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data Source Name** | A name you choose for this connection, for example _Sentry_.                                                                                 |
| **Server URL**       | The URL of your own Sentry server without a path. For Sentry in the cloud: `https://sentry.io`, or `https://de.sentry.io` for the EU region. |
| **Token**            | The auth token from step 1.                                                                                                                  |

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fm2pGUBcXo6bUjxsovySl%2Fform-sentry.png?alt=media&#x26;token=26bd5a4c-d950-4289-a35d-fb17382da1d7" alt="Sentry data source form in Oobeya"><figcaption><p>The Sentry data source form on the Integrations page.</p></figcaption></figure>

{% hint style="info" %}
Since Oobeya 2.1 there is no separate install step: the integration is enabled when you save its first data source. See [Adding New Integration](https://docs.oobeya.io/integrations/adding-new-integration).
{% endhint %}

### Ready to Connect

Now Oobeya is connected with your own **Sentry** account to diagnose, fix, and optimize the performance of the code.

### **Next Steps**

* [Network Access Requirements](https://docs.oobeya.io/integrations/network-access-requirements)
* [Create a new Git Analysis](https://docs.oobeya.io/gitwiser-repo-analytics/settings-for-git-analytics/initialize-development-analytics)
