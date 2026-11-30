---
icon: dharmachakra
---

# Oobeya Version Upgrade for Kubernetes Installations

{% hint style="info" %}
Upgrading to **Oobeya 2.1 or later**? The manifest files of the new release already contain the MCP paths and timeouts, so users can connect their AI tools after the upgrade. If you maintain your own Ingress, add them as described in [Upgrading an Existing Installation for MCP](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#kubernetes-static-deployment).
{% endhint %}

### Access Requirements

* Access to Azure Container Registry (ACR)
* Docker login credentials for ACR access (provided by the Oobeya Team if you don't have one)

### Upgrading Oobeya version

Follow the steps below for the quick and easy version upgrade of Oobeya.

1- List the pods under the oobeya namespace.

```
kubectl get pods -n oobeya
```

It is given as `imagePullPolicy: Always` in the deployment.yml manifest files.

`oobeya-mongo` and `oobeya-rabbitmq` are static pods. They do not need to receive updates.

Deployments should be restarted as a rollout restart.

**Note**: The `oobeya-dashboard` deployment must be restarted first, after which the other deployments can be restarted.

**Deployments List:**

* `oobeya-dashboard`
* `oobeya-uaa`

After those services are up and running:

* `oobeya-agilespace`
* `oobeya-addons`
* `oobeya-devteam`
* `oobeya-gateway`
* `oobeya-gitwiser`
* `oobeya-ui`

2- Run the update command with the deployment name

```
kubectl rollout restart deployment <deployment-name> -n oobeya
```

3- Check the condition of the pods again

```
kubectl get pods -n oobeya
```
