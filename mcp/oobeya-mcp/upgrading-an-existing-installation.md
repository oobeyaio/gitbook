---
description: >-
  What to change when you upgrade an existing Docker, Kubernetes, Helm, or
  OpenShift installation to Oobeya 2.1 so that users can connect their AI tools
  through MCP.
---

# Upgrading an Existing Installation for MCP

Use this page when you upgrade an existing Oobeya installation to **2.1.0 or later** and want your users to connect their AI tools through MCP. Find your installation type below, make the change it needs, then verify.

{% hint style="info" %}
**Prerequisites:** Oobeya MCP requires Oobeya **2.1.0 or later** for both the backend and the UI; upgrade both together. Your Oobeya address must be served over **HTTPS**. What the MCP paths do and the optional settings are explained in [Setup for Administrators](https://docs.oobeya.io/mcp/oobeya-mcp/setup-for-administrators).
{% endhint %}

### Which steps do I need?

| Installation            | Your setup                                                                                                                                                                | What to do                                                                                                                                                                                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Docker (docker-compose) | `nginx.conf` is **not** mounted as a volume                                                                                                                               | Upgrade only. See [Docker option 1](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#docker-option-1).                                                                                                                                                      |
| Docker (docker-compose) | `nginx.conf` **is** mounted as a volume (for example after the [HTTPS configuration](https://docs.oobeya.io/installations/installation-video/https-configuration-docker)) | Add the MCP locations to `nginx.conf`, then upgrade. See [Docker option 2](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#docker-option-2).                                                                                                               |
| Kubernetes              | Static Helm chart or manifest files                                                                                                                                       | Use the latest chart package or manifest files from Oobeya; they already contain the MCP paths. With your own Ingress, add them by hand. See [Kubernetes static deployment](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#kubernetes-static-deployment). |
| Kubernetes or OpenShift | Helm chart from Artifact Hub                                                                                                                                              | Upgrade to the latest chart. See [Helm chart from Artifact Hub](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#helm-chart-from-artifact-hub).                                                                                                             |
| OpenShift               | Static manifest files (`route.yml`)                                                                                                                                       | Use the latest manifest files from Oobeya; they already contain the MCP routes. With your own routes, add them by hand. See [OpenShift static deployment](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#openshift-static-deployment).                    |

### Docker option 1

**`nginx.conf` is not mounted as a volume.**

If the nginx service in your `docker-compose.yml` does **not** mount `nginx.conf` as a volume, the nginx configuration comes from the image, and you only update the application:

```bash
docker-compose pull && docker-compose down && docker-compose up -d
```

Then [verify the setup](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#verify).

### Docker option 2

**`nginx.conf` is mounted as a volume.**

If the nginx service in your `docker-compose.yml` mounts `nginx.conf` as a volume, your file is used instead of the one in the image, so it must route the MCP paths. Add these four blocks inside the existing `server { ... }` block that serves HTTPS:

```nginx
location = /mcp {
    set $target_api "oobeya-dashboard";

    proxy_pass http://$target_api:8080;
    proxy_redirect     off;
    proxy_http_version 1.1;
    proxy_buffering    off;
    proxy_read_timeout 300s;

    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Proto https;
    proxy_set_header   X-Forwarded-Port 443;
    proxy_set_header   X-Forwarded-Scheme https;
}

location /.well-known/oauth-protected-resource {
    set $target_api "oobeya-dashboard";

    proxy_pass http://$target_api:8080;
    proxy_redirect     off;

    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Proto https;
    proxy_set_header   X-Forwarded-Port 443;
    proxy_set_header   X-Forwarded-Scheme https;
}

location /.well-known/oauth-authorization-server {
    set $target_api "oobeya-dashboard";

    proxy_pass http://$target_api:8080;
    proxy_redirect     off;

    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Proto https;
    proxy_set_header   X-Forwarded-Port 443;
    proxy_set_header   X-Forwarded-Scheme https;
}

location /oauth2/ {
    set $target_api "oobeya-dashboard";

    proxy_pass http://$target_api:8080;
    proxy_redirect     off;

    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Proto https;
    proxy_set_header   X-Forwarded-Port 443;
    proxy_set_header   X-Forwarded-Scheme https;
}
```

{% hint style="warning" %}
* `/mcp` needs `proxy_buffering off` and a `proxy_read_timeout` of at least 120 seconds; 300 seconds is recommended.
* The blocks assume HTTPS on port 443. If Oobeya is served on another port, set `X-Forwarded-Port` to that port.
* If your other `location` blocks set security headers with `add_header`, repeat them in these blocks. nginx does not inherit `add_header` into a `location` that defines its own.
{% endhint %}

After you save `nginx.conf`, update the application so that the new configuration and the latest images are loaded:

```bash
docker-compose pull && docker-compose down && docker-compose up -d
```

Then [verify the setup](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#verify).

### Kubernetes static deployment

If Oobeya was deployed with the Helm chart package or the Kubernetes manifest files from Oobeya, use the files of the new release (see [Oobeya Installation Tutorial (Helm)](https://docs.oobeya.io/installations/oobeya-installation-tutorial-helm)). They already contain the MCP paths and timeouts for NGINX Ingress, Traefik, and OpenShift, so you only apply them and upgrade.

If you maintain your own Ingress instead, add the four MCP paths to the Ingress of the platform service, under `spec.rules[].http.paths`:

```yaml
      # MCP Configuration
      - path: /mcp
        pathType: Exact
        backend:
          service:
            name: oobeya-dashboard
            port:
              number: 8080
      - path: /.well-known/oauth-protected-resource
        pathType: Prefix
        backend:
          service:
            name: oobeya-dashboard
            port:
              number: 8080
      - path: /.well-known/oauth-authorization-server
        pathType: Prefix
        backend:
          service:
            name: oobeya-dashboard
            port:
              number: 8080
      - path: /oauth2
        pathType: Prefix
        backend:
          service:
            name: oobeya-dashboard
            port:
              number: 8080
```

With the NGINX Ingress Controller, also set these annotations on the Ingress. The default read timeout of 60 seconds is too short for MCP.

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
```

Apply the Ingress and upgrade as described in [Oobeya Version Upgrade for Kubernetes Installations](https://docs.oobeya.io/installations/oobeya-installation-tutorial-kubernetes/oobeya-version-upgrade-for-kubernetes-installations) or [for Helm Installations](https://docs.oobeya.io/installations/oobeya-installation-tutorial-helm/oobeya-version-upgrade-for-helm-installations):

```bash
kubectl apply -f <your-ingress-file>.yml -n <namespace>
```

Then [verify the setup](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#verify).

### Helm chart from Artifact Hub

If Oobeya was deployed to Kubernetes or OpenShift with the [Oobeya Helm chart on Artifact Hub](https://artifacthub.io/packages/helm/oobeya/oobeya), update the repository and upgrade to the latest chart release:

```bash
# 1. Find the release name, namespace, and the local alias of the Oobeya Helm repository
helm list -A
helm repo list

# 2. Fetch the latest chart versions
helm repo update

# 3. Check the latest available chart and app version
helm search repo oobeya/oobeya

# 4. Back up the values used by your release
helm get values <release-name> -n <namespace> > oobeya-values-backup.yaml

# 5. Upgrade to the latest release, keeping your values
helm upgrade <release-name> oobeya/oobeya -n <namespace> -f oobeya-values-backup.yaml

# 6. Confirm the upgrade and wait for the pods to become ready
helm history <release-name> -n <namespace>
kubectl get pods -n <namespace> -w      # on OpenShift: oc get pods -n <namespace> -w
```

{% hint style="info" %}
* Replace `oobeya/` with the repository alias shown by `helm repo list` if it differs.
* If the repository is not added on your machine yet, add it with `helm repo add oobeya <repository-url>`, using the repository URL shown under **Install** on the Artifact Hub page.
* If the upgrade causes problems, roll back with `helm rollback <release-name> <revision> -n <namespace>`.
{% endhint %}

Then [verify the setup](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#verify).

### OpenShift static deployment

If Oobeya was deployed on OpenShift with the static manifest files, the files of the new release already contain the MCP routes and the route timeout. Use them when you upgrade, then [verify the setup](https://docs.oobeya.io/mcp/oobeya-mcp/upgrading-an-existing-installation#verify).

If you maintain your own routes instead, route the same four paths (`/mcp`, `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/oauth2`) to the `oobeya-dashboard` service on port 8080, and raise the route timeout for `/mcp` to at least 120 seconds (for example with the `haproxy.router.openshift.io/timeout: 300s` annotation).

### Verify

Run these requests against your Oobeya address:

```bash
curl -s https://<your-oobeya-address>/.well-known/oauth-protected-resource
curl -s https://<your-oobeya-address>/.well-known/oauth-authorization-server
curl -s https://<your-oobeya-address>/oauth2/jwks
curl -s -i https://<your-oobeya-address>/mcp
```

| Request                                   | Expected response                                                                       |
| ----------------------------------------- | --------------------------------------------------------------------------------------- |
| `/.well-known/oauth-protected-resource`   | `200`, JSON whose `resource` is `https://<your-oobeya-address>/mcp`                     |
| `/.well-known/oauth-authorization-server` | `200`, JSON whose `issuer` is your Oobeya address                                       |
| `/oauth2/jwks`                            | `200`, JSON with a `keys` list                                                          |
| `/mcp`                                    | `401`, JSON, and a `WWW-Authenticate` header that points to the protected-resource path |

| Symptom                                                      | What to do                                                                                                                           |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| A request returns an HTML page                               | The path is not routed to the `oobeya-dashboard` service. Check your nginx, Ingress, or route configuration.                         |
| The JSON contains `http://` addresses or internal host names | The forwarded headers are missing. Forward them, or set `PLATFORM_SERVER_URL` on the platform service to your public Oobeya address. |
| `/mcp` ends with a gateway timeout                           | The proxy read timeout is too short. Allow at least 120 seconds.                                                                     |

More symptoms are listed in [Setup for Administrators: Troubleshooting](https://docs.oobeya.io/mcp/oobeya-mcp/setup-for-administrators#id-9.-troubleshooting).

### Next steps

* Users connect their AI tools by themselves: see [Using Oobeya from Your AI Tool](https://docs.oobeya.io/mcp/oobeya-mcp/using-oobeya-from-your-ai-tool).
* To turn MCP off or change token lifetimes, see [Setup for Administrators: Optional Settings](https://docs.oobeya.io/mcp/oobeya-mcp/setup-for-administrators#id-3.-optional-settings).
