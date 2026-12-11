# Fleet + 12factor

A minimal [Rancher Fleet](https://fleet.rancher.io/) GitOps bundle that installs the [`12factor` Helm chart](https://chart.lalyo.sh/) from its Helm repository.

## Deploy with Fleet

1. Push this repository to a Git server reachable by your Rancher/Fleet installation.
2. In Rancher, add it as a **Git Repo** (Cluster Management → Continuous Delivery → Git Repos). Select the branch to track and use `/` as the repository path.
3. Target the cluster(s) where you want the app installed. Fleet creates the `twelvefactor` namespace and deploys the chart there.

Fleet reads [`fleet.yaml`](fleet.yaml), fetches chart version `0.1.9` from `https://chart.lalyo.sh`, and applies the values in that file. Commits to the tracked branch are reconciled by Fleet.

## Access the app

The chart creates a Service and an Ingress. With the checked-in values, the ingress host is:

```text
twelvefactor.twelvefactor.k3z.eu
```

This requires an ingress controller in the cluster and DNS for that hostname to point to it. To use your own domain, change `tld` in `fleet.yaml`; alternatively, set `fqdn` to a complete hostname. For example:

```yaml
    fqdn: app.example.com
```

The chart does not configure TLS or install an ingress controller. Configure those separately if needed.

## Customize

Edit the `helm.values` section in `fleet.yaml` and commit the change. The chart supports `title`, `body`, `color`, `color2`, `bodystyle`, `image`, `tld`, and `fqdn`. The chart version is pinned so upgrades are deliberate; change `helm.version` to upgrade.
