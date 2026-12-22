# Argo CD sync activity dashboard

`argocd-sync-activity.json` is a native Grafana dashboard (no plugins) for Argo CD apps, the clusters they deploy to, the Argo CD controller and repo server, and the Crossplane resources the apps manage. Import it into Grafana 11+ (built and checked on 13.4).

This README explains the rules the queries follow and every fix made so far, so anyone changing the dashboard (person or agent) keeps them.

## The setup it is built for

- **Datasource: promxy.** Grafana queries promxy, which fans each query out to one Prometheus per cluster and merges the answers.
- **Several Argo CD instances.** Each hub cluster runs its own Argo CD, and they can use the same names: every instance has its own `in-cluster`, app names can repeat, and two hubs can register the same cluster URL.
- **Cluster label: `env`.** Every series has a label saying which cluster (Prometheus) it came from. Its name is the `cluster_label` variable, default `env`. Queries use `$cluster_label`, never a literal label name.

Variables, in filter order: `cluster_label` → `src` (**Argo CD cluster**, the values of that label) → `namespace` (**Argo CD instance**) → `dest_cluster` (**Managed cluster**) → `project` → `dest_ns` → `app`.

## Rules every query follows

### Rule A: promxy-safe aggregation

Promxy pushes an aggregation over a bare selector down to every Prometheus. If the results carry no label that tells the backends apart, they look identical, and promxy keeps **one** backend's answer instead of adding them up.

```promql
# wrong behind promxy: returns one cluster's count, not the total
count(argocd_app_info)
sum by (project) (argocd_app_info)

# right: aggregate per cluster first (results differ by $cluster_label), then combine
sum (count by ($cluster_label) (argocd_app_info))
sum by (project) (count by ($cluster_label, project) (argocd_app_info))
```

Use `sum` outside `count`/`sum` and `max` outside `max`. This applies to **every** aggregation over a selector, also when it sits inside a bigger expression: in `sum(x) - sum(y)` or `count(a unless b)`, promxy may still hand each aggregation to one Prometheus. So each side gets the per-cluster step:

```promql
sum (sum by ($cluster_label) (x)) - sum (sum by ($cluster_label) (y))
sum (count by ($cluster_label) (a unless b))
```

This is what made the overview tile show impossible numbers like "800 / 702": the two halves came from different populations.

### Rule B: identity includes the Argo CD cluster

Names repeat across Argo CD instances, so whenever a query groups or joins on **what something is**, `$cluster_label` is part of the key:

| Thing | Key |
|---|---|
| Application | `$cluster_label, namespace, name` |
| Registered cluster | `$cluster_label, namespace, server` |
| Crossplane resource | `$cluster_label, app, customresource_group, customresource_kind, name` |

This applies to `by (...)`, `on (...)` and `group_left(...)`. If it is missing, two different apps (or clusters) with the same name are merged into one row or matched against each other.

### Rule C: every filter applies wherever the label exists

- Every selector that filters on `namespace=~"$namespace"` also filters on `$cluster_label=~"$src"`. Argo CD namespaces are usually named the same on every hub (`argocd`, `openshift-gitops`), so filtering on the namespace alone does not limit a panel to one Argo CD cluster.
- Metrics that carry a `server` label filter on `server=~"$dest_cluster"`.

### Rule D: tables show which Argo CD cluster a row belongs to

Tables listing apps, clusters or Crossplane resources show an **Argo CD cluster** column first, and chart legends add it in brackets, e.g. `in-cluster (hub-east)`.

## What was fixed, and why

### 1. Managed-cluster charts merged same-named clusters (panels 524, 211, 208, 532)

**Charts:** OutOfSync apps by cluster, K8s API errors (/min), Cluster cache age, Cached objects per cluster.

**Problem:** the inner join kept `$cluster_label`, but the final aggregation was `sum/max by (managed_cluster)`, which dropped it. Every Argo CD instance has its own `in-cluster`, so the lines from all hubs were merged:
- On the demo, hub-west's `in-cluster` cache age (61 s) was hidden behind hub-east's (161 s): `max` kept only the larger value.
- OutOfSync counts from both hubs were stacked under one legend entry.

**Fix:** group by `($cluster_label, managed_cluster)` and use the legend `{{managed_cluster}} ({{$cluster_label}})`. The cluster colour overrides match `^in-cluster.*` etc., so they still apply because the name comes first.

```promql
# before
max by (managed_cluster) (... cache age per (cluster, namespace, server) joined to its name ...)
# after
max by ($cluster_label, managed_cluster) (...)
```

### 2. Panels ignored the "Argo CD cluster" filter

**Panels:**
- Registered clusters (531, queries A, B, D, E)
- 211, 208, 532
- The whole "Controller & repo-server health" row: 202–207, 209, 210, 212, 541
- The joins to `argocd_cluster_info` in 107, 6, 524 and the `dest_cluster` variable

**Problem:** they filtered on `namespace=~"$namespace"` only. When the hubs use the same namespace name, selecting one Argo CD cluster still showed every hub's data.

**Fix:** add `$cluster_label=~"$src"` next to every `namespace=~"$namespace"` (Rule C).

### 3. Two charts ignored the "Managed cluster" filter (panels 211, 208)

**Problem:** K8s API errors and Cluster cache age had no `server=~"$dest_cluster"`, even though their row says it filters by managed cluster. Picking one cluster still charted all of them.

**Fix:** add `server=~"$dest_cluster"` to `argocd_app_k8s_request_total` and `argocd_cluster_cache_age_seconds` in both branches of the query.

### 4. A literal `env` next to `$cluster_label` (panels 107, 6)

**Problem:** these grouped by `..., $cluster_label, project, env, ...`. When the label is `env` that is the same label twice. If it were changed to another label, `env` would refer to a label that doesn't exist.

**Fix:** removed the literal `env`.

**Limit that remains:** table transformations cannot use dashboard variables, so the rename of the column to "Argo CD cluster" is keyed on `env`. With a different cluster label the column still shows, but under the raw label name and at the end of the table.

### 5. Registered clusters could merge two Argo CD instances in one cluster (panel 531)

**Problem:** the grouping was `($cluster_label, server)`. If one cluster ran two Argo CD instances that both registered the same server, their rows merged: connection state from one and cache age from the other, with the app counts added together.

**Fix:** group by `($cluster_label, namespace, server)` in all five queries. The namespace column is hidden, like in the other tables.

### 6. Crossplane resource identity ignored the API group (panels 712, 713)

**Problem:** the per-resource rows were keyed by kind and name only. Two providers can both have a kind called `Object`, and `max` would then hide a False status.

**Fix:** add `customresource_group` to the grouping; the column is hidden.

**Not done:** `namespace` (for namespaced Crossplane v2 resources). On kube-state-metrics series `namespace` is often the exporter's own namespace, which would split rows for no reason and show a misleading column. Add it if your `crossplane:mr_condition` rule carries the resource's namespace.

### 7. Crossplane trend legend didn't name the cluster (panel 714)

The legend names the cluster, so the same kind in two clusters is told apart. It is now `Not Ready · {{kind}} ({{$cluster_label}})` (see 10).

### 8. The Managed cluster list groups by server URL (variable `dest_cluster`)

The same server URL under two hubs (for example `https://kubernetes.default.svc`) is one entry, so selecting it selects both hubs' in-clusters. Combine it with the Argo CD cluster filter to pick one. This is left as it is on purpose: it is a filter, not a count.

### Smaller fixes

- **App conditions (511)** now counts apps, not condition series: an app with two errors counts once, as its description says.
  ```promql
  sum (count by ($cluster_label) (count by ($cluster_label, namespace, name) (argocd_app_condition{...} and on ($cluster_label, namespace, name) argocd_app_info{...})))
  ```
- **The per-resource Crossplane tables (712, 713)** follow the Argo CD cluster filter. The tiles, the kinds list and the trend (701–704, 714) count every cluster and are not filtered. If your Crossplane metrics are scraped under a different `env` than the Argo CD hub, selecting one Argo CD cluster empties 712/713. Select "All" in that case.
- Removed a column rename that never applied in "Crossplane resources per kind" (711): that table is grouped by kind only.
- Corrected stale descriptions: the ad-hoc Filters, panel 108 (mentioned a bar it no longer has), 511, the Crossplane lists, and the row titles, which now name the filters they follow.
- The panels inside the collapsed "Details" row now sit directly under it in the JSON (they had stale y positions).

### 9. The Crossplane list said "all Ready" while the tiles showed problems

**What was seen (real setup):** the tiles showed 966 resources, Not Ready 5 / 966 and Not Synced 14 / 966. The list next to them said "✓ All Crossplane resources of the selected apps are Ready and Synced", and every per-application and per-resource table was empty. Only "per kind" had data.

**Why:** the section used two different sources:

| Source | What it has | Used by |
|---|---|---|
| `crossplane_managed_resource_exists/ready/synced` | counts per kind (`gvk`), exported by every Crossplane provider, no setup needed | the tiles, "per kind" |
| `crossplane:mr_condition` | one series per resource (name, app, Ready/Synced, reason); needs kube-state-metrics custom-resource-state config **and** a recording rule | the list, "per application", "all resources", the trend |

The real setup does not have `crossplane:mr_condition`, so every panel built on it was empty. The list's no-data text was "all Ready and Synced", so an empty result looked like good news.

**Fix:**
- **The list next to the tiles** ("Crossplane kinds with resources not Ready or not Synced") now reads the same provider metrics as the tiles. It has one row per cluster and kind with problems, so its rows add up to the tile numbers. (Its empty-state text was later made neutral, see 10.)
  ```promql
  # rows: kinds where something is not Ready or not Synced
  E  = sum by ($cluster_label, gvk) (crossplane_managed_resource_exists)
  NR = E - sum by ($cluster_label, gvk) (crossplane_managed_resource_ready)
  NS = E - sum by ($cluster_label, gvk) (crossplane_managed_resource_synced)
  E and on ($cluster_label, gvk) (NR > 0 or NS > 0)     # Total; NR / NS the same way
  ```
- **The trend** ("not Ready / not Synced over time, per kind") also uses the provider metrics: Not Ready solid, Not Synced dashed. It moved up next to the list.
- **"Crossplane resources per application" and "All Crossplane resources"** genuinely need per-resource data, so their titles now say "(needs crossplane:mr_condition)" and the tables show "No rows" without it. A table's no-data text can't be used for this message: Grafana squeezes it into one narrow column.
- **To get per-resource detail** (which resource, which app, why), add kube-state-metrics custom-resource-state for the Crossplane managed resources plus the `crossplane:mr_condition` recording rule. Check with `count(crossplane:mr_condition)` in Explore.

The tiles, the list and the trend are not filtered by the selections above (all clusters) and use the same per-kind numbers, so the list adds up to the tiles. The two per-resource tables follow the Argo CD cluster and Application filters.

### 10. Second review (after 843a7a5)

**10.1 "All good" when there is no data (704, 714, 702, 703).** The kinds list and the trend had "✓ Every resource is Ready and Synced" as their no-data text, and the Not Ready / Not Synced tiles fell back to a green 0 (`or vector(0)`). So if a provider pod is down, a provider is too old to export these metrics, the time range has no data, or an ad-hoc filter matches nothing, everything looked healthy.
- The tiles fall back to `sum(...) * 0` of the Crossplane total instead of `vector(0)`: 0 when the metrics exist, **No data** (grey) when they don't.
- The list says "No kinds with problems. If the tiles say No data, the provider metrics are missing." The trend's text says the same.

**10.2 Tiles and list could disagree in edge cases.** Not Ready / Not Synced are now computed per cluster and kind, the same way in the tiles, the list, the trend and the per-kind table:
```promql
E  = sum by ($cluster_label, gvk) (crossplane_managed_resource_exists)
NR = clamp_min(E - (sum by ($cluster_label, gvk) (crossplane_managed_resource_ready) or E * 0), 0)
NS = the same with _synced
tile: sum (NR) or (sum (sum by ($cluster_label) (crossplane_managed_resource_exists)) * 0)
```
`clamp_min` keeps a kind from going below 0 (ready > exists). `or E * 0` counts a kind whose `ready` series is missing as all not Ready, instead of dropping it from the list while the tile counts it.

**10.3 Long Crossplane kind names were cut off (704, 711, 714).** Real `gvk` values are long (`networking.azure.upbound.io/v1beta1, Kind=PrivateDnsZoneVirtualNetworkLink`), so the useful part was cut. `label_replace` now splits them into **Kind** (`PrivateDnsZoneVirtualNetworkLink`) and **API group/version** (`networking.azure.upbound.io/v1beta1`) columns, and the trend legend uses the short kind.

**10.4 Trend lines just ended when a kind recovered (714).** It used `NR > 0`, so a recovered kind and a provider that stopped reporting looked the same. Now it draws every kind that had a problem in the window, down to 0 when it recovers:
```promql
NR and on ($cluster_label, gvk) (max_over_time((NR)[$__range:$__interval]) > 0)
```
Not Ready is red (solid), Not Synced orange (dashed), in shades per kind, so the colour says what the problem is.

**10.5 Controller work queues showed every operator's queues (207).** `workqueue_depth` with only the cluster and namespace filters (default All) also matched Crossplane providers, cert-manager and others. It is now limited to Argo CD's queues: `name=~"app_.*|project_.*"`.

**10.6 Clicking an app filtered by name only (107, 512, 513, 6, 108, 7).** The link set only `var-app`, so `guestbook` on hub-east also showed hub-west's `guestbook`. The link now also sets the app's Argo CD cluster and instance:
```
var-app=${__value.raw}&var-src=${__data.fields["Argo CD cluster"]}&var-namespace=${__data.fields["Argo CD instance"]}
```
The Argo CD instance column is hidden (`custom.hidden`) rather than removed, so the link can read it.

**10.7 Rule A on the remaining counts (101, 511, 3, 2).** `count(a unless b)`, `count(count by ...)`, `count(... > 0)` and `round(sum(...))` now have the per-cluster step inside, for example `sum (count by ($cluster_label) (a unless b))`. Same numbers on one Prometheus; correct totals if promxy pushes the aggregation down.

**10.8 README** corrected: the filter note (only 712/713 follow it), sections 6, 7 and 9, and Rule A.

### 11. "No app conditions" could be a dropped metric (panels 511, 512)

Argo CD exports `argocd_app_condition` only for apps that currently have a condition, so an empty result can't tell "no conditions" apart from "the metric is off in Argo CD (the default) or dropped on the way to Prometheus". Table 512 used to say "✓ No app conditions" in that case. It now says "No app conditions reported. If the Argo CD UI shows some, argocd_app_condition is not reaching Prometheus (see README)", and the descriptions of 511 and 512 explain how to check. Text only; no query changed. The real fix is in the next to-do.

### Earlier changes (already in git history)

- **215588f:** fixed 42 queries in 25 panels for promxy (Rule A), and defaulted the cluster label to `env`.
- **f33fedd:** the "Not Synced & Healthy" tile shows `x / total` with a sparkline scaled from 0 to the live total. Query B builds the unit suffix and query C is the max, both applied through a *Config from query results* transform.
- **9c901f9:** the Crossplane Not Ready / Not Synced tiles use the same `x / total` pattern.
- **9515f24:** added Rule B to 30 queries in 11 panels, and folded the separate Crossplane dashboard into this one as the collapsed "Crossplane details" row.

## To do: monitoring keep list (outside this dashboard)

A live investigation (2026-12-21) found two gaps that no dashboard edit can fix. Both are in the monitoring config that remote-writes each cluster's metrics; dry-run any change there first.

**1. Clusters are missing from the "Argo CD cluster" filter.** The filter is `label_values(argocd_app_info, $cluster_label)`, so a cluster appears only if at least one of its `argocd_app_info` series reaches the Prometheus this dashboard reads. Each cluster's monitoring config sends only the metric names on its keep list and drops the rest. The clusters that appear have the `argocd_*` names on that list; the missing ones don't, so their Argo CD data is dropped before it reaches Prometheus. Their Argo CD pods are scraped fine (`up == 1` for application-controller, repo-server and server). It isn't a dashboard problem or an Argo CD version problem: the data never arrives, so no query can show it. Once the names below are on a cluster's keep list, it appears in the filter and fills every panel with no dashboard change.

To list the affected clusters, run this in Explore against the dashboard's datasource. It shows every cluster that sends metrics but no Argo CD app data; a cluster that doesn't run Argo CD at all belongs on it too and is fine:

```
group by (env) (up) unless group by (env) (argocd_app_info)
```

Caveat: for the cluster that was investigated, its API wasn't reachable, so the dropped keep list is the most likely cause, not a confirmed one. What was verified: its targets are up, and its `argocd_*` series never arrive, neither at the dashboard's datasource nor in that cluster's own metrics store.

Not done on purpose: building the filter from `up` so these clusters appear anyway. Their panels would stay empty, so it wouldn't help.

**2. App conditions (511, 512) are empty everywhere.** Two things stop it, and both need fixing:

- **Argo CD doesn't export it by default.** Per the [Argo CD metrics docs](https://argo-cd.readthedocs.io/en/stable/operator-manual/metrics/), condition metrics are off until you list which condition types to report. This is why no cluster has it, whatever the OpenShift GitOps version (seen on 1.22). It isn't a version problem; nothing was removed in Argo CD 3.x (the 3.0 upgrade notes only remove `argocd_app_sync_status`, `argocd_app_health_status` and `argocd_app_created_time`).
- **It's on no cluster's keep list** (see the list below).

**Turn it on** for each Argo CD instance, listing every condition type, so panel 511 (`.*Error`, `.*Warning`) and table 512 see all of them. In plain Argo CD this is the `controller.metrics.application.conditions` key in `argocd-cmd-params-cm`, or the `--metrics-application-conditions` controller flag, once per type. With the OpenShift GitOps operator, `argocd-cmd-params-cm` is managed by the operator and manual edits are reverted, so set the flags on the `ArgoCD` resource instead:

```yaml
apiVersion: argoproj.io/v1beta1
kind: ArgoCD
metadata:
  name: openshift-gitops          # each instance
  namespace: openshift-gitops
spec:
  controller:
    extraCommandArgs:
      - --metrics-application-conditions=SyncError
      - --metrics-application-conditions=ComparisonError
      - --metrics-application-conditions=InvalidSpecError
      - --metrics-application-conditions=DeletionError
      - --metrics-application-conditions=UnknownError
      - --metrics-application-conditions=OrphanedResourceWarning
      - --metrics-application-conditions=SharedResourceWarning
      - --metrics-application-conditions=RepeatedResourceWarning
      - --metrics-application-conditions=ExcludedResourceWarning
```

Not verified here: that `spec.controller.extraCommandArgs` is accepted by your operator version (check `oc explain argocd.spec.controller.extraCommandArgs`), and the exact list of condition types in your Argo CD version (`oc get applications -A -o jsonpath='{..status.conditions[*].type}'` shows the ones in use). After the controller restarts, check on the controller itself, before the keep list matters:

```
oc -n openshift-gitops port-forward statefulset/openshift-gitops-application-controller 8082:8082
curl -s localhost:8082/metrics | grep '^argocd_app_condition'
```

It only lists apps that have a condition right now, so it can be empty on a healthy instance. Then add `argocd_app_condition` to the keep list (it's already in the list below).

**Fix:** make every cluster's keep list include exactly what this dashboard reads. This is every `argocd_*` name the dashboard uses (checked against the JSON), with `argocd_app_condition` added:

```
argocd_app_info|argocd_app_sync_total|argocd_app_reconcile_bucket|argocd_app_k8s_request_total|argocd_app_condition|argocd_cluster_info|argocd_cluster_connection_status|argocd_cluster_cache_age_seconds|argocd_cluster_api_resource_objects|argocd_git_request_total|argocd_git_request_duration_seconds_bucket|argocd_git_fetch_fail_total|argocd_repo_pending_request_total
```

The dashboard also reads `workqueue_depth` (panel 207) and `crossplane_managed_resource_exists|crossplane_managed_resource_ready|crossplane_managed_resource_synced` (Crossplane tiles and tables). These already arrive from the investigated clusters; keep them on any new list.

**Check, before and after** (in Explore, against the dashboard's datasource):

- Clusters with Argo CD targets but no app inventory; it should be empty after the fix. Put your Argo CD namespaces in the regex:
  `group by (env) (up{namespace=~"openshift-gitops|<other Argo CD namespaces>"} == 1) unless group by (env) (argocd_app_info)`
- Conditions arrive: `count by (env) (argocd_app_condition)` should be non-empty wherever the Argo CD UI shows an app with a condition.
- One cluster can run several Argo CD instances and controller replicas. The dashboard already keys every app on cluster + namespace + name, so duplicates per replica don't double-count.

## To do: per-resource Crossplane data (panels 712, 713)

**Wanted:** "Crossplane resources per application" (712) and "All Crossplane resources" (713) show data. They are kept in the dashboard on purpose and need no dashboard change: once `crossplane:mr_condition` reaches the dashboard's datasource, they fill.

**Why they are empty:** the providers' own metrics (`crossplane_managed_resource_exists/ready/synced`) only count resources per kind (`gvk`). They never name a resource or its Argo CD app, so no query can build a per-resource or per-app table from them.

**What the panels expect:** one series per managed resource and condition:

| Label | Value |
|---|---|
| `env` (`$cluster_label`) | the cluster, added the same way as on every other series |
| `customresource_group`, `customresource_kind` | the resource's API group and kind |
| `name` | the resource's name |
| `app` | the Argo CD application that manages it |
| `type` | `Ready` or `Synced` |
| value | `1` if the condition is `True`, else `0` |

Three changes, all outside this dashboard, on every cluster that runs Crossplane:

**1. Export the resources with kube-state-metrics.** The built-in OpenShift kube-state-metrics can't be given extra config, so run a separate small instance (for example in a namespace scraped by user-workload monitoring) with `--custom-resource-state-config-file` and this config. Add one `resources` entry per provider API group; get the groups from `group by (gvk) (crossplane_managed_resource_exists)` (the part before the first `/`).

```yaml
kind: CustomResourceStateMetrics
spec:
  resources:
    - groupVersionKind:
        group: "networking.azure.upbound.io"   # one entry per provider API group
        version: "*"
        kind: "*"
      metricNamePrefix: crossplane
      labelsFromPath:
        name: [metadata, name]
        app: [metadata, labels, "argocd.argoproj.io/instance"]
      metrics:
        - name: mr_status_condition
          help: "Crossplane managed resource condition"
          each:
            type: StateSet
            stateSet:
              labelName: status
              path: [status, conditions]
              labelsFromPath:
                type: [type]
              valueFrom: [status]
              list: ["True", "False", "Unknown"]
```

This produces `crossplane_mr_status_condition{customresource_group, customresource_kind, customresource_version, name, app, type, status}`, with value 1 on the series whose `status` matches.

- Its service account needs a ClusterRole with `get`, `list`, `watch` on those API groups.
- `version: "*"` / `kind: "*"` wildcards need a recent kube-state-metrics; check the release you deploy supports them, or list each kind.
- If your Argo CD tracks resources with an annotation instead of the `argocd.argoproj.io/instance` label, export the annotation instead (`app_tracking: [metadata, annotations, "argocd.argoproj.io/tracking-id"]`) and extract the app in the rule below: `label_replace(..., "app", "$1", "app_tracking", "([^:]+):.*")`.

**2. Recording rule** (a PrometheusRule where the series are scraped):

```yaml
groups:
  - name: crossplane-mr
    rules:
      - record: crossplane:mr_condition
        expr: |
          max by (customresource_group, customresource_kind, name, app, type) (
            crossplane_mr_status_condition{type=~"Ready|Synced", status="True"}
          )
          or
          max by (customresource_group, customresource_kind, name, app, type) (
            crossplane_mr_status_condition{type=~"Ready|Synced"}
          ) * 0
```

The first half is 1 where the condition is True; the `or` half fills the rest with 0. `env` is not in the `by`: it is added later, the same way it is added to every other series from that cluster. If your setup adds it before the rule runs, add `env` to both `by` lists.

**3. Keep list:** add `crossplane:mr_condition` to each cluster's keep list (see the keep-list to-do above). The raw `crossplane_mr_status_condition` doesn't need to be kept.

**Check:**
- `count by (env) (crossplane:mr_condition{type="Ready"})` should equal `sum by (env) (crossplane_managed_resource_exists)` per cluster, give or take resources that are being created or deleted.
- `count(crossplane:mr_condition{app=""})` shows resources without an Argo CD app. A few are normal, but if it's most of them, the app label or annotation is wrong.
- Panels 712 and 713 fill, and the "Not Ready" counts in 712 match the "Not Ready" tile.

**Cost:** two series per managed resource (Ready, Synced). For about 1,000 resources that's about 2,000 series.

**Not verified:** this config hasn't been run against a real cluster (only the label names the panels expect were checked against the dashboard JSON). Dry-run it and adjust paths to your kube-state-metrics version.

## To do: clicking an app opens it in Argo CD

**Wanted:** in "Apps not Synced & Healthy" (panel 107), clicking an application opens that app's page in Argo CD. "Filter the dashboard by this app" stays as the second choice in the click menu. Optionally do the same in the other app tables (512, 513, 6, 108, 7).

**Why it isn't done yet:** the Argo CD hosts are internal and weren't shared. The metrics don't carry the host, and every Argo CD instance has its own, so the dashboard needs a lookup from **Argo CD cluster (`env`) + Argo CD instance (`namespace`)** to the host. Everything else is known. An app's page in Argo CD is always:

```
<argocd-host>/applications/<namespace>/<app-name>
```

**How (native Grafana, no plugins), tested on the demo:**

1. **Add the host as a label in query A of panel 107.** Wrap the whole expression:
   - `label_join` builds a `cluster/instance` key.
   - Then one `label_replace` per Argo CD instance sets `argocd_host`.

   Add one `label_replace` line per instance. `$1` is not used, and the key must match exactly.
   ```promql
   label_replace(
     label_replace(
       label_join(<current query A>, "argocd_key", "/", "$cluster_label", "namespace"),
       "argocd_host", "https://<host of hub-east / openshift-gitops>", "argocd_key", "hub-east/openshift-gitops"),
     "argocd_host", "https://<host of hub-west / gitops-team-b>", "argocd_key", "hub-west/gitops-team-b")
   ```
   - To list the keys, run `count by (env, namespace) (argocd_app_info)` in Explore.
   - Rows whose key has no line get no `argocd_host`. Their Argo CD link will be broken, so cover every instance.
   - This is a query change: per Rule B it keeps every label, and promxy is not affected (`label_*` work per series).
2. **Hide the helper columns.** In the panel's organize transform, exclude `argocd_key`. Hide `argocd_host` with a `custom.hidden` override; don't exclude it, because the link reads it. This is the same pattern as the hidden "Argo CD instance" column.
3. **Links on the Application column:** add the Argo CD link first and keep the existing filter link second. With two links, Grafana shows a small menu on click.
   ```json
   {"title": "Open in Argo CD", "targetBlank": true,
    "url": "${__data.fields.argocd_host}/applications/${__data.fields[\"Argo CD instance\"]}/${__value.raw}"}
   ```
   The existing link, unchanged: `Filter dashboard by this app` (`var-app=${__value.raw}&var-src=...&var-namespace=...`).
4. **Check it:**
   - Click an app on each hub; it opens the right Argo CD.
   - Note the full-width layout check: a hidden column takes no width.
   - Add a line to this README saying which panels have the link.

**Simpler alternative:** if every host follows one pattern, skip the lookup and build the host in the link directly. For example, OpenShift GitOps routes are `https://<instance>-server-<namespace>.apps.<cluster domain>`. You still need the instance name, which is not always the namespace.

## Layout and column widths

**Target screen: 1920 px wide.** At that width a full-width panel is 1849 px, and one grid unit (of 24) is about 77 px.

**Columns:**
- Every table column has a fixed width, set to fit its longest value or its header (whichever is wider).
- Name-type columns (Application, Name, Repo, Server, Condition, Kind…) get about 10% extra, since real names can be longer than the demo's.
- Count and time columns (Total, Not Ready, Sync runs, Last sync…) have no filter funnel, which saves about 24 px each; filtering a number is not useful.
- Spare space stays empty at the right of a table instead of stretching a column. The only column without a fixed width is the sync-history bar chart, which uses the room.

**Panels:** tables that are tall but narrow sit side by side, each sized so its fitted columns fit:
- **Problems:** "Apps not Synced & Healthy" (16 units) next to the App conditions tile (8); then "App conditions" (10) next to "Apps with failed syncs" (14).
- **Crossplane:** the tiles (5), the kinds-with-problems list (12) and the trend (7) in one line.
- **Crossplane details:** "per kind" over "per application" on the left (12), "All Crossplane resources" on the right (12).
- **Details:** "Sync runs per app, latest failure first" (13) next to "Sync runs per app and result" (11).
- Wide tables stay full width: Registered clusters, All applications.

On narrower screens (for example 1280 px), the paired tables scroll sideways inside their panel; nothing is cut off. Widths were measured on the demo data. If your names are longer, a cell ends in "…". Widen that column under *Overrides → Fields with name → Column width*.

## How changes are checked

Every query change was run against Prometheus, old and new, at the same instant (for the second review, 18 changed queries × 3 cluster selections: identical except where the fix meant to change the result):
- Queries that only gained a filter return identical results with "All" selected.
- Queries that gained `$cluster_label` in a grouping return the old values once summed (or maxed) back over the cluster label.
- With one Argo CD cluster selected, the fixed panels return only that cluster's series.

They were also rendered in Grafana at 1920 px to check that every panel has data, no panels overlap, and no value or header is cut off. The Crossplane section was also checked with no per-resource data: the provider-based panels still fill in, and the two per-resource tables show "No rows" under a title that says what they need.

**Not verified against a real promxy.** The checks ran on a demo stack: two Argo CD hubs (`hub-east`, `hub-west`) with fake metrics, behind a single Prometheus. Before trusting the numbers in your setup, check that:

- every metric the dashboard uses carries `env` (`argocd_app_info`, `argocd_app_condition`, `argocd_app_sync_total`, `argocd_cluster_*`, `argocd_app_k8s_request_total`, the controller and repo-server metrics, and the Crossplane metrics). A metric without it puts empty Argo CD cluster cells in the tables, and selecting one Argo CD cluster hides it;
- `crossplane:mr_condition` exists, which needs the kube-state-metrics custom-resource config. Only "per application" and "All Crossplane resources" need it; everything else in the Crossplane section uses the providers' own `crossplane_managed_resource_*` metrics;
- the trend's subquery (`max_over_time(...[$__range:$__interval])`) is fast enough through promxy over long time ranges.
