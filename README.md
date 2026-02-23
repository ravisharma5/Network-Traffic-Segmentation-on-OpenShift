# Network traffic segmentation on OpenShift 4.18 bare metal

## Can you separate east-west and north-south traffic across two NICs?

Yes. On an OCP 4.18 bare metal cluster with dual NICs (e.g., 1G + 10G), you can split traffic so that management and external-facing traffic stays on one interface while inter-node cluster traffic moves to the other. This is a day-2 change -- no cluster reinstall required.

## How the split works

After segmentation, each node uses two interfaces:

| Interface | Traffic direction | What it carries |
|-----------|------------------|-----------------|
| 1G (primary) | North-south + management | SSH, API server (6443), web console, Ingress routes (80/443), etcd replication |
| 10G (secondary) | East-west | Direct node-to-node traffic, ODF/Ceph storage replication |

```
           +-----------+    +-----------+    +-----------+
           |  Node 1   |    |  Node 2   |    |  Node 3   |
           | 1G   10G  |    | 1G   10G  |    | 1G   10G  |
           +--+----+---+    +--+----+---+    +--+----+---+
              |    |           |    |           |    |
   +----------+    +----------+    +----------+    |
   |  1G Switch   |       10G Switch               |
   |  (management)|       (east-west)              |
   +--------------+       +------------------------+
```

- **1G interface** carries north-south traffic: external API access, user-facing Ingress routes, SSH to nodes, etcd control plane replication, and OVN Geneve tunnel traffic (pod-to-pod overlay).
- **10G interface** carries east-west traffic: direct node-to-node communication and ODF/Ceph OSD-to-OSD replication.

## How it's implemented

Three OpenShift components make this work:

1. **NMState Operator** -- Configures the secondary 10G NIC on each node with a static IP, MTU settings, and static routes. No default gateway on the 10G interface (that would break management access). Applied per-node via `NodeNetworkConfigurationPolicy` (NNCP) resources.

2. **Static routes** -- Kernel routes direct cluster-network and service-network CIDR traffic through the 10G interface. All other traffic (management, API, external) continues through the 1G default route.

3. **Multus + ODF network selectors** -- For storage traffic separation, a Multus `NetworkAttachmentDefinition` maps the 10G interface into the ODF namespace. The `StorageCluster` CR is configured with `network.provider: multus` and a cluster network selector pointing to the 10G NAD. OSD replication then flows over 10G while client I/O stays on the pod network.

## What you can expect

| Metric | 1G (before) | 10G (after) |
|--------|-------------|-------------|
| Node-to-node throughput | ~940 Mbps | 8-9.5 Gbps (jumbo frames) |
| Storage replication throughput | ~800 Mbps | 8-9.5 Gbps |
| Management access | 1G | Unchanged (still 1G) |

## Limitations on OCP 4.18

A few traffic types are bound to the primary NIC at install time and can't move on a running cluster:

- **OVN Geneve tunnels (pod-to-pod overlay)** -- The tunnel endpoint IP (`ovn-encap-ip`) is tied to the node's InternalIP. There is no supported day-2 mechanism to redirect it to a secondary interface. Red Hat solution 7039606 confirms this is by design. Pod-to-pod overlay traffic stays on 1G.

- **etcd replication** -- etcd members bind to the machine network IP at install. Changing peer URLs on a running cluster risks quorum loss.

- **API server and Ingress backends** -- `kube-apiserver` and `openshift-router` bind to the node's machine network IP. Can't be rebound post-install.

These are architectural constraints, not misconfigurations. Moving them would require reinstalling the cluster with the 10G interface as the machine network.

**Partial workaround for pod traffic:** User Defined Networks (UDN) with localnet topology can route *specific* workload traffic over 10G, but this doesn't replace the default cluster network -- it adds a secondary network for selected namespaces.

## Rollout approach

The implementation follows a canary strategy:

1. **Pre-flight** -- Verify hardware (10G NICs, link speed, switch ports), validate network infrastructure (VLAN, firewall rules for UDP 6081, MTU), confirm IP availability, take an etcd backup.
2. **Canary node** -- Configure 10G on one worker node first. Validate connectivity, routing, reboot persistence. If anything fails, roll back one node instead of the whole cluster.
3. **Sequential rollout** -- Configure remaining nodes one at a time with validation between each.
4. **Storage separation** -- If ODF is deployed, create a Multus NAD for the 10G interface and configure the StorageCluster to use it for OSD replication.

Each phase is independently reversible. NMState rollback requires setting `state: absent` in the NNCP before deleting it (just deleting the NNCP leaves the interface configured).

## References

| Resource | Topic |
|----------|-------|
| [Red Hat solution 7039606](https://access.redhat.com/solutions/7039606) | OVN tunnel endpoint behavior with secondary interfaces |
| [Red Hat solution 7068052](https://access.redhat.com/solutions/7068052) | Secondary NIC without default gateway pattern |
| [Red Hat solution 5915951](https://access.redhat.com/solutions/5915951) | Adding a second network interface on OCP 4 nodes |
| [OCP 4.18 NMState docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/networking/kubernetes-nmstate) | NMState Operator reference |
| [OCP 4.18 UDN docs](https://docs.okd.io/4.18/networking/multiple_networks/primary_networks/about-user-defined-networks.html) | User Defined Networks |

A detailed step-by-step implementation runbook is available separately: [network-segmentation-runbook.md](./network-segmentation-runbook.md).
