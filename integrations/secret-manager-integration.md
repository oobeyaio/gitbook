---
description: >-
  Read passwords and tokens from CyberArk, Azure Key Vault or AWS Secrets
  Manager.
icon: vault
---

# Secret Manager Integration

Oobeya can read passwords and tokens from the secret manager you already use. You enter the name of a secret in Oobeya, not its value, so the value stays in your secret manager.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FUyPwYVPTscJiSGPgxpZu%2Fsm-datasource-form.png?alt=media&#x26;token=760e67f4-d732-416c-aed0-6fbd1671f1b4" alt="GitHub data source that reads its token from Azure Key Vault"><figcaption><p>GitHub data source that reads its token from Azure Key Vault</p></figcaption></figure>

## What Is Supported

| Secret managers                                                              | Where you can use a secret                                                              |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| CyberArk (Central Credential Provider), Azure Key Vault, AWS Secrets Manager | Data sources, LDAP, Microsoft Entra ID (Azure AD), Keycloak, and the mail server (SMTP) |

* You connect **one** secret manager to an Oobeya installation.
* Claude Code data sources, custom data sources and Okta do not support it yet.
* You need Oobeya back end 2.1.15 and front end 2.1.13 or later.

## Step 1: Connect the Secret Manager

This step is for the person who manages the Oobeya server. There is no screen for it in Oobeya: you add a few environment variables and restart the services.

Before you start, make sure that the Oobeya server can reach the secret manager. For the addresses and ports, see [Network Access Requirements](https://docs.oobeya.io/integrations/network-access-requirements).

{% hint style="warning" %}
Use a safe, vault or AWS secret that only Oobeya uses. When Oobeya starts, it also looks there for [its own settings](https://docs.oobeya.io/integrations/secret-manager-integration#optional-keep-the-settings-of-oobeya-there-too), and a value it finds replaces the environment variable. In a shared vault, a secret of another team with the same name, for example `RABBITMQ_PASSWORD`, would replace yours.
{% endhint %}

### CyberArk

Oobeya reads secrets from the web service of the Central Credential Provider (CCP).

| Variable                 | Value                                                                                                                 |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `SECRET_PROVIDER`        | `CYBERARK`                                                                                                            |
| `CYBERARK_URL`           | Address of the CCP server, for example `https://ccp.mycompany.com`. Oobeya adds `/AIMWebService/api/Accounts` itself. |
| `CYBERARK_APP_ID`        | The application ID you created for Oobeya                                                                             |
| `CYBERARK_SAFE`          | The safe that holds the secrets                                                                                       |
| `CYBERARK_CERT_PATH`     | Optional. Path of the client certificate inside the container, as a PKCS#12 file (`.p12` or `.pfx`)                   |
| `CYBERARK_CERT_PASSWORD` | Optional. Password of the certificate file                                                                            |

In CyberArk, allow the application ID to read the safe.

* **Client certificate:** the file must be at the same path in every service that gets these variables. If it is missing, the service does not start. With Helm, add the file to the `customSSL` secret, which is mounted at `/srv/certs`. With Docker Compose, mount it as a volume in each service.
* **Server certificate:** if the CCP server uses a certificate of your own authority, every service must trust it. With Helm, see [Custom SSL Configuration](https://docs.oobeya.io/installations/oobeya-installation-tutorial-helm/custom-ssl-configuration).

### Azure Key Vault

| Variable              | Value                                                                |
| --------------------- | -------------------------------------------------------------------- |
| `SECRET_PROVIDER`     | `AZURE_KEY_VAULT`                                                    |
| `AZURE_KEY_VAULT_URL` | Address of the vault, for example `https://my-vault.vault.azure.net` |
| `AZURE_TENANT_ID`     | Tenant of the app registration                                       |
| `AZURE_CLIENT_ID`     | Client ID of the app registration                                    |
| `AZURE_CLIENT_SECRET` | Client secret of the app registration                                |

You can leave out the last three if Oobeya runs in Azure with a managed identity or a workload identity. For a user-assigned identity, keep `AZURE_CLIENT_ID`. On Kubernetes, connect the identity to the service account that the Oobeya pods use, which is `default` unless you changed it.

Give the app or the identity the **Key Vault Secrets User** role on the vault.

### AWS Secrets Manager

| Variable                                     | Value                                                         |
| -------------------------------------------- | ------------------------------------------------------------- |
| `SECRET_PROVIDER`                            | `AWS_SECRETS_MANAGER`                                         |
| `AWS_REGION`                                 | Region of the secrets, for example `eu-central-1`             |
| `AWS_SECRET_NAME`                            | Recommended. Name of one secret that holds all values as JSON |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Access key of an IAM user                                     |

You can leave out the access key if Oobeya runs in AWS with an instance profile or an IAM role for service accounts (IRSA). For IRSA, connect the role to the service account that the Oobeya pods use, which is `default` unless you changed it.

With `AWS_SECRET_NAME`, you keep all values in one secret and use the names inside it:

```json
{
  "GITHUB_ACCESS_TOKEN": "...",
  "SMTP_PASSWORD": "..."
}
```

The identity needs the `secretsmanager:GetSecretValue` permission for that one secret. If you encrypt it with your own KMS key, it also needs `kms:Decrypt`.

Without `AWS_SECRET_NAME`, Oobeya reads each name as a separate secret. When it starts, it also looks for [its own settings](https://docs.oobeya.io/integrations/secret-manager-integration#optional-keep-the-settings-of-oobeya-there-too). Allow `secretsmanager:GetSecretValue` for those names too, even if you do not create them. If AWS denies access to one of them, the services do not start.

### Add the Variables

All Oobeya services need the same variables.

**Docker Compose**

Add the variables to the `env.list` file, one per line:

```bash
SECRET_PROVIDER=AZURE_KEY_VAULT
AZURE_KEY_VAULT_URL=https://my-vault.vault.azure.net
AZURE_TENANT_ID=<tenant-id>
AZURE_CLIENT_ID=<client-id>
AZURE_CLIENT_SECRET=<client-secret>
```

Then restart Oobeya:

```bash
docker-compose down && docker-compose up -d
```

**Kubernetes, Helm and OpenShift**

Put the same lines in a file, for example `secret-manager.env`, and create a Kubernetes secret from it:

```bash
kubectl create secret generic oobeya-secret-manager \
  --namespace oobeya --from-env-file=secret-manager.env
```

Then add the secret to the services. They restart on their own:

```bash
kubectl set env --namespace oobeya --from=secret/oobeya-secret-manager \
  deployment/oobeya-dashboard deployment/oobeya-uaa \
  deployment/oobeya-addons deployment/oobeya-gitwiser \
  deployment/oobeya-devteam deployment/oobeya-agilespace \
  deployment/oobeya-gateway
```

If your installation has an `oobeya-notifier` deployment, add it to the command too. That service sends the e-mails and reads the SMTP password.

If you deploy with a GitOps tool such as Argo CD, add the variables to the manifests in your repository instead. Otherwise the tool removes them.

{% hint style="warning" %}
The services read the secret manager when they start. If it cannot be reached, or a required variable is missing, they do not start. The service log shows the reason.
{% endhint %}

## Step 2: Use a Secret in Oobeya

After Step 1, a new option appears in the forms: **Use CyberArk**, **Use Azure Key Vault** or **Use AWS Secrets Manager**.

1. Create the secret in your secret manager and note its name, for example `GITHUB_ACCESS_TOKEN`.
2. In Oobeya, open the form that needs the credential.
3. Select the **Use …** option.
4. Type the **name** of the secret in the token or password field.
5. Click **Test Connection** if the form has this button, then save. For the mail server, save first and then send a test e-mail.

| Credential                           | Where to find the form                                                                                                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Token, password or API key of a tool | **Integrations** > click the tool. See [Adding a New Data Source](https://docs.oobeya.io/integrations/adding-new-integration/adding-a-new-data-source).                    |
| LDAP password                        | **Administration** > **Authentication**. See [LDAP](https://docs.oobeya.io/administration/user-management-single-sign-on-auth-settings/configuring-ldap-active-directory). |
| Client secret of Microsoft Entra ID  | **Administration** > **Authentication**. See [Microsoft Entra](https://docs.oobeya.io/administration/user-management-single-sign-on-auth-settings/azure-ad-integration).   |
| Client secret of Keycloak            | **Administration** > **Authentication**. See [Keycloak](https://docs.oobeya.io/administration/user-management-single-sign-on-auth-settings/keycloak-integration).          |
| SMTP password                        | **Administration** > **Notifications**                                                                                                                                     |

{% hint style="info" %}
Only passwords, tokens, keys and client secrets can come from the secret manager. Type usernames, **Client ID**, **Application ID** and **Installation ID** as they are.
{% endhint %}

### Names of Secrets

| Secret manager          | What to type                                                                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CyberArk**            | The object name of the account in the safe                                                                                                                    |
| **Azure Key Vault**     | The name of the secret. Key Vault does not allow underscores, so Oobeya changes them to dashes: `GITHUB_ACCESS_TOKEN` reads the secret `GITHUB-ACCESS-TOKEN`. |
| **AWS Secrets Manager** | The name inside the JSON secret, or the name of the secret if you do not use `AWS_SECRET_NAME`. ARNs are not accepted.                                        |

### Change an Existing Connection

You can switch a saved connection at any time. Open its form, select the option, type the name of the secret and save. Oobeya then deletes the saved value and keeps only the name.

The option applies to the whole form, so every password, token or key in it must be the name of a secret. For a GitHub App, also type the **Client ID**, **Application ID** and **Installation ID** again.

To go back, clear the option and type the real value. You cannot save while the field is empty.

## When a Secret Changes

Change the value in your secret manager and keep the name. You do not need to do anything in Oobeya: it reads the new value within 5 minutes.

To change this time, set `SECRET_PROVIDER_CACHE_SECONDS`. The default is `300`.

If the mail server rejected the old password in the meantime, Oobeya pauses e-mails. Wait 5 minutes, then save the form under **Notifications** again.

The credentials of Step 1, for example `AZURE_CLIENT_SECRET`, are different: Oobeya reads them only when it starts. When you renew one, update `env.list` and restart. On Kubernetes, update the secret and run `kubectl rollout restart` for the services.

## Optional: Keep the Settings of Oobeya There Too

Oobeya can also read its own passwords, such as the MongoDB connection strings, from the secret manager. Create a secret with the same name as the environment variable. Oobeya looks for these names each time it starts, and a value it finds replaces the environment variable.

<details>

<summary>Names Oobeya looks for</summary>

| Group          | Names                                                                                                                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MongoDB**    | `PLATFORM_MONGODB_URI`, `UAA_MONGODB_URI`, `ADDONS_MONGODB_URI`, `GITWISER_MONGODB_URI`, `DEVTEAM_MONGODB_URI`, `AGILESPACE_MONGODB_URI`, `NOTIFIER_MONGODB_URI`, `OOBEYA_GATEWAY_MONGODB_URI` |
| **RabbitMQ**   | `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD`                                                                                                                                                       |
| **Encryption** | `OOBEYA_ENCRYPTION_SECRET_KEY`, `OOBEYA_GATEWAY_ENCRYPTION_SECRET_KEY`                                                                                                                         |
| **Services**   | `UAA_CLIENT_SECRET`, `UAA_DEFAULT_PASSWORD`, `GITHUB_CLIENT_SECRET`, `MONITORING_ADMIN_PASSWORD`, `OOBEYA_CONNECTOR_ADMIN_API_KEY`                                                             |

To add other variables, list their names in `SECRET_PROVIDER_KEYS`, separated by commas.

</details>

* You do not need all of them. If a name is missing, Oobeya uses the environment variable and writes a warning to the log.
* A change takes effect after a restart.
* These names are reserved. You cannot use them in the forms of Step 2.

{% hint style="danger" %}
Copy the encryption keys exactly as they are today, and only if your installation already sets them. With a different key, Oobeya cannot read the credentials it has saved.
{% endhint %}

## Troubleshooting

You see these messages in the form or in the service log.

| Message                                                                       | What to do                                                                                         |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **SECRET\_PROVIDER** is set, but the option does not appear in the forms      | Check that the variables reached the `oobeya-dashboard` service, and reload the page.              |
| Unknown SECRET\_PROVIDER value                                                | Use `CYBERARK`, `AZURE_KEY_VAULT` or `AWS_SECRETS_MANAGER`.                                        |
| … must be set when SECRET\_PROVIDER is …                                      | Add the missing variable and restart.                                                              |
| Secret … was not found in …                                                   | Check the spelling of the name, and that the secret is in the safe, vault or region you connected. |
| Secret … is a system setting and cannot be used here                          | The name is reserved for Oobeya, or it is an ARN. Use another name.                                |
| CyberArk is not reachable at …                                                | Check the address, the firewall and the certificate of the CCP server.                             |
| CyberArk returned HTTP 403                                                    | Check the application ID, its access to the safe, and the client certificate.                      |
| Azure Key Vault could not be read … / AWS Secrets Manager could not be read … | Check the credentials and the permissions of the identity, and the network access.                 |

## Common Questions

<details>

<summary>What happens if the secret manager is down?</summary>

Oobeya uses a value it has already read for up to 5 minutes. After that, connections that need a secret fail until the secret manager is back. This includes signing in with LDAP, Entra ID or Keycloak, so keep one administrator with an Oobeya password.

Do not restart Oobeya in the meantime. The services do not start without the secret manager.

</details>

<details>

<summary>Can I use a secret for some connections and a saved value for others?</summary>

Yes. You choose it for each form.

</details>

<details>

<summary>Does Oobeya write to the secret manager?</summary>

No. It only reads.

</details>

<details>

<summary>How is this different from the Vault option of the Helm chart?</summary>

The `vault` part of `values.yaml` uses the External Secrets Operator to fill the Kubernetes secrets of the installation. It does not add an option to the forms. This page is about credentials you enter in Oobeya.

</details>
