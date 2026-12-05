# sops-operator — encrypted secrets from git, decrypted in the cluster

Turns **SOPS-encrypted `SopsSecret` CRs committed to git** into real Kubernetes `Secret`s. It is the
missing piece that lets *platform* tools (Jenkins first) have credentials under GitOps without ever
putting a password in git in plaintext.

## The shape — you already know it

> **cert-manager:** write a `Certificate` CR → the operator works → a real **Secret** appears (TLS cert).
>
> **sops-operator:** write a `SopsSecret` CR → the operator works → a real **Secret** appears (your password).

## Why not let Argo CD decrypt?

Argo CD *can* decrypt during manifest generation (that's what the CMP plugin does for the app units
in `mogambo-kubernetes`). We deliberately do **not** extend that to platform secrets, because
decrypting at generation time means the **repo-server — and its Redis cache — hold plaintext**.

With the operator, the flow keeps plaintext out of everything except the final Secret:

```
git (SopsSecret, encrypted)
  → Argo CD applies it STILL ENCRYPTED      ← never sees plaintext
  → operator decrypts in-cluster (age key)
  → real Secret
  → the tool consumes it
```

## The one bootstrap secret

The age private key (`sops-age`) **cannot** be stored encrypted — nothing would be able to decrypt
it. It is the root of trust, so it is created out-of-band **once per cluster**, in this namespace:

```bash
kubectl create namespace sops-operator
kubectl -n sops-operator create secret generic sops-age --from-file=keys.txt=$HOME/.config/sops/age/keys.txt
```

Everything else in the system is encrypted in git. (The same key already exists in the `argocd`
namespace for the app-unit CMP plugin — this is a second copy for the operator.)

## Where secrets live

This folder is the **mechanism only**. Each encrypted secret lives in **the folder of the tool that
uses it** — e.g. Jenkins' credentials are in [`../jenkins/secrets/`](../jenkins/secrets/), applied by
`jenkins-secrets` and landing in the `jenkins` namespace. The operator folder never accumulates other
tools' secrets (same reason the platform repo never lists app repos).

## Writing a secret

1. Write the plaintext CR (in the consuming tool's folder):

```yaml
apiVersion: isindir.github.com/v1alpha3
kind: SopsSecret
metadata:
  name: jenkins-credentials
  namespace: jenkins
spec:
  secretTemplates:
    - name: github-userpass            # the real Secret that will be created
      labels:
        jenkins.io/credentials-type: usernamePassword   # how Jenkins picks it up
      stringData:
        username: my-user
        password: my-token
```

2. Encrypt it **in place** (the file keeps its name and is always encrypted from here on):

```bash
sops --encrypt --in-place jenkins/secrets/jenkins-credentials.yaml
```

The repo's [`.sops.yaml`](../.sops.yaml) supplies the age recipient and tells SOPS to encrypt only
the **values** (`^(data|stringData)$`) — so names and labels stay reviewable in git while
`username`/`password` become `ENC[...]`. You don't pass `--age` or `--encrypted-regex` by hand.

3. Commit the file. Argo CD applies it; the operator creates the Secret (~5s).

> Values-only encryption (via `.sops.yaml`) is deliberate — encrypting the whole file would hide the
> Secret's *name and labels* too, so a reviewer couldn't tell what a file produces without decrypting it.

## Checking it worked

```bash
kubectl get sopssecret -A                 # status should be Healthy
kubectl -n <ns> get secret <name>         # the real Secret
```

If a CR fails to decrypt, the operator reports it in `.status.message` — that is the GitOps-native
replacement for "run a decrypt job to see if my secret is valid".

## How it's deployed

| Application | What | Sync-wave |
|---|---|---|
| `sops-operator` | the chart (`sops-secrets-operator` 0.30.2), namespace `sops-operator` | **-4** |

Wave −4: after cert-manager (−5), before every tool that consumes a Secret. Values (the age wiring)
live in [`values.yaml`](./values.yaml) — the chart has no first-class `age:` option, so the key is
mounted manually and pointed at via `SOPS_AGE_KEY_FILE`. That wiring was proven by a spike before
being committed.
