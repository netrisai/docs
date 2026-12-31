.. meta::
    :description: Unmanaged EVPN VTEP: interconnecting a Netris-managed fabric with EVPN VTEPs that Netris does not manage

.. _unmanaged-evpn-vtep:

===================
Unmanaged EVPN VTEP
===================

.. contents:: Table of Contents
   :depth: 2
   :local:

Overview
========

Starting with Netris 4.21.0, a Netris-managed fabric can interconnect with EVPN VTEPs that Netris does not manage — an **unmanaged VTEP**, also called a third-party or bring-your-own VTEP. The device is typically a server or another appliance whose VXLAN/EVPN configuration is owned by another controller.

.. image:: images/unmanaged-vtep-flow.png
    :align: center
    :alt: Sequence diagram between a 3rd-party controller, the NCP portal and the Netris Controller for VPC creation and VPC peering
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Unmanaged VTEP operation sequence for VPC creation and VPC peering</em></p>

Netris remains the source of truth for VNI and route-target assignment and publishes those values through the REST API. The non-Netris system that owns those VTEPs — your own automation, a controller, a provisioning pipeline, or any other process — reads the values and configures its VTEPs to match. Netris sends no EVPN or VXLAN configuration to the unmanaged VTEP itself.

This differs from :doc:`EVPN on Host <evpn-on-host>`, where Netris manages the host VTEP through the EVPN-on-Host agent.

What qualifies as an unmanaged VTEP
===================================

A server object in Inventory is treated as an unmanaged VTEP when both are true:

* its **Role** is set to **Generic**, and
* it has at least one Link to a Netris-managed switch with **Underlay** enabled.

Netris models the device as a server object so that the fabric side of the connection — underlay addressing, ACLs, and the BGP session toward the device — is configured as it is for any other underlay-connected node.

AS number modes
===============

The **AS Number** field on the server object determines how the switch forms its BGP session toward the device.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Mode
     - Behavior
   * - **Assign automatically**
     - Netris reserves an AS number from the System ASN range and configures the switch with that specific remote AS. The system that owns the VTEP reads the assigned value from the API and configures the device to use it.
   * - **Enter manually**
     - You supply the AS number the device uses. Otherwise identical to Assign automatically.
   * - **ASN-Agnostic**
     - Netris assigns no AS number. The switch accepts any AS number the device presents, except the switch's own. AS numbers are assigned outside Netris and are not registered in it. The API reports the AS number as externally managed.

.. warning::

   ASN-Agnostic is offered only on servers with the **Generic** role, and is honored only on **NVIDIA Cumulus Linux** switches. Dell SONiC and Arista EOS switches ignore the setting and configure no BGP session toward an ASN-Agnostic server. Use Assign automatically or Enter manually on those platforms.

Route targets
=============

Every VNI Netris creates — a VPC's L3VNI, a V-Net's L2VNI, an E-BGP session's VNI — has an import list and an export list of route targets. Each entry records why it is present.

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Type
     - Where it comes from
   * - ``default-RT``
     - Generated when the VNI is created, as ``<Default Route-Target Prefix>:<VNI>``, using the prefix of the Site the VNI belongs to. A VNI that spans Sites with different prefixes gets one entry per distinct prefix. See :doc:`Netris Site <site>`.
   * - ``vpc-peering-RT``
     - Added as ``<VPC peering ID>:0`` when a VPC peering is created, on the L3VNI of each member VPC and on the L2VNI of each matching V-Net. Removed when the peering is deleted. See :doc:`VPC Peering <vpc-peering>`.
   * - ``custom-RT``
     - Added by you on a VPC. See :ref:`L3VNI and route targets <vpc-l3vni-route-targets>` on the Netris VPC page.

Route targets of a VPC's L3VNI are editable. Netris generates route targets for V-Net, E-BGP, and VLAN VNIs, and they are read-only.

Edited and custom route targets on a VPC's L3VNI are realized on **NVIDIA Cumulus Linux** switches and, starting with Netris 4.23.0, by the EVPN-on-Host agent. Dell SONiC and Arista EOS agents use ``0:<VNI>`` for the VPC VRF regardless of what the VPC's route-target lists contain. Plan custom route targets for fabrics built on Cumulus Linux.

Reading the values through the API
==================================

The system that owns the unmanaged VTEPs consumes Netris data by polling the REST API. Netris doesn't push updates, and there's no dedicated endpoint; a standard API user or token with read access is sufficient.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Endpoint
     - What it returns
   * - ``GET /api/v2/vpc``
     - ``vni`` (L3VNI), ``vniMode``, ``vrfName``, and ``routeTargets`` with each entry's ``value``, ``type``, and originating VPC peering.
   * - ``GET /api/v2/vnet``
     - ``vxlanID`` (L2VNI) and ``routeTargets``. VLAN-aware V-Nets also return ``vlanRouteTargets``, one entry per VLAN VNI.
   * - ``GET /api/v2/ebgp``
     - ``vxlan`` and its ``routeTargets``. Both are ``null`` for a session with no VNI.
   * - ``GET /api/v2/vpc-peering``
     - Each member VPC's ``name``, ``vni``, and full ``routeTargets``.
   * - ``GET /api/v2/sites``
     - ``defaultRtAsn`` — the Site's Default Route-Target Prefix.
   * - ``GET /api/v2/hw/server/{id}``
     - ``asnMode`` (``assigned``, ``disabled``, or ``asn-agnostic``) and ``asnNumber``. For an ASN-Agnostic server ``asnNumber.asn`` is ``null``.
