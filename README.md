# Open NET Kubernetes Adapter

**Language:** [Deutsch](README.de.md)

## What is Open NET Kubernetes Adapter?

The Open NET Kubernetes Adapter is intended to become an independently
publishable library for provisioning approved communication rules in Kubernetes
via the Kubernetes API (REST). Open NET defines the desired state, approvals,
adoption, and verification; the adapter is intended to implement the
product-independent target contract of the Open NET framework without its own
runtime or database and without changes to the core. It manages NetworkPolicy
objects that permit communication in approved namespaces; workload management,
Services, Ingress routes, and general cluster administration are outside its
scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open NET Kubernetes Adapter?

Open NET defines approved communication rules; Kubernetes implements them as
allow-only NetworkPolicies whose effects depend on pod selectors, additive
foreign policies, and the CNI. This adapter is intended to manage exactly these
rules in approved namespaces without configuring workloads or the CNI. Foreign
additive NetworkPolicies that undermine an isolation guarantee are detected and
reported.

## Core principle

Open NET remains authoritative for desired state, approvals, and verification;
the adapter implements only the approved target specification. Managed
NetworkPolicies are marked with labels and annotations using a fixed key and
identified by their UID; matching names alone never result in the takeover of
foreign rules.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
