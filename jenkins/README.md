# jenkins — CI, in-cluster and GitOps-managed

Jenkins runs **inside the cluster** as a platform tool, installed by Argo CD from the official Helm
chart — replacing the old `bootcamp/` Docker-Compose instance. Reached through the shared Envoy
Gateway at **http://jenkins.localtest.me:8090/**.

> **Phase 1 (this commit): the _controller_ only** — GitOps-managed, reachable, **no builds yet**.
> Credentials-as-code (SOPS), the job set, and ephemeral rootless-BuildKit build agents land in
> later phases. CI still runs on the old bootcamp Jenkins until Phase 5 retires it.

## How it's deployed (GitOps — no scripts)

| Application | What | Sync-wave |
|---|---|---|
| `jenkins` | the Helm chart (`jenkins` 5.14.5), namespace `jenkins`, values from [`values.yaml`](./values.yaml) | 0 |
| `jenkins-resources` | the HTTPRoute (this folder) | 1 |

The chart creates the controller, its Service, the PVC, the ServiceAccount **and** the RBAC the
Kubernetes plugin needs to spawn agent pods — so this folder adds only the route (no duplicate
RBAC, deliberately). Bump the chart in [`app/chart.yaml`](./app/chart.yaml) or edit
[`values.yaml`](./values.yaml) and push to change it.

Prerequisite: the shared `mogambo` Gateway allow-lists this namespace — `jenkins` is in its
`allowedRoutes.namespaces` selector (see [../gateway/gateway.yaml](../gateway/gateway.yaml)).

## Log in

Credentials come from the **`jenkins-admin` Secret**, which we own — *not* from the chart's
generator. Read them with:

```bash
kubectl -n jenkins get secret jenkins-admin -o jsonpath='{.data.jenkins-admin-password}' | base64 -d; echo
```

Open **http://jenkins.localtest.me:8090/**, user `admin`, paste the password.

To change the password, update the Secret and restart the controller:

```bash
kubectl -n jenkins create secret generic jenkins-admin \
  --from-literal=jenkins-admin-user=admin \
  --from-literal=jenkins-admin-password='<new-password>' \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n jenkins rollout restart statefulset/jenkins
```

> ### Why not let the chart generate the password?
> Because **random generation and GitOps are incompatible.** The chart rolls a new random password
> on every Helm render, and Argo CD re-renders on every sync — so the `jenkins` Secret's password
> changed on each reconcile while Jenkins' user database kept the very first one. Every documented
> "read the secret" password was therefore wrong, and Jenkins logged duplicate-`admin` warnings.
> We set `controller.admin.createSecret: false` + `existingSecret: jenkins-admin` so the credential
> is **stable and owned by us**.

### Phase 1 bootstrap gap (closed in Phase 2)

`jenkins-admin` is currently created **imperatively, once** (the command above) — so a brand-new
cluster needs that one step, exactly like the SOPS age key does today. **Phase 2 closes this** by
committing the credential SOPS-encrypted to git, so the Secret is reconciled like everything else.
The `existingSecret` reference in `values.yaml` won't change when that happens.

## Config is code

The controller is configured by **JCasC** (`controller.JCasC` in [`values.yaml`](./values.yaml)) —
not by hand. A banner on the dashboard says so. To change Jenkins, edit `values.yaml` and push;
don't click-configure (Argo CD self-heals it back).

## Footprint

Lean by design (controller `512Mi`–`1Gi`, 8Gi PVC) — the only always-on cost. Build agents (later
phases) are ephemeral pods that exist only during a build.
