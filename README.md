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

Use `sum` outside `count`/`sum` and `max` outside `max`. Expressions that contain `unless`/`and`/`or`, a binary operator, or an aggregation of an aggregation are evaluated by promxy itself and need no change.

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

### 6. Crossplane resource identity ignored the API group (panels 704, 713)

**Problem:** rows were keyed by kind and name only. Two providers can both have a kind called `Object`, and `max` would then hide a False status.

**Fix:** add `customresource_group` to the grouping; the column is hidden.

**Not done:** `namespace` (for namespaced Crossplane v2 resources). On kube-state-metrics series `namespace` is often the exporter's own namespace, which would split rows for no reason and show a misleading column. Add it if your `crossplane:mr_condition` rule carries the resource's namespace.

### 7. Crossplane trend legend didn't name the cluster (panel 714)

The legend is now `{{app}} ({{$cluster_label}})`, so the same app name in two clusters is told apart.

### 8. The Managed cluster list groups by server URL (variable `dest_cluster`)

The same server URL under two hubs (for example `https://kubernetes.default.svc`) is one entry, so selecting it selects both hubs' in-clusters. Combine it with the Argo CD cluster filter to pick one. This is left as it is on purpose: it is a filter, not a count.

### Smaller fixes

- **App conditions (511)** now counts apps, not condition series: an app with two errors counts once, as its description says.
  ```promql
  count(count by ($cluster_label, namespace, name) (argocd_app_condition{...} and on ($cluster_label, namespace, name) argocd_app_info{...}))
  ```
- **The Crossplane lists (704, 712, 713, 714)** now follow the Argo CD cluster filter too. The two tiles at the top of the section still count every resource. If your Crossplane metrics are scraped under a different `env` than the Argo CD hub, selecting one Argo CD cluster empties these lists. Select "All" in that case.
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
- **The list next to the tiles** ("Crossplane kinds with resources not Ready or not Synced") now reads the same provider metrics as the tiles. It has one row per cluster and kind with problems, so its rows add up to the tile numbers. Its "✓ Every Crossplane resource is Ready and Synced" message can now only appear when that is true.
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

The tiles, the list and the trend are not filtered by the selections above (all clusters), so they always agree with each other. The two per-resource tables follow the Argo CD cluster and Application filters.

### Earlier changes (already in git history)

- **215588f:** fixed 42 queries in 25 panels for promxy (Rule A), and defaulted the cluster label to `env`.
- **f33fedd:** the "Not Synced & Healthy" tile shows `x / total` with a sparkline scaled from 0 to the live total. Query B builds the unit suffix and query C is the max, both applied through a *Config from query results* transform.
- **9c901f9:** the Crossplane Not Ready / Not Synced tiles use the same `x / total` pattern.
- **9515f24:** added Rule B to 30 queries in 11 panels, and folded the separate Crossplane dashboard into this one as the collapsed "Crossplane details" row.

## Layout and column widths

**Target screen: 1920 px wide.** At that width a full-width panel is 1849 px, and one grid unit (of 24) is about 77 px.

**Columns:**
- Every table column has a fixed width, set to fit its longest value or its header (whichever is wider).
- Name-type columns (Application, Name, Repo, Server, Condition, Kind…) get about 10% extra, since real names can be longer than the demo's.
- Count and time columns (Total, Not Ready, Sync runs, Last sync…) have no filter funnel, which saves about 24 px each; filtering a number is not useful.
- Spare space stays empty at the right of a table instead of stretching a column. The only column without a fixed width is the sync-history bar chart, which uses the room.

**Panels:** tables that are tall but narrow sit side by side, each sized so its fitted columns fit:
- **Problems:** "Apps not Synced & Healthy" (16 units) next to the App conditions tile (8); then "App conditions" (10) next to "Apps with failed syncs" (14).
- **Crossplane:** the tiles (6), the kinds-with-problems list (10) and the trend (8) in one line.
- **Crossplane details:** "per kind" over "per application" on the left (12), "All Crossplane resources" on the right (12).
- **Details:** "Sync runs per app, latest failure first" (13) next to "Sync runs per app and result" (11).
- Wide tables stay full width: Registered clusters, All applications.

On narrower screens (for example 1280 px), the paired tables scroll sideways inside their panel; nothing is cut off. Widths were measured on the demo data. If your names are longer, a cell ends in "…". Widen that column under *Overrides → Fields with name → Column width*.

## How changes are checked

Every query change was run against Prometheus, old and new, at the same instant:
- Queries that only gained a filter return identical results with "All" selected.
- Queries that gained `$cluster_label` in a grouping return the old values once summed (or maxed) back over the cluster label.
- With one Argo CD cluster selected, the fixed panels return only that cluster's series.

They were also rendered in Grafana at 1920 px to check that every panel has data, no panels overlap, and no value or header is cut off. The Crossplane section was also checked with no per-resource data: the provider-based panels still fill in, and the two per-resource tables show "No rows" under a title that says what they need.

**Not verified against a real promxy.** The checks ran on a demo stack: two Argo CD hubs (`hub-east`, `hub-west`) with fake metrics, behind a single Prometheus. Before trusting the numbers in your setup, check that:

- every metric the dashboard uses carries `env` (`argocd_app_info`, `argocd_app_condition`, `argocd_app_sync_total`, `argocd_cluster_*`, `argocd_app_k8s_request_total`, the controller and repo-server metrics, and the Crossplane metrics). A metric without it puts empty Argo CD cluster cells in the tables, and selecting one Argo CD cluster hides it;
- `crossplane:mr_condition` exists, which needs the kube-state-metrics custom-resource config. The per-kind table uses the providers' own `crossplane_managed_resource_*` metrics instead.
