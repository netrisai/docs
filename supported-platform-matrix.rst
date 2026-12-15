===================================================
Netris Supported Functionality and Platforms Matrix
===================================================

.. contents:: Table of Contents
   :local:
   :depth: 1

Switch Fabric Management Functions
==================================
.. list-table::
   :header-rows: 1

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - Fabric Manager
      - Day0, Day1, and Day2 switch fabric operations.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - North-South (frontend) Fabric
      - Manage switches in the North-South fabric.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - East-West (backend/scale out) Fabric*
      - Manage switches in East-West Ethernet-based fabrics including multi-plane deployments.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Out-of-Band (management) Fabric
      - Manage switches in the Out-of-Band fabric.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Topology Manager
      - Design and operate the switch fabric.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Maintenance Mode
      - Offload a network node for a maintenance.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`IPAM (IP Address Management) </ipam>`
      - Manage IP subnets. Assign RBAC, multi-tenancy, and service-based rules and roles to IP address resources.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Looking Glass
      - Lookup underlay and overlay routing info of any managed network node without SSH-ing.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - BGP Unnumbered
      - Any network topology with BGP unnumbered underlay
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - BGP Numbered
      - Any network topology with BGP numbered underlay
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - VXLAN/EVPN
      - VXLAN over BGP/EVPN switch fabric
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - AI switch fabric
      - Optimizations for AI workloads. See AI Specific Functions section below.
      - ✔
      - TBD
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`/installation/ztp`
      - Zero-touch provisioning of the NOS & Netris agent
      - ✔
      - Coming Soon
      - Coming Soon
      - Q1 2027
      - Q1 2027
   *  - Upgrade/Downgrade
      - Upgrade & Downgrade of Netris agent through the controller
      - ✔
      - Coming Soon
      - Coming Soon
      - Q1 2027
      - Q1 2027
   *  - Custom Config Snippets
      - Custom configuration snippets for unique use cases.
      - ✔
      - Coming Soon
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :ref:`SNMPv2 polling <snmp_settings>`
      - Enable SNMPv2 server.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :ref:`Syslog Destinations <syslog_settings>`
      - Forward switch and SoftGate logs to up to 4 remote syslog servers configured on the Inventory Profile.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - AAA (RADIUS) Authentication
      - Authenticate switch logins against RADIUS servers configured on the Inventory Profile, with a configurable authentication order and local fallback.
      - ✔
      - ✔
      - Coming Soon
      - Q1 2027
      - Q1 2027

\* Netris also integrates with NVIDIA UFM and NVIDIA NMX-C to automate partition management across NVIDIA Quantum InfiniBand and NVL72 fabrics.

Host Networking
=============================================

.. list-table::
   :header-rows: 1

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - :doc:`HBN (Host Based Networking) for BlueField DPUs </bluefield-3-dpus>`
      - Extend the EVPN/VXLAN fabric into BlueField DPUs for hardware-enforced tenant isolation at the server level.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Compute VXLAN/EVPN extension (EOH) </evpn-on-host>`
      - Extend VXLAN/EVPN fabric into compute layer.
      - ✔
      - ✔
      - TBD
      - Q1 2027
      - Q1 2027

Monitoring & Telemetry
==================================
.. list-table::
   :header-rows: 1

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - :doc:`Monitoring: Switch Ports</monitoring-observability/healthchecks>`
      - Automatic monitoring of Link statuses, link utilization, laser signal levels, temperature, errors, packets, transceiver presence.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Monitoring: Resources</monitoring-observability/healthchecks>`
      - Automatic monitoring of CPU, RAM, Disk, and ASIC resources.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Monitoring: Sensors</monitoring-observability/healthchecks>`
      - Automatic monitoring of temperature, fans, power supply statuses.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Monitoring: System Processes</monitoring-observability/healthchecks>`
      - Automatic monitoring of critical system processes.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Topology Validation </monitoring-observability/topology-validation>`
      - Detect wiring errors switch-to-switch & switch-to-SoftGate.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Server Wiring Validation</monitoring-observability/topology-validation>`
      - Detect wiring errors switch-to-server.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`NVIDIA NetQ integration </monitoring-observability/netq>`
      - Activate NVIDIA NetQ Blueprint through Netris topology
      - ✔
      - N/A
      - N/A
      - N/A
      - N/A
   *  - Arista LANZ congestion monitoring
      - Detect microbursts and queue congestion on switch ports and the CPU queue, with congestion events logged to syslog and streamed to external monitoring clients.
      - N/A
      - N/A
      - ✔
      - N/A
      - N/A

See :doc:`monitoring-observability/healthchecks` for more details on monitoring and telemetry features.

External Routing Functions
==========================

.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - External BGP (SoftGate)
      - Terminate full routing table on SoftGate Gateway-server.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - External BGP (Switch)
      - Peer with external routers.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - BGP Route-Maps
      - Create chain of BGP rules.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Static Routes
      - Define static routing rules.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027



Cloud Networking Functions & Constructs
=======================================

.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - VPC (Virtual Private Cloud)
      - Isolated VPCs, VRFs. Overlapping IPs supported.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`V-Net (Subnet)<vnet>`
      - L3VPN VXLAN or L2VPN VXLAN with an anycast default Gateway, and built-in DHCP.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Dynamic VPC Assignment with 802.1X <dynamic-vpc-assignment>`
      - Let a server choose its VPC by authenticating over 802.1X; RADIUS returns the VRF name and the switchport is placed into it. L3VPN V-Nets and Server Clusters on the East-West fabric, with untagged switchports.
      - ✔
      - N/A
      - N/A
      - N/A
      - N/A
   *  - :doc:`DHCP Relay (IPv4) <dhcp-and-dhcp-relay>`
      - Relay DHCPv4 requests from a V-Net to an external DHCP server, including across VPC peering.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`DHCPv6 Relay <dhcp-and-dhcp-relay>`
      - Relay DHCPv6 requests from a V-Net to an external DHCPv6 server, including across VPC peering.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Server Cluster (Profiling) </server-cluster>`
      - Create network constructs template, then apply it on groups of servers.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Internet Gateway
      - Provide shared Internet access to V-Nets and VPC
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - NAT Gateway
      - Provide shared DNAT, PAT, 1:1 NAT to multiple V-Nets and multiple VPCs
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`L4 Load Balancer</l4-load-balancer>`
      - Provide on-demand elastic load balancer service to hosts in multiple V-Nets and multiple VPCs
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Subnet Global Routing
      - Enable Internet Routing between a custom VPC and a System VPC on a per-subnet basis. SoftGate HS only
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - VPC Peering
      - Enable peering (route-leaking) between VPCs.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027

.. _overlay-network-functions:

Overlay Network Functions
==========================
.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - :doc:`L2VPN VXLAN VLAN Aware<vnet>`
      - L2VPN VXLAN with VLAN tagged or untagged termination on switch port.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`L2VPN VXLAN VLAN Unaware<vnet>`
      - L2VPN VXLAN with VLAN tagged or untagged termination on switch port supporting different VLAN IDs on different end points.
      - N/A
      - N/A
      - ✔
      - N/A
      - N/A
   *  - :doc:`L3VPN VXLAN<vnet>`
      - L3VPN VXLAN, Commonly used in high performance computing, such as AI clusters.
      - ✔
      - ✔
      - TBD
      - Q1 2027
      - Q1 2027
   *  - :doc:`Unmanaged EVPN VTEP interconnect <unmanaged-evpn-vtep>`
      - Interconnect with EVPN VTEPs that Netris does not manage. VRF name, L2VNI, L3VNI, and route targets are published through the API.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`ASN-Agnostic server peering <unmanaged-evpn-vtep>`
      - Switch accepts any BGP AS number the connected server presents.
      - ✔
      - N/A
      - N/A
      - N/A
      - N/A
   *  - :ref:`Custom VPC route targets <vpc-l3vni-route-targets>`
      - User-defined import and export route targets on a VPC's L3VNI realized on the switch.
      - ✔
      - TBD
      - TBD
      - Q1 2027
      - Q1 2027
   *  - :doc:`EVPN-MH / VXLAN-ESI <lag>`
      - EVPN MultiHoming based on VXLAN and ESI for automatic Active-Active server network multihoming
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`LACP <lag>`
      - Link Aggregation or Active-Standby server multihoming.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`MC-LAG <lag>`
      - Traditional MC-LAG-based server multihoming
      - ✔
      - TBD
      - TBD
      - Q1 2027
      - Q1 2027


AI Specific Functions
=====================
.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - Spectrum-X
      - Switch-fabric management and automation optimized for NVIDIA Spectrum-X architecture
      - ✔
      - N/A
      - N/A
      - N/A
      - N/A
   *  - Rail-optimized topology
      - Switch-fabric management and automation optimized for rail-optimized fabrics
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - QoS for RoCE
      - Enable QoS for RoCE based on best practices
      - ✔
      - TBD
      - ✔
      - Q1 2027
      - Q1 2027
   *  - RoCE Adaptive Routing
      - Enable RoCE adaptive routing based on best practices
      - ✔
      - TBD
      - ✔
      - Q1 2027
      - Q1 2027
   *  - RoCE Congestion Control
      - Enable automatic congestion control for RoCE workloads
      - ✔
      - N/A
      - ✔
      - Q1 2027
      - Q1 2027
   *  - RoCE and QoS fine tuning
      - Allow fine tuning of QoS and other RoCE specific parameters
      - N/A
      - TBD
      - ✔
      - N/A
      - N/A
   *  - SuperNIC auto-configuration for RoCE
      - Automatically configure IP addresses, routing, RoCE and other SuperNIC specific configuration on GPU servers
      - ✔
      - TBD
      - TBD
      - Q1 2027
      - Q1 2027

Security
========
.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - NVIDIA Cumulus
      - Dell-SONiC

        BCM-SONiC
      - Arista EOS
      - Nokia SR Linux
      - Juniper Junos OS Evolved
   *  - :doc:`Network ACLs</acls>`
      - Centralized Network Access Control Lists.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - :doc:`Managed Device Profiling <inventory-profile>`
      - Managed switch & SoftGate protection from unwanted access, push administrative and system settings (NTP, DNS, timezone, etc.)
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027
   *  - Audit Logs
      - Log all controller access and changes.
      - ✔
      - ✔
      - ✔
      - Q1 2027
      - Q1 2027


Netris Controller Administration
================================

.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - Globally
   *  - :doc:`Role Based Access Control <accounts>`
      - Who can view and edit which aspects of the system.
      - ✔
   *  - Automated Backup
      - Daily backup of Netris Controller
      - ✔
   *  - HA Controller
      - 3-node, HA Netris Controller cluster
      - ✔
   *  - :doc:`Air Gapped setup <installation/controller-k3s-air-gap-ha>`
      - Run Netris controller in Air Gapped environment and host switch & SoftGate software for local install.
      - ✔

Management Interfaces
=====================

.. list-table::
   :header-rows: 0

   *  - Function
      - Description
      - Globally
   *  - Web Console
      - Manage through intuitive web interface.
      - ✔
   *  - RestAPI
      - Integrate your other systems or your customer-facing portal with Netris consuming RestAPIs.
      - ✔
   *  - IaC: Terraform
      - Manage your infrastructure as a code using Terraform.
      - ✔

Netris and NOS versions compatibility matrix
============================================

.. list-table::
   :header-rows: 0

   * - **Netris Version**
     - **Cumulus Linux**
     - **Dell BCM-SONiC**
     - **Arista EOS**
     - **SoftGate HS OS**
     - **Availability**
   * - 4.22.1
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1, 5.18.3, 5.19.0
     - N/A
     - N/A
     - Ubuntu 24.04
     - ✔
   * - 4.22.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1, 5.18.3
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.21.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1, 5.18.3
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.20.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1, 5.18.3
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.19.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.18.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.17.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0 - 5.18.1
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.16.0
     - 5.11 - 5.14, 5.16 - 5.16.6, 5.18.0
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.15.0
     - 5.11 - 5.14, 5.16 - 5.16.6
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.14.0
     - 5.11 - 5.14, 5.16 - 5.16.6
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.13.0
     - 5.11 - 5.14, 5.16 - 5.16.6
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.12.0
     - 5.11 - 5.14, 5.16
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.11.0
     - 5.11 - 5.14, 5.16
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.10.0
     - 5.11 - 5.14, 5.16
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.9.0
     - 5.11 - 5.14, 5.16
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.8.0
     - 5.11 - 5.14, 5.16
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.7.0
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.6.0
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.5.3
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.5.2
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.5.1
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.5.0
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.4.1
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.4.0
     - 5.11 - 5.13
     - 4.5
     - 4.34.1F
     - Ubuntu 24.04
     - ✔
   * - 4.3.0
     - 5.9
     - 4.1
     - N/A
     - Ubuntu 20.04
     - ✔
   * - 4.2.0
     - 5.9
     - 4.1
     - N/A
     - Ubuntu 20.04
     - ✔
   * - 4.1.1
     - 5.7
     - N/A
     - N/A
     - Ubuntu 20.04
     - ✔
   * - 4.0.0
     - 5.7
     - N/A
     - N/A
     - Ubuntu 20.04
     - ✔
   * - 3.5.0
     - 5.7
     - N/A
     - N/A
     - Ubuntu 20.04
     - ✔
   * - 3.4.1
     - 5.7
     - N/A
     - N/A
     - Ubuntu 20.04
     - ✔

Note: SoftGate PRO has been discontinued and superseded by SoftGate HS.

See :doc:`release-notes/index` for more details on Netris releases.