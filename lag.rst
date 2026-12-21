.. meta::
    :description: Link Aggregation

======================
Link Aggregation (LAG)
======================

.. contents:: Table of Contents
   :local:
   :depth: 2

Overview
--------

Link Aggregation (LAG), also known as link bundling, Ethernet/network/NIC bonding, or port teaming, is a method of combining (aggregating) multiple network connections in parallel to increase throughput beyond what a single connection could sustain and to provide redundancy in case one of the links fails.

.. image:: images/lag_diagram.png
   :align: center
   :alt: LAG diagram


The Link Aggregation Control Protocol (LACP) is a key component of LAG. It's a protocol for the collective handling of multiple physical ports that can be seen as a single channel for network traffic. 

Netris supports Automatic and Custom modes of configuring LAGs, each described below.


Automatic LAG with EVPN Multi-homing
------------------------------------

If LACP is configured on the server side, then Netris will automatically identify the corresponding switch port pairs and form a LAG with EVPN Multihoming enabled for any switch ports participating in a V-Net service.

EVPN Multi-Homing (EVPN-MH) offers robust support for an all-active redundancy model for servers. This means that all connections from a server to multiple switches are concurrently active and operational, ensuring high availability, load balancing, and seamless failover capabilities. As a result, EVPN-MH enhances network resilience and continuity of service.

.. image:: images/lag_diagram2.png
   :align: center
   :alt: EVPN-MH diagram


.. note::

   **Active Active Multi-homing is currently limited to:**

   * Switch OS Cumulus 5.3 or higher. 
   * Netris 4.0 or higher.
   * One port per switch. To aggregate more than one port per switch on a V-Net, use a Custom LAG (see Custom LAG below).
   * Only two switches in EVPN-MH domain with ASIC Spectrum A1.

When you add switch ports to a V-Net service, Netris agents automatically configure LAG and apply LACP with EVPN-MH and LACP fallback. If Active-Active Multi Homing is not supported on your hardware, Active-Standby LACP LAG will be configured. 

Both in Active-Active and Active-Standby cases LACP should be configured on the server side. If the server does not have LACP configured, the LAG will fallback into non LACP mode and one of two links will still remain active.


To create a V-Net with EVPN-MH go to Service → V-Net → +Add

.. image:: images/lag_add_vnet.png
   :align: center
   :alt: Add LAG to V-Net

   

Custom LAG
----------

There are several use cases when you may need a Custom (manually configured) LAG.

* Aggregate more than one port per switch on a V-Net (with or without EVPN).
* LACP fallback is not sufficient and needs to be unconditionally disabled on the switch side. EVPN-MH will be deactivated in this case. 

.. image:: images/lag_diagram3.png
   :align: center
   :alt: Custom LAG diagram

Please note that a Custom LAG can only be created with one switch. However, if you add two or more Custom LAGs to a V-Net, EVPN-MH will be automatically activated.

.. warning::
   Server Cluster cannot use a Custom LAG. Switch ports in a LAG cannot take a link, and a Server Cluster finds switch ports through its servers' links. Automatic Link Aggregation does not combine them either: it creates one bond per switch port. To bond more than one link from a server to the same switch in a Server Cluster, declare the bond in server custom JSON, as described in :doc:`Link Aggregation and Multihoming <link-aggregation-and-multihoming>`. Automatic Link Aggregation can stay on.

To create a Custom LAG go to Network → Network Interfaces.

.. image:: images/lag_add_lag.png
   :align: center
   :alt: Add Custom LAG

Add a new LAG.

.. image:: images/lag_add_lag2.png
   :align: center
   :alt: Add Custom LAG
   :width: 543
   :height: 337
 
Set necessary options.
  
.. image:: images/lag_add_lag3.png
   :align: center
   :alt: Add Custom LAG
   :width: 543
   :height: 337
