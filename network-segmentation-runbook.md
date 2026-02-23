# OpenShift 4.18 Network Traffic Segmentation Configuration Guide

## Table of contents

- [Executive summary](#executive-summary)
- [Introduction](#introduction)
- [Downtime impact summary](#downtime-impact-summary)
- [Prerequisites](#prerequisites)
  - [Cluster requirements](#cluster-requirements)
  - [Access requirements](#access-requirements)
  - [Hardware requirements](#hardware-requirements)
  - [Network requirements](#network-requirements)
  - [Known limitations](#known-limitations)
- [Pre-flight validation checklist](#pre-flight-validation-checklist)
  - [Hardware validation](#hardware-validation)
  - [Network infrastructure validation](#network-infrastructure-validation)
  - [IP planning validation](#ip-planning-validation)
  - [Manual pre-test (before NMState)](#manual-pre-test-before-nmstate)
  - [Backup and safety](#backup-and-safety)
  - [Pre-flight validation complete](#pre-flight-validation-complete)
- [Phase 2: Secondary NIC configuration](#phase-2-secondary-nic-configuration)
  - [NMState Operator validation](#nmstate-operator-validation)
  - [Canary node configuration](#canary-node-configuration)
  - [Reboot persistence validation](#reboot-persistence-validation)
  - [Rollback: Reverting canary node configuration](#rollback-reverting-canary-node-configuration)
  - [Canary node configuration complete](#canary-node-configuration-complete)
  - [Remaining nodes configuration](#remaining-nodes-configuration)
  - [Sequential rollout procedure](#sequential-rollout-procedure)
  - [Rollout completion checklist](#rollout-completion-checklist)
  - [Handling rollout failures](#handling-rollout-failures)
  - [Bandwidth validation with iperf3](#bandwidth-validation-with-iperf3)
  - [Traffic verification with tcpdump](#traffic-verification-with-tcpdump)
  - [Phase 2 completion criteria](#phase-2-completion-criteria)
  - [What was accomplished](#what-was-accomplished)
  - [What remains on 1G](#what-remains-on-1g)
  - [Next steps](#next-steps)
- [Phase 3: OVN tunnel endpoint limitation and alternatives](#phase-3-ovn-tunnel-endpoint-limitation-and-alternatives)
  - [Phase 3 completion criteria](#phase-3-completion-criteria)
  - [What was accomplished](#what-was-accomplished-1)
  - [Path forward](#path-forward)
- [Phase 4: Storage network separation](#phase-4-storage-network-separation)
  - [Rollback: Reverting ODF network configuration](#rollback-reverting-odf-network-configuration)
  - [Phase 4 completion criteria](#phase-4-completion-criteria)
  - [What was accomplished](#what-was-accomplished-2)
  - [Path forward](#path-forward-1)
  - [Final validation: management traffic](#final-validation-management-traffic)
- [Network topology diagrams](#network-topology-diagrams)
  - [Before network segmentation](#before-network-segmentation)
  - [After network segmentation](#after-network-segmentation)
  - [Traffic flow detail](#traffic-flow-detail)
- [Known limitations and constraints](#known-limitations-and-constraints)
  - [etcd replication traffic](#etcd-replication-traffic)
  - [API server and Ingress controller](#api-server-and-ingress-controller)
  - [OVN-Kubernetes Geneve tunnels](#ovn-kubernetes-geneve-tunnels)

---

## Executive summary

This runbook walks you through segmenting network traffic on an OCP 4.18 bare metal cluster. The goal: move east-west cluster traffic off the 1G management interface and onto a dedicated 10G link.

**Moves to 10G:** Direct node-to-node traffic (configured via NMState NNCP) and ODF/Ceph OSD replication (configured via Multus NAD). See [Network Topology Diagrams](#network-topology-diagrams) for before/after visuals.

**Stays on 1G:** Management traffic (SSH, API server, web console, Ingress), etcd replication, and OVN-Kubernetes Geneve tunnels (pod-to-pod). These bind to the machine network IP at install time and can't move on a running cluster. See [Known limitations and constraints](#known-limitations-and-constraints) for details.

**Scope:** Day-2 configuration only -- no cluster reinstall needed. Four phases: pre-flight validation, secondary NIC configuration (canary-first), OVN tunnel limitation documentation, and storage network separation.

**Audience:** OpenShift operators doing day-2 network work on OCP 4.18 bare metal. You should be familiar with OCP concepts (nodes, operators, pods). Each step includes commands, expected output, and context.

---

## Introduction

This guide covers segmenting network traffic on an OCP 4.18 bare metal cluster -- moving east-west traffic (pod-to-pod via OVN-Kubernetes Geneve tunnels, storage replication) from the 1G management interface to a dedicated 10G link. Management traffic (SSH, API, web console) stays on 1G.

**Moves to 10G:**

- Pod-to-pod traffic (OVN-Kubernetes Geneve tunnels, UDP 6081)
- Storage replication traffic between nodes (if applicable)

**Stays on 1G:**

- SSH, API server, web console, Ingress traffic
- etcd member-to-member replication (can't be migrated on a running cluster)

---

## Downtime impact summary

Review this section before beginning any changes to plan maintenance windows.

| Configuration Step | Impact | Expected Duration |
|----|--------|-------------------|
| **Phase 1: Pre-Flight Validation** | | |
| Verify cluster health and node access | No downtime | 5-10 min |
| Verify 10G NIC hardware on all nodes | No downtime | 10-15 min (depends on node count) |
| Verify network infrastructure (switch, firewall) | No downtime | 10-15 min |
| Validate IP planning and conflict detection | No downtime | 5-10 min |
| Manual pre-test (temporary IP on one node) | No downtime | 5-10 min |
| Create etcd backup | No downtime (minor I/O impact) | 5-10 min |
| **Phase 2: Secondary NIC Configuration** | | |
| Install/verify NMState Operator | No downtime | 5 min |
| Apply NMState NNCP per node | Pod migration during node drain (5-15 min per node) | 15-45 min total (rolling, node-by-node) |
| Validate 10G connectivity between all nodes | No downtime | 10 min |
| **Phase 3: OVN Tunnel Endpoint Limitation** | | |
| Document limitation and validate baseline | No downtime (documentation and read-only validation) | 15-30 min |
| Open Red Hat support case for future guidance | No downtime | 10 min |
| **Phase 4: Storage Separation** | | |
| Reconfigure storage replication network | Depends on storage solution; potential brief I/O pause | 15-30 min |
| Validate storage traffic on 10G | No downtime | 10 min |

> **Note:** Phase 1 steps are validation only and cause no downtime. Plan maintenance windows for Phases 2-4 where noted. The durations above are estimates; actual times depend on cluster size, workload density, and storage configuration.

---

## Prerequisites

Complete these prerequisites before starting the pre-flight checklist.

### Cluster requirements

- OpenShift Container Platform 4.18, bare metal deployment
- OVN-Kubernetes CNI (default since OCP 4.7)
- At least 3 worker nodes (for workload availability during node drain)

### Access requirements

- **cluster-admin role** on the OpenShift cluster (`oc whoami` should show a user with cluster-admin)
- **SSH access** to nodes or ability to use `oc debug node/<node-name>` for host-level inspection
- **Console/IPMI access** verified and working for all nodes -- this is your recovery path if a network misconfiguration breaks SSH access

### Hardware requirements

- **10G NIC installed** on all nodes where traffic segmentation will be configured
- **10G switch** with connectivity to all nodes, ports configured and link up
- 10G NIC cabling verified (SFP+ modules, DAC cables, or fiber as appropriate)

### Network requirements

- **10G subnet allocated** with enough available IP addresses for all nodes (one IP per node)
- **Firewall rules** allowing UDP 6081 (Geneve) between all nodes on the 10G network
- Additional firewall rules: TCP 6641 and TCP 6642 (OVN Southbound and Northbound DB) if OVN traffic will cross firewall boundaries
- No overlapping routes between the 10G subnet and existing cluster networks

### Known limitations

> **etcd traffic cannot be migrated to 10G on a running cluster.** etcd members bind to the machine network IP at install time. Changing the etcd peer and client URLs on a running cluster is not supported and risks cluster instability. etcd replication traffic will remain on the 1G management interface. This is an accepted constraint.

> **API and Ingress backends remain on 1G machine network IP.** The Kubernetes API server (`kube-apiserver`) and OpenShift Ingress controller backends bind to the node's host IP on the machine network. This binding cannot be changed post-install. External access to the API and application routes will continue to use the 1G interface. This is an accepted constraint.

---

## Pre-flight validation checklist

Complete all steps in this section before making any configuration changes. Each step includes exact commands to run and expected output patterns.

### Hardware validation

Verify that 10G NICs are present on all target nodes, identify the correct interface names, and confirm link speed before proceeding.

**1. Verify cluster nodes are accessible**

```bash
oc get nodes
```

**Expected output:**

```
NAME         STATUS   ROLES                  AGE   VERSION
master-0     Ready    control-plane,master   45d   v1.31.x
master-1     Ready    control-plane,master   45d   v1.31.x
master-2     Ready    control-plane,master   45d   v1.31.x
worker-0     Ready    worker                 45d   v1.31.x
worker-1     Ready    worker                 45d   v1.31.x
worker-2     Ready    worker                 45d   v1.31.x
```

All nodes should show STATUS "Ready". If any node shows "NotReady" or "SchedulingDisabled", resolve that before proceeding. Don't attempt network changes on an unhealthy cluster.

---

**2. Identify all worker nodes**

If you are configuring 10G on worker nodes only:

```bash
oc get nodes -l node-role.kubernetes.io/worker
```

If you are also configuring control plane nodes:

```bash
oc get nodes -l node-role.kubernetes.io/master
```

**Expected output:** A list of nodes (minimum 3 workers for this guide). Record these node names -- you'll need them in subsequent steps for per-node hardware verification.

---

**3. For each node, verify 10G NIC exists and identify interface name**

Repeat this step for **every target node**. Interface names may differ between nodes due to hardware variance.

```bash
oc debug node/<node-name>
```

Once inside the debug pod:

```bash
chroot /host
ip link show
```

**Expected output:** Look for the 10G interface in the list. It will typically have a name like `ens1f0`, `eno1`, `enp3s0f0`, or `eth1`, depending on hardware and BIOS settings.

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 ...
2: ens0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...    <-- 1G management interface (already in use)
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...  <-- 10G interface (target)
```

Look for:

- **state UP** or **state DOWN** (DOWN is acceptable if the interface has no configuration yet; the cable must be connected)
- The interface should be a physical ethernet device (not a bridge, bond, or vlan)

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

NMState NNCP requires exact interface names, and different server models or NIC placements can produce different names across nodes. Never assume all nodes use the same interface name.

---

**4. Verify 10G link speed on each interface**

For each target node, confirm the NIC is actually running at 10G (not 1G on the wrong port):

```bash
oc debug node/<node-name>
chroot /host
ethtool <interface-name> | grep Speed
```

**Expected output:**

```
Speed: 10000Mb/s
```

If the output shows `1000Mb/s`, you're either looking at the wrong interface or the NIC is negotiating down to 1G. Check cabling and switch port config -- a NIC running at 1G defeats the purpose.

```bash
exit
exit
```

---

**5. Verify 10G interface is not already in use**

For each target node, confirm the 10G interface has no IP addresses configured:

```bash
oc debug node/<node-name>
chroot /host
ip addr show <interface-name>
```

**Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet6 fe80::xxxx:xxxx:xxxx:xxxx/64 scope link
       valid_lft forever preferred_lft forever
```

The interface should show:

- **No `inet` (IPv4) address** -- only a link-local `inet6 fe80::` address is acceptable
- If it already has an IPv4 address, find out what's using it before proceeding -- it will conflict with NNCP

```bash
exit
exit
```

---

**6. Create node interface mapping table**

After completing steps 3-5 on all target nodes, fill in the following table with your findings:

| Node Name | 10G Interface Name | Link Speed | Current State |
|-----------|--------------------|------------|---------------|
| worker-0  | ens1f0             | 10000Mb/s  | UP, no IP     |
| worker-1  | ens1f0             | 10000Mb/s  | UP, no IP     |
| worker-2  | ens2f0             | 10000Mb/s  | UP, no IP     |

> **Important:** If interface names differ across nodes (as shown above where worker-2 uses `ens2f0` instead of `ens1f0`), you will need either:
>
> - **Per-node NNCPs** with different interface names and node selectors targeting individual nodes, or
> - **MAC address matching** in the NNCP configuration to identify the correct interface regardless of name
>
> This table is your reference for NMState configuration in Phase 2. Keep it accurate.

This table feeds directly into the NMState NNCP manifests in Phase 2. A wrong interface name means a "Degraded" NNCP with an "interface not found" error.

---

> **Reference:** For additional background on adding a second network interface to OCP nodes, see [Red Hat Solution 5915951: How to add a second network interface on RHOCP 4 nodes](https://access.redhat.com/solutions/5915951). This solution covers both Machine/MachineSet and NMState approaches.

### Network infrastructure validation

Verify 10G network infrastructure (switch, VLAN, firewall, MTU) before applying NMState. Finding infrastructure problems after NMState applies means rollback under pressure.

**7. Verify 10G switch connectivity**

- Confirm with network team: Are all nodes' 10G NICs connected to 10G switch ports?
- Confirm switch ports are enabled and configured for correct speed (10G auto-negotiation or forced 10G)
- Check link lights on server NICs and switch ports (physical verification if accessible)

Layer 1 must work before Layer 3. If the switch port is disabled or the cable is bad, NMState can't fix that.

---

**8. Verify VLAN/subnet allocation**

- Confirm with network team: Is 10G subnet allocated and reserved for OCP cluster use?
- Example subnet: 10.10.10.0/24 (adjust to your environment)
- Verify no other systems are using this subnet
- Confirm VLAN tag (if applicable) is configured on switch ports
- Document subnet details:
  - CIDR: ________________
  - Gateway IP: ________________
  - Usable IP range: ________________

IP conflicts or VLAN misconfiguration after NMState applies are painful to diagnose. Confirm allocation with the network team first.

---

**9. Verify firewall rules allow OVN Geneve traffic**

OVN-Kubernetes requires UDP port 6081 (Geneve encapsulation) between all nodes on the 10G network.

- Confirm with network/security team: Is UDP 6081 allowed on the 10G subnet?
- If a firewall exists between nodes, verify rules allow:
  - **UDP 6081** (bidirectional, all nodes to all nodes) -- Geneve tunnel encapsulation
  - **ICMP** (for ping testing during validation)
- Optional: Test with netcat from one node to another's proposed 10G IP:

```bash
nc -u -v <remote-ip> 6081
```

The symptom of blocked Geneve traffic is deceptive: ping works fine (ICMP passes), but pods can't communicate across nodes. Hard to diagnose after the fact because basic connectivity looks normal.

---

**10. Verify MTU support (if using jumbo frames)**

- If planning MTU 9000 (jumbo frames), confirm with network team: Does the 10G switch support MTU 9000 on all ports and VLANs?
- Confirm end-to-end path supports jumbo frames (switch, VLAN, uplinks between switches)
- If the switch does not support MTU 9000, plan to use MTU 1500 (standard) in NMState configuration
- Note: Geneve MTU should be physical MTU minus 100 bytes (e.g., physical 9000 -> Geneve 8900)

MTU mismatch causes silent packet drops or fragmentation -- you'll see retransmissions and throughput well below 10G.

**MTU guidance:** Jumbo frames (MTU 9000) get you 7.5-8 Gbps but require end-to-end switch support. Standard MTU 1500 works everywhere but limits throughput to ~2.4 Gbps due to per-packet overhead.

---

### IP planning validation

Plan and validate IP address assignments for the 10G network before NMState configuration. Detect conflicts and document all details needed for Phase 2 NNCP creation.

**11. Verify IP addresses are available**

For each node, select an IP address from the 10G subnet. Ping each proposed IP from an existing node to verify it is not in use:

```bash
ping -c 3 <proposed-10g-ip>
```

**Expected output:**

```
PING 10.10.10.10 (10.10.10.10) 56(84) bytes of data.
From 10.10.10.1 icmp_seq=1 Destination Host Unreachable
From 10.10.10.1 icmp_seq=2 Destination Host Unreachable
From 10.10.10.1 icmp_seq=3 Destination Host Unreachable
```

- **"Destination Host Unreachable" or 100% packet loss** confirms the IP is not in use -- this is what you want
- **If ping succeeds** (receives replies): the IP is already taken. Pick a different one. Duplicate IPs cause intermittent packet loss and connection resets that are miserable to debug.

---

**12. Create IP allocation table**

Document the planned IP allocation for all nodes. This table feeds directly into the NMState NNCP manifests in Phase 2.

| Node Name | 10G Interface | 10G IP Address | Gateway (if applicable) |
|-----------|---------------|----------------|-------------------------|
| worker-0  | ens1f0        | 10.10.10.10/24 | N/A (no default gateway)|
| worker-1  | ens1f0        | 10.10.10.11/24 | N/A                     |
| worker-2  | ens2f0        | 10.10.10.12/24 | N/A                     |

> **Do not assign a default gateway on the 10G interface.** A second default gateway creates a routing conflict -- the kernel may send management traffic (SSH, API) through the 10G interface instead of 1G, breaking your access to the node. Use static routes only. See Red Hat solution 7068052.

---

**13. Verify no routing conflicts**

From a node, check the existing routing table to ensure no routes to the 10G subnet already exist:

```bash
oc debug node/<node-name>
chroot /host
ip route show
```

**Expected output:**

```
default via 192.168.1.1 dev ens0 proto dhcp metric 100
192.168.1.0/24 dev ens0 proto kernel scope link src 192.168.1.10 metric 100
```

- **Expected:** No routes to the 10G subnet (10.10.10.0/24 in the example) already exist
- **If a route exists** to the 10G subnet: Investigate why (misconfiguration? existing network overlap?). Resolve before proceeding

```bash
exit   # leave chroot
exit   # leave debug pod
```

If the kernel already has a route to the 10G subnet through a different interface, traffic won't use the 10G interface even after NMState configures it.

---

**14. Document subnet and gateway details**

Record these values -- they are used directly in the NMState NNCP configuration in Phase 2:

- 10G Subnet CIDR: ________________ (e.g., 10.10.10.0/24)
- Gateway IP (if exists on 10G network): ________________ (used for static routes, NOT as default gateway)
- MTU: ________________ (1500 or 9000, based on infrastructure validation in step 10)
- VLAN tag (if applicable): ________________

You'll need these values for the NMState NNCP manifest in Phase 2. Gather them now so you're not hunting for network details mid-configuration.

---

### Manual pre-test (before NMState)

Test connectivity manually on one node before touching NMState. If connectivity fails here, the problem is infrastructure (switch, VLAN, firewall), not OpenShift.

**15. Select one test node**

- Choose one worker node for the manual test
- Example: `TEST_NODE="worker-0"`

If the manual test fails, you fix infrastructure on one node instead of rolling back NMState across the cluster.

---

**16. Manually configure 10G IP temporarily**

This configuration will **not persist** across a reboot. It is a temporary test only.

Access the test node:

```bash
oc debug node/$TEST_NODE
chroot /host
```

Add the IP address temporarily:

```bash
ip addr add <test-node-10g-ip>/24 dev <10g-interface-name>
ip link set <10g-interface-name> up
```

Example:

```bash
ip addr add 10.10.10.10/24 dev ens1f0
ip link set ens1f0 up
```

Verify the interface is up:

```bash
ip link show <10g-interface-name>
```

**Expected output:** The interface state should show "state UP":

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
```

Verify the IP is assigned:

```bash
ip addr show <10g-interface-name>
```

**Expected output:** Shows the assigned IP address:

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.10/24 brd 10.10.10.255 scope global ens1f0
       valid_lft forever preferred_lft forever
```

If `ip addr add` fails or the interface doesn't come up, the issue is at the host or driver level, not the network.

---

**17. Test connectivity to 10G gateway or another node**

Ping the 10G gateway (if one exists on the 10G network):

```bash
ping -c 5 <10g-gateway-ip>
```

Or ping another node's proposed 10G IP (requires manually configuring a second node using step 16):

```bash
ping -c 5 <other-node-10g-ip>
```

**Expected output:**

```
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=0.234 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=0.198 ms
64 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=0.215 ms
64 bytes from 10.10.10.1: icmp_seq=4 ttl=64 time=0.201 ms
64 bytes from 10.10.10.1: icmp_seq=5 ttl=64 time=0.189 ms

--- 10.10.10.1 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4006ms
```

- **0% packet loss** -- proceed to MTU test
- **If ping fails:**
  - Check switch connectivity: Are switch ports enabled?
  - Check VLAN configuration: Is the VLAN tag correct on the switch port?
  - Check firewall rules: Is ICMP allowed on the 10G subnet?
  - **Do NOT proceed to NMState** until connectivity works at this level. NMState can't fix infrastructure problems.

---

**18. Test MTU if using jumbo frames**

If planning to use MTU 9000 (jumbo frames), test with large packets to verify end-to-end jumbo frame support:

```bash
ping -M do -s 8972 -c 3 <10g-gateway-ip>
```

- `-M do`: Do not fragment packets (forces the full packet through or fails)
- `-s 8972`: Payload size (8972 + 28 byte IP/ICMP header = 9000 total)

**Expected output:**

```
PING 10.10.10.1 (10.10.10.1) 8972(9000) bytes of data.
8980 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=0.312 ms
8980 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=0.298 ms
8980 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=0.305 ms

--- 10.10.10.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

- **"3 packets transmitted, 3 received, 0% packet loss"** confirms jumbo frame support
- **If ping fails** with "message too long" or "Frag needed and DF set (mtu = 1500)":
  - MTU 9000 is not supported end-to-end on this network path
  - Plan to use MTU 1500 in NMState configuration instead
  - Update IP planning documentation (step 14) to reflect MTU 1500

The `-M do` flag forces the test to fail visibly instead of silently fragmenting, giving you a clear answer on jumbo frame support.

---

**19. Clean up manual configuration**

Remove the temporary IP configuration to return the interface to its original state:

```bash
ip addr del <test-node-10g-ip>/24 dev <10g-interface-name>
ip link set <10g-interface-name> down
```

Example:

```bash
ip addr del 10.10.10.10/24 dev ens1f0
ip link set ens1f0 down
```

Verify cleanup:

```bash
ip addr show <10g-interface-name>
```

**Expected output:** The interface should show no `inet` (IPv4) addresses -- only a link-local `inet6 fe80::` address is acceptable:

```
3: ens1f0: <BROADCAST,MULTICAST> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
```

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

Manual configuration doesn't persist across reboot, but explicit cleanup confirms the interface is in the expected state before NMState takes over. If you configured a second test node, clean that up too.

---

> **Manual pre-test successful?** If you completed steps 15-19 with successful connectivity (and MTU test if applicable), the 10G network infrastructure is validated. Proceed to Backup and Safety procedures, then to Phase 2 NMState configuration.

### Backup and safety

#### etcd backup procedure

**Critical: Take etcd backup BEFORE making any network configuration changes.**

**1. Verify cluster is eligible for backup**

Check cluster uptime to ensure it has been running for at least 24 hours since installation:

```bash
oc get clusterversion -o jsonpath='{.items[0].status.history[0].startedTime}'
```

**Expected output:** A timestamp at least 24 hours in the past.

etcd certificates rotate 24 hours post-install. A backup taken before that first rotation may contain pre-rotation certificates, making it unusable for restore.

---

**2. Schedule backup during off-peak hours**

- etcd snapshot performs a full data dump with high disk I/O
- Avoid taking backup during peak business hours to prevent API latency spikes
- Recommended: Nights, weekends, or planned maintenance windows

The backup briefly blocks etcd writes, which causes API slowness during high traffic. Schedule accordingly.

---

**3. Identify a control plane node**

List control plane nodes:

```bash
oc get nodes -l node-role.kubernetes.io/master
```

Select one control plane node for backup (etcd runs on all control plane nodes; any one will have the full dataset).

Example:

```bash
CONTROL_PLANE_NODE="master-0"
```

etcd only runs on control plane nodes. Any one of them has the full dataset.

---

**4. Access control plane node and run backup script**

Access the node:

```bash
oc debug node/$CONTROL_PLANE_NODE
chroot /host
```

Create backup directory:

```bash
mkdir -p /home/core/assets/backup
```

Run the built-in etcd backup script:

```bash
/usr/local/bin/cluster-backup.sh /home/core/assets/backup
```

**Expected output:**

```
etcdctl version: 3.5.x
API version: 3
etcd snapshot saved at /home/core/assets/backup/snapshot_<timestamp>.db
Static pod manifest backup saved at /home/core/assets/backup/static_pod_manifest_<timestamp>.tar.gz
```

Use `cluster-backup.sh` rather than `etcdctl` directly -- it handles both the etcd snapshot and static pod manifests in the correct order. A restore without the static pod manifests will fail.

---

**5. Verify backup files exist**

List backup files:

```bash
ls -lh /home/core/assets/backup/
```

**Expected output:** Two files with recent timestamps:

- `snapshot_<timestamp>.db` -- etcd snapshot
- `static_pod_manifest_<timestamp>.tar.gz` -- static pod manifests

Check file sizes are reasonable. The snapshot is typically several hundred MB to a few GB depending on cluster size and the number of objects stored in etcd.

A zero-byte or missing file means the backup failed.

---

**6. Copy backup to external storage (CRITICAL)**

If the cluster becomes inaccessible, backups stored on cluster nodes are not retrievable. Copy to an external location (NFS share, object storage, backup server):

```bash
# Example with scp (adjust to your environment):
scp /home/core/assets/backup/* user@backup-server:/backups/ocp-etcd/$(date +%Y%m%d)/
```

Or use `oc debug` to copy files out:

```bash
exit  # exit chroot
exit  # exit debug pod
oc debug node/$CONTROL_PLANE_NODE -- cat /host/home/core/assets/backup/snapshot_*.db > etcd-backup-$(date +%Y%m%d).db
oc debug node/$CONTROL_PLANE_NODE -- cat /host/home/core/assets/backup/static_pod_manifest_*.tar.gz > static-pod-backup-$(date +%Y%m%d).tar.gz
```

Verify copied files are accessible from the external location.

If the cluster is inaccessible, backups stored on cluster nodes are also inaccessible. Always copy them externally.

---

**7. Document backup location and timestamp**

Record in your execution log:

- Backup taken at: ________________ (date/time)
- Backup stored at: ________________ (external path)
- Backup size: ________________

During an emergency you don't want to be hunting for backup locations.

---

> **Reference:** For complete etcd restore procedures, see Red Hat OpenShift documentation: [Restoring to a previous cluster state](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/backup_and_restore/control-plane-backup-and-restore#dr-restoring-cluster-state).

> **WARNING:** etcd restore is a destructive operation that reverts the entire cluster to the backup state. All changes made after the backup (deployments, configuration, secrets) will be lost. Only perform restore if network configuration causes catastrophic cluster failure. Consult Red Hat support before restoring etcd.

#### Node drain procedures

Drain nodes before applying NIC configuration. This migrates running pods to other nodes so they aren't disrupted during the network change.

**1. Cordon node to prevent new pod scheduling**

```bash
oc adm cordon <node-name>
```

**Expected output:** `node/<node-name> cordoned`

This prevents new pods from being scheduled to the node while you're reconfiguring its network.

---

**2. Drain node to evict existing pods**

```bash
oc adm drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force \
  --grace-period=30 \
  --timeout=300s
```

**Expected output:** `node/<node-name> drained` (may take 1-5 minutes depending on pod count)

Flag explanations:

- `--ignore-daemonsets` -- DaemonSet pods (e.g., ovnkube-node, node-exporter) run on every node by design and cannot be evicted
- `--delete-emptydir-data` -- Allows eviction of pods using emptyDir volumes (data in emptyDir is ephemeral and will be lost)
- `--force` -- Evicts pods not managed by a ReplicationController, ReplicaSet, Job, DaemonSet, or StatefulSet
- `--grace-period=30` -- Gives pods 30 seconds to gracefully shut down before being killed
- `--timeout=300s` -- Fails the drain if pods do not evict within 5 minutes (prevents indefinite blocking)

The flags ensure the drain completes in a reasonable time without getting stuck on DaemonSet pods or orphaned pods.

---

**3. Verify pod evacuation**

```bash
oc get pods --all-namespaces --field-selector spec.nodeName=<node-name>
```

**Expected output:** Only DaemonSet pods remain (e.g., ovnkube-node, node-exporter, monitoring agents).

If non-DaemonSet pods remain, the drain didn't complete. Investigate before continuing.

---

**4. Expected duration**

- Typical drain time: 1-5 minutes per node (depends on pod count and graceful shutdown time)
- Pods with PersistentVolumes may take longer to migrate (storage detach/attach cycles)
- Pods without PodDisruptionBudgets may be evicted immediately
- PodDisruptionBudgets (PDBs) may delay eviction to maintain minimum availability

Expect brief workload disruption during pod migration. Plan maintenance windows accordingly.

---

**5. After network configuration, uncordon node**

```bash
oc adm uncordon <node-name>
```

**Expected output:** `node/<node-name> uncordoned`

Verify node is schedulable:

```bash
oc get node <node-name>
```

**Expected:** STATUS shows "Ready" with no "SchedulingDisabled" condition.

Don't forget to uncordon -- leaving a node drained permanently reduces cluster capacity.

---

> **Note:** DaemonSets (like OVN-Kubernetes ovnkube-node) are expected to remain on the node during drain because they run on all nodes by design. They will adapt to the new network configuration automatically.

#### Rollback procedures

**Purpose: Revert network configuration if issues occur.**

**CRITICAL: NMState NNCP deletion does NOT remove interface configuration.** Deleting the NNCP object only removes the policy from Kubernetes -- it does not undo the network changes that were applied to the node. To actually revert the configuration, you must use the two-step process below.

**1. Edit NNCP to set interface state to absent**

Locate the NNCP manifest file used in Phase 2. Edit the NNCP, changing `state: up` to `state: absent` for the 10G interface:

```yaml
interfaces:
  - name: ens1f0
    type: ethernet
    state: absent  # Changed from "up" to "absent"
```

NMState only acts on explicit desired state. Without this step, deleting the NNCP object leaves the interface configured with its IP, routes, and everything else intact.

---

**2. Apply the modified NNCP**

```bash
oc apply -f <nncp-rollback-manifest.yaml>
```

**Expected output:** `nodenetworkconfigurationpolicy.nmstate.io/<name> configured`

This triggers NMState to reconcile the new desired state (`absent`) against the current state, removing the interface configuration from targeted nodes.

---

**3. Wait for reconciliation and verify**

Check NNCP status:

```bash
oc get nncp
```

**Expected:** STATUS shows "Available" (may take 30-60 seconds).

Verify interface is removed on target nodes:

```bash
oc debug node/<node-name>
chroot /host
ip addr show <10g-interface-name>
```

**Expected:** No `inet`/`inet6` addresses configured (except link-local `fe80::`).

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

Don't just trust the NNCP status -- always verify on the node itself.

---

**4. Delete the NNCP**

After verifying the interface configuration is removed:

```bash
oc delete nncp <nncp-name>
```

Leaving stale NNCP objects can cause confusion if someone accidentally modifies them later.

---

**5. Verify management traffic still works**

- Test SSH access to nodes: `ssh core@<node-ip>`
- Test API access: `oc get nodes`
- Test console access: Open OpenShift web console

**Expected:** All management access works normally on the 1G interface.

Confirms rollback didn't break management access.

---

> **WARNING:** If you delete NNCP without setting `state: absent` first, the 10G interface will remain configured with its IP address and routes. This leaves the node in an unexpected state where the configuration exists but no policy manages it. Always use the two-step rollback process: (1) set `state: absent` and apply, (2) delete NNCP.

> **Note:** For OVN and storage rollback procedures (Phases 3-4), refer to those phase sections. This rollback procedure applies to NMState NIC configuration only.

#### Console/IPMI access verification

**Purpose: Ensure out-of-band recovery path is available before network changes.**

If network configuration breaks SSH access, console/IPMI access is the recovery path. Verify it works BEFORE making changes.

**1. Identify console/IPMI access method**

- For bare metal servers: IPMI/BMC web interface or `ipmitool` CLI
- For virtual machines: Hypervisor console (vCenter, oVirt, etc.)
- Document access method: ________________
- Document credentials location: ________________

During an emergency you don't want to be hunting for IPMI credentials.

---

**2. Test console access on one node**

Access IPMI/BMC web interface for one node:

1. Log in with credentials
2. Open console/remote KVM
3. Verify you can see node console output (login prompt or running system)

If using `ipmitool` CLI:

```bash
ipmitool -I lanplus -H <node-ipmi-ip> -U <user> -P <password> sol activate
```

**Expected output:** Serial console output appears (login prompt or system messages).

Exit: `~.` (tilde-period) to disconnect `ipmitool` SOL session.

Discovering broken console access during an outage -- when SSH is already gone -- leaves you with no recovery path.

---

**3. Verify IPMI network is out-of-band**

- IPMI network should be separate from production network (dedicated management network)
- Test: Can you access IPMI when SSH to the node is unavailable?
- If IPMI network routes through the same production switches, it is NOT truly out-of-band
- Document IPMI network topology: ________________

If IPMI routes through the production switches, breaking the production network takes IPMI down with it. That's not a recovery path.

---

**4. Test virtual media (if needed for recovery)**

If recovery requires mounting an ISO (e.g., rescue image):

1. Access IPMI virtual media interface
2. Attempt to mount a test ISO (does not need to boot)
3. Verify virtual media connection succeeds

Discovering broken virtual media during an emergency wastes time you don't have.

---

**5. Document emergency access procedure**

Create an emergency access reference (store externally, not only on the OCP cluster):

- IPMI access URLs: ________________
- Credentials location: ________________
- Steps to access console: ________________
- Escalation contact if IPMI fails: ________________

If the cluster is down, documentation stored on the cluster is also down. Store emergency procedures externally (wiki, shared drive, printed copy).

---

> **Note:** Console/IPMI access is the last-resort recovery path when network configuration breaks SSH. Verifying it works before making changes is critical for production environments. For non-production labs without IPMI, ensure physical console access is available or accept the risk of requiring physical datacenter access for recovery.

> **Note:** If IPMI access is unavailable or untested, consider higher-risk configuration changes (like OVN tunnel migration in Phase 3) to be performed during maintenance windows with datacenter staff on standby.

---

### Pre-flight validation complete

Pre-flight validation is complete when all items below are checked:

- [ ] All nodes have 10G NICs identified and interface names documented (Hardware Validation steps 1-6)
- [ ] 10G switch, VLAN, firewall (UDP 6081), and MTU validated (Network Infrastructure steps 7-10)
- [ ] IP addresses verified available, no routing conflicts (IP Planning steps 11-14)
- [ ] Manual pre-test confirms 10G connectivity works (Manual Pre-Test steps 15-19)
- [ ] etcd backup taken and stored externally (etcd Backup Procedure steps 1-7)
- [ ] Console/IPMI access tested and working (Console/IPMI steps 1-5)
- [ ] Node drain and rollback procedures understood (Node Drain and Rollback sections)
- [ ] All required information documented in execution log

**Proceed to Phase 2: Secondary NIC Configuration when all items are checked.**

---

## Phase 2: Secondary NIC configuration

This phase configures the 10G secondary NIC on all cluster nodes using the Kubernetes NMState Operator. By the end of Phase 2, every target node will have a configured 10G interface with a static IP address, correct MTU, no default gateway (to avoid routing conflicts), and static routes directing cluster network traffic over the 10G link.

Phase 2 uses a canary strategy: configure one worker node first, validate thoroughly (including reboot persistence), then roll out to remaining nodes sequentially. Before starting, confirm that Phase 1 Pre-Flight Validation is complete, your IP allocation table (step 12) and node interface mapping table (step 6) are filled in, and an etcd backup is stored externally.

### NMState Operator validation

Before creating any NIC configuration, verify the NMState Operator is installed, its pods are running, and the operator instance is ready to accept configuration policies.

---

**20. Verify NMState Operator is installed**

```bash
oc get csv -n openshift-nmstate | grep nmstate
```

**Expected output:**

```
kubernetes-nmstate-operator.4.18.x   Kubernetes NMState Operator   4.18.x   kubernetes-nmstate-operator.4.18.x   Succeeded
```

The CSV (ClusterServiceVersion) should show `Succeeded` in the PHASE column. The version should match your OCP 4.18 release.

If the command returns no results or shows a different phase:

- **No output:** The NMState Operator is not installed. Install it from OperatorHub: Navigate to Operators > OperatorHub in the OpenShift web console, search for "Kubernetes NMState Operator", and install with default settings (all namespaces, automatic approval).
- **Phase shows "Installing" or "Pending":** Wait for installation to complete. Check operator events with `oc describe csv -n openshift-nmstate`.

---

**21. Verify NMState Operator pods are running**

```bash
oc get pods -n openshift-nmstate
```

**Expected output:**

```
NAME                                    READY   STATUS    RESTARTS   AGE
nmstate-handler-xxxxx                   1/1     Running   0          10d
nmstate-handler-yyyyy                   1/1     Running   0          10d
nmstate-handler-zzzzz                   1/1     Running   0          10d
nmstate-operator-aaaaa-bbbbb            1/1     Running   0          10d
nmstate-webhook-ccccc-ddddd             1/1     Running   0          10d
```

Verify:

- **nmstate-handler pods:** One DaemonSet pod per node (should match your total node count). These are the agents that apply network configuration on each node.
- **nmstate-operator pod:** The operator controller managing NNCP lifecycle.
- **nmstate-webhook pod:** The admission webhook that validates NNCP manifests before they are accepted.
- All pods should show STATUS `Running` and READY `1/1`.

If any pods show `CrashLoopBackOff`, `Error`, or `Pending`:

- Check pod logs: `oc logs <pod-name> -n openshift-nmstate`
- Check events: `oc describe pod <pod-name> -n openshift-nmstate`

---

**22. Verify NMState instance is ready**

```bash
oc get nmstate -n openshift-nmstate nmstate -o jsonpath='{.status.conditions[?(@.type=="Available")].status}'
```

**Expected output:**

```
True
```

If the output is `False` or empty:

- Check the full status: `oc get nmstate -n openshift-nmstate nmstate -o yaml`
- Look for conditions explaining why the instance is not available
- Common cause: NMState instance CR was not created after operator installation. Create it:

```bash
cat <<EOF | oc apply -f -
apiVersion: nmstate.io/v1
kind: NMState
metadata:
  name: nmstate
EOF
```

### Canary node configuration

Configure the 10G NIC on a single worker node first (the "canary") to validate the full procedure before rolling out to remaining nodes. This section covers selecting the canary, creating the NNCP manifest, draining the node, applying configuration, and verifying the result.

---

**23. Select canary node**

Choose one worker node from your node interface mapping table (step 6) and IP allocation table (step 12) to serve as the canary. Set shell variables for convenience:

```bash
CANARY_NODE="worker-0"
CANARY_INTERFACE="ens1f0"
CANARY_IP="10.10.10.10"
```

Adjust these values to match your environment:

- `CANARY_NODE`: The hostname of the worker node you are configuring first
- `CANARY_INTERFACE`: The 10G interface name from your node interface mapping table (step 6)
- `CANARY_IP`: The 10G IP address from your IP allocation table (step 12)

---

**24. Retrieve cluster network CIDRs for static routes**

Static routes on the 10G interface must direct cluster network (pod) traffic and service network traffic through the 10G link. Retrieve your cluster's specific CIDR values:

Cluster network CIDR (pod network):

```bash
oc get network.config.openshift.io cluster -o jsonpath='{.spec.clusterNetwork[*].cidr}'
```

**Expected output:**

```
10.128.0.0/14
```

Service network CIDR:

```bash
oc get network.config.openshift.io cluster -o jsonpath='{.spec.serviceNetwork[*]}'
```

**Expected output:**

```
172.30.0.0/16
```

Record these two CIDR values -- they are required in the NNCP manifest in the next step:

- Cluster network CIDR: ________________
- Service network CIDR: ________________

These CIDR values are set at install time and vary between clusters. Using incorrect values will cause traffic to be routed to the wrong interface.

---

**25. Create canary node NNCP manifest**

Create a NodeNetworkConfigurationPolicy manifest for the canary node. Save this file as `worker-0-10g-nic.yaml` (adjust the filename to match your canary node name).

```yaml
# NodeNetworkConfigurationPolicy for canary node 10G NIC configuration
# Adjust: metadata.name, nodeSelector hostname, interface name, IP address,
#         MTU, and route CIDRs to match your environment
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: worker-0-10g-nic                # Unique name per node (convention: <hostname>-10g-nic)
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-0     # Targets ONLY this specific node
  desiredState:
    interfaces:
      - name: ens1f0                     # 10G interface name from step 6 mapping table
        description: "10G secondary NIC for cluster east-west traffic"
        type: ethernet
        state: up                        # Brings the interface up with configuration
        mtu: 9000                        # Use 9000 if Phase 1 step 18 jumbo frame test passed
                                         # Use 1500 if jumbo frame test failed or was skipped
        ipv4:
          enabled: true
          dhcp: false                    # Static IP assignment (no DHCP)
          address:
            - ip: 10.10.10.10            # Unique IP from step 12 IP allocation table
              prefix-length: 24          # Subnet mask (adjust to match your 10G subnet)
          # CRITICAL: No "gateway" field here. Adding a default gateway to the 10G
          # interface creates a dual-default-gateway conflict that breaks management
          # access. See Red Hat solution 7068052. Only static routes (below) are used.
    routes:
      config:
        - destination: 10.128.0.0/14     # Cluster network CIDR from step 24
          next-hop-address: 10.10.10.1   # 10G subnet gateway (adjust to your environment)
          next-hop-interface: ens1f0      # 10G interface name
          table-id: 254                  # Main routing table
        - destination: 172.30.0.0/16     # Service network CIDR from step 24
          next-hop-address: 10.10.10.1   # Same 10G subnet gateway
          next-hop-interface: ens1f0      # 10G interface name
          table-id: 254                  # Main routing table
```

**Key configuration elements explained:**

- **`nodeSelector`**: Targets exactly one node by hostname. This ensures each node gets its own unique IP address and interface name. Never omit nodeSelector with static IPs.
- **`state: up`**: Tells NMState to bring the interface up and apply the configuration.
- **`mtu: 9000`**: Jumbo frames for maximum 10G throughput. Use `mtu: 1500` if your Phase 1 step 18 jumbo frame test failed or your switch does not support jumbo frames.
- **`dhcp: false`**: Static IP assignment. DHCP is not used because each node needs a predictable, documented IP address.
- **No `gateway` field in `ipv4`**: This is intentional and critical. Adding a default gateway here creates two default routes in the kernel routing table (one via 1G, one via 10G), causing management traffic (SSH, API) to be misrouted through the 10G interface and breaking access. Per Red Hat solution 7068052, use static routes only.
- **`routes: config`**: Specific routes for cluster and service network CIDRs. These ensure only cluster east-west traffic uses the 10G interface. All other traffic (including management) continues to use the 1G default route.
- **`table-id: 254`**: Ensures routes are added to the main routing table (table 254 is the Linux main table).

Save the manifest:

```bash
# Save as worker-0-10g-nic.yaml (adjust filename for your canary node)
```

---

**26. Cordon canary node**

Prevent new pods from being scheduled to the canary node before making network changes:

```bash
oc adm cordon $CANARY_NODE
```

**Expected output:**

```
node/worker-0 cordoned
```

Verify the node shows `SchedulingDisabled`:

```bash
oc get node $CANARY_NODE
```

**Expected output:**

```
NAME       STATUS                     ROLES    AGE   VERSION
worker-0   Ready,SchedulingDisabled   worker   45d   v1.31.x
```

---

**27. Drain canary node**

Evict running workloads from the canary node to other nodes before applying the NNCP:

```bash
oc adm drain $CANARY_NODE --ignore-daemonsets --delete-emptydir-data --force --grace-period=30 --timeout=300s
```

**Expected output:**

```
evicting pod default/my-app-xxxxx-yyyyy
evicting pod monitoring/prometheus-k8s-0
...
node/worker-0 drained
```

The drain may take 1-5 minutes depending on the number of pods and their graceful shutdown time.

Flag reference (from Backup and Safety section):

- `--ignore-daemonsets`: DaemonSet pods run on every node by design and cannot be evicted
- `--delete-emptydir-data`: Allows eviction of pods using emptyDir volumes (ephemeral data will be lost)
- `--force`: Evicts pods not managed by a ReplicationController, ReplicaSet, Job, DaemonSet, or StatefulSet
- `--grace-period=30`: Gives pods 30 seconds to gracefully shut down before being killed
- `--timeout=300s`: Fails the drain if pods do not evict within 5 minutes (prevents indefinite blocking)

NetworkManager briefly disrupts the interface when applying NMState configuration, so draining prevents running pods from experiencing connection resets during the flap.

---

**28. Verify pod evacuation**

Confirm only DaemonSet pods remain on the canary node:

```bash
oc get pods --all-namespaces --field-selector spec.nodeName=$CANARY_NODE
```

**Expected output:**

```
NAMESPACE               NAME                        READY   STATUS    RESTARTS   AGE
openshift-dns           dns-default-xxxxx           2/2     Running   0          45d
openshift-multus        multus-xxxxx                1/1     Running   0          45d
openshift-nmstate       nmstate-handler-xxxxx       1/1     Running   0          10d
openshift-ovn-kubernetes ovnkube-node-xxxxx         2/2     Running   0          45d
openshift-monitoring    node-exporter-xxxxx         2/2     Running   0          45d
```

Only DaemonSet-managed pods should remain (ovnkube-node, dns, node-exporter, nmstate-handler, multus, etc.). If you see non-DaemonSet pods still running, the drain did not complete -- investigate before continuing.

---

**29. Apply canary NNCP**

Apply the NNCP manifest created in step 25:

```bash
oc apply -f worker-0-10g-nic.yaml
```

**Expected output:**

```
nodenetworkconfigurationpolicy.nmstate.io/worker-0-10g-nic created
```

Monitor the NNCP status until it reaches `Available`:

```bash
oc get nncp worker-0-10g-nic
```

**Expected output** (after 30-90 seconds):

```
NAME               STATUS
worker-0-10g-nic   Available
```

If STATUS shows `Progressing`, wait and check again. If STATUS shows `Degraded`, check the NNCE for error details (step 30).

---

**30. Verify NNCE status for canary node**

Check the NodeNetworkConfigurationEnactment (NNCE) for the canary node to confirm per-node configuration status:

```bash
oc get nnce | grep $CANARY_NODE
```

**Expected output:**

```
worker-0.worker-0-10g-nic   AvailableSuccessfully Configured
```

The NNCE name format is `<node-name>.<nncp-name>`. The STATUS should show `AvailableSuccessfully Configured`.

If STATUS shows `Degraded`, inspect the failure message:

```bash
oc get nnce worker-0.worker-0-10g-nic -o jsonpath='{.status.conditions[?(@.type=="Failing")].message}'
```

Common failure causes:

- **"interface ens1f0 not found":** Wrong interface name in NNCP. Check step 6 mapping table and correct the NNCP manifest.
- **"IP address already in use":** IP conflict. Check step 11 (IP availability verification) and choose a different IP.
- **NetworkManager errors:** Check handler pod logs: `oc logs <nmstate-handler-pod> -n openshift-nmstate`

While NNCP shows overall policy status, NNCE shows whether configuration was actually applied on the specific target node. A `Degraded` NNCE must be investigated before proceeding.

---

**31. Verify interface configuration on canary node**

Access the canary node to verify the 10G interface is configured correctly at the operating system level:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Verify the interface has the correct IP address and MTU:

```bash
ip addr show $CANARY_INTERFACE
```

**Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.10/24 brd 10.10.10.255 scope global noprefixroute ens1f0
       valid_lft forever preferred_lft forever
```

Verify:

- **state UP**: Interface is active
- **mtu 9000** (or 1500): Matches your NNCP configuration
- **inet 10.10.10.10/24**: Correct IP address and prefix length from your NNCP

Verify routing table -- static routes exist and NO default gateway on 10G interface:

```bash
ip route show
```

**Expected output:**

```
default via 192.168.1.1 dev ens0 proto dhcp metric 100
10.10.10.0/24 dev ens1f0 proto kernel scope link src 10.10.10.10 metric 150
10.128.0.0/14 via 10.10.10.1 dev ens1f0 proto static metric 150
172.30.0.0/16 via 10.10.10.1 dev ens1f0 proto static metric 150
192.168.1.0/24 dev ens0 proto kernel scope link src 192.168.1.10 metric 100
```

Verify:

- **Default route** points to 1G interface ONLY (e.g., `default via 192.168.1.1 dev ens0`) -- there must be NO second default route via the 10G interface
- **Cluster network route** exists (e.g., `10.128.0.0/14 via 10.10.10.1 dev ens1f0`)
- **Service network route** exists (e.g., `172.30.0.0/16 via 10.10.10.1 dev ens1f0`)
- **10G subnet route** exists (e.g., `10.10.10.0/24 dev ens1f0`)

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

Do not trust NNCP/NNCE status alone -- always verify on the node. The most important check here is confirming no default gateway exists on the 10G interface, which would cause management access loss.

---

**32. Test 10G connectivity from canary node**

Test basic network connectivity from the canary node to verify the 10G interface is operational:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Test that the 1G management network still works (critical safety check):

```bash
ping -c 3 <another-node-1g-ip>
```

**Expected output:**

```
PING 192.168.1.11 (192.168.1.11) 56(84) bytes of data.
64 bytes from 192.168.1.11: icmp_seq=1 ttl=64 time=0.234 ms
64 bytes from 192.168.1.11: icmp_seq=2 ttl=64 time=0.198 ms
64 bytes from 192.168.1.11: icmp_seq=3 ttl=64 time=0.215 ms

--- 192.168.1.11 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

- **0% packet loss**: Management network works -- proceed to 10G test
- **If ping fails**: Management network is broken. Use the rollback procedure (documented later in this section) immediately

Test 10G connectivity (if a gateway or another configured 10G IP exists):

```bash
ping -c 3 <10g-gateway-or-another-10g-ip>
```

**Expected output:**

```
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=0.312 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=0.298 ms
64 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=0.305 ms

--- 10.10.10.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

- **0% packet loss**: 10G connectivity confirmed
- **"Destination Host Unreachable"**: Acceptable if this is the first node configured on the 10G network and no gateway exists. 10G reachability will be fully tested once more nodes are configured in Phase 2 Plan 02.

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

If the 1G management ping fails, the node is unreachable via SSH and `oc debug`, and you will need console/IPMI access for recovery.

> **Note:** If you need to test 10G connectivity between two nodes at this stage, you can temporarily configure a second node's 10G interface using the manual method from Phase 1 step 16 (temporary `ip addr add`), test connectivity, then clean up the temporary configuration with step 19. This does not require a second NNCP.

### Reboot persistence validation

NMState configures the 10G interface through NetworkManager, which persists configuration across reboots. Validate this critical behavior on the canary node before rolling out to remaining nodes.

---

**33. Reboot canary node to test persistence**

Reboot the canary node to verify the 10G configuration survives a full power cycle:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
systemctl reboot
```

The debug pod will disconnect immediately as the node reboots. This is expected.

Wait 2-3 minutes for the node to reboot, then check node status:

```bash
oc get nodes
```

**Expected output** (after 3-5 minutes):

```
NAME         STATUS   ROLES                  AGE   VERSION
master-0     Ready    control-plane,master   45d   v1.31.x
master-1     Ready    control-plane,master   45d   v1.31.x
master-2     Ready    control-plane,master   45d   v1.31.x
worker-0     Ready,SchedulingDisabled   worker   45d   v1.31.x
worker-1     Ready    worker                 45d   v1.31.x
worker-2     Ready    worker                 45d   v1.31.x
```

The canary node should return to `Ready` status (still showing `SchedulingDisabled` because it is cordoned). If the node remains `NotReady` for more than 10 minutes, investigate using console/IPMI access.

This validates requirement NIC-06 (reboot persistence) before cluster-wide rollout. If the configuration is lost on reboot, the 10G interface will come up without an IP address.

---

**34. Verify configuration persisted after reboot**

After the canary node returns to `Ready` status, verify the 10G interface configuration survived the reboot:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Verify the interface still has the correct IP address and MTU:

```bash
ip addr show $CANARY_INTERFACE
```

**Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.10/24 brd 10.10.10.255 scope global noprefixroute ens1f0
       valid_lft forever preferred_lft forever
```

This should match the output from step 31 exactly (same IP, same MTU, same state UP).

Verify static routes are still present:

```bash
ip route show
```

**Expected output:**

```
default via 192.168.1.1 dev ens0 proto dhcp metric 100
10.10.10.0/24 dev ens1f0 proto kernel scope link src 10.10.10.10 metric 150
10.128.0.0/14 via 10.10.10.1 dev ens1f0 proto static metric 150
172.30.0.0/16 via 10.10.10.1 dev ens1f0 proto static metric 150
192.168.1.0/24 dev ens0 proto kernel scope link src 192.168.1.10 metric 100
```

Verify the same routing checks from step 31:

- Default route still points to 1G interface only
- Cluster network and service network static routes still present via 10G interface
- No additional unexpected routes

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

If anything is missing, do not proceed to remaining nodes -- all nodes would exhibit the same failure after their next reboot.

---

**35. Verify NNCE status after reboot**

Confirm the NMState configuration enactment status remains healthy after reboot:

```bash
oc get nnce | grep $CANARY_NODE
```

**Expected output:**

```
worker-0.worker-0-10g-nic   AvailableSuccessfully Configured
```

The NNCE status should remain `AvailableSuccessfully Configured` after the reboot. If status shows `Degraded`:

- The NMState handler re-reconciled after reboot and detected a configuration drift
- Inspect the failure: `oc get nnce worker-0.worker-0-10g-nic -o jsonpath='{.status.conditions[?(@.type=="Failing")].message}'`
- Common cause: NetworkManager profile was modified outside of NMState during the boot process

---

### Rollback: Reverting canary node configuration

If any validation step failed, or if you need to revert the canary node configuration for any reason, use this two-step rollback procedure. **Always follow this procedure -- do not simply delete the NNCP.**

---

**R1. Edit NNCP to set state: absent**

Open the NNCP manifest file (`worker-0-10g-nic.yaml`) and change `state: up` to `state: absent` in the interfaces section:

```yaml
    interfaces:
      - name: ens1f0
        type: ethernet
        state: absent    # Changed from "up" to "absent"
```

The full modified manifest should look like:

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: worker-0-10g-nic
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-0
  desiredState:
    interfaces:
      - name: ens1f0
        type: ethernet
        state: absent    # This tells NMState to REMOVE the configuration
```

---

**R2. Apply the modified NNCP**

Apply the manifest with `state: absent`:

```bash
oc apply -f worker-0-10g-nic.yaml
```

**Expected output:**

```
nodenetworkconfigurationpolicy.nmstate.io/worker-0-10g-nic configured
```

---

**R3. Wait for reconciliation**

Monitor the NNCP status until reconciliation completes:

```bash
oc get nncp worker-0-10g-nic
```

**Expected output** (after 30-60 seconds):

```
NAME               STATUS
worker-0-10g-nic   Available
```

`Available` status means the `state: absent` was successfully applied -- the interface configuration has been removed.

---

**R4. Verify configuration removed on canary node**

Access the canary node to confirm the interface configuration was actually removed:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Check the interface:

```bash
ip addr show $CANARY_INTERFACE
```

**Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet6 fe80::xxxx:xxxx:xxxx:xxxx/64 scope link
       valid_lft forever preferred_lft forever
```

- **No `inet` (IPv4) address**: Configuration removed successfully
- **Only link-local `inet6 fe80::`**: Acceptable (this is always present)

Check that static routes are removed:

```bash
ip route show
```

**Expected output:** No routes to cluster network CIDR or service network CIDR via the 10G interface. Only the default route via 1G interface and its subnet route should remain.

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

---

**R5. Delete NNCP object**

After verifying the configuration is removed from the node, delete the NNCP object:

```bash
oc delete nncp worker-0-10g-nic
```

**Expected output:**

```
nodenetworkconfigurationpolicy.nmstate.io "worker-0-10g-nic" deleted
```

Verify deletion:

```bash
oc get nncp worker-0-10g-nic
```

**Expected output:**

```
Error from server (NotFound): nodenetworkconfigurationpolicies.nmstate.io "worker-0-10g-nic" not found
```

---

**R6. Uncordon canary node**

Restore the canary node to normal scheduling:

```bash
oc adm uncordon $CANARY_NODE
```

**Expected output:**

```
node/worker-0 uncordoned
```

Verify the node is schedulable:

```bash
oc get node $CANARY_NODE
```

**Expected output:**

```
NAME       STATUS   ROLES    AGE   VERSION
worker-0   Ready    worker   45d   v1.31.x
```

The node should show `Ready` with no `SchedulingDisabled` condition. Workloads will begin scheduling back to this node.

---

> **WARNING: Do NOT delete NNCP without setting state: absent first.** Deleting the NNCP object does not remove interface configuration from the node. The IP address, MTU, and static routes will remain configured on the interface with no managing policy. Always use the two-step rollback: (1) set `state: absent` and apply, (2) delete NNCP. This is a common NMState mistake and hard to recover from because the orphaned configuration persists across reboots.

---

### Canary node configuration complete

Before proceeding to configure remaining nodes, verify all items in this checklist:

- [ ] NNCP applied successfully, NNCP status "Available" (step 29)
- [ ] NNCE status "AvailableSuccessfully Configured" for canary node (step 30)
- [ ] Interface configured with correct IP address and MTU on canary node (step 31)
- [ ] Static routes present for cluster and service network CIDRs (step 31)
- [ ] No default gateway on 10G interface (step 31)
- [ ] 1G management network still accessible from canary node (step 32)
- [ ] Configuration persisted after node reboot (steps 33-34)
- [ ] NNCE status remains "AvailableSuccessfully Configured" after reboot (step 35)

**If all items are checked:** Uncordon the canary node (step 36) and proceed to Plan 02 to configure remaining nodes.

**If any item failed:** Use the rollback procedure above (steps R1-R6) to revert the canary node configuration. Troubleshoot the root cause before attempting again.

---

**36. Uncordon canary node (if all validation passed)**

If all canary node validation passed, restore the node to normal scheduling:

```bash
oc adm uncordon $CANARY_NODE
```

**Expected output:**

```
node/worker-0 uncordoned
```

Verify the node is fully operational:

```bash
oc get node $CANARY_NODE
```

**Expected output:**

```
NAME       STATUS   ROLES    AGE   VERSION
worker-0   Ready    worker   45d   v1.31.x
```

The node should show `Ready` with no `SchedulingDisabled` condition. The Kubernetes scheduler will resume placing pods on this node.

### Remaining nodes configuration

The canary node (first worker) is now configured and validated with a 10G NIC, static IP, correct MTU, static routes, and reboot persistence. The remaining nodes will be configured sequentially using the same pattern that was validated on the canary.

Each remaining node follows the same drain, apply NNCP, validate, uncordon cycle used for the canary node. The critical difference between nodes is that each NNCP manifest has a different `nodeSelector` (targeting a specific node by hostname) and a different IP address (from your IP allocation table in step 12). If interface names vary across nodes (documented in your node interface mapping table from step 6), the interface name in each NNCP must also match the target node's actual 10G interface.

---

**37. Create NNCP manifests for each remaining node**

Using the canary node NNCP manifest (`worker-0-10g-nic.yaml` from step 25) as a template, create a new NNCP manifest file for each remaining node from your Phase 1 node interface mapping table (step 6) and IP allocation table (step 12).

For each remaining node, create a manifest file with:

- **Different `metadata.name`**: Use the convention `<hostname>-10g-nic` (e.g., `worker-1-10g-nic`, `worker-2-10g-nic`)
- **Different `nodeSelector`**: Target the specific node by hostname (e.g., `kubernetes.io/hostname: worker-1.example.com`)
- **Different IP address**: From your Phase 1 IP allocation table (step 12) -- each node must have a unique IP
- **Same interface name IF consistent across nodes**, OR a node-specific interface name from your Phase 1 node interface mapping table (step 6) if interfaces vary between nodes
- **Same MTU**: The MTU value validated in Phase 1 step 18 (9000 or 1500)
- **Same static routes**: Cluster network CIDR and service network CIDR from step 24
- **Same "no default gateway" configuration**: No `gateway` field in the `ipv4` section

Example diff showing the changes between the canary node (worker-0) and the next node (worker-1):

```yaml
# Changes needed for worker-1 (compared to worker-0 canary NNCP):
metadata:
  name: worker-1-10g-nic                     # was: worker-0-10g-nic
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-1.example.com  # was: worker-0.example.com
  desiredState:
    interfaces:
      - name: ens1f0                          # verify from mapping table; may differ per node
        ipv4:
          address:
            - ip: 10.10.10.11                 # was: 10.10.10.10 (unique per node)
```

All other fields (type, state, mtu, dhcp, prefix-length, routes, table-id) remain identical to the canary NNCP.

Save each manifest as `<node-name>-10g-nic.yaml` (e.g., `worker-1-10g-nic.yaml`, `worker-2-10g-nic.yaml`).

Copy-paste errors (duplicate IPs, wrong hostnames) are the most common source of rollout failures, so review each manifest carefully.

---

**38. Verify NNCP manifests for all remaining nodes**

Before applying any NNCP to the cluster, review each created manifest file and confirm the following checklist for every manifest:

- [ ] Correct node hostname in `nodeSelector` (matches the target node exactly)
- [ ] Unique IP address (no duplicates across all NNCP files, including the canary node NNCP)
- [ ] Correct interface name from Phase 1 node interface mapping table (step 6)
- [ ] No `gateway` field in the `ipv4` section (no default gateway on 10G interface)
- [ ] Static routes to cluster network CIDR and service network CIDR are present
- [ ] Correct MTU value (matches the value validated in Phase 1 step 18)

**NNCP Manifest Tracking Table:**

Use this table to track NNCP manifest creation and review for all remaining nodes. Fill in values from your Phase 1 tables (steps 6 and 12):

| Node Name | NNCP File | Interface | IP Address | Status |
|-----------|-----------|-----------|------------|--------|
| worker-1  | worker-1-10g-nic.yaml | ens1f0 | 10.10.10.11 | [ ] Created [ ] Reviewed |
| worker-2  | worker-2-10g-nic.yaml | ens2f0 | 10.10.10.12 | [ ] Created [ ] Reviewed |
| *(add rows for each remaining node)* | | | | |

### Sequential rollout procedure

Apply NNCP to remaining nodes one at a time. Complete all validation steps for one node before proceeding to the next. **Do NOT apply NNCP to multiple nodes in parallel during initial rollout.** Sequential rollout limits the blast radius -- if configuration fails on one node, all other unconfigured nodes are unaffected.

---

**39. Select next node for configuration**

Select one node from the remaining nodes list (NNCP Manifest Tracking Table in step 38). Set shell variables for convenience:

```bash
NEXT_NODE="worker-1"
NEXT_NNCP_FILE="worker-1-10g-nic.yaml"
```

Adjust these values to match the node you are configuring in this iteration.

---

**40. Drain next node**

Cordon the node to prevent new pod scheduling:

```bash
oc adm cordon $NEXT_NODE
```

**Expected output:**

```
node/worker-1 cordoned
```

Drain the node to evict running workloads:

```bash
oc adm drain $NEXT_NODE --ignore-daemonsets --delete-emptydir-data --force --grace-period=30 --timeout=300s
```

**Expected output:**

```
evicting pod default/my-app-xxxxx-yyyyy
...
node/worker-1 drained
```

Verify only DaemonSet pods remain:

```bash
oc get pods --all-namespaces --field-selector spec.nodeName=$NEXT_NODE
```

**Expected output:** Only DaemonSet pods remain (ovnkube-node, dns, node-exporter, nmstate-handler, multus, etc.). If non-DaemonSet pods are still running, the drain did not complete -- investigate before continuing.

---

**41. Apply NNCP to next node**

Apply the node-specific NNCP manifest:

```bash
oc apply -f $NEXT_NNCP_FILE
```

**Expected output:**

```
nodenetworkconfigurationpolicy.nmstate.io/worker-1-10g-nic created
```

Monitor the NNCP status until it reaches `Available`:

```bash
oc get nncp
```

**Expected output** (after 30-90 seconds):

```
NAME               STATUS
worker-0-10g-nic   Available
worker-1-10g-nic   Available
```

All applied NNCPs should show `Available` status.

Check the NNCE for the specific node:

```bash
oc get nnce | grep $NEXT_NODE
```

**Expected output:**

```
worker-1.worker-1-10g-nic   AvailableSuccessfully Configured
```

If NNCE shows `Degraded`:

1. Retrieve the error message:

```bash
oc get nnce $NEXT_NODE.$NEXT_NODE-10g-nic -o jsonpath='{.status.conditions[?(@.type=="Failing")].message}'
```

2. Review the error message and troubleshoot:
   - **"Interface not found"**: Verify interface name in NNCP matches the actual node interface from Phase 1 node interface mapping table (step 6)
   - **"Duplicate IP"** or **"IP address already in use"**: Verify IP address in NNCP is unique and not already in use on the network
   - **"MTU configuration failed"**: Verify MTU value is supported by the switch (test with Phase 1 step 18 method)

3. **Do NOT proceed to the next node** until the current node shows `AvailableSuccessfully Configured`

---

**42. Verify configuration on next node**

Access the node to verify the 10G interface is configured correctly:

```bash
oc debug node/$NEXT_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Verify the interface has the correct IP address and MTU:

```bash
ip addr show <interface-name>
```

Use the interface name from the NNCP manifest for this node. **Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
    link/ether aa:bb:cc:dd:ee:ff brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.11/24 brd 10.10.10.255 scope global noprefixroute ens1f0
       valid_lft forever preferred_lft forever
```

Verify the routing table -- static routes present and no default gateway on the 10G interface:

```bash
ip route show
```

**Expected output:**

```
default via 192.168.1.1 dev ens0 proto dhcp metric 100
10.10.10.0/24 dev ens1f0 proto kernel scope link src 10.10.10.11 metric 150
10.128.0.0/14 via 10.10.10.1 dev ens1f0 proto static metric 150
172.30.0.0/16 via 10.10.10.1 dev ens1f0 proto static metric 150
192.168.1.0/24 dev ens0 proto kernel scope link src 192.168.1.11 metric 100
```

Verify:

- **Default route** points to 1G interface ONLY (no second default route via 10G)
- **Cluster network route** exists via 10G interface
- **Service network route** exists via 10G interface

Test connectivity to the canary node on the 10G network:

```bash
ping -c 3 <canary-node-10g-ip>
```

**Expected output:**

```
PING 10.10.10.10 (10.10.10.10) 56(84) bytes of data.
64 bytes from 10.10.10.10: icmp_seq=1 ttl=64 time=0.234 ms
64 bytes from 10.10.10.10: icmp_seq=2 ttl=64 time=0.198 ms
64 bytes from 10.10.10.10: icmp_seq=3 ttl=64 time=0.215 ms

--- 10.10.10.10 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

- **0% packet loss**: 10G connectivity to canary node confirmed
- **If ping fails**: Stop rollout. See "Handling Rollout Failures" section below

This is the first multi-node validation of the 10G path, confirming the switch, cabling, IP addressing, and routing all work between two independently configured nodes.

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

---

**43. Test connectivity from canary node to next node**

Verify bidirectional connectivity by testing from the canary node to the newly configured node:

```bash
oc debug node/$CANARY_NODE
```

Once inside the debug pod:

```bash
chroot /host
```

Ping the newly configured node's 10G IP:

```bash
ping -c 3 <next-node-10g-ip>
```

**Expected output:**

```
PING 10.10.10.11 (10.10.10.11) 56(84) bytes of data.
64 bytes from 10.10.10.11: icmp_seq=1 ttl=64 time=0.312 ms
64 bytes from 10.10.10.11: icmp_seq=2 ttl=64 time=0.298 ms
64 bytes from 10.10.10.11: icmp_seq=3 ttl=64 time=0.305 ms

--- 10.10.10.11 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

- **0% packet loss**: Bidirectional 10G connectivity confirmed
- **If ping fails**: Stop rollout. See "Handling Rollout Failures" section below

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

If only one direction works, that indicates an asymmetric routing or firewall issue. Both directions must work for OVN Geneve tunnels and storage replication.

---

**44. Uncordon next node and prepare for next iteration**

Restore the node to normal scheduling:

```bash
oc adm uncordon $NEXT_NODE
```

**Expected output:**

```
node/worker-1 uncordoned
```

Verify the node is fully operational:

```bash
oc get node $NEXT_NODE
```

**Expected output:**

```
NAME       STATUS   ROLES    AGE   VERSION
worker-1   Ready    worker   45d   v1.31.x
```

The node should show `Ready` with no `SchedulingDisabled` condition.

Update the NNCP Manifest Tracking Table (step 38): mark this node as complete.

**If more nodes remain:** Return to step 39 and repeat the cycle (select next node, drain, apply NNCP, validate, uncordon) for the next node in the tracking table.

**If all nodes are configured:** Proceed to the Rollout Completion Checklist below.

---

### Rollout completion checklist

After configuring all remaining nodes, verify the following items before proceeding to Phase 2 Plan 03 (bandwidth validation with iperf3):

- [ ] NNCP applied to all target nodes (verify with `oc get nncp` -- all NNCPs should show STATUS "Available")
- [ ] All NNCE show "AvailableSuccessfully Configured" (verify with `oc get nnce` -- no Degraded entries)
- [ ] All nodes have 10G interface configured with correct IP (spot-check with `oc debug node/<node>` and `ip addr show <interface>`)
- [ ] Bidirectional ping tests between all nodes on 10G network succeed with 0% packet loss
- [ ] All nodes uncordoned and show "Ready" status (verify with `oc get nodes` -- no "SchedulingDisabled")

**When all items are checked, proceed to Plan 03 for bandwidth validation with iperf3.**

---

### Handling rollout failures

If any step fails during the sequential rollout, stop and troubleshoot the current node before proceeding. Do not continue to the next node with an unresolved failure.

---

#### Scenario 1: NNCE shows Degraded status

**Stop rollout.** Do not proceed to the next node.

1. Retrieve the error message:

```bash
oc get nnce <enactment-name> -o jsonpath='{.status.conditions[?(@.type=="Failing")].message}'
```

2. Common causes and resolutions:

   - **"Interface not found"**: The interface name in the NNCP does not match the actual interface on this node. Verify the correct interface name from the Phase 1 node interface mapping table (step 6). Different nodes may have different interface names due to hardware variance.

   - **"Duplicate IP"** or **"IP address already in use"**: The IP address in the NNCP is already assigned to another device on the network. Verify the IP address is unique and not in use by pinging it from another node before applying the NNCP.

   - **"MTU configuration failed"**: The MTU value is not supported by the switch port connected to this node. Verify MTU support using the Phase 1 step 18 jumbo frame test method. If MTU 9000 is not supported on this specific port, use MTU 1500 for this node's NNCP.

3. Resolution:
   - Fix the NNCP manifest file with the corrected values
   - Delete the degraded NNCP using the two-step rollback procedure (set `state: absent`, apply, then delete -- documented in the Rollback: Reverting Canary Node Configuration section, steps R1-R5)
   - Re-apply the corrected NNCP manifest
   - After resolution: Re-validate the current node (steps 42-43) before proceeding to the next node

---

#### Scenario 2: Ping test fails between nodes

**Stop rollout.** Do not proceed to the next node.

1. Verify 10G switch ports are enabled and correctly configured:
   - Contact network team to confirm the switch port for this node is enabled
   - Confirm speed negotiation (10G auto-negotiate or forced 10G)
   - Confirm VLAN configuration matches other nodes

2. Verify firewall rules allow ICMP on the 10G network:
   - Contact security team to confirm ICMP is permitted on the 10G subnet
   - If firewall rules changed since Phase 1 pre-test, request they be restored

3. Verify no routing conflicts:

```bash
oc debug node/<node>
chroot /host
ip route show
```

   Check for unexpected routes that may be directing traffic to the wrong interface.

4. Resolution:
   - Fix the infrastructure issue (switch port, firewall rule, cabling)
   - Re-test ping between nodes
   - If ping still fails after infrastructure fix: Review the NNCP static routes configuration -- ensure cluster network and service network CIDRs are correct and the next-hop address is reachable

---

#### Scenario 3: Node does not return to Ready after NNCP

**Wait 5 minutes** for node stabilization before escalating.

1. Check node status:

```bash
oc get node <node> -o yaml
```

   Review the `conditions` section for error details (e.g., `NetworkUnavailable`, `DiskPressure`, `MemoryPressure`).

2. If the node shows `NetworkUnavailable`:
   - The 10G configuration may have disrupted the 1G management interface
   - Access the node via console/IPMI (verified in Phase 1 Console/IPMI Access Verification section)
   - Check if the default route still points to the 1G interface: `ip route show | grep default`

3. If the node is unreachable via `oc debug`:
   - Use console/IPMI access to connect to the node directly
   - Check for network misconfiguration preventing kubelet communication with the API server
   - Verify the 1G interface is still up and configured: `ip addr show <1g-interface>`

4. Resolution:
   - If the 10G NNCP caused the issue: Use console/IPMI to run the rollback procedure (set `state: absent` in NNCP, apply, then delete) or manually reconfigure NetworkManager via console
   - If the issue is unrelated to the NNCP: Investigate other causes (disk, memory, kubelet crash) before continuing
   - After the node returns to Ready: Re-validate the 10G configuration before proceeding to the next node

> **Important:** Console/IPMI access is your recovery path when SSH and `oc debug` are unavailable. This is why Phase 1 Console/IPMI Access Verification is a mandatory pre-flight step. If you skipped that verification and the node is unreachable, you may need physical datacenter access to recover.

### Bandwidth validation with iperf3

With all nodes configured and 10G connectivity confirmed via ping tests, validate that the 10G interfaces are delivering expected throughput. iperf3 measures actual TCP bandwidth between two nodes over the 10G network, giving you a quantitative confirmation that the link is performing as expected. The expected throughput depends on your configured MTU: jumbo frames (MTU 9000) achieve significantly higher single-stream throughput than standard MTU (1500) due to reduced per-packet overhead. These tests use `hostNetwork: true` to bypass pod networking and test the host 10G interface directly.

---

**45. Deploy iperf3 server pod on first node**

Deploy an iperf3 server pod on your canary node (or any configured node) using `hostNetwork: true` to test the 10G interface directly:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: iperf-server
  labels:
    app: iperf-server
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-0.example.com  # Adjust to your canary node
  hostNetwork: true  # Use host network to test 10G interface directly
  containers:
  - name: iperf3
    image: registry.redhat.io/rhel8/support-tools:latest
    command:
    - /bin/sh
    - -c
    - "iperf3 -s"
    ports:
    - containerPort: 5201
```

Save this as `iperf-server.yaml` and apply:

```bash
oc apply -f iperf-server.yaml
```

Wait for the pod to be ready:

```bash
oc wait --for=condition=Ready pod/iperf-server --timeout=60s
```

**Expected output:**

```
pod/iperf-server condition met
```

`hostNetwork: true` ensures the test uses the host's 10G interface directly rather than going through pod networking, which would test the 1G path instead.

---

**46. Deploy iperf3 client pod on second node**

Deploy an iperf3 client pod on a different node from the server. The client pod runs a `sleep` command so you can `exec` into it to run tests:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: iperf-client
  labels:
    app: iperf-client
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-1.example.com  # Different node from server
  hostNetwork: true
  containers:
  - name: iperf3
    image: registry.redhat.io/rhel8/support-tools:latest
    command:
    - /bin/sh
    - -c
    - "sleep 3600"
```

Save this as `iperf-client.yaml` and apply:

```bash
oc apply -f iperf-client.yaml
```

Wait for the pod to be ready:

```bash
oc wait --for=condition=Ready pod/iperf-client --timeout=60s
```

**Expected output:**

```
pod/iperf-client condition met
```

---

**47. Run iperf3 bandwidth test (single stream)**

Run a 10-second single-stream TCP bandwidth test from the client to the server using the server node's 10G IP address:

```bash
oc exec iperf-client -- iperf3 -c <server-node-10g-ip> -t 10
```

Example (using the canary node's 10G IP):

```bash
oc exec iperf-client -- iperf3 -c 10.10.10.10 -t 10
```

**Expected output for MTU 9000 (jumbo frames):**

```
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-10.00  sec  9.31 GBytes  8.00 Gbits/sec  sender
[  5]   0.00-10.00  sec  9.30 GBytes  7.99 Gbits/sec  receiver
```

**Expected output for MTU 1500 (standard):**

```
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-10.00  sec  2.79 GBytes  2.40 Gbits/sec  sender
[  5]   0.00-10.00  sec  2.78 GBytes  2.39 Gbits/sec  receiver
```

**Interpreting Results:**

| Observed Throughput | MTU | Status | Action |
|---------------------|-----|--------|--------|
| 7.5-9 Gbps | 9000 | Excellent | 10G fully utilized with jumbo frames |
| 2.0-3.0 Gbps | 1500 | Expected | 10G limited by per-packet overhead (standard MTU) |
| 2.0-3.0 Gbps | 9000 | Problem | Jumbo frames not working; check Phase 1 step 18 MTU validation |
| <1 Gbps | Any | Problem | Traffic not using 10G interface; check routes with `ip route show` |

---

**48. Run iperf3 parallel streams test**

Run the same test with 4 parallel TCP streams to better saturate the 10G link:

```bash
oc exec iperf-client -- iperf3 -c <server-node-10g-ip> -t 10 -P 4
```

The `-P 4` flag runs 4 parallel TCP streams simultaneously. This better utilizes the 10G bandwidth because a single TCP stream may be limited by TCP window size, CPU affinity, or interrupt handling. The total throughput reported at the end should be higher than the single-stream test, especially for MTU 1500.

**Expected output:** The summary line at the bottom shows combined throughput across all streams. For MTU 9000, expect 9+ Gbps total. For MTU 1500, expect 5-8 Gbps total (significantly higher than the single-stream 2.4 Gbps).

---

**49. Test reverse direction (server to client)**

Run the bandwidth test in reverse direction (server sends data to client):

```bash
oc exec iperf-client -- iperf3 -c <server-node-10g-ip> -t 10 -R
```

The `-R` flag reverses the direction: instead of the client sending data to the server, the server sends data to the client. This tests the return path over the 10G network.

**Expected output:** Similar throughput to the forward direction test (step 47). The sender and receiver bitrates should be within 10% of the forward test results.

Asymmetric results (high throughput in one direction, low in the other) indicate a misconfigured switch port, asymmetric routing, or a directional firewall rule.

---

**50. Clean up iperf3 test pods**

Remove the test pods after validation is complete:

```bash
oc delete pod iperf-server iperf-client
```

**Expected output:**

```
pod "iperf-server" deleted
pod "iperf-client" deleted
```

### Traffic verification with tcpdump

With bandwidth validated, verify which traffic uses which interface. tcpdump captures packets on specific interfaces to confirm traffic flows are routed correctly. At this stage (Phase 2 complete), only direct node-to-node traffic (such as iperf3, ping) should use the 10G interface. Pod-to-pod traffic via OVN Geneve tunnels still uses the 1G management interface because the OVN tunnel endpoints have not been migrated to 10G yet -- that is the focus of Phase 3.

---

**51. Verify 10G interface carries node-to-node traffic**

Access any configured node to capture traffic on the 10G interface:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
```

Start a tcpdump capture on the 10G interface listening for ICMP traffic:

```bash
tcpdump -i <10g-interface-name> -c 20 icmp
```

While tcpdump is running, open a second terminal and ping the node from another node on the 10G network:

```bash
oc debug node/<different-node>
```

Once inside the debug pod:

```bash
chroot /host
ping <first-node-10g-ip>
```

**Expected output in tcpdump (first terminal):**

```
12:34:56.789012 IP 10.10.10.11 > 10.10.10.10: ICMP echo request, id 1234, seq 1
12:34:56.789123 IP 10.10.10.10 > 10.10.10.11: ICMP echo reply, id 1234, seq 1
12:34:57.790045 IP 10.10.10.11 > 10.10.10.10: ICMP echo request, id 1234, seq 2
12:34:57.790156 IP 10.10.10.10 > 10.10.10.11: ICMP echo reply, id 1234, seq 2
```

ICMP echo request and reply packets captured on the 10G interface confirm that node-to-node traffic is using the 10G path.

Stop the ping (Ctrl+C) and exit both debug sessions:

```bash
exit   # leave chroot
exit   # leave debug pod
```

---

**52. Verify 1G interface still carries management traffic**

Access any configured node to capture traffic on the 1G management interface:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
```

Capture non-SSH traffic on the 1G interface for 30 seconds:

```bash
timeout 30 tcpdump -i <1g-interface-name> -nn not port 22
```

The `-nn` flag disables name resolution for faster output. The `not port 22` filter excludes SSH traffic (which is the debug pod's own connection) to focus on other management traffic.

**Expected output:** Traffic to/from the API server (port 6443), metrics endpoints, and etcd communication (ports 2379-2380):

```
12:34:56.123456 IP 192.168.1.10.12345 > 192.168.1.100.6443: Flags [P.], seq 1:100, ...
12:34:56.234567 IP 192.168.1.100.6443 > 192.168.1.10.12345: Flags [P.], seq 1:200, ...
12:34:57.345678 IP 192.168.1.10.45678 > 192.168.1.20.9100: Flags [S], seq 123456, ...
```

You should see API server traffic (port 6443), node metrics traffic, and potentially etcd client communication. This confirms that management and control plane traffic continues to use the 1G interface as expected.

---

**53. Attempt to capture OVN Geneve traffic on 10G interface (expect none at this stage)**

Check whether OVN Geneve tunnel traffic (pod-to-pod communication) appears on the 10G interface. At this stage, it should NOT:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
```

Capture Geneve tunnel traffic (UDP port 6081) on the 10G interface for 30 seconds:

```bash
timeout 30 tcpdump -i <10g-interface-name> -nn udp port 6081
```

**Expected output:**

```
0 packets captured
0 packets received by filter
0 packets dropped by kernel
```

No Geneve packets should be captured on the 10G interface because OVN tunnel endpoints are still configured to use the 1G management interface IP addresses.

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

---

**54. Verify OVN Geneve traffic still on 1G interface (current state before Phase 3)**

Confirm that pod-to-pod traffic (OVN Geneve tunnels) is still using the 1G management interface:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
```

Capture Geneve tunnel traffic (UDP port 6081) on the 1G interface for 30 seconds:

```bash
timeout 30 tcpdump -i <1g-interface-name> -nn udp port 6081
```

**Expected output:** Geneve packets captured between node IPs on the 1G network:

```
12:34:56.123456 IP 192.168.1.10.12345 > 192.168.1.11.6081: Geneve, ...
12:34:56.234567 IP 192.168.1.11.23456 > 192.168.1.10.6081: Geneve, ...
12:34:57.345678 IP 192.168.1.10.34567 > 192.168.1.12.6081: Geneve, ...
```

You should see UDP traffic on port 6081 between node management IPs. This is OVN-Kubernetes Geneve-encapsulated pod-to-pod traffic flowing between nodes.

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

After Phase 3 migration, repeating this test on 1G should show no Geneve traffic, and step 53 on 10G should capture it instead.

---

**Current Traffic Distribution (Phase 2 Complete):**

After completing Phase 2, traffic is distributed across interfaces as follows:

| Traffic Type | Interface | Port/Protocol | Phase 2 Status |
|--------------|-----------|---------------|----------------|
| Node-to-node direct (iperf3, ping) | 10G | Various | Using 10G |
| Pod-to-pod (OVN Geneve tunnels) | 1G | UDP 6081 | Still on 1G (Phase 3 migrates) |
| Management (SSH, console) | 1G | TCP 22, etc. | Stays on 1G (by design) |
| API server | 1G | TCP 6443 | Stays on 1G (by design) |
| etcd replication | 1G | TCP 2379-2380 | Stays on 1G (cannot migrate) |
| Storage replication | TBD | Varies | Phase 4 migrates if applicable |

> **Note:** After Phase 3, the "Pod-to-pod" row would change to "10G" -- that's the highest-volume traffic and the main reason for this migration.

### Phase 2 completion criteria

**Phase 2: Secondary NIC Configuration Complete**

Verify all items below are checked before proceeding to Phase 3. Each item references the step where it was validated so you can re-run the check if needed.

**Configuration:**

- [ ] NMState operator is installed and running (steps 20-22)
- [ ] Canary node configured, validated, and uncordoned (steps 23-36)
- [ ] All remaining nodes configured with per-node NNCP (steps 37-44)
- [ ] All NNCE show "AvailableSuccessfully Configured" status (verify: `oc get nnce`)
- [ ] All nodes show "Ready" status with no "SchedulingDisabled" (verify: `oc get nodes`)

**Validation:**

- [ ] Canary node configuration persisted after reboot (steps 33-35)
- [ ] Bidirectional ping tests succeed between all nodes on 10G network (steps 42-43)
- [ ] iperf3 bandwidth tests show expected throughput for configured MTU (steps 45-50)
- [ ] tcpdump confirms 10G interface carries node-to-node traffic (step 51)
- [ ] tcpdump confirms 1G interface still carries management and cluster traffic (step 52)

**Documentation:**

- [ ] Interface mapping table updated with all nodes (from Phase 1 step 6)
- [ ] IP allocation table updated with all configured IPs (from Phase 1 step 12)
- [ ] MTU value documented (1500 or 9000 from Phase 1 step 18)
- [ ] All NNCP manifest files saved for reference and future rollback if needed

> **Note:** When all items are checked, Phase 2 is complete. All nodes have 10G NICs configured, but cluster traffic (pod-to-pod, storage) is still traversing the 1G interface. Proceed to Phase 3 to migrate OVN-Kubernetes Geneve tunnel endpoints to the 10G network.

---

### What was accomplished

Phase 2 established the 10G network infrastructure layer across all cluster nodes. Each node now has a configured 10G interface with static IP address, appropriate MTU (1500 or 9000), no default gateway, and static routes directing cluster and service network traffic to the 10G interface. Bandwidth validation confirms the 10G links are performing as expected (7.5-9 Gbps with jumbo frames, or 2-3 Gbps with standard MTU). Traffic verification confirms node-to-node direct traffic uses the 10G interface, while cluster traffic (OVN Geneve tunnels) remains on the 1G management interface -- this is expected and will be addressed in Phase 3.

### What remains on 1G

After Phase 2, the following traffic still uses the 1G management interface:

- **Pod-to-pod communication** (OVN-Kubernetes Geneve tunnels on UDP 6081) -- Phase 3 will migrate this to 10G
- **etcd member-to-member replication** (TCP 2379-2380) -- cannot be migrated on a running cluster; stays on 1G permanently
- **API server access** (TCP 6443) -- backends bound to machine network IP at install time; stays on 1G permanently
- **SSH and console access** (TCP 22) -- stays on 1G by design for management isolation
- **Storage replication** (if applicable) -- Phase 4 will migrate this to 10G if a replication storage solution is deployed

Phase 3 will migrate pod-to-pod traffic (OVN Geneve tunnels) to the 10G network. This is the highest-volume traffic type and the primary goal of the entire migration. etcd and API server traffic will remain on 1G by design -- this is an accepted constraint documented in the introduction.

### Next steps

---

**55. Proceed to Phase 3 (OVN Tunnel Endpoint Limitation and Alternatives)**

Review Phase 3 to understand why OVN Geneve tunnel endpoints cannot be redirected to the 10G interface on OCP 4.18, what alternatives exist, and how to engage Red Hat support for a future supported migration path.

---

## Phase 3: OVN tunnel endpoint limitation and alternatives

Phase 2 established the 10G network infrastructure: every node has a configured 10G interface with static IP, correct MTU, no default gateway, and static routes. Direct node-to-node traffic (iperf3, ping) uses the 10G path. However, the highest-volume east-west traffic -- pod-to-pod communication via OVN-Kubernetes Geneve tunnels (UDP 6081) -- remains on the 1G management interface.

Research into migrating OVN Geneve tunnel endpoints to the 10G interface revealed a fundamental limitation: **there is no supported mechanism to redirect OVN tunnel traffic to a secondary NIC on OCP 4.18.** The tunnel endpoint IP (`ovn-encap-ip`) is tied to the node's InternalIP, which is the machine network IP assigned at install time. Red Hat solution 7039606 confirms they actively fixed a bug where secondary IPs were accidentally used for tunnels -- meaning the current behavior (tunnels on the primary interface) is the intended design.

Phase 3 does not migrate any traffic. Instead, it documents the limitation, validates the current pod-to-pod baseline on 1G, maps the traffic distribution across both interfaces, evaluates UDN as a partial alternative for specific workloads, records MTU values for future migration readiness, and provides a Red Hat support case template for requesting a future migration path.

---

**56. Understand why OVN tunnel endpoints cannot be redirected to the 10G interface**

OVN-Kubernetes uses Geneve encapsulation (UDP port 6081) for all pod-to-pod traffic between nodes. The tunnel endpoint IP on each node is controlled by the `external_ids:ovn-encap-ip` value in the Open vSwitch (OVS) database. This value determines which node IP address is used as the source and destination for Geneve-encapsulated packets.

Inspect the current tunnel endpoint configuration on any node:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
ovs-vsctl get Open_vSwitch . external_ids:ovn-encap-ip
```

**Expected output:**

```
"192.168.1.10"
```

This shows the node's machine network IP (1G interface) -- not the 10G interface IP. This is the IP address that OVN uses for all Geneve tunnel endpoints on this node.

Check the encapsulation type:

```bash
ovs-vsctl get Open_vSwitch . external_ids:ovn-encap-type
```

**Expected output:**

```
geneve
```

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

**Why this cannot be changed on OCP 4.18:**

1. **ovn-encap-ip is set by ovnkube-node at startup.** The ovnkube-node DaemonSet pod initializes `external_ids:ovn-encap-ip` from the node's InternalIP (the machine network IP set at install time). There is no configuration parameter to override this for standard dual-NIC scenarios.

2. **Red Hat solution 7039606 confirms this is intentional.** The solution article "Incorrect Geneve tunnel when node has a secondary interface in RHOCP 4" describes a scenario where OVN accidentally used a secondary interface IP for tunnels after a node had multiple IPs. Red Hat fixed this as a bug -- meaning the correct behavior is to always use the primary (machine network) IP for tunnel endpoints.

3. **Manual OVS changes do not persist.** While you can manually change `ovn-encap-ip` via `ovs-vsctl set`, the ovnkube-node pod reconciles OVS external_ids on restart. Any manual change would be overwritten when the pod restarts or the node reboots.

4. **No Cluster Network Operator parameter exists.** The `network.config.openshift.io/cluster` resource does not expose a field for specifying which interface OVN should use for tunnel endpoints. The `gatewayConfig` section controls pod egress routing, not tunnel encapsulation.

5. **Alternative approaches carry unacceptable risk.** Research evaluated five alternatives:

| Alternative | Feasible? | Supported? | Risk | Achieves Goal? |
|-------------|-----------|------------|------|----------------|
| User Defined Networks (UDN) | Yes (limited) | Yes | Medium | **No** -- UDN adds secondary networks, does not replace default |
| Policy-based routing on host | Possibly | **No** | **Critical** | **Uncertain** -- OVN ignores host routes |
| Change kubelet nodeIP to 10G | Yes | **Partial** | **Critical** | **Yes** -- but risks cluster instability |
| OVN transit switch config | No | N/A | N/A | **No** -- logical construct, not interface selector |
| Cluster Network Operator config | No | N/A | N/A | **No** -- no such parameter exists |

**References:**

- [Red Hat solution 7039606: Incorrect Geneve tunnel when node has a secondary interface](https://access.redhat.com/solutions/7039606) (subscription required)
- [OCPBUGS-32461: ovn-encap-ip not respected for geneve tunnels](https://issues.redhat.com/browse/OCPBUGS-32461) (fixed in OCP 4.16 -- confirms bug existed where encap-ip was incorrect)
- [Red Hat solution 6987084: OpenShift installation or SDN to OVN migration stuck where nodes have multiple interfaces](https://access.redhat.com/solutions/6987084) (subscription required)

---

**57. Validate current pod-to-pod traffic baseline on 1G interface**

Since OVN Geneve tunnel traffic remains on the 1G interface, establish a documented baseline of current pod-to-pod performance. This baseline serves two purposes: (1) it quantifies the current pod-to-pod bandwidth constraint on 1G, and (2) it provides a comparison point for future measurement if Red Hat provides a supported tunnel migration procedure.

Deploy test pods (without `hostNetwork: true`) so traffic traverses the OVN Geneve overlay on the 1G interface:

```yaml
# iperf3 server pod on first node (using pod network, NOT host network)
apiVersion: v1
kind: Pod
metadata:
  name: pod-iperf-server
  labels:
    app: pod-iperf-server
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-0   # Adjust to your node
  containers:
  - name: iperf3
    image: registry.redhat.io/rhel8/support-tools:latest
    command:
    - /bin/sh
    - -c
    - "iperf3 -s"
    ports:
    - containerPort: 5201
---
# iperf3 client pod on second node (using pod network, NOT host network)
apiVersion: v1
kind: Pod
metadata:
  name: pod-iperf-client
  labels:
    app: pod-iperf-client
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-1   # Different node from server
  containers:
  - name: iperf3
    image: registry.redhat.io/rhel8/support-tools:latest
    command:
    - /bin/sh
    - -c
    - "sleep 3600"
```

Save this as `pod-iperf-test.yaml` and apply:

```bash
oc apply -f pod-iperf-test.yaml
```

Wait for both pods to be ready:

```bash
oc wait --for=condition=Ready pod/pod-iperf-server pod/pod-iperf-client --timeout=120s
```

Get the server pod's cluster IP:

```bash
POD_SERVER_IP=$(oc get pod pod-iperf-server -o jsonpath='{.status.podIP}')
echo "Server pod IP: $POD_SERVER_IP"
```

Run the pod-to-pod bandwidth test:

```bash
oc exec pod-iperf-client -- iperf3 -c $POD_SERVER_IP -t 10
```

**Expected output (pod-to-pod over 1G Geneve tunnels):**

```
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-10.00  sec   935 MBytes   785 Mbits/sec  sender
[  5]   0.00-10.00  sec   933 MBytes   783 Mbits/sec  receiver
```

Record the baseline result:

- Pod-to-pod bandwidth (1G via Geneve): ________________ Mbps
- Date measured: ________________

This is the current pod-to-pod throughput constraint. All cross-node pod communication is limited to approximately 800 Mbps (effective throughput on a 1 Gbps link after Geneve encapsulation overhead).

Verify Geneve traffic is on the 1G interface during the test. While the iperf3 test is running (or immediately after), capture Geneve traffic:

```bash
oc debug node/<server-node>
```

Once inside the debug pod:

```bash
chroot /host
timeout 10 tcpdump -i <1g-interface-name> -nn udp port 6081 -c 20
```

**Expected output:**

```
12:34:56.123456 IP 192.168.1.11.12345 > 192.168.1.10.6081: Geneve, ...
12:34:56.234567 IP 192.168.1.10.23456 > 192.168.1.11.6081: Geneve, ...
```

Geneve packets appear between node management IPs (1G interface), confirming pod-to-pod traffic uses the 1G path.

Verify no Geneve traffic appears on the 10G interface:

```bash
timeout 10 tcpdump -i <10g-interface-name> -nn udp port 6081
```

**Expected output:**

```
0 packets captured
```

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

Clean up test pods:

```bash
oc delete pod pod-iperf-server pod-iperf-client
```

Compare this result to the Phase 2 iperf3 results (steps 47-49), which tested direct node-to-node bandwidth on 10G using hostNetwork pods. The difference shows how much bandwidth would be gained if OVN tunnel migration becomes possible in a future OCP release.

---

**58. Document current traffic distribution across 1G and 10G interfaces**

After completing Phase 2, traffic is distributed across the two interfaces as follows. This table represents the final achievable state on OCP 4.18 without OVN tunnel migration:

**Current Traffic Distribution (Phase 2 + Phase 3 Limitation Applied):**

| Traffic Type | Interface | Port/Protocol | Status | Can Be Changed? |
|--------------|-----------|---------------|--------|-----------------|
| Node-to-node direct (iperf3, ping via static routes) | **10G** | Various | Using 10G since Phase 2 | Already on 10G |
| Pod-to-pod (OVN Geneve overlay tunnels) | **1G** | UDP 6081 | Remains on 1G | **No** -- ovn-encap-ip tied to InternalIP |
| Management (SSH, node access) | **1G** | TCP 22 | Stays on 1G | By design -- accepted |
| API server (kube-apiserver) | **1G** | TCP 6443 | Stays on 1G | By design -- bound to machine network IP |
| Ingress / OpenShift routes | **1G** | TCP 80, 443 | Stays on 1G | By design -- bound to machine network IP |
| etcd replication | **1G** | TCP 2379-2380 | Stays on 1G | **No** -- cannot migrate on running cluster |
| Storage replication (if applicable) | **TBD** | Varies | Phase 4 evaluates | Depends on storage solution |

**What IS using the 10G interface:**

The static routes configured in Phase 2 direct cluster network CIDR and service network CIDR traffic through the 10G interface at the kernel routing table level. This means:

- Direct node-to-node communication using tools like `ping`, `iperf3`, `ssh` (when using 10G IP addresses) uses the 10G path
- Any application or service that explicitly targets 10G IP addresses uses the 10G path
- The 10G network infrastructure is fully operational and ready for future use

**What is NOT using the 10G interface (and why):**

- **OVN Geneve tunnels (pod-to-pod):** OVN-Kubernetes encapsulates pod traffic in Geneve packets addressed to the destination node's `ovn-encap-ip`, which is the 1G machine network IP. Even though static routes exist for the cluster CIDR via 10G, the Geneve tunnel endpoint addresses are on the 1G subnet, so tunnels use the 1G path.

- **etcd replication:** etcd members bind to the machine network IP at install time. The peer and client URLs cannot be changed on a running cluster without risking quorum loss.

- **API and Ingress backends:** The Kubernetes API server and OpenShift Ingress controller backends bind to the node's machine network IP. This binding is set at install time and cannot be changed post-install.

Verify the current distribution by checking the OVN tunnel endpoint configuration on each node:

```bash
for NODE in $(oc get nodes -o jsonpath='{.items[*].metadata.name}'); do
  echo "Node: $NODE"
  echo "  InternalIP: $(oc get node $NODE -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')"
  echo "  OVN host-cidrs: $(oc get node $NODE -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/host-cidrs}' 2>/dev/null || echo 'N/A')"
  echo "  OVN primary-ifaddr: $(oc get node $NODE -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-primary-ifaddr}' 2>/dev/null || echo 'N/A')"
  echo "---"
done
```

**Expected output:**

```
Node: master-0
  InternalIP: 192.168.1.100
  OVN host-cidrs: ["192.168.1.100/24","10.10.10.100/24"]
  OVN primary-ifaddr: {"ipv4":"192.168.1.100/24"}
---
Node: worker-0
  InternalIP: 192.168.1.10
  OVN host-cidrs: ["192.168.1.10/24","10.10.10.10/24"]
  OVN primary-ifaddr: {"ipv4":"192.168.1.10/24"}
---
```

Note that `host-cidrs` shows both 1G and 10G IPs (both are known to OVN), but `node-primary-ifaddr` shows only the 1G machine network IP. The primary interface address is what OVN uses for tunnel endpoints.

---

**59. Open Red Hat support case requesting tunnel migration capability**

Since no supported day-2 procedure exists in public documentation for redirecting OVN Geneve tunnel endpoints to a secondary NIC, open a Red Hat support case to request guidance and submit a Request for Enhancement (RFE).

**Support case subject line:**

```
Supported procedure to migrate OVN-Kubernetes Geneve tunnel endpoints to secondary NIC on OCP 4.18 bare metal
```

**Support case description template:**

```
Environment:
- OpenShift Container Platform 4.18, bare metal
- OVN-Kubernetes CNI (default)
- Dual-NIC configuration: 1G management + 10G dedicated east-west traffic
- 10G NIC configured via NMState NNCP with static IP, static routes, no default gateway
- All nodes have 10G connectivity validated (ping, iperf3)

Current state:
- OVN Geneve tunnel endpoints (ovn-encap-ip) are bound to node InternalIP
  on the 1G machine network interface
- Direct node-to-node traffic uses the 10G interface via static routes
- Pod-to-pod traffic (Geneve UDP 6081) remains on the 1G interface

Request:
1. Is there a supported day-2 procedure to change OVN Geneve tunnel
   endpoint IPs from the 1G machine network IP to the 10G secondary
   NIC IP on OCP 4.18?

2. We found Red Hat solution 7039606 ("Incorrect Geneve tunnel when
   node has a secondary interface in RHOCP 4") which describes fixing
   a bug where secondary IPs were used. Does this mean OVN tunnel
   endpoint redirection to secondary NIC is intentionally unsupported?

3. If no supported procedure exists today, can an RFE (Request for
   Enhancement) be filed for configurable OVN tunnel endpoint interface
   selection in a future OCP release?

4. If tunnel endpoint migration is not feasible, is User Defined
   Networks (UDN) with localnet topology a recommended partial
   alternative for routing specific workload traffic via 10G?

5. Can tunnel endpoint migration be done node-by-node (canary approach)
   or would it require a cluster-wide simultaneous change?

References:
- Red Hat solution 7039606
- Red Hat solution 6987084 (multi-interface OVN issues)
- OCPBUGS-32461 (ovn-encap-ip not respected for geneve tunnels)
```

**How to open the support case:**

1. Log in to [Red Hat Customer Portal](https://access.redhat.com/support/cases/#/case/new)
2. Select severity based on business impact (Severity 3 for guidance requests)
3. Product: OpenShift Container Platform
4. Version: 4.18
5. Paste the description template above, adjusting environment details to match your cluster

**Record the support case details:**

- Case number: ________________
- Date opened: ________________
- Red Hat response summary: ________________
- Action items from Red Hat: ________________

Public documentation does not cover this use case, so a support case is the only path to an officially supported procedure. The case also creates an RFE record that may influence future OCP releases.

---

**60. Evaluate User Defined Networks (UDN) as partial alternative for specific workloads**

While UDN cannot replace the default OVN-Kubernetes cluster network, it can provide a secondary network on the 10G interface for specific high-bandwidth workloads. This is a partial alternative -- not a solution to the tunnel migration limitation.

**What UDN provides:**

- **UserDefinedNetwork (UDN):** Namespace-scoped additional networks that pods can attach to alongside the default cluster network
- **ClusterUserDefinedNetwork (CUDN):** Cluster-scoped networks spanning multiple namespaces
- **Localnet topology:** Connects pods directly to the physical 10G network via an OVS bridge, bypassing Geneve encapsulation entirely

**What UDN does NOT provide:**

- Does **NOT** redirect default cluster network (OVN overlay) traffic to 10G
- Does **NOT** transparently migrate existing pods -- pods must be recreated with secondary network annotations
- Does **NOT** move all pod-to-pod traffic to 10G -- only specifically annotated pods on the UDN network use 10G

**When UDN localnet makes sense:**

Consider UDN with localnet topology if you have specific workloads that:

- Require high-bandwidth pod-to-pod communication (e.g., distributed database clusters, AI/ML training jobs, large data transfers between pods)
- Can tolerate being redesigned to use a secondary network interface
- Do not need to communicate with pods on the default cluster network at high bandwidth

**Example use case: High-bandwidth storage pods**

A set of storage or database pods that replicate data between each other could use a UDN localnet network on the 10G interface for replication traffic, while still using the default cluster network (1G) for client-facing traffic.

**UDN localnet conceptual example:**

```yaml
apiVersion: k8s.ovn.org/v1
kind: UserDefinedNetwork
metadata:
  name: high-bandwidth-net
  namespace: storage-workloads
spec:
  topology: Localnet              # Direct connection to physical network
  layer2:
    role: Secondary               # Additional network, not primary
    subnets:
      - cidr: 10.10.10.0/24       # Matches 10G subnet
    joinSubnets:
      - cidr: 100.65.0.0/16
```

> **Note:** This is a conceptual example only. Localnet topology for UDN is GA in OCP 4.19+ and Tech Preview in OCP 4.18. Implementing this requires additional physical network configuration (VLAN, OVS bridge mapping) and is beyond the scope of this runbook. Consult the [OCP 4.18 User Defined Networks documentation](https://docs.okd.io/4.18/networking/multiple_networks/primary_networks/about-user-defined-networks.html) for detailed implementation steps.

**Decision: Should you implement UDN localnet?**

| Scenario | Recommendation |
|----------|---------------|
| All pod-to-pod traffic needs 10G | UDN will **NOT** help -- wait for Red Hat support case guidance |
| Specific workloads need 10G bandwidth | UDN localnet **may** help -- evaluate per-workload |
| No specific high-bandwidth workloads identified | **Skip** UDN -- the 10G infrastructure is ready if needed later |

---

**61. Document MTU considerations for future tunnel migration**

If Red Hat provides a supported procedure for migrating OVN Geneve tunnel endpoints to the 10G interface in a future OCP release, MTU compatibility must be verified before migration. Document these values now for future reference.

Check the cluster network MTU (immutable -- set at install time):

```bash
oc get network.config.openshift.io cluster -o jsonpath='{.status.clusterNetworkMTU}'
```

**Expected output:**

```
1400
```

Check the 10G interface MTU on any node:

```bash
oc debug node/<any-node>
```

Once inside the debug pod:

```bash
chroot /host
ip link show <10g-interface-name> | grep mtu
```

**Expected output:**

```
3: ens1f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 ...
```

Exit the debug pod:

```bash
exit   # leave chroot
exit   # leave debug pod
```

**MTU compatibility check:**

OVN-Kubernetes Geneve encapsulation adds approximately 100 bytes of overhead per packet (50-byte Geneve header + IP + UDP headers). The cluster network MTU must be less than or equal to the physical interface MTU minus 100 bytes.

| 10G Interface MTU | Geneve Overhead | Maximum Cluster MTU | Your Cluster MTU | Compatible? |
|-------------------|----------------|---------------------|-----------------|-------------|
| 1500 | 100 bytes | 1400 | ____________ | ____________ |
| 9000 (jumbo) | 100 bytes | 8900 | ____________ | ____________ |

Record MTU values for future reference:

- Cluster network MTU: ________________
- 10G interface MTU: ________________
- Maximum supported cluster MTU for 10G: ________________ (10G MTU minus 100)
- Compatible: [ ] Yes [ ] No

**If MTU is NOT compatible:**

The cluster network MTU is **immutable after installation**. It cannot be changed without reinstalling the cluster. If your cluster MTU exceeds what the 10G interface can support with Geneve overhead:

- **If 10G MTU is 1500 and cluster MTU is 1400:** Compatible. Standard configuration.
- **If 10G MTU is 9000 and cluster MTU is 1400:** Compatible. The 10G interface supports larger frames than needed.
- **If 10G MTU is 1500 and cluster MTU is 1500:** **NOT compatible.** Geneve overhead would require 1600 byte physical frames, which 1500 MTU cannot carry. This would cause packet fragmentation or drops for maximum-size pod packets.

**Mitigation for incompatible MTU:**

If MTU is incompatible, you have two options when tunnel migration becomes available:

1. **Reduce the 10G interface MTU** to match the required physical MTU (not practical if already at 1500)
2. **Accept that fragmentation will occur** for maximum-size packets (performance impact)
3. **Reinstall the cluster** with a cluster MTU that accounts for the 10G interface MTU and Geneve overhead

Documenting these values now lets you quickly assess readiness if Red Hat provides a supported migration procedure later. Cluster MTU cannot be changed post-install, so an incompatibility discovered at migration time would block the migration entirely.

---

### Phase 3 completion criteria

**Phase 3: OVN Tunnel Endpoint Limitation Documentation Complete**

Phase 3 scope was adjusted from implementation to documentation after research confirmed no supported tunnel migration mechanism exists for OCP 4.18. Verify all items below are checked:

**Understanding:**

- [ ] Reviewed why OVN Geneve tunnel endpoints are tied to node InternalIP (step 56)
- [ ] Confirmed ovn-encap-ip shows 1G machine network IP on all nodes (step 56)
- [ ] Understand that Red Hat solution 7039606 confirms current behavior is intentional (step 56)

**Baseline:**

- [ ] Pod-to-pod bandwidth baseline measured on 1G Geneve path (step 57)
- [ ] Geneve traffic confirmed on 1G interface via tcpdump (step 57)
- [ ] Geneve traffic confirmed NOT on 10G interface via tcpdump (step 57)

**Traffic Distribution:**

- [ ] Current traffic distribution table reviewed and understood (step 58)
- [ ] OVN node annotations inspected on all nodes (step 58)
- [ ] Accept that pod-to-pod traffic remains on 1G until Red Hat provides supported migration

**Support Engagement:**

- [ ] Red Hat support case opened with description template (step 59)
- [ ] Support case number and date recorded (step 59)

**Alternatives:**

- [ ] UDN localnet evaluated for specific workload applicability (step 60)
- [ ] Decision recorded: implement UDN localnet or skip (step 60)

**Future Readiness:**

- [ ] Cluster network MTU documented (step 61)
- [ ] 10G interface MTU documented (step 61)
- [ ] MTU compatibility for future tunnel migration confirmed or documented as incompatible (step 61)

> **Note:** Phase 3 is complete when all items above are checked. The 10G infrastructure from Phase 2 remains fully operational and ready for immediate use if Red Hat provides a supported tunnel migration procedure. Proceed to Phase 4 to evaluate storage traffic separation.

---

### What was accomplished

Phase 3 documented the OVN tunnel endpoint limitation on OCP 4.18. OVN-Kubernetes ties Geneve tunnel endpoints to the node's InternalIP by design, and no supported day-2 procedure exists to redirect them. This phase established a pod-to-pod bandwidth baseline on 1G, mapped the traffic distribution across both interfaces, evaluated UDN localnet as a partial alternative, recorded MTU values for future readiness, and provided a Red Hat support case template requesting a migration path.

### Path forward

The recommended path forward depends on Red Hat's support case response:

| Red Hat Response | Action |
|------------------|--------|
| Supported procedure provided | Return to Phase 3, implement migration following Red Hat guidance |
| Confirm no procedure exists, RFE filed | Accept current state; use UDN localnet for specific high-bandwidth workloads if needed |
| Suggest cluster reinstall with 10G as machine network | Evaluate business case for reinstall vs accepting 1G for pod-to-pod traffic |

Regardless of Red Hat's response, the 10G network infrastructure from Phase 2 is in place and operational. Proceed to Phase 4 (Storage Separation Guide) to evaluate whether storage replication traffic can be moved to the 10G interface independently of OVN tunnel migration.

---

## Phase 4: Storage network separation

Phase 3 confirmed that OVN-Kubernetes Geneve tunnel endpoints cannot be redirected to the 10G interface on OCP 4.18. However, storage replication traffic is a separate concern. OpenShift Data Foundation (ODF), which uses Ceph as its storage backend, supports dedicated networks for OSD replication traffic via Multus NetworkAttachmentDefinitions. Unlike OVN tunnel endpoints, Ceph's cluster network is configurable at ODF deployment time through the StorageCluster custom resource.

Storage replication is where 10G actually pays off on OCP 4.18. Configuring the Ceph cluster network to use the 10G interface routes OSD replication traffic (3x data replication, heartbeat, recovery) over the 10G link instead of 1G.

**ODF/Ceph network architecture:**

ODF separates storage traffic into two logical networks following Ceph's architecture:

- **Public network** (client traffic): Application pods read/write to Ceph via MON, MGR, and OSD public endpoints. This traffic uses the default pod network (OVN on 1G) and is typically low-volume compared to replication.
- **Cluster network** (replication traffic): OSD-to-OSD replication (every write is replicated to 2 additional OSDs by default), heartbeat, and recovery/rebalancing. This is the bandwidth-intensive path -- replication traffic easily dwarfs client traffic.

```
+------------------------------------------------------------+
|                    Application Pods                         |
|              (PVCs, Object Storage clients)                 |
+------------------------+-----------------------------------+
                         | Client Storage Traffic
                         | (Read/Write to Ceph)
                         v
+------------------------------------------------------------+
|              PUBLIC NETWORK (pod network / 1G)              |
|         RBD clients --> MON/MGR --> OSD public endpoint     |
+------------------------------------------------------------+

+------------------------------------------------------------+
|            CLUSTER NETWORK (10G interface)                  |
|      OSD <--replication--> OSD (3x copies of data)         |
|      OSD <--heartbeat----> OSD                             |
|      OSD <--recovery-----> OSD (rebalancing)               |
+------------------------------------------------------------+
```

**Fresh install approach:** The customer has ODF deployed but is willing to reinstall it fresh with the 10G cluster network configured from day 1. This is the recommended approach because Rook/Ceph documentation explicitly states that changing network configuration after deployment is NOT supported and will result in a non-functioning cluster. The fresh install approach eliminates migration complexity entirely.

**Single network configuration (cluster only):** This guide configures only the cluster network selector on the 10G interface. Client traffic continues to use the default pod network (OVN on 1G). This focuses the 10G bandwidth on the performance bottleneck (replication) and keeps the configuration simple.

Phase 4 checks whether ODF is deployed, creates a Multus NetworkAttachmentDefinition on the 10G interface, configures the StorageCluster CR to route OSD replication through it, and validates the result with tcpdump and iperf3. It does not cover full ODF installation/uninstallation (assumes operator familiarity), does not configure the public network on a separate Multus interface, and does not migrate an existing ODF deployment's network settings (fresh install is required).

Before starting, confirm that Phase 2 is complete (10G interface on all nodes), Phase 3 documentation is done, all nodes share the same 10G interface name (e.g., `ens224`), and -- if ODF is currently deployed -- you have a plan for data migration or accept data loss during reinstall.

---

**62. Determine if OpenShift Data Foundation (ODF) is deployed**

Check whether a StorageCluster exists in the openshift-storage namespace:

```bash
oc get storagecluster -n openshift-storage
```

**Expected output (ODF deployed):**

```
NAME                 AGE     PHASE   EXTERNAL   CREATED AT             VERSION
ocs-storagecluster   120d    Ready              2025-10-25T10:30:00Z   4.18.0
```

If the StorageCluster is present and in `Ready` phase, ODF is deployed and storage network separation applies. Continue to step 63.

**Expected output (ODF NOT deployed):**

```
No resources found in openshift-storage namespace.
```

Or:

```
error: the server doesn't have a resource type "storagecluster"
```

If no StorageCluster exists or the openshift-storage namespace does not exist, ODF is not deployed. **Skip to step 67** for the "not applicable" documentation.

Also verify OSD pods are running (their replication traffic is what moves to 10G):

```bash
oc get pods -n openshift-storage -l app=rook-ceph-osd -o wide
```

**Expected output:**

```
NAME                               READY   STATUS    RESTARTS   AGE    IP             NODE       ...
rook-ceph-osd-0-7f6d9b5c4-x2k8j   2/2     Running   0          120d   10.128.2.15    worker-1   ...
rook-ceph-osd-1-8a4e6c3d5-m9n1p   2/2     Running   0          120d   10.128.3.22    worker-2   ...
rook-ceph-osd-2-5b7f8d2e6-k4j7q   2/2     Running   0          120d   10.128.1.18    worker-3   ...
```

Note the NODE column -- these are the nodes where OSD replication traffic flows. All of these nodes must have the 10G interface configured (Phase 2).

If ODF is not deployed, there is no storage replication traffic to separate. Skip to step 67.

---

**63. Create Multus NetworkAttachmentDefinition for ODF cluster network**

Before reinstalling ODF with network configuration, the Multus NetworkAttachmentDefinition (NAD) must exist in the `openshift-storage` namespace. The NAD tells Multus how to attach the 10G physical interface to ODF storage pods.

Create a file named `ocs-cluster-nad.yaml` with the following content:

```yaml
# NetworkAttachmentDefinition for ODF cluster network (OSD replication traffic)
# This NAD attaches the 10G physical interface to ODF pods via macvlan
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: ocs-cluster                # Name referenced by StorageCluster CR
  namespace: openshift-storage     # Must be in the ODF namespace
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "macvlan",
      "master": "ens224",
      "mode": "bridge",
      "ipam": {
        "type": "whereabouts",
        "range": "10.10.10.0/24"
      }
    }
```

**Field-by-field explanation:**

| Field | Value | Purpose |
|-------|-------|---------|
| `cniVersion` | `0.3.1` | CNI specification version; 0.3.1 is the standard for OCP 4.18 |
| `type` | `macvlan` | Layer 2 virtualization; pods get their own MAC address on the physical network segment |
| `master` | `ens224` | Physical 10G interface name on worker nodes (must match across ALL storage nodes -- verify from Phase 2 NNCP) |
| `mode` | `bridge` | Allows pod-to-pod communication on the same host; required for OSD pods on the same node |
| `ipam.type` | `whereabouts` | Only supported IPAM for ODF Multus networks; provides cluster-wide IP coordination to prevent conflicts |
| `ipam.range` | `10.10.10.0/24` | IP subnet for cluster network; matches the 10G interface subnet from Phase 2 |

**Constraints:**

- The `master` interface name must be identical on all nodes hosting OSD pods. If your nodes have different interface names, resolve this with NMState NNCP before proceeding.
- The `namespace` must be `openshift-storage` (where ODF pods run). A NAD in any other namespace will not be visible to ODF.
- The `ipam.range` should match the 10G subnet configured in Phase 2. Whereabouts will automatically allocate IPs from this range and prevent conflicts.

Ensure the `openshift-storage` namespace exists before creating the NAD:

```bash
oc get namespace openshift-storage
```

If the namespace does not exist (because ODF was fully uninstalled), create it:

```bash
oc create namespace openshift-storage
```

Apply the NetworkAttachmentDefinition:

```bash
oc create -f ocs-cluster-nad.yaml
```

**Expected output:**

```
networkattachmentdefinition.k8s.cni.cncf.io/ocs-cluster created
```

Verify the NAD was created:

```bash
oc get network-attachment-definitions -n openshift-storage
```

**Expected output:**

```
NAME          AGE
ocs-cluster   5s
```

The NAD must exist before the StorageCluster CR references it. If the StorageCluster is created first and points to a non-existent NAD, the Rook operator will wait indefinitely and OSD pods will not start.

---

**64. Configure StorageCluster CR with Multus network provider**

When installing (or reinstalling) ODF, the StorageCluster custom resource needs a network configuration block telling the Rook operator to use Multus for the cluster network.

The relevant section of the StorageCluster YAML is the `spec.network` block. Add this to your StorageCluster manifest before creating it:

```yaml
# StorageCluster network configuration excerpt
# Add this under spec: in your StorageCluster manifest
spec:
  network:
    ipFamily: IPv4                 # IP version for Ceph network (IPv4 for this deployment)
    provider: multus               # Tells Rook to use Multus CNI for network attachment
    selectors:
      # Cluster network: OSD-to-OSD replication traffic flows here (10G interface)
      # Format: <namespace>/<nad-name>
      cluster: openshift-storage/ocs-cluster
      # Public network: NOT specified -- client traffic uses default pod network (OVN on 1G)
      # Uncomment below ONLY if you need client traffic on a separate Multus network:
      # public: openshift-storage/ocs-public
```

**A complete minimal StorageCluster example with network configuration:**

```yaml
apiVersion: ocs.openshift.io/v1
kind: StorageCluster
metadata:
  name: ocs-storagecluster
  namespace: openshift-storage
spec:
  network:
    ipFamily: IPv4
    provider: multus
    selectors:
      cluster: openshift-storage/ocs-cluster   # 10G interface for replication
  manageNodes: false
  monDataDirHostPath: /var/lib/rook
  storageDeviceSets:
    - name: ocs-deviceset
      count: 3                     # One OSD set per storage node
      replica: 1
      dataPVCTemplate:
        spec:
          storageClassName: localblock   # From Local Storage Operator
          accessModes:
            - ReadWriteOnce
          volumeMode: Block
          resources:
            requests:
              storage: 500Gi       # Size per OSD -- adjust to your disk size
      portable: false              # OSDs are tied to specific nodes (bare metal)
```

**Field-by-field explanation for network section:**

| Field | Value | Purpose |
|-------|-------|---------|
| `network.ipFamily` | `IPv4` | IP protocol family for Ceph daemons; use IPv4 unless your cluster is IPv6 |
| `network.provider` | `multus` | Instructs the Rook operator to attach Multus NADs to storage pods instead of using the default pod network |
| `network.selectors.cluster` | `openshift-storage/ocs-cluster` | References the NAD created in step 63; format is `<namespace>/<nad-name>` |

**Network behavior after configuration:**

- OSD pods attach to both the default pod network AND the 10G cluster network via Multus
- OSD replication traffic (TCP ports 6800-7300) flows over the 10G interface (cluster network)
- Client traffic (application reads/writes to Ceph) flows over the default pod network (OVN on 1G)
- MON, MGR, and RGW pods use only the public/pod network (they do not handle replication traffic)

**Prerequisites before creating the StorageCluster:**

1. NetworkAttachmentDefinition `ocs-cluster` exists in `openshift-storage` namespace (step 63)
2. Local Storage Operator is installed and LocalVolumeSet/LocalVolume resources are configured
3. ODF Operator is installed via OperatorHub
4. If reinstalling: previous StorageCluster and associated PVCs have been fully removed

> **Note:** This guide focuses on the network configuration only. The full ODF installation procedure (operator subscriptions, Local Storage Operator setup, disk preparation) is documented in Red Hat's "Deploying OpenShift Data Foundation using bare metal infrastructure" guide. Adjust the `storageDeviceSets` section to match your specific hardware and disk layout.

Create the StorageCluster:

```bash
oc create -f storagecluster.yaml
```

**Expected output:**

```
storagecluster.ocs.openshift.io/ocs-storagecluster created
```

Monitor ODF deployment progress:

```bash
oc get storagecluster -n openshift-storage -w
```

Wait for the `PHASE` to reach `Ready` (this may take 10-15 minutes):

```
NAME                 AGE    PHASE          EXTERNAL   CREATED AT             VERSION
ocs-storagecluster   30s    Progressing               2026-02-22T10:30:00Z   4.18.0
ocs-storagecluster   5m     Progressing               2026-02-22T10:30:00Z   4.18.0
ocs-storagecluster   12m    Ready                     2026-02-22T10:30:00Z   4.18.0
```

Press Ctrl+C once `Ready` appears. If the phase stays in `Progressing` for more than 20 minutes, check OSD pod events:

```bash
oc get events -n openshift-storage --sort-by='.lastTimestamp' | tail -20
```

---

### Rollback: Reverting ODF network configuration

If OSD pods fail to start, Ceph health is degraded, or network configuration needs to be reverted, follow this rollback procedure. **This procedure removes the entire ODF deployment** because Ceph does not support changing network configuration on a running cluster.

> **Warning:** This rollback will destroy all data stored in ODF. Ensure application data is backed up or migrated before proceeding. This is expected for a fresh install approach where the previous ODF deployment was already removed.

---

**R1. Delete all PVCs using ODF storage classes**

Before removing the StorageCluster, delete all PersistentVolumeClaims that use ODF-backed storage classes. The uninstaller will block indefinitely if PVCs still reference ODF storage.

List PVCs using ODF storage classes:

```bash
oc get pvc --all-namespaces -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,STORAGECLASS:.spec.storageClassName' | grep -E 'ocs-storagecluster|openshift-storage'
```

Delete each PVC listed (adjust namespace and name for your environment):

```bash
oc delete pvc <pvc-name> -n <namespace>
```

The ODF uninstaller waits for all PVCs to be deleted before removing the storage cluster. If applications still hold PVCs, `oc delete storagecluster` will hang indefinitely.

---

**R2. Delete the StorageCluster**

Remove the StorageCluster custom resource:

```bash
oc delete storagecluster ocs-storagecluster -n openshift-storage
```

This triggers the ODF uninstall process. Wait for completion (may take 5-10 minutes):

```bash
oc get pods -n openshift-storage -w
```

Wait until all OSD, MON, and MGR pods are terminated. Press Ctrl+C when only the ODF operator pods remain.

---

**R3. Delete the NetworkAttachmentDefinition**

Remove the cluster network NAD:

```bash
oc delete networkattachmentdefinition ocs-cluster -n openshift-storage
```

**Expected output:**

```
networkattachmentdefinition.k8s.cni.cncf.io "ocs-cluster" deleted
```

---

**R4. Verify cluster network reverted to pod network**

After rollback, verify that no Multus network attachments remain for ODF:

```bash
oc get network-attachment-definitions -n openshift-storage
```

**Expected output:**

```
No resources found in openshift-storage namespace.
```

Verify no OSD pods are running:

```bash
oc get pods -n openshift-storage -l app=rook-ceph-osd
```

**Expected output:**

```
No resources found in openshift-storage namespace.
```

At this point, ODF has been fully removed. You can reinstall ODF without Multus network configuration (all traffic on pod network) or re-create the NAD (step 63) and reinstall with the corrected configuration.

Orphaned Ceph data on disks may need manual cleanup with `wipefs -a /dev/<disk>` or `sgdisk --zap-all /dev/<disk>` before reinstalling ODF.

---

**65. Validate OSD replication traffic on 10G with tcpdump**

After ODF is deployed with the Multus cluster network, verify that OSD replication traffic actually flows over the 10G interface and not the 1G management interface.

Identify which nodes host OSD pods:

```bash
oc get pods -n openshift-storage -l app=rook-ceph-osd -o wide
```

**Expected output:**

```
NAME                               READY   STATUS    RESTARTS   AGE   IP             NODE       ...
rook-ceph-osd-0-7f6d9b5c4-x2k8j   2/2     Running   0          10m   10.128.2.15    worker-1   ...
rook-ceph-osd-1-8a4e6c3d5-m9n1p   2/2     Running   0          10m   10.128.3.22    worker-2   ...
rook-ceph-osd-2-5b7f8d2e6-k4j7q   2/2     Running   0          10m   10.128.1.18    worker-3   ...
```

SSH to one of the OSD nodes (e.g., worker-1):

```bash
ssh core@<worker-1-management-ip>
```

**Step 1: Confirm the 10G interface has a Multus-assigned IP from the cluster network range:**

```bash
ip addr show ens224
```

**Expected output:**

```
3: ens224: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:50:56:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.51/24 brd 10.10.10.255 scope global ens224
       valid_lft forever preferred_lft forever
```

Verify the IP is in the 10.10.10.0/24 range (the cluster network IPAM range from the NAD).

**Step 2: Capture OSD replication traffic on the 10G interface:**

Ceph OSD daemons communicate on TCP ports 6800-7300 for replication, heartbeat, and recovery. Capture traffic on the 10G interface to confirm replication flows here:

```bash
sudo tcpdump -i ens224 -nn 'tcp portrange 6800-7300' -c 100
```

**Expected output (traffic present -- success):**

```
14:32:15.123456 IP 10.10.10.51.6802 > 10.10.10.52.6800: Flags [P.], seq 1:8193, ack 1, win 512, length 8192
14:32:15.123789 IP 10.10.10.52.6803 > 10.10.10.51.6801: Flags [.], ack 8193, win 1024
14:32:15.124012 IP 10.10.10.51.6804 > 10.10.10.53.6800: Flags [P.], seq 1:4097, ack 1, win 512, length 4096
...
100 packets captured
```

Key indicators of success:

- Source and destination IPs are in the 10.10.10.0/24 range (10G subnet)
- Ports are in the 6800-7300 range (OSD daemon ports)
- Packet sizes show actual data transfer (not just handshakes)

If tcpdump shows no traffic after 60 seconds, generate some storage I/O to trigger replication:

```bash
# From a separate terminal on the cluster (not the SSH session)
oc run io-test --image=busybox --restart=Never -- sh -c "dd if=/dev/urandom of=/tmp/testfile bs=1M count=100"
# Note: This only works if a PVC backed by ODF is mounted. For a quick test,
# create a PVC and pod that writes data:
```

**Step 3: Verify NO OSD replication traffic on the 1G interface:**

```bash
sudo tcpdump -i ens192 -nn 'tcp portrange 6800-7300' -c 10 -W 1 -G 30
```

**Expected output (no traffic -- success):**

```
tcpdump: listening on ens192, link-type EN10MB (Ethernet), snapshot length 262144 bytes
0 packets captured
0 packets received by filter
```

The `-G 30` flag sets a 30-second rotation timer. If no packets are captured within 30 seconds, this confirms that OSD replication traffic is NOT flowing on the 1G interface.

If you DO see OSD traffic on the 1G interface (ports 6800-7300 with non-10G IPs), the Multus cluster network is not properly configured. Check:

- NAD `master` field matches the actual 10G interface name on this node
- StorageCluster `network.selectors.cluster` matches the NAD namespace/name exactly
- OSD pods were restarted after the StorageCluster was created with network config

**Step 4: Exit SSH session:**

```bash
exit
```

tcpdump gives packet-level proof that traffic flows on the correct interface. Configuration alone does not confirm that Multus, macvlan, whereabouts, Rook, and Ceph all interacted correctly.

---

**66. Test bandwidth between OSD nodes with iperf3**

After confirming traffic flows on the correct interface (step 65), validate that the 10G link delivers near-line-rate performance for storage replication. Deploy iperf3 pods with `hostNetwork: true` to test the 10G interface directly, bypassing OVN.

**Step 1: Deploy iperf3 server on the first OSD node.**

Create a file named `iperf3-server-osd.yaml`:

```yaml
# iperf3 server pod for storage network bandwidth testing
# hostNetwork: true to test the 10G interface directly, bypassing OVN
apiVersion: v1
kind: Pod
metadata:
  name: iperf3-server
  namespace: openshift-storage
  labels:
    app: iperf3-storage-test
spec:
  hostNetwork: true                # CRITICAL: Use host networking to access 10G interface directly
  nodeSelector:
    kubernetes.io/hostname: worker-1   # Replace with actual OSD node hostname
  containers:
  - name: iperf3
    image: networkstatic/iperf3:latest
    command: ["iperf3", "-s", "-p", "5201"]   # Start iperf3 in server mode on port 5201
    ports:
    - containerPort: 5201
      hostPort: 5201
      protocol: TCP
  restartPolicy: Never
```

Deploy the server:

```bash
oc create -f iperf3-server-osd.yaml
```

Wait for the server pod to be running:

```bash
oc get pod -n openshift-storage iperf3-server -w
```

Wait until STATUS shows `Running`, then press Ctrl+C.

**Step 2: Deploy iperf3 client on the second OSD node.**

Create a file named `iperf3-client-osd.yaml`:

```yaml
# iperf3 client pod targeting the 10G IP of the server node
# Tests actual 10G bandwidth available for OSD replication
apiVersion: v1
kind: Pod
metadata:
  name: iperf3-client
  namespace: openshift-storage
  labels:
    app: iperf3-storage-test
spec:
  hostNetwork: true
  nodeSelector:
    kubernetes.io/hostname: worker-2   # Replace with actual second OSD node hostname
  containers:
  - name: iperf3
    image: networkstatic/iperf3:latest
    command:
    - iperf3
    - "-c"
    - "10.10.10.51"     # 10G IP of worker-1 (iperf3 server) -- replace with actual IP
    - "-t"
    - "30"              # Test duration: 30 seconds
    - "-P"
    - "4"               # Parallel streams: 4 (saturates 10G link)
    - "-i"
    - "5"               # Report interval: every 5 seconds
  restartPolicy: Never
```

Deploy the client (this starts the bandwidth test immediately):

```bash
oc create -f iperf3-client-osd.yaml
```

**Step 3: View test results:**

```bash
oc logs -n openshift-storage iperf3-client
```

**Expected output (10G performance -- success):**

```
Connecting to host 10.10.10.51, port 5201
[  5] local 10.10.10.52 port 45678 connected to 10.10.10.51 port 5201
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-5.00   sec  5.82 GBytes  9.99 Gbits/sec    0             sender
[  5]   5.00-10.00  sec  5.81 GBytes  9.98 Gbits/sec    0             sender
[  5]  10.00-15.00  sec  5.80 GBytes  9.97 Gbits/sec    0             sender
[  5]  15.00-20.00  sec  5.82 GBytes  9.99 Gbits/sec    0             sender
[  5]  20.00-25.00  sec  5.81 GBytes  9.98 Gbits/sec    0             sender
[  5]  25.00-30.00  sec  5.80 GBytes  9.97 Gbits/sec    0             sender
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-30.00  sec  34.9 GBytes  9.98 Gbits/sec    0             sender
[SUM]   0.00-30.00  sec  34.9 GBytes  9.98 Gbits/sec                  receiver
```

**Success criteria:**

| Metric | Expected | Action if Not Met |
|--------|----------|-------------------|
| Bitrate | 8-9.5 Gbits/sec or higher | Check for network congestion, MTU mismatch, or cable issues |
| Retr (retransmissions) | 0 or very low (< 10) | High retransmissions indicate packet loss -- check switch port errors |
| Consistency | Stable across all intervals | Large variation indicates shared bandwidth or congestion |

**If bandwidth is significantly below 8 Gbits/sec:**

- Verify the iperf3 client is targeting the 10G IP (10.10.10.x), not the 1G management IP
- Check for MTU mismatch: `ip link show ens224` on both nodes should show the same MTU
- Check switch port statistics for errors or drops
- Ensure no other heavy traffic on the 10G interface during the test

**Step 4: Clean up test pods:**

```bash
oc delete pod -n openshift-storage iperf3-server iperf3-client
```

**Expected output:**

```
pod "iperf3-server" deleted
pod "iperf3-client" deleted
```

---

**67. Document ODF not applicable scenario**

If step 62 determined that ODF is not deployed on your cluster, storage network separation is not applicable. Document this finding and proceed to Phase 5.

**Record this result:**

```
Storage Network Separation: NOT APPLICABLE

Reason: No OpenShift Data Foundation (ODF) StorageCluster detected in the
openshift-storage namespace. There is no storage replication traffic to
separate onto the 10G interface.

If ODF is deployed in the future, return to Phase 4 step 62 and follow
steps 63-66 to configure OSD replication traffic on the 10G interface.
```

**If using a different storage solution (not ODF):**

Other storage solutions (Portworx, external SAN/NAS, hostPath) may or may not support dedicated replication networks. This guide covers ODF/Ceph only. For other storage solutions:

| Storage Solution | Replication Network Support | Action |
|------------------|----------------------------|--------|
| ODF/Ceph | Yes -- Multus NetworkAttachmentDefinition | Follow steps 63-66 |
| Portworx | Yes -- separate data interface configurable | Consult Portworx documentation for network configuration |
| External SAN/NAS (e.g., NetApp, Pure Storage) | N/A -- replication handled by external array | No action needed; storage traffic is external to OCP |
| hostPath / local-path-provisioner | No replication | No action needed; no replication traffic exists |
| NFS (in-cluster or external) | No configurable replication network | No action needed; NFS traffic uses standard pod networking |

---

### Phase 4 completion criteria

**Phase 4: Storage Network Separation Complete**

Verify all applicable items below are checked. If ODF is not deployed, only the first item applies.

**ODF Detection:**

- [ ] Checked for StorageCluster in openshift-storage namespace (step 62)
- [ ] Documented result: ODF deployed / ODF not deployed

**If ODF IS deployed (steps 63-66):**

**Network Configuration:**

- [ ] NetworkAttachmentDefinition `ocs-cluster` created in `openshift-storage` namespace (step 63)
- [ ] NAD references correct 10G interface name matching Phase 2 NNCP (step 63)
- [ ] NAD uses whereabouts IPAM with 10G subnet range (step 63)
- [ ] StorageCluster CR includes `network.provider: multus` (step 64)
- [ ] StorageCluster CR includes `network.selectors.cluster: openshift-storage/ocs-cluster` (step 64)
- [ ] StorageCluster reached `Ready` phase (step 64)

**Validation:**

- [ ] OSD replication traffic (TCP 6800-7300) observed on 10G interface via tcpdump (step 65)
- [ ] Source/destination IPs in tcpdump match 10G subnet (10.10.10.0/24) (step 65)
- [ ] No OSD replication traffic observed on 1G interface (step 65)
- [ ] iperf3 bandwidth between OSD nodes shows 8-9.5+ Gbits/sec on 10G (step 66)
- [ ] iperf3 shows 0 or minimal retransmissions (step 66)
- [ ] iperf3 test pods cleaned up (step 66)

**If ODF is NOT deployed (step 67):**

- [ ] Documented "not applicable" with reason (step 67)
- [ ] Noted that Phase 4 can be revisited if ODF is deployed in the future (step 67)

> **Note:** Phase 4 is complete when all applicable items above are checked. The 10G interface now carries OSD replication traffic, which is the most bandwidth-intensive storage operation. Combined with Phase 2 (10G node-to-node connectivity), this maximizes the use of the 10G infrastructure on OCP 4.18. Proceed to Phase 5 for final runbook assembly and topology documentation.

---

### What was accomplished

Phase 4 configured ODF to route OSD replication traffic over the 10G interface using a Multus NetworkAttachmentDefinition (macvlan + whereabouts IPAM) and the StorageCluster CR's `network.selectors.cluster` field. tcpdump confirmed replication packets on 10G and their absence on 1G, and iperf3 confirmed near-line-rate throughput between OSD nodes. Rollback procedures and a "not applicable" path for clusters without ODF are included.

**Traffic distribution after Phase 4:**

| Traffic Type | Interface | Speed | Notes |
|-------------|-----------|-------|-------|
| Node management (SSH, API, console) | ens192 (1G) | 1 Gbps | Unchanged from baseline |
| OVN Geneve tunnels (pod-to-pod) | ens192 (1G) | 1 Gbps | Cannot migrate on OCP 4.18 (Phase 3) |
| Direct node-to-node (non-OVN) | ens224 (10G) | 10 Gbps | Configured in Phase 2 |
| OSD replication (storage) | ens224 (10G) | 10 Gbps | **Configured in Phase 4** |
| Storage client I/O (app to Ceph) | Pod network (1G) | 1 Gbps | Uses default OVN pod network |
| etcd replication | ens192 (1G) | 1 Gbps | Cannot migrate on running cluster |

### Path forward

Phase 4 completes the storage network separation. The 10G interface now carries two types of traffic: direct node-to-node connectivity (Phase 2) and OSD replication (Phase 4). OVN tunnel traffic and etcd replication remain on 1G due to architectural limitations documented in Phase 3.

The runbook is now complete. The 10G interface carries direct node-to-node connectivity (Phase 2) and OSD replication traffic (Phase 4). See [Known limitations and constraints](#known-limitations-and-constraints) below for a consolidated summary of what remains on 1G and why.

---

### Final validation: management traffic

After completing all network segmentation changes, validate that management traffic (SSH, API, web console) remains functional on the 1G interface. The management validation procedure is documented in **Phase 2, Rollback section, step 5: Verify management traffic still works** (test SSH, API, and console access on the 1G interface). This confirms that cluster administration continues via the 1G management interface as designed, and that the 10G interface carries only east-west traffic (node-to-node, storage).

**Quick validation commands:**

```bash
# Test API access
oc get nodes

# Test SSH access (from outside cluster)
ssh core@<node-management-ip>

# Test web console
# Open https://<console-url> in browser
```

---

## Network topology diagrams

The following diagrams visualize the network topology before and after traffic segmentation, and detail which traffic types use which network paths. These diagrams complement the step-by-step procedures and provide a high-level view of the final network architecture.

### Before network segmentation

```mermaid
graph TB
    subgraph "Worker Node 1"
        W1[Worker Node 1<br/>ens192: 192.168.1.10/24]
    end

    subgraph "Worker Node 2"
        W2[Worker Node 2<br/>ens192: 192.168.1.11/24]
    end

    subgraph "Worker Node 3"
        W3[Worker Node 3<br/>ens192: 192.168.1.12/24]
    end

    SW1[1G Switch<br/>192.168.1.0/24]

    W1 -->|1 Gbps| SW1
    W2 -->|1 Gbps| SW1
    W3 -->|1 Gbps| SW1

    SW1 -.->|All Traffic| MGMT[Management Network<br/>SSH, API, Console<br/>Pod-to-pod OVN Geneve<br/>Storage replication<br/>etcd replication]

    style MGMT fill:#ff9999
    style SW1 fill:#cccccc
```

Before segmentation, all cluster traffic traverses the 1G management interface (ens192). This creates a bottleneck for high-bandwidth east-west traffic (pod-to-pod, storage).

### After network segmentation

```mermaid
graph TB
    subgraph "Worker Node 1"
        W1_1G[ens192: 192.168.1.10/24<br/>1G Management]
        W1_10G[ens224: 10.10.10.10/24<br/>10G East-West]
    end

    subgraph "Worker Node 2"
        W2_1G[ens192: 192.168.1.11/24<br/>1G Management]
        W2_10G[ens224: 10.10.10.11/24<br/>10G East-West]
    end

    subgraph "Worker Node 3"
        W3_1G[ens192: 192.168.1.12/24<br/>1G Management]
        W3_10G[ens224: 10.10.10.12/24<br/>10G East-West]
    end

    SW1[1G Switch<br/>192.168.1.0/24]
    SW10[10G Switch<br/>10.10.10.0/24]

    W1_1G -->|1 Gbps| SW1
    W2_1G -->|1 Gbps| SW1
    W3_1G -->|1 Gbps| SW1

    W1_10G -->|10 Gbps| SW10
    W2_10G -->|10 Gbps| SW10
    W3_10G -->|10 Gbps| SW10

    SW1 -.->|Management Only| MGMT[SSH, API, Console<br/>etcd replication<br/>OVN Geneve tunnels*]
    SW10 -.->|East-West Only| EASTWEST[Node-to-node traffic<br/>Storage replication OSD]

    style MGMT fill:#99ccff
    style EASTWEST fill:#99ff99
    style SW1 fill:#cccccc
    style SW10 fill:#cccccc
```

After segmentation, nodes have dual interfaces. The 1G interface (ens192) carries management traffic. The 10G interface (ens224) carries direct node-to-node and storage replication traffic. *OVN Geneve tunnels remain on 1G due to OCP 4.18 limitation (see [Known Limitations and Constraints](#known-limitations-and-constraints)).

### Traffic flow detail

```mermaid
flowchart TD
    START[Network Traffic] --> DECISION{Traffic Type?}

    DECISION -->|SSH to Node| SSH[1G Interface<br/>ens192]
    DECISION -->|API Access| API[1G Interface<br/>ens192]
    DECISION -->|Web Console| CONSOLE[1G Interface<br/>ens192]
    DECISION -->|etcd Replication| ETCD[1G Interface<br/>ens192]
    DECISION -->|Pod-to-Pod OVN| OVN[1G Interface<br/>ens192<br/>UDP 6081 Geneve]

    DECISION -->|Node-to-Node Direct| NODE[10G Interface<br/>ens224<br/>via static routes]
    DECISION -->|Storage Replication| STORAGE[10G Interface<br/>ens224<br/>OSD cluster network]

    SSH --> LIMIT1[Constraint: Management bound to machine network]
    API --> LIMIT1
    CONSOLE --> LIMIT1
    ETCD --> LIMIT2[Constraint: etcd binds at install time]
    OVN --> LIMIT3[Constraint: ovn-encap-ip tied to InternalIP]

    NODE --> SUCCESS[10G Bandwidth Utilized]
    STORAGE --> SUCCESS

    style SSH fill:#ffcccc
    style API fill:#ffcccc
    style CONSOLE fill:#ffcccc
    style ETCD fill:#ffcccc
    style OVN fill:#ffcccc
    style NODE fill:#ccffcc
    style STORAGE fill:#ccffcc
    style LIMIT1 fill:#ffeeee
    style LIMIT2 fill:#ffeeee
    style LIMIT3 fill:#ffeeee
    style SUCCESS fill:#eeffee
```

Traffic flow decision tree showing which interface carries each traffic type. Red flows (1G) include management and constrained traffic types. Green flows (10G) include successfully migrated east-west traffic.

---

## Known limitations and constraints

This section consolidates all constraints identified during the network segmentation process. Each limitation has a technical rationale explaining why the traffic cannot be migrated to the 10G interface on a running OCP 4.18 cluster. These are accepted constraints based on day-2 operational boundaries (no cluster reinstallation).

### etcd replication traffic

- **Cannot migrate to 10G on a running cluster.**
- **Technical rationale:** etcd binds to the machine network IP (InternalIP) at install time. The peer and client URLs are set in the etcd static pod manifest (`/etc/kubernetes/manifests/etcd-pod.yaml`) and reference the node's primary IP address. Changing the etcd listen and advertise URLs on a running cluster is unsupported and risks cluster instability -- etcd quorum loss can render the entire cluster unrecoverable.
- **Traffic impact:** etcd member-to-member replication traffic stays on the 1G management interface. This includes leader election, log replication, and snapshot transfers between the three control plane nodes.
- **Accepted constraint:** Per customer requirements, this is a day-2 configuration change only. Migrating etcd to a different network would require cluster reinstallation with a custom install-config specifying the 10G network as the machine network.

### API server and Ingress controller

- **Backends remain bound to the machine network IP (1G interface).**
- **Technical rationale:** The Kubernetes API server (`kube-apiserver`) and OpenShift Ingress controller (`openshift-router`) pods bind to the node's host IP on the machine network. This binding is established during cluster installation and cannot be changed post-install. The API server's `--advertise-address` and the Ingress controller's endpoint publishing strategy both reference the node's InternalIP.
- **Traffic impact:** External API access (port 6443) and application route traffic (ports 80/443) continue via the 1G interface. Internal pod-to-API-server communication also traverses the 1G network.
- **Accepted constraint:** Per customer requirements, this is standard OCP architecture. API and Ingress use the node's primary network interface as designed.

### OVN-Kubernetes Geneve tunnels

- **Tunnel endpoints cannot be redirected to the secondary interface on OCP 4.18.**
- **Technical rationale:** The OVN tunnel endpoint IP (`ovn-encap-ip`) is derived from the node's InternalIP, which is set via the `kubernetes.io/hostname` annotation and the machine network assignment at install time. There is no configuration override in the OVN-Kubernetes CNI to specify an alternative interface for Geneve tunnel endpoints. The OVN controller automatically uses the node's InternalIP for encapsulation.
- **Red Hat solution reference:** Red Hat solution 7039606 confirms there is no supported mechanism for migrating OVN tunnel endpoints to a secondary interface on OCP 4.18. This is a platform architectural limitation, not a misconfiguration.
- **Traffic impact:** Pod-to-pod communication via Geneve tunnels (UDP 6081) stays on the 1G management interface. This includes all east-west pod traffic that traverses the OVN overlay network between nodes.
- **Workaround (partial):** User Defined Networks (UDN) with a localnet provider can direct specific workload traffic to the 10G interface. However, this does NOT redirect the default cluster network -- it creates an additional network for selected namespaces only.
- **Support recommendation:** Open a Red Hat support case requesting OVN tunnel endpoint migration capability for future OCP releases. Phase 3 of this runbook documents the specific questions to include in the support case and provides a template.
- **Reference:** Phase 3 of this runbook documents this limitation in detail with validation procedures, alternative approaches, and the Red Hat support case template.

### Summary of Red Hat solution references

| Solution | Topic | Relevance |
|----------|-------|-----------|
| Red Hat solution 7039606 | OVN tunnel endpoint configuration | Confirms no supported mechanism for tunnel migration on OCP 4.18 |
| Red Hat solution 7068052 | NMState NNCP configuration | Reference for secondary NIC configuration via NMState Operator |
| Red Hat solution 5915951 | Secondary NIC on OpenShift | General guidance for adding secondary network interfaces |

---
