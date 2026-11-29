# Fluent Bit, Elasticsearch and Kibana on Kubernetes

This repository deploys a production-shaped home-lab log pipeline:

```text
Container stdout/stderr
        |
        v
Fluent Bit DaemonSet (one pod per node)
        |
        v
Elasticsearch StatefulSet (daily k8s-logs-* indices)
        |
        v
Kibana NodePort / optional Ingress
```

Fluent Bit attaches Kubernetes metadata, promotes JSON application fields, and
uses an on-disk buffer. Elasticsearch stores and rotates logs through ILM.
Kibana provides discovery and dashboards.

## Pinned releases

| Component | Version |
|---|---|
| Elasticsearch | `docker.elastic.co/elasticsearch/elasticsearch:9.5.7` |
| Kibana | `docker.elastic.co/kibana/kibana:9.5.7` |
| Fluent Bit | `fluent/fluent-bit:5.2.1` |
| Setup curl container | `curlimages/curl:8.23.0` |
| Log generator | `busybox:1.38.0` |
| Argo CD application example | Argo CD `v3.6.3` compatible |

The Elastic components must use the same major/minor version. When upgrading,
upgrade Elasticsearch and Kibana together and review Elastic's upgrade notes.

## Repository layout

| File | Purpose |
|---|---|
| `00-namespace.yaml` | Privileged `logging` namespace and demo namespace |
| `01-create-secrets.sh` | Optional: creates the credentials Secret from a workstation |
| `05-secrets-bootstrap.yaml` | In-cluster Job (Argo CD PreSync hook) that generates the credentials Secret |
| `10-elasticsearch.yaml` | Elasticsearch headless/ClusterIP services, StatefulSet and PDB |
| `20-es-setup-job.yaml` | Kibana user, Fluent Bit writer role, ILM policy and index template |
| `30-kibana.yaml` | Kibana Deployment, NodePort Service and PDB |
| `40-fluent-bit-rbac.yaml` | Fluent Bit ServiceAccount and read-only ClusterRole |
| `42-fluent-bit-daemonset.yaml` | Node log collector and metrics Service |
| `50-log-generator.yaml` | Restricted test workload and PDB |
| `60-network-policies.yaml` | Default-deny isolation and explicit logging paths |
| `config/fluent-bit.conf` | Fluent Bit input, filter and Elasticsearch output |
| `config/parsers.conf` | Optional plain-text application parser |
| `argocd/application.yaml` | Argo CD Application manifest |
| `argocd/kustomization.yaml` | Applies the Argo CD Application |
| `monitoring/prometheus-fluent-bit.yaml` | Prometheus scrape and alert examples |
| `kustomization.yaml` | Main Kustomize build |
| `deploy.sh` | Direct-deployment workflow |

## Primitives used

- Stateful storage for Elasticsearch
- `vm.max_map_count=262144` prerequisite
- On-disk Fluent Bit tail database and output buffer
- Kubernetes metadata filtering and JSON log merging
- Daily index names with a seven-day ILM delete policy
- Explicit least-privilege Elasticsearch role
- Kubernetes PDB, startup/readiness/liveness probes and restricted workload security
- Default-deny network policies inside the `logging` namespace
- Kustomize ConfigMap hashing so Fluent Bit restarts when configuration changes
- Argo CD automated sync, prune and self-healing

## Prerequisites

- Kubernetes cluster and `kubectl` access
- A default `StorageClass`
- About 4 GiB free RAM for the default lab sizing
- `openssl` on the machine running the secret script
- NetworkPolicy support if isolation is required

Set the Elasticsearch host kernel setting on every node:

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
```

Check storage:

```bash
kubectl get storageclass
```

## Credentials

The credentials are deliberately not stored in Git. The `logging-credentials`
Secret holds the `elastic` superuser password, the `kibana_system` and
`fluent-bit` Elasticsearch passwords, and the Kibana encryption keys.

`05-secrets-bootstrap.yaml` creates it automatically. Its `secrets-bootstrap` Job
runs as an Argo CD PreSync hook (or as a normal Job with `kubectl apply -k .`),
generates random values inside the cluster, and creates the Secret if it is missing.
If the Secret exists but lacks keys, only the missing keys are added. Check it with:

```bash
kubectl -n logging logs job/secrets-bootstrap
```

Alternatively, create the Secret from a workstation before deploying:

```bash
./01-create-secrets.sh
```

Both are idempotent: rerunning them never replaces existing passwords.
Elasticsearch only reads its bootstrap password on initial cluster data creation,
so changing passwords means changing the Elasticsearch security state and Secret
through a controlled rotation process.

Read the elastic password:

```bash
kubectl -n logging get secret logging-credentials \
  -o jsonpath='{.data.ELASTIC_PASSWORD}' | base64 -d; echo
```

For real environments, replace this script with External Secrets Operator, Sealed
Secrets or Vault and remove the local script from the deployment workflow.

## Direct Kubernetes deployment

From the repository root:

```bash
./deploy.sh
```

The script checks `kubectl` connectivity, creates credentials, applies the base
Kustomize build, and waits for Elasticsearch, the setup Job, Kibana and Fluent Bit.

Manual deployment:

```bash
./01-create-secrets.sh
kubectl apply -k .
kubectl -n logging get pods -w
kubectl -n logging logs job/es-setup
```

Open Kibana:

```text
http://<node-ip>:30601
```

Log in with `elastic` and the password read from the Secret.

## Argo CD deployment

The base manifests are separate from the Argo CD Application manifest. Install
Argo CD in the cluster first, for example:

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml
```

No manual credential step is needed: the `secrets-bootstrap` PreSync hook creates
the `logging-credentials` Secret before the other resources are synced.

Register the repository as a public/private source in Argo CD if required, then
apply the Application:

```bash
kubectl apply -k argocd/
```

In the Argo CD UI, open `fluentbit-elastic-kibana`. Automated sync is enabled,
with prune and self-healing.

The sync waves are:

0. PreSync hook: `secrets-bootstrap` creates the credentials Secret
1. Namespace and supporting base resources
2. Elasticsearch and storage
3. Elasticsearch setup Job
4. Kibana and Fluent Bit
5. The demo log generator

The setup Job configures users and retention each time it runs. It is idempotent.
To rerun it manually:

```bash
kubectl -n logging delete job es-setup
kubectl -n logging apply -k .
```

For GitOps, do not commit `logging-credentials`. The Kubernetes Secret must exist
before Argo CD sync reaches Elasticsearch.

## Verification

Check workload health:

```bash
kubectl -n logging get pods
kubectl -n logging get pvc
kubectl -n logging rollout status statefulset/elasticsearch
kubectl -n logging rollout status deployment/kibana
kubectl -n logging rollout status daemonset/fluent-bit
kubectl -n logging logs job/es-setup
```

Port-forward Elasticsearch:

```bash
kubectl -n logging port-forward svc/elasticsearch 9200:9200
PW=$(kubectl -n logging get secret logging-credentials \
  -o jsonpath='{.data.ELASTIC_PASSWORD}' | base64 -d)

curl -fsS -u elastic:$PW http://127.0.0.1:9200/_cluster/health?pretty
curl -fsS -u elastic:$PW http://127.0.0.1:9200/_cat/indices?v
curl -fsS -u elastic:$PW \
  http://127.0.0.1:9200/_security/role/fluent-bit-writer?pretty
```

Check Fluent Bit:

```bash
FB=$(kubectl -n logging get pod -l app.kubernetes.io/name=fluent-bit \
  -o name | head -1)
kubectl -n logging port-forward "$FB" 2020:2020

curl -fsS http://127.0.0.1:2020/api/v1/health
curl -fsS http://127.0.0.1:2020/api/v1/metrics/prometheus |
  grep -E 'fluentbit_(input_records|output_proc_records|output_errors|output_retries)_total'
```

In Kibana:

1. Open **Stack Management → Data Views**.
2. Create `k8s-logs-*`.
3. Use `@timestamp` as the time field.
4. Open **Discover** and set the refresh interval.

Useful KQL examples:

```text
kubernetes.namespace_name : "demo"
kubernetes.pod_name : log-generator*
level : "error"
level : ("error" or "warn")
kubernetes.labels.team : "platform"
```

## Prometheus

The repository adds a `fluent-bit-metrics` Service. Existing Prometheus can scrape
`/api/v1/metrics/prometheus` on port `2020`.

Use `monitoring/prometheus-fluent-bit.yaml` as a copyable scrape job and alert-rule
example. The critical output-error alert is based on
`fluentbit_output_errors_total`.

## Configuration changes

Fluent Bit configuration is managed by Kustomize's `configMapGenerator`. Its
generated name includes the content hash, so the DaemonSet spec changes and
rolls automatically after Kustomize sync.

To tune Elasticsearch resources, change heap and memory together:

```text
ES_JAVA_OPTS = -Xms1g -Xmx1g
memory limit = approximately 2x heap
```

To change retention, edit the `7d` value in `20-es-setup-job.yaml`, delete and
recreate the setup Job, then rerun the ILM policy and template. Existing indices
keep the policy they were created with.

To resize storage, change the volume claim template before initial deployment.
Changing it later requires StorageClass volume expansion support.

## Troubleshooting

| Symptom | Check |
|---|---|
| Elasticsearch is Pending | `kubectl -n logging get pvc` and default StorageClass |
| `max virtual memory areas` or ES crashes | `vm.max_map_count` on every node |
| Kibana cannot authenticate | `kubectl -n logging logs job/es-setup` |
| Fluent Bit returns 401 | Secret password and `fluent-bit-writer` role |
| No logs in Discover | Time range, data view and `/cat/indices` |
| Fluent Bit restarts | Pod logs and memory limit |
| Setup Job fails | Job events and `kubectl -n logging logs job/es-setup` |
| Network traffic is blocked | Inspect `60-network-policies.yaml` and CoreDNS labels |

General diagnosis order:

1. Source: Fluent Bit input metrics
2. Transport: Fluent Bit retries and output errors
3. Sink: Elasticsearch cluster health
4. View: Kibana data view and time range

## Suggested production hardening

For a real cluster, keep these changes outside this lab's direct manifests:

- Run at least three Elasticsearch nodes with dedicated roles
- Enforce HTTP and transport TLS with cert-manager or the Elastic Operator
- Use an Ingress and TLS for Kibana, plus SSO or Elastic security realms
- Store credentials in External Secrets, Sealed Secrets or Vault
- Use data streams or rollover ILM instead of only daily index names
- Add snapshots to S3, MinIO or another object store
- Add dedicated hot/warm/cold tiers and replica counts
- Add a production StorageClass with expansion and backup policies
- Restrict and test NetworkPolicies in the real CNI
- Define Alertmanager routing for critical delivery failures
- Consider the Elastic Cloud on Kubernetes operator for lifecycle management

## Cleanup

Direct cleanup:

```bash
kubectl delete -k .
kubectl delete namespace demo
```

To also remove the Elasticsearch volume:

```bash
kubectl -n logging delete pvc data-elasticsearch-0
```

The `logging-credentials` Secret is removed when the namespace is deleted.
