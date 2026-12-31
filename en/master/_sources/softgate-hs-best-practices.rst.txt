.. meta::
  :description: SoftGate HS Best Practices

==========================
SoftGate HS Best Practices
==========================

.. contents:: Table of Contents
   :local:
   :depth: 3

.. note::

   Best practices for deploying a SoftGate HS cluster. Each step states the action only.

   For how SoftGate works, see :doc:`SoftGate HS <netris-softgate-HS>`.

1. Plan the cluster
===================

1. Deploy at least four nodes: two in the General role, two in the SNAT role.
2. Decide each node's role before provisioning. Changing a node's role later interrupts traffic through it: its SNAT rules are removed and DNAT rules applied, or the reverse. Make the change in Maintenance Mode.
3. Size the two roles separately. Size for burst traffic, not average. Include SNAT egress volume in General-node capacity.
4. Decide for each SNAT node whether XDP acceleration is on, and size the SNAT role for that choice. XDP acceleration is off by default; turn it on per SoftGate with ``routerctl -R snat enable``. See SoftGate node Data Plane on :doc:`SoftGate HS <netris-softgate-HS>`.
5. If XDP acceleration stays off, keep the SNAT rule count per node low. On that path, packet rate falls with every rule added.
6. Scale from the four-node baseline on observed load.

2. Select hardware
==================

1. Use dedicated bare-metal servers meeting the per-node specification in :doc:`Hardware Requirements <supported-switch-hardware>`.
2. Fit NVIDIA ConnectX-5 or later dataplane NICs that support a 4096-descriptor receive ring.
3. Fit a separate, dedicated management NIC.
4. Fit one dual-port dataplane NIC.

Sizing for 100 Gb/s of external traffic
---------------------------------------

Per node, for 100 Gb/s of external SNAT traffic (both directions combined) at an average packet size of about 1200 bytes, with XDP acceleration on for the SNAT role. One node of each role carries that role's full load after its peer fails, so size every node for the full 100 Gb/s.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Component
     - Recommendation
   * - CPU
     - 32 physical cores, current or previous generation Intel Xeon or AMD EPYC. Prefer higher clock speed.
   * - Sockets
     - Single socket strongly preferred. If dual socket: Intel only, under 64 cores total.
   * - Memory
     - One DIMM in every memory channel. 16 GB DIMMs are sufficient. Total RAM still meets :doc:`Hardware Requirements <supported-switch-hardware>`.
   * - Dataplane NIC
     - One dual-port 100G NVIDIA ConnectX-6 Dx or ConnectX-7, in a PCIe Gen4 x16 or faster slot.
   * - Node count
     - At least four: two General, two SNAT.

SNAT throughput falls as active sessions increase. Hardware above this baseline is fine, within the socket and core limits above.

3. Configure BIOS
=================

Complete before installing the Netris agent.

1. Disable hyperthreading.
2. Apply the platform settings below. Where a vendor menu name differs, apply the intent: maximum performance, no idle states, no frequency scaling.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Platform
     - Settings
   * - Intel
     - | System Profile: Performance
       | C-states / C1E: Disabled
       | Uncore frequency: Max
   * - AMD EPYC
     - | Determinism slider: Performance
       | Global C-state Control: Disabled
       | DF C-states: Disabled
       | APBDIS: 1
       | Fixed SOC P-state: P0

4. Install the operating system
===============================

1. Install Ubuntu 24.04 LTS, clean.
2. Partition the disk. Minimum capacity is in :doc:`Hardware Requirements <supported-switch-hardware>`.

.. list-table::
   :header-rows: 1
   :widths: 15 15 15 55

   * - Mount
     - Size
     - Filesystem
     - Holds
   * - ``/``
     - 100 GB
     - ext4
     - OS, ``/opt/netris``, FRR, air-gapped install packages
   * - ``/var``
     - 100 GB
     - ext4
     - apt cache, dpkg, Kea leases, crash dumps
   * - ``/var/log``
     - 100 GB
     - ext4
     - FRR, agent and journald logs

3. Provide Internet connectivity, or stage the air-gapped installation package.
4. Provide management and BMC reachability independent of the dataplane interfaces.
5. Stop managing node network configuration with Netplan. The Netris installer replaces Netplan with ``ifupdown`` and migrates existing configuration to ``/etc/network/interfaces``.

5. Disable OS frequency scaling
===============================

Complete after installing the operating system. Re-apply after every reboot.

1. Set the CPU governor to performance.

   .. code-block:: shell

      sudo cpupower frequency-set -g performance

2. Disable the C1E idle state on every core on Intel CPUs, or the C2 idle state on AMD CPUs.

   .. tab-set::

      .. tab-item:: Intel

         .. code-block:: shell

            for cpu in /sys/devices/system/cpu/cpu[0-9]*; do
              for state in "$cpu"/cpuidle/state*; do
                if [ "$(cat "$state/name")" = "C1E" ]; then
                  echo 1 > "$state/disable"
                fi
              done
            done

      .. tab-item:: AMD

         .. code-block:: shell

            for cpu in /sys/devices/system/cpu/cpu[0-9]*; do
              for state in "$cpu"/cpuidle/state*; do
                if [ "$(cat "$state/name")" = "C2" ]; then
                  echo 1 > "$state/disable"
                fi
              done
            done

3. Verify: read ``usage`` and ``disable`` under ``/sys/devices/system/cpu/cpu*/cpuidle/state*/``. A core with C1E (Intel) or C2 (AMD) in use accumulates entries continuously.

6. Cable the nodes
==================

1. Connect two dataplane ports per node to two different leaf switches in the North-South fabric.
2. Connect at least one dedicated management port per node, plus BMC.
3. Connect the upstream routers to the Netris-managed fabric.

7. Configure the upstream routers
=================================

Configure outside Netris, before provisioning.

1. Define peer relationships on every upstream router with every SoftGate node.
2. Advertise a default route to the SoftGates.
3. Accept the global prefixes the SoftGates advertise, including host routes: /32 for IPv4, /128 for IPv6.
4. Enable BGP multipath with a path count at least equal to the number of SoftGates in the role serving the pool. On Cisco IOS, IOS-XE and NX-OS, and on Arista EOS, set ``maximum-paths <n>`` under the BGP address family. On Junos, set ``multipath`` under the BGP group or neighbor. AS-path relax is not required.
5. Confirm the platform supports the full session count with BFD enabled: nodes x upstream routers.
6. Confirm the platform accepts BFD at the FRR default intervals. Netris does not set the BFD transmit interval, receive interval or detect multiplier; the FRR defaults apply.
7. Confirm path MTU is sufficient for maximum-size BGP updates. 1500 bytes recommended.

8. Plan addressing
==================

1. Create all NAT and L4LB address pools in ``vpc-1:Default``.
2. Create at least two pools of type NAT: one for SNAT, one for DNAT. A pool must not serve both. Pools can be any size.
3. Size SNAT space for one global IP per SNAT rule, plus headroom.
4. Do not assign one global IP to a SNAT rule and another service at the same time.

.. note::

   A shared SNAT/DNAT pool is supported. If you use one, apply the shared-pool prefix list in step 11.

9. Create IPAM subnets
======================

See Prerequisites under :ref:`Installation and Initial Deployment <netris-softgate-HS-installation>` on SoftGate HS, and :doc:`IPAM <ipam>`.

1. Create at least one subnet with purpose *Loopback* in ``vpc-1:Default``.
2. Create at least one subnet with purpose *Management*, in either the Management VPC or ``vpc-1:Default``.

10. Create the nodes and install the agent
==========================================

Per node. Full details are under :ref:`Installation and Initial Deployment <netris-softgate-HS-installation>` on SoftGate HS.

1. In **Network > Inventory**, add hardware with Type *SoftGate*, Flavor *SoftGate HS*, and the chosen role.
2. Define the node's links to the fabric.
3. Run the per-node one-line installer on the server.
4. Reboot the server.
5. Confirm the node reports a heartbeat in the controller.

11. Configure eBGP and prefix lists
===================================

See :ref:`Upstream/Border Routers (EBGP) <softgate-upstream-border-routers>` on SoftGate HS.

1. Create an E-BGP session from every SoftGate to every upstream router.
2. Set the Site ASN in Site options. All SoftGates in a Site share it.
3. Apply an outbound prefix list matching your pool layout.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Pool layout
     - Role
     - Outbound prefix list (IPv4)
   * - Separate pools
     - SNAT
     - ``permit <SNAT range>/xx le 32``, one entry per SNAT pool
   * - Separate pools
     - General
     - ``permit <DNAT range>/xx``, one entry per DNAT pool
   * - Shared pool
     - Both
     - ``permit <NAT range>/xx le 32``

4. For IPv6, use ``le 128``. This applies to L4LB addresses only; Netris does not support NAT on IPv6.
5. Disable *Remove Private AS* on these sessions. See the Remove Private AS note on the :doc:`BGP <bgp>` page.
6. Define one route-map per direction in the EBGP route-maps menu and apply it to every session or use prefix lists in the Advanced section of EBGP object definition.
7. To import specific non-default prefixes from upstream, tag them with BGP community ``0:7`` using a prefix list and route-map on the eBGP peer. See :doc:`BGP <bgp>`.

.. note::

   BGP timers are configurable in the controller; BFD intervals are not. SoftGate runs the FRR defaults.

12. Configure NAT and load-balancing rules
==========================================

1. Create SNAT rules against the SNAT pool, DNAT, 1:1 NAT, and L4LB rules against the DNAT pool.
2. Give each SNAT rule its own global IP.
3. Where one SNAT rule exceeds the capacity of a single node, split it across more global IPs. Split toward rules carrying roughly equal traffic, not toward an equal number of rules. Several rules can share a global IP.
4. Schedule SNAT rule changes and SNAT node additions into a maintenance window. Both redistribute rule ownership and reset the sessions that move.

13. Configure Site ACL policy
=============================

See :doc:`Netris Site <site>` and :doc:`ACL entries for DNAT and L4LB traffic <acls>`.

Under the default *Permit* policy, no action is required. Under a *Deny* policy:

1. Write an ACL entry permitting every NAT'd and load-balanced flow.
2. Write each entry against the translated internal address in the VPC that owns the workload: the DNAT target or L4LB backend, not the global IP and not VPC-1. SNAT entries also use internal addresses.
3. Write all entries before switching a live Site to Deny.
4. Keep the entry count minimal on high-throughput nodes.
5. No entries are needed for Netris DHCP or E-BGP control traffic.

.. warning::

   Before upgrading SoftGates from a release earlier than 4.6.0, review every ACL entry written against a NAT global IP or L4LB frontend. Entries matching the pre-translation address took effect before 4.6.0 and do not after.

14. Configure DHCP
==================

1. Configure DHCP as described in :doc:`DHCP and DHCP Relay <dhcp-and-dhcp-relay>`. The service runs on General-role nodes.

15. Validate
============

1. Confirm the upstream route table: pool aggregates with as many next hops as there are nodes in the role, and SNAT host routes with exactly one next hop each. A SNAT global IP with no host route of its own is misconfigured.
2. Confirm XDP attachment with ``bpftool net``. It lists the interfaces carrying the XDP program. Every dataplane interface linked to the fabric must appear under ``xdp``.

   .. code-block:: shell-session

      netris@sg4:~$ sudo bpftool net
      xdp:
      enp202s0f0np0(5) driver id 5370
      enp202s0f1np1(6) driver id 5370
      tc:
      flow_dissector:
      netfilter:

3. On SNAT nodes with XDP acceleration on, run ``routerctl -L snat`` and confirm it shows ``SNAT in XDP: active``.
4. Monitor ``rx_out_of_buffer`` and ``rx_discards_phy`` on the dataplane NICs. These increment before anything else degrades.
5. Monitor CPU utilization and ``rx_missed`` on SNAT and General nodes.

16. Do not change
=================

The agent owns the following and enforces them continuously. Manual changes are reverted or break forwarding.

* Kernel sysctl settings. The agent re-applies them every 10 seconds, with no report.
* Dataplane receive ring size, enforced at 4096 descriptors. Not configurable.
* Dataplane MTU, capped at 3498 bytes by XDP.
* XDP attachment and netfilter rules. Do not restart ``systemd-networkd`` by hand: it can detach the XDP program and remove FRR routes while the node continues to report healthy.
* FRR configuration.

Receive offloads need no action. Contact Netris before changing NIC queue counts or offloads on a live node.

17. Day-2 operations
====================

1. Use :doc:`Maintenance Mode <maintenance-mode>` to drain a node. Do not power it down.
2. Schedule both the drain and the return of a SNAT node into the maintenance window. Each resets SNAT sessions.
3. Adding or removing a node changes the upstream path count and the eBGP session count. Update the upstream routers in the same change.
4. Schedule turning SNAT XDP acceleration off (``routerctl -R snat disable``) into a maintenance window. It briefly interrupts traffic through that SoftGate.
