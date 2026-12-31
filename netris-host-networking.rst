.. meta::
    :description: Netris Host Networking

Netris Host Networking
======================

Netris Host Networking (NHN) is an optional component for GPU servers on NVIDIA Spectrum-X east-west fabrics. It configures the server's east-west networking from information that the connected Netris-managed switches advertise over LLDP. It needs no direct connectivity to the Netris Controller and no per-host inventory.

Each NHN version targets one NVIDIA Spectrum-X reference architecture (RA) release. Use the page for the release your fabric runs.

How NHN works
-------------

NHN runs as a daemon, ``netris-hnp``, on each GPU server. It takes the server's east-west network settings from the Netris-managed switches the server is cabled to, over LLDP.

.. code-block:: text

   Netris Controller
         │  intended state
         ▼
   Netris agent on the switch
         │  LLDP, custom TLVs (OUI 02:00:5E), per port
         ▼
   lldpd on the server
         │  lldpctl
         ▼
   netris-hnp
         │
         ▼
   host network configuration

1. The Netris Controller holds the fabric's intended state. For each switch port, the Netris agent on the switch works out what the attached server interface needs: addresses, gateway, routes, MTU and bond membership. It advertises these in custom LLDP TLVs (organizationally specific, OUI ``02:00:5E``).
2. ``lldpd`` on the server receives the TLVs.
3. On a fixed interval, NHN lists the server's interfaces over netlink, reads each interface's LLDP data with ``lldpctl``, and decodes the Netris TLVs.
4. NHN turns the decoded settings into the host's network configuration. Interfaces that share a bond name become members of an LACP (802.3ad) bond, and the bond carries their addresses and routes.
5. NHN compares the result with the configuration already on disk. It writes and applies the configuration only when something changed.
6. NHN caches the LLDP data it used. If an interface stops reporting LLDP, because the link went down, the switch rebooted or ``lldpd`` restarted, NHN keeps that interface's configuration from the cache instead of removing it.

NHN works entirely through LLDP on the local links. It needs no connectivity to the Netris Controller and no per-host inventory. How often NHN runs, which network managers it supports and how the SuperNICs are prepared differ by version. Each version page lists them under Version-specific behavior.

NHN versions
------------

.. list-table::
   :header-rows: 1

   * - NHN version
     - Spectrum-X RA
     - Cumulus Linux
     - GPU platforms
     - Netris Controller
   * - :doc:`2.1.2 <netris-host-networking-2.1.2>`
     - 2.1.2
     - 5.16.1
     - H100, H200, B200, GB200, B300, GB300
     - 4.9.0 or later

For documentation on other Spectrum-X releases, contact docs@netris.io.

.. toctree::
   :maxdepth: 1
   :hidden:

   netris-host-networking-2.1.2
