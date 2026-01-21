# HyperShift KubeVirt NAD Example

This repository provides a **minimal, working example** of deploying a
HyperShift Hosted Control Plane (HCP) on top of OpenShift using:

- HyperShift
- KubeVirt
- Multus secondary network (NAD)
- External DHCP
- No pod default network

The focus of this example is showing how to use a **secondary network as the
default worker network**, including successful bootstrap (Ignition) and
stable worker connectivity.

---

## Repository Structure

```
.
├── 00-namespaces/
│   └── namespaces.yaml
├── 10-networking/
│   └── nad.yaml
├── 20-secrets/
│   ├── pull-secret.yaml
│   ├── ssh-key.yaml
│   └── user-ca-bundle.yaml
├── 30-hypershift/
│   ├── hosted-cluster.yaml
│   └── nodepool.yaml
├── 40-acm/
│   └── managedcluster.yaml
├── kustomization.yaml
└── README.md
```

---

## Prerequisites

- OpenShift cluster with:
  - HyperShift installed
  - KubeVirt installed
  - Multus enabled
- A bridge interface (e.g. `bridge-net`) present on all KubeVirt nodes
- VLAN trunking configured on the bridge
- An external DHCP server reachable from the VLAN, providing:
  - IP address
  - Default gateway
  - DNS server and search domain

---

## Configuration Variables

Before applying the manifests, replace the following placeholders in the yaml files.

### Required variables

- **`BASE64_DOCKERCONFIGJSON`**  
  Base64-encoded contents of your `~/.docker/config.json`.  
  This is used for the pull secret so the cluster can pull OpenShift release images
  and any mirrored images from private registries.

- **`BASE_DOMAIN`**  
  Base domain used for the hosted cluster (for example: `example.com`).  
  Routes and service endpoints will be created under this domain

- **`CA_BUNDLE`**  
  PEM-encoded CA certificate bundle used to trust internal registries,
  load balancers, or routes signed by a private CA.

- **`MIRROR_REGISTRY`**  
  Registry hostname (and optional path) used as an image mirror
  for OpenShift release images (for example: `registry.example.com/ocp-mirror`).

- **`SSH_PUBLIC_KEY`**  
  SSH public key that will be injected into worker nodes for debugging
  and break-glass access.

- **`STORAGE_CLASS`**  
  StorageClass name used by the different components

---

## Apply Order

Kubernetes does not guarantee resource creation order when applying a
kustomization.  
For this example, **namespaces must exist before other resources are created**.

### Step 1: Create namespaces

Run this **once**, on the **management cluster**:

```bash
oc apply -f 00-namespaces/namespaces.yaml
```

Verify:

```bash
oc get ns
```

---

### Step 2: Deploy HyperShift resources

This applies:

- NetworkAttachmentDefinition (NAD)
- Secrets (pull secret, SSH key, trust bundle)
- HostedCluster
- NodePool
- Worker MachineConfig (via ConfigMap referenced by the NodePool)

Run:

```bash
oc apply -k .
```

---

## Cleanup

To remove everything created by this example:

```bash
oc delete -k .
```

---

## Notes

- The NetworkAttachmentDefinition assumes a bridge named `bridge-net` exists
  on all KubeVirt nodes.
- Worker VMs obtain IP address, gateway, and DNS via **external DHCP**.
- DNS must be available during bootstrap for Ignition to succeed.
- Worker OS configuration (for example, persistent DNS settings) is applied
  via a NodePool-attached MachineConfig after bootstrap.

---

## Troubleshooting

- **Ignition fails to download**  
  Ensure DHCP provides DNS and that the worker network can reach the Ignition
  endpoint (Route, NodePort, or LoadBalancer).

- **No IP on worker VM**  
  Verify VLAN trunking, bridge configuration, and DHCP reachability from the
  KubeVirt nodes.

---

## Why this works

- DHCP provides all required networking information **before Ignition runs**.
- The NAD is used only for L2 attachment; IP configuration happens in the guest.

