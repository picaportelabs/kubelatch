<p align="center"><img src="https://docs.kubelatch.com/assets/kubelatch.svg" width="112" alt="kubelatch"></p>

# kubelatch

kubelatch gives people, CI pipelines and AI agents Kubernetes permissions with an end date, on the SSO you already have. Your cluster already knows who signs in; kubelatch adds the rest: how long each permission lasts, what it allows, and a record of every request to the API server. Permissions go by role: six system roles and, in Pro, custom roles you compose.

Permissions carry an end date, 30 days unless you pick another in the web UI (where **Never** has to be chosen on purpose), and `cluster-admin` never lasts past 8 hours. Every credential belongs to someone, always expires, and stops working on the next request once revoked. Every request through kubelatch leaves one readable audit row, the same on every cloud, and people, pipelines and agents all come in through the same door. The bindings your clusters already give your SSO's groups stay as they are, and a kubelatch permission can make someone a member of those groups for as long as it lasts. It works the same on managed clusters (EKS, GKE, AKS) and self-managed ones (kubeadm, k3s, RKE2, Talos).

```mermaid
flowchart LR
    u["People, CI and AI agents<br/>kubectl, k9s, Helm, MCP"] -->|"own credential"| kl["kubelatch<br/>proxy and audit"]
    adm["Admins"] -->|"permissions"| kl
    kl -->|"acts as that person"| k8s["Your clusters<br/>EKS · GKE · AKS · k3s…"]
    kl --> pg[("Postgres<br/>inventory and audit")]
```

**Status:** public preview. It works, but pieces are still missing (they're on the [roadmap](https://docs.kubelatch.com/roadmap/)), there's no stability commitment between versions yet, and only the latest release is supported.

**Editions.** kubelatch is free for a small team: 2 clusters, 5 people, 24 hours of audit and the six system roles. Pro lifts those limits and adds custom roles, access requests and reviews, rules per environment, an audit that is sealed and sent to your own systems, and more, with a license key verified offline, priced per person at [kubelatch.com/pricing](https://kubelatch.com/pricing/), with a 30-day trial. See [Editions and license](https://docs.kubelatch.com/operate/editions/). What we commit to:

- What is in Free stays in Free; its limits only ever loosen.
- No telemetry: the key is verified offline. The only call kubelatch makes to Picaporte Labs is the daily version check, which fetches a small JSON document, sends nothing and turns off with KUBELATCH_UPDATE_CHECK=false. Air-gapped installations work.
- A limit only stops a new registration. Nothing that exists is cut: access through the proxy, grants, credentials, clusters, people and the custom roles already materialized keep working. If a key was ever installed, audit older than 24 hours is kept, not served, until a key is installed.
- On request, the code can be reviewed under NDA, and we commit to publishing the summary of an external penetration test.

## Install

On Kubernetes, with the Helm chart (the image and the chart are published on GHCR for each release):

```bash
helm --kubeconfig "$MGMT_KUBECONFIG" install kubelatch oci://ghcr.io/picaportelabs/charts/kubelatch \
  --version "$KUBELATCH_VERSION" -n kubelatch -f values.yaml
```

The install guide, the values reference and the rest of the manual are at <https://docs.kubelatch.com> (English) and <https://docs.kubelatch.com/es/> (Spanish). To try it on your machine first: [Try it locally](https://docs.kubelatch.com/getting-started/local/), about 15 minutes with the [`docker-compose.yaml`](docker-compose.yaml) of this repository and a disposable kind cluster.

The `kubelatch` CLI (browser or device-code sign-in, a kubeconfig with an exec plugin) and `kubelatch-server` are attached to each [release](https://github.com/picaportelabs/kubelatch/releases) for Linux and macOS, amd64 and arm64, with a checksums file.

## Pricing

Free for a small team: 2 clusters, 5 people, 24 hours of audit, the six system roles. Pro lifts the limits and adds what a larger organization needs, for $15 per person per month, billed yearly, and the first 30 days are free: [kubelatch.com/pricing](https://kubelatch.com/pricing/).

## In this repository

| Path | What |
| --- | --- |
| [`docker-compose.yaml`](docker-compose.yaml) | kubelatch and Postgres on your machine, for the [local tutorial](https://docs.kubelatch.com/getting-started/local/); not for production |
| [`examples/github-actions/`](examples/github-actions/) | A GitHub Actions workflow that gets a credential through OIDC, no secret stored |
| [`examples/helm/`](examples/helm/) | Values for the chart: an L4 LoadBalancer with cert-manager and two replicas, and an ingress-nginx Ingress |
| [`integrations/`](integrations/) | The Claude Code plugin (`claude plugin marketplace add picaportelabs/kubelatch`), and the same rules for `AGENTS.md`, `CLAUDE.md` and Cursor |
| [`docs/research/`](docs/research/) | The research behind the design (in Spanish): credentials, RBAC and audit in Kubernetes, the proxy spike, and whether the system roles cover a team's week |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each release; also at [docs.kubelatch.com/releases](https://docs.kubelatch.com/releases/), in English and Spanish |
| [`SUPPORT.md`](SUPPORT.md), [`CONTRIBUTING.md`](CONTRIBUTING.md) | Where to ask and what a bug report needs; what this repository takes |

The source code is not published; it can be reviewed under NDA. See [Security](SECURITY.md).

## Support

Questions and ideas: [Discussions](https://github.com/picaportelabs/kubelatch/discussions). Bugs: [Issues](https://github.com/picaportelabs/kubelatch/issues). Pro customers: `pro@kubelatch.com`. What to put in a bug report, and which releases are supported: [SUPPORT.md](SUPPORT.md).

## Security

Report vulnerabilities to `security@kubelatch.com`, as [SECURITY.md](SECURITY.md) describes. The security model is documented at <https://docs.kubelatch.com/concepts/security/>.

## License

kubelatch is proprietary software under the [End User License Agreement](LICENSE). Pro subscriptions are governed by the [terms](https://kubelatch.com/terms/).
