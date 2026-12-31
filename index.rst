.. Read the Docs Template documentation master file, created by
   sphinx-quickstart on Tue Aug 26 14:19:49 2014.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

.. include:: /_includes/links.rst

Welcome to Netris Documentation
==================================================

Learn how to :doc:`get started with Netris VPC Networking</vpc-gateways-with-managed-fabric>` for your network environment.

You are welcome to join our community Slack_ channel to get additional support from our engineers and community.

.. toctree::
   :maxdepth: 2
   :caption: Get Started

   introduction
   definitions
   netris-architecture

.. toctree::
   :maxdepth: 2
   :caption: Try & Learn Netris

   try-learn/nvidia-spectrum-x-scenario
   try-learn/onprem-k8s

.. toctree::
   :maxdepth: 2
   :caption: Reference

   supported-platform-matrix
   nos-compatibility-matrix
   supported-switch-hardware

.. toctree::
   :maxdepth: 2
   :caption: Installation

   installation/installation
   switch-agent-installation
   netris-softgate-HS
   netris-host-networking
   bluefield-3-dpu-installation

.. toctree::
   :maxdepth: 2
   :caption: Fabric Management

   site
   vpc
   topology-management
   inventory-profile
   ipam
   bgp
   network-interfaces
   lag
   maintenance-mode
   maintenance-functions
   static-routing
   dynamic-vpc-assignment

.. toctree::
   :maxdepth: 4
   :caption: Services

   vnet
   server-cluster
   nat
   l4-load-balancer
   vpc-peering
   vpc-connect
   acls

.. toctree::
   :maxdepth: 4
   :caption: Netris Integrations

   netris-ufm-integration
   netris-nvlink-integration
   bluefield-3-dpus
   kubernetes-integration
   cloudstack/netris-cloudstack
   terraform-integration
   evpn-on-host
   unmanaged-evpn-vtep

.. toctree::
   :maxdepth: 2
   :caption: Monitoring & Observability

   monitoring-observability/visibility
   monitoring-observability/topology-validation
   monitoring-observability/netq
   monitoring-observability/healthchecks
   monitoring-observability/looking-glass

.. toctree::
   :maxdepth: 0
   :caption: Tutorials

   vpc-gateways-with-managed-fabric.rst

.. toctree::
   :maxdepth: 4
   :caption: Miscellaneous

   general-settings
   accounts
   authentication
   labels
   custom-configuration-snippets

.. toctree::
   :maxdepth: 2
   :caption: Release Notes

   release-notes/index
