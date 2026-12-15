# jenkins — CI, in-cluster and GitOps-managed

Jenkins runs **inside the cluster** as a platform tool, installed by Argo CD from the official Helm
chart — replacing the old `bootcamp/` Docker-Compose instance. Reached through the shared Envoy
Gateway at **http://jenkins.localtest.me:8090/**.

> **Fully migrated.** The controller, credentials-as-code (SOPS), the JCasC job set, and ephemeral
> rootless-BuildKit build agents all run here now; the old bootcamp Jenkins is retired. CI is
> entirely in-cluster.

## How it's deployed (GitOps — no scripts)

| Application | What | Sync-wave |
|---|---|---|
| `jenkins` | the Helm chart (`jenkins` 5.14.5), namespace `jenkins`, values from [`values.yaml`](./values.yaml) | 0 |
| `jenkins-resources` | the HTTPRoute + read-secrets Role (this folder) | 1 |
| `jenkins-secrets` | the SOPS-encrypted credentials under [`secrets/`](./secrets) — decrypted in-cluster by the sops-operator | 1 |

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

To change the password, edit the **encrypted** Secret and push — Argo CD + the sops-operator
reconcile it (no imperative `kubectl create`):

```bash
sops jenkins/secrets/jenkins-admin.yaml   # opens decrypted in $EDITOR, re-encrypts on save
git commit -am "chore(jenkins): rotate admin password" && git push
kubectl -n jenkins rollout restart statefulset/jenkins   # re-seed from the new Secret
```

> ### Why not let the chart generate the password?
> Because **random generation and GitOps are incompatible.** The chart rolls a new random password
> on every Helm render, and Argo CD re-renders on every sync — so the `jenkins` Secret's password
> changed on each reconcile while Jenkins' user database kept the very first one. Every documented
> "read the secret" password was therefore wrong, and Jenkins logged duplicate-`admin` warnings.
> We set `controller.admin.createSecret: false` + `existingSecret: jenkins-admin` so the credential
> is **stable and owned by us**.

### Reproducible from git

`jenkins-admin` is **committed SOPS-encrypted** at [`secrets/jenkins-admin.yaml`](./secrets/jenkins-admin.yaml)
(a `SopsSecret` the operator decrypts) — so a brand-new cluster re-creates the same admin login with
no imperative step. Nothing here is hand-created any more **except the one key that can't be**:

### The one bootstrap step a fresh cluster needs: the age key

The age **private** key must not live in git (it's what decrypts everything), so it's the single
secret you seed by hand on a new cluster — the sops-operator reads it to decrypt every `SopsSecret`,
and the `sops-decrypt` job mounts it. Create it from the key file you already hold (the one whose
public half is the recipient in [`../.sops.yaml`](../.sops.yaml)):

```bash
# the operator's copy (namespace sops-operator) — see ../sops-operator/README.md
kubectl -n sops-operator create secret generic sops-age \
  --from-file=keys.txt=$HOME/.config/sops/age/keys.txt
# the jenkins copy the sops-decrypt pipeline mounts (namespace jenkins)
kubectl -n jenkins create secret generic sops-age \
  --from-file=keys.txt=$HOME/.config/sops/age/keys.txt
```

Everything else — admin login, GitHub + Docker Hub credentials, jobs, agents — reconciles from git.

## Config is code

The controller is configured by **JCasC** (`controller.JCasC` in [`values.yaml`](./values.yaml)) —
not by hand. A banner on the dashboard says so. To change Jenkins, edit `values.yaml` and push;
don't click-configure (Argo CD self-heals it back).

## Footprint

Controller `1Gi`–`2Gi` (the JVM needs a real heap — at 1Gi it defaulted to a 256Mi heap and
GC-thrashed; `javaOpts` lets it use ~70% of the container), 8Gi PVC — the only always-on cost.
Build agents are ephemeral pods that exist only during a build.

## Browser timeouts are a route setting, not a resource problem

If the UI returns **`upstream request timeout`**, that's the **Envoy Gateway** cutting off a slow
response — not Jenkins being under-resourced (it answers normal pages in ~2s). The fix lives in
[`route.yaml`](./route.yaml): the HTTPRoute sets `timeouts.request` generously so large pages (long
console logs, cold renders) aren't cut at Envoy's 15s default. Don't reach for more memory for this.
