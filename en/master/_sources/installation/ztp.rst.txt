.. meta::
   :description: Netris Zero Touch Provisioning (ZTP)

##############################
Zero Touch Provisioning (ZTP)
##############################

.. contents:: Table of Contents
   :local:
   :depth: 3

Overview
========

Netris Zero Touch Provisioning (ZTP) automates the initial configuration and onboarding of Netris-managed switches. Netris ZTP automatically installs the appropriate Network Operating System (NOS) based on the switch make and model, configures management networking, and registers the device with the Netris Controller.

The following diagram demonstrates the ZTP process.

.. image:: ../images/ZTP-process-diagram.svg
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

When a new switch is powered on and connected to the management network, it sends a DHCP discover request on its eth0 (management) interface. The Netris ZTP DHCP server responds with the correct IP address and a link to download the appropriate NOS based on the switch's MAC address found in the discover request. The switch then downloads its NOS image from the Netris Controller local repository, installs it, and registers with the controller — all without operator intervention.

Netris ZTP significantly reduces deployment time and eliminates manual configuration errors, especially in environments with many switches to provision.

Prerequisites
=============

To enable ZTP, the following requirements must be satisfied. Complete each item in the order listed.

1. HA Controller with North-South VIP
--------------------------------------

Deploy the Netris Controller with a North-South Virtual IP (N/S VIP) configured. The N/S VIP is the address switches and other infrastructure devices use to reach the controller services.

See: :ref:`Deploy North-South controller VIP <North-South-vip>`

.. tip::

   The N/S VIP is required only when deploying a hierarchical (a.k.a. hybrid) Out-of-Band Management network topology. In direct-to-CMN deployments, you can use the controller's CMN VIP instead, and the N/S VIP is not required. Contact Netris Support to learn more about Hybrid and Direct-to-CMN deployments.

2. Configure Netris Local Repository
-------------------------------------

See: :ref:`Installing the Local Repository <install-local-repo>`

3. Upload NOS images to the local repo
---------------------------------------

Identify the path to the local directory where the local repo is located on each of the controller nodes (``$PVC_PATH``), as described in the :ref:`Local Repo installation instructions <install-local-repo>`.

Below is the command to identify the directory name on a controller node (must be run on each controller node separately):

.. code-block:: shell

   export PVC_PATH=$(kubectl get pv $(kubectl get pvc staticsite-$(kubectl -nnetris-controller get pod -l app.kubernetes.io/instance=netris-local-repo --field-selector spec.nodeName=$(hostname | tr '[:upper:]' '[:lower:]') --no-headers -o custom-columns=":metadata.name") -n netris-controller -o jsonpath="{.spec.volumeName}") -o jsonpath="{.spec.local.path}")

   echo $PVC_PATH

Copy the NOS image to your home directory on each controller node:

.. code-block:: shell

   scp cumulus-linux-5.16.1-mlx-amd64.bin <username>@<controller_IP>:

.. tip::

   The above example command may need to be modified to include the appropriate username and/or port number for your environment.

   This method will be improved in future releases to allow uploading through the Netris Controller UI or API, eliminating the need for manual file transfer to each controller node.

Then, on each controller node, copy the image into the local repo directory. Use the ``$PVC_PATH`` value from that node, because the path is different on every node:

.. code-block:: shell

   sudo cp cumulus-linux-5.16.1-mlx-amd64.bin $PVC_PATH/repo/ztp_images/

The image must be on every controller node. Requests are balanced across the nodes, so if one node does not have the image, some switches fail to download it and have to retry.

.. _ztp-controller-address-resolution:

4. Controller Management Address Resolution
-------------------------------------------

Netris automatically resolves the Controller Management Address for each management subnet. The Controller IP Discovery service determines which controller address reaches each management subnet and writes that address to the subnet object in IPAM.

.. image:: ../images/ztp-edit-subnet-controller-ip-resolved.png
   :align: center
   :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: A management subnet after discovery, showing the resolved Controller Management Address on the subnet edit form</em></p>

The ZTP DHCP server and the Netris agent installer both read it from there, so every switch receives a provisioning URL pointing to the controller address reachable from its own management segment.

Netris serves every management segment at once. Seed switches on the CMN and switches on the management V-Net can be provisioned, rebuilt, and upgraded in parallel, with no operator action between phases.

ZTP and the agent installation one-liner use only this per-subnet address.

By default, the Netris agent installer is downloaded from the Netris public repository. You can optionally enable the :ref:`Local Repository feature <install-local-repo>` to source the Netris agent installer directly from the Netris controller.

Netris serves the repository at ``http://<controller-management-address>/repo/``, using the per-subnet Controller Management Address described above, and embeds that URL in the agent installation one-liner.

.. note::

   Controller IP Discovery resolves addresses from the controller's own Kubernetes environment: kube-vip VIPs on HA controllers, or the controller's LoadBalancer service on single-node and cloud deployments. External load balancers that are not represented as a Kubernetes LoadBalancer service are not supported.

5. IPAM Subnets in the Management VPC
--------------------------------------

.. tip::

   Netris automatically configures ZTP for any subnet in IPAM with Purpose set to "management".

.. image:: ../images/ZTP-IPAM.png
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

A typical Netris deployment includes at least two "management" subnets: one for all Netris-managed switches and one for the initial set of "seed" switches.

The above screenshot demonstrates this configuration.

* ``10.254.96.0/24`` is the subnet for the "seed" switches (attached to the System VPC)
* ``10.254.98.0/24`` is the subnet for all other Netris-managed switches (attached to the Management VPC)

.. tip::

   You must set the default gateway value on the subnet. This option is visible only when the subnet purpose is set to management.

   .. image:: ../images/ztp-ipam-management-default-gateway.png
      :align: center
      :class: with-shadow

   .. raw:: html

      <p style="text-align: center;"><em>Figure: Adding a management subnet.</em></p>

Each management subnet also carries a read-only **Controller Management Address** attribute showing the address Netris resolved for that subnet. The Add Subnet form does not show the Controller Management Address. It appears on the subnet edit form. Until discovery completes, the value reads ``Not yet resolved``. Netris does not provision switches on a subnet whose Controller Management Address has not resolved.

.. image:: ../images/ztp-edit-subnet-controller-ip-not-resolved.png
   :align: center
   :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: A management subnet whose Controller Management Address has not yet resolved</em></p>

If your Netris deployment includes a dedicated subnet for the controller's North-South VIP, create this subnet in IPAM as well.

.. tip::

   The Controller Management Network is a physically separate, statically configured, non-Netris-managed management network. It connects Netris Controller nodes (for HA communication) and seed switches (in hierarchical deployments) or OOB switches (in direct-to-CMN deployments).

.. tip::

   Seed switches — the initial set of 2 to 6 Netris-managed switches provisioned before any other switches in hierarchical deployments — have their management ports connected directly to CMN.

6. V-Net with DHCP Relay
-------------------------

If the Netris-managed switches are in a different VNet from the controller's North-South VIP, then configure a DHCP relay in the switch management VNet, pointing to the Netris controller's North-South VIP address. This ensures that DHCP requests from switches on the management V-Net are forwarded to the ZTP DHCP server running on the Netris controller.

.. image:: ../images/ZTP-Vnet-Relay.png
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

.. tip::

   Depending on your routing domain configuration, you may need to provision a local static route to the switches' loopbacks on each Netris Controller so the DHCP server (running on the Netris Controller node) can properly forward DHCP reply traffic. See the example in :ref:`ztp-static-routes` below.

7. Inventory Profile Configuration
-----------------------------------

Each inventory profile used for ZTP must specify the following:

* **NOS Image** — the network operating system image file that ZTP will install on the switch.
* **NOS Admin Password** — the administrative password Netris will configure on the switch after provisioning is complete.

.. image:: ../images/ZTP-Inventory-Profile.png
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

8. Switch MAC Address in Inventory
-----------------------------------

Populate the MAC address of each switch in the corresponding switch object within the Netris inventory. The MAC address must be that of the switch's **eth0** interface. This is the address the switch uses during its initial DHCP discovery, and it is how the ZTP server identifies which NOS to assign.

.. image:: ../images/ZTP-MAC-address.png
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

**Where to Find the MAC Address:**

1. **Switch chassis label** — a sticker on the front or rear of the switch, typically near the serial number.
2. **Original packaging** — the shipping box label includes the MAC address, part number, and serial number.

.. _ztp-static-routes:

9. Configure Static Routes on the Controller Nodes
---------------------------------------------------

The controller nodes need static routes to communicate with the management V-Net subnet through the N/S interface. Without these routes, the controller cannot reach the switches on the management network.

On each controller node, edit the Netplan configuration file at ``/etc/netplan/50-cloud-init.yaml`` to add the required routes.

**Example Netplan Configuration**

In this example, the controller has two interfaces:

* ``ens3`` — the primary interface with the default gateway.
* ``ens8`` — the N/S VIP interface, used to reach the management networks.

.. code-block:: yaml

   network:
     version: 2
     ethernets:
       ens3:
         addresses:
           - "10.254.96.130/24"
         nameservers:
           addresses:
             - 8.8.8.8
           search:
             - netris.local
         routes:
           - to: "default"
             via: "10.254.96.1"
       ens8:
         addresses:
           - 10.8.0.100/24
         routes:
           - to: 10.254.97.0/24
             via: 10.8.0.1
           - to: 10.254.98.0/24
             via: 10.8.0.1

In this example, ``10.254.98.0/24`` is the management subnet where the switches' management ports reside. ``10.254.97.0/24`` is a prefix from which the switches' loopback IPs are allocated. The routes point to the appropriate next-hop gateways reachable through the ``ens8`` interface.

After editing, apply the configuration:

.. code-block:: shell

   sudo netplan apply

.. note::

   Repeat this step on all controller nodes in the HA cluster. Each node must have the same routes so that whichever node is active can reach the management networks.

.. _ztp-deploy-dhcp-server:

10. Deploy the Netris ZTP DHCP Server
-------------------------------------

Deploy the Netris ZTP DHCP server as a Kubernetes workload on the controller cluster, following the same pattern used for other controller services (e.g., the local repository). The manifest is located at:

.. code-block:: shell

   manifests/netris-controller/ztp-dhcp-server.yaml

The ZTP DHCP server is not part of the Netris Controller Helm chart. After you reinstall or upgrade the controller, apply this manifest again from the package of the installed version.

Deploy the ZTP DHCP server by applying the manifest from the first controller node without modifying it:

.. code-block:: shell

   kubectl apply -f manifests/netris-controller/ztp-dhcp-server.yaml

Expected output:

.. code-block:: shell

   deployment.apps/netris-ztp-dhcp-server created

Verify the DHCP server pod is running:

.. code-block:: shell

   kubectl -n netris-controller get pods -l app.kubernetes.io/instance=netris-ztp-dhcp-server

11. Verify ZTP Readiness
-------------------------

After deploying the DHCP server, confirm the following:

1. The ZTP DHCP server pod is in a Running state, as shown in the Dashboard.

.. image:: ../images/ZTP-health.png
   :align: center
   :class: with-shadow

.. raw:: html

  <br />

2. The controller nodes can reach the management subnets (verify with ping from a controller node).
3. Switch MAC addresses are populated in the Netris inventory.
4. The inventory profile has the NOS image and the admin password configured.

Once everything is confirmed, power on the switches. They will automatically perform a DHCP request, receive their configuration from the ZTP server, download and install the NOS image, and register with the Netris Controller.

How ZTP works (Process Summary)
===============================

For reference, here is the sequence of events that occurs when a switch is provisioned via ZTP:

1. The switch powers on with no configuration and sends a DHCP discover on its eth0 (management) interface.
2. The ZTP DHCP server matches the DHCP request to a switch object in Netris using the source MAC address.
3. The server assigns the correct management IP address and provides boot parameters, including the URL of the NOS image on the local repository.
4. The switch downloads and installs the NOS image.
5. After installation, the switch reboots into the new NOS, initiates the ZTP process, which configures the admin credentials from the inventory profile, downloads the Netris switch agent, and establishes a connection to the Netris Controller. A switch may take 10-15 minutes to provision, depending on the switch's hardware and other factors.
6. The switch appears as provisioned in the Netris inventory and begins receiving its intended network configuration.

ZTP with a Non-Netris-Managed Management Network
================================================

Some operators run the out-of-band (OOB) management network themselves, without Netris. ZTP supports this in two ways:

* **Relay to the Netris ZTP DHCP server.** The operator's management gateways relay DHCP requests from switch management segments to the controller. Netris stays the DHCP server for the switches it provisions. This is the simpler option and keeps the DHCP options in step with Netris automatically.
* **Use the operator's own DHCP server.** The operator's DHCP server answers the switches directly and hands out the options Netris ZTP needs.

Netris prerequisites for both methods
-------------------------------------

* Each switch management subnet exists in IPAM with Purpose set to "management" and a default gateway, and its **Controller Management Address** has resolved. The provisioning endpoint on the controller accepts requests only from addresses in management subnets.
* Each switch object in inventory carries the MAC address of the switch's eth0 interface.
* The switch's inventory profile has the **NOS Image** and **NOS Admin Password** set, and the image is in the local repository.
* The controller nodes have routes to the switch management subnets. See :ref:`Configure Static Routes on the Controller Nodes <ztp-static-routes>` above.

Management network requirements
-------------------------------

* Switch management interfaces reach the Controller Management Address of their subnet over HTTP (TCP port 80).
* The controller ingress accepts HTTP requests addressed to an IP address, as it does by default. If the ingress accepts only an FQDN, the provisioning URL returns 404, and the switch installs the NOS but not the Netris agent. See :ref:`404 from the provisioning URL <ztp-provisioning-url-404>` under Troubleshooting.
* There is no source NAT between the switch management interfaces and the controller. The controller accepts provisioning requests only from addresses in management subnets, and identifies the switch by the eth0 MAC address sent with the request. A translated source address outside those subnets is refused with ``403 FORBIDDEN``.

Relay to the Netris ZTP DHCP server
-----------------------------------

On the gateway of each switch management segment, configure a DHCP relay with:

* **Server:** the Controller Management Address shown on that management subnet in IPAM.
* **Source address:** an address the controller nodes can route back to. If the relay sources requests from a loopback, add a static route to it on each controller node.

Deploy the Netris ZTP DHCP server as described in :ref:`Deploy the Netris ZTP DHCP Server <ztp-deploy-dhcp-server>` above.

The Netris ZTP DHCP server answers only switches whose eth0 MAC address is in Netris inventory. Another DHCP server can serve other devices on the same segment, but it must not offer leases to these switches.

Use your own DHCP server
------------------------

If your DHCP server serves all switches, do not deploy the Netris ZTP DHCP server.

Create a reservation for each switch, keyed by its eth0 MAC address. Use the switch's management IP address from Netris inventory as the fixed address: during provisioning, the switch sets that address on eth0 as a static address. Include the following options:

.. list-table::
   :header-rows: 1
   :widths: 25 10 65

   * - Option
     - Code
     - Value
   * - Subnet mask
     - 1
     - The mask of the management subnet.
   * - Router
     - 3
     - The management subnet's default gateway. A switch that receives no default gateway cannot reach the controller.
   * - Host name
     - 12
     - Optional. The switch name in Netris inventory. The agent installation sets the host name.
   * - Default URL
     - 114
     - ``http://<controller-management-address>/repo/ztp_images/<nos-image-file>``. The NOS installer ONIE downloads. ``<nos-image-file>`` is the NOS Image set on the switch's inventory profile.
   * - Cumulus provision URL
     - 239
     - ``http://<controller-management-address>/api/v2/ztp/provision``. The provisioning script Cumulus Linux ZTP runs after the NOS boots.

Example host reservation for ISC DHCP (``dhcpd.conf``):

.. code-block:: text

   option cumulus-provision-url code 239 = text;

   subnet <management-subnet> netmask <netmask> {
     option routers <default-gateway>;
     host <switch-name> {
       hardware ethernet <eth0-mac>;
       fixed-address <switch-management-ip>;
       option host-name "<switch-name>";
       option default-url "http://<controller-management-address>/repo/ztp_images/<nos-image-file>";
       option cumulus-provision-url "http://<controller-management-address>/api/v2/ztp/provision";
     }
   }

Netris does not update your DHCP server. When a subnet's Controller Management Address, a switch's MAC address, or an inventory profile's NOS image changes, update the matching reservations.

Option 239 is specific to NVIDIA Cumulus Linux. For the platforms ZTP supports, see the :doc:`Supported Functionality and Platforms Matrix <../supported-platform-matrix>`.

Troubleshooting
===============

If a switch does not provision as expected, check the following:

**DHCP server logs:** Check the ZTP DHCP server pod logs for DHCP discover/offer/request/ack messages.

.. code-block:: shell

   kubectl -n netris-controller logs -l app.kubernetes.io/instance=netris-ztp-dhcp-server

**MAC address mismatch:** Verify that the MAC address in the Netris inventory matches the eth0 MAC address printed on the switch.

**Network reachability:** From a controller node, ping the management subnet gateway to confirm the static routes are in place.

**DHCP relay:** Confirm the V-Net DHCP relay is pointing to the correct N/S VIP address.

**403 FORBIDDEN from the provisioning URL:** The controller refused the switch's request. Confirm that the switch's management address is in an IPAM subnet with Purpose "management" and that no NAT sits between the switch and the controller. To test from the switch:

.. code-block:: shell

   curl 'http://<controller-management-address>/api/v2/ztp/provision' --header 'Cumulus-Mgmt-Mac: <eth0-mac>'

.. _ztp-provisioning-url-404:

**404 from the provisioning URL:** Check the response body. ``NOT FOUND`` means no Cumulus Linux switch in inventory has that eth0 MAC address. ``404 page not found`` means the controller ingress accepts only an FQDN. ZTP needs HTTP access by IP address. To allow it, save this second Ingress as ``ingress-by-ip.yaml``:

.. code-block:: yaml

   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     annotations:
       traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
       traefik.ingress.kubernetes.io/router.middlewares: netris-controller-compress-middleware@kubernetescrd
     name: netris-controller-ha-web-service-byip
     namespace: netris-controller
   spec:
     ingressClassName: traefik
     rules:
     - http:
         paths:
         - backend:
             service:
               name: netris-controller-ha-web-service-frontend
               port:
                 number: 80
           path: /
           pathType: Prefix
         - backend:
             service:
               name: netris-controller-ha-web-service-backend
               port:
                 number: 80
           path: /api
           pathType: Prefix
         - backend:
             service:
               name: netris-controller-ha-web-service-backend
               port:
                 number: 80
           path: /socket.io
           pathType: Prefix

Apply it on the first controller node:

.. code-block:: shell

   kubectl apply -f ingress-by-ip.yaml

This Ingress serves the whole web UI and API over HTTP by IP address. It is not part of the Helm chart. If you reinstall the controller, apply it again.

**Controller Management Address not resolved:** In IPAM, check the **Controller Management Address** attribute on the switch's management subnet. If it reads ``Not yet resolved``, Netris could not determine which controller address reaches that subnet. Confirm the controller has a route to the subnet and that a controller VIP exists in the subnet the controller uses to reach it. Then check the Controller IP Discovery logs for ``controller IP unresolved`` and the subnet's CIDR:

.. code-block:: shell

   kubectl -n netris-controller logs daemonset/netris-controller-ha-controller-ip-discovery

**NOS image and admin password:** Verify the NOS image name in the Inventory Profile matches the NOS images uploaded to the local repo, and that the profile has a NOS admin password set.

For additional assistance, contact Netris Support.
