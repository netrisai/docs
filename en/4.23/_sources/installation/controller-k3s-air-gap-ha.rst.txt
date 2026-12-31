.. meta::
  :description: Installing HA Netris Controller in Air-Gapped Environments
 
Installing HA Netris Controller in Air-Gapped Environments
===========================================================

.. contents:: Table of Contents
   :local:
   :depth: 4

Why Air-Gapped Installation?
----------------------------
In many production or regulated environments, network connectivity is tightly restricted for security or compliance reasons. An **air-gapped** environment prevents unauthorized external access and ensures no reliance on external artifact repositories. All required components—binaries, container images, and Helm charts—are transferred manually (e.g., via USB, secure copy) and installed entirely offline. This approach:

- **Enhances Security** by limiting the potential attack surface.
- **Ensures Consistency** of the software stack across multiple deployments.
- **Complies** with strict regulatory standards where internet access may be disallowed.


Why a High Availability (HA) Cluster?
-------------------------------------

Running **Netris Controller** on a **high availability (HA)** cluster provides resilience against hardware or software failures. By deploying multiple control-plane nodes, each with redundant services, the cluster can tolerate node downtime without losing critical functionality. Benefits include:

- **Redundancy**: No single point of failure in the control plane or the critical components of Netris Controller.
- **Scalability**: Workloads can be spread across multiple nodes, easing resource constraints.
- **Reliability**: Uninterrupted operation even during maintenance or unexpected issues on a node.



Prerequisites
-------------

1. **Three Servers** in the same private network, each meeting the minimum :doc:`hardware requirements </supported-switch-hardware>` for K3S and Netris Controller.
2. **Two Virtual IP Addresses (VIPs)** and an IP address for each controller node available on that network. The VIPs must be free addresses **in the same subnet as the nodes**, and every node must be able to reach them:
   
  - **KubeAPI VIP** (e.g., 192.168.0.40/32)
  - **Netris Controller VIP** (e.g., 192.168.0.50/32)
  

**Example IP Assignments**
  - Node addresses:
  
    - 192.168.0.1/24 – node1
    - 192.168.0.2/24 – node2
    - 192.168.0.3/24 – node3
  
  - KubeAPI VIP: 192.168.0.40/32
  - Netris Controller VIP: 192.168.0.50/32

.. warning::

   **Stable node IP addresses.** Assign each controller node a fixed IP address — statically on the node (recommended) or by DHCP reservation. K3S and the cluster overlay network bind to the node addresses present during installation, and the cluster does not recover on its own if those addresses change.

   For example, a node whose default route is reached through a dynamically addressed interface builds the cluster overlay on that address. After a reboot or a power outage, the interface comes up with a different address and the Kubernetes cluster breaks.


3. **Default Gateway** configured on each server. If no default route exists, add a dummy route or black-hole route to satisfy K3S requirements.
4. **Air-Gapped Artifacts**. You have the complete set of binaries, container images, Helm charts, CRDs, and manifests in the ``netris-controller-ha/`` folder.
5. **Firewall Rules:** The following ports **must be open between all three nodes** to ensure proper K3S cluster functionality:

  +----------+------------+--------------------------------------------------+
  | Protocol | Port       | Description                                      |
  +==========+============+==================================================+
  | TCP      | 2379-2380  | Required only for HA with embedded etcd          |
  +----------+------------+--------------------------------------------------+
  | TCP      | 6443       | K3S supervisor and Kubernetes API Server         |
  +----------+------------+--------------------------------------------------+
  | UDP      | 8472       | Required only for Flannel VXLAN                  |
  +----------+------------+--------------------------------------------------+
  | TCP      | 10250      | Kubelet metrics                                  |
  +----------+------------+--------------------------------------------------+

  **Ports on the Netris Controller VIP.** Open the following ports to the Netris Controller VIP from the sources listed. Every connection is initiated by the source; the controller does not open connections to switches or SoftGates on these ports. If you deploy the North-South VIP (step 6), the same TCP ports are also served on it: open them from the North-South endpoints that use it.

  .. list-table::
     :header-rows: 1

     * - Port
       - Protocol
       - Source
       - Purpose
       - Required
     * - 443
       - TCP
       - Browsers, API clients (Terraform, Netris Operator), switches and SoftGates
       - Web console, REST API, agent installation
       - Always
     * - 80
       - TCP
       - Switches and SoftGates; browsers
       - Local repository (``http://<controller-management-address>/repo/``); HTTP access to the web console
       - Always in air-gapped installs (local repository)
     * - 50051
       - TCP
       - Switch, SoftGate and other Netris agents
       - gRPC agent channel (TLS)
       - Always
     * - 3033
       - TCP
       - Switch, SoftGate and other Netris agents
       - Telescope monitoring check results
       - Always
     * - 2003
       - TCP
       - Switches and SoftGates
       - Metrics (Graphite plaintext protocol)
       - Always
     * - 4222
       - TCP
       - Switches running the RCE agent
       - Maintenance Functions (NATS, mutual TLS)
       - Only for :doc:`Maintenance Functions <../maintenance-functions>`
     * - 8333
       - TCP
       - Switches running the RCE agent
       - Tech-support bundle upload (S3 API)
       - Only for :doc:`Maintenance Functions <../maintenance-functions>`
     * - 1812, 1813
       - UDP
       - Switches mapped to a Dynamic VPC Group
       - RADIUS authentication and accounting
       - Only with Netris-hosted Dynamic VPC Groups

  RADIUS is served only on the Netris Controller VIP by default. To serve it on the North-South VIP as well, set ``radius-agent.additionalServices``. See :doc:`controller-ha-tuning`.

  The controller does not require outbound Internet access. If you add an Active Directory authentication scheme, the controller connects to the domain controllers on TCP 636 (LDAPS).

6. **Root privileges.** Run these procedures as root or as a user with root privileges. I.e., add ``username ALL=(ALL:ALL) ALL`` to your ``sudoers`` file.

.. warning::
   **CPU AVX Instruction Support Required:** MongoDB requires CPUs with AVX instruction set support. This is commonly missing in virtualized environments (KVM/Proxmox/VMware VMs). Check AVX support before installation:
   
   .. code-block:: bash
   
      cat /proc/cpuinfo | grep avx
   
   If it returns no output, enable AVX support before proceeding.



Obtain the Installation File
----------------------------

Contact `Netris <https://www.netris.io/demo/>`_ to acquire the air-gapped installation package, named **netris-controller-ha-v4.x.x.tar.gz**. This package contains everything you need for an HA deployment of Netris Controller on K3S without internet connectivity.



Steps to Install
----------------


1. Preparing Each Node
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1.1 Transfer the File to the Servers
""""""""""""""""""""""""""""""""""""

Use a secure copy method (e.g., SCP, USB drive) to move the netris-controller-ha-v4.x.x.tar.gz file to all **three** target nodes running Ubuntu 24.04 or RHEL 9.8.


1.2 Extract the Tarball
""""""""""""""""""""""""""""""""""

Once the file is on the servers, extract its contents on **all three nodes**:

.. code-block:: shell

  tar -xzvf netris-controller-ha-v4.x.x.tar.gz

This will create a folder containing all necessary scripts, binaries, images, Helm charts, CRDs, and manifests.


1.3 Navigate to the Installation Directory
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

On **all three nodes**, save the path of the extracted folder (the **package folder**) in ``PKG`` and change to it. Replace the path with yours; it depends on where you extracted the package. For example:

.. code-block:: shell

  PKG=/root/netris-controller-ha-v4.21.0-003
  cd $PKG
  ls $PKG/manifests/kube-vip.yaml

The ``ls`` must print the file path, not ``No such file or directory``. All later steps run from this folder, and the commands that edit files use ``$PKG``. ``PKG`` is lost when you log out: if you open a new SSH session, run the first two lines again.


2. Install K3s and kube-vip
^^^^^^^^^^^^^^^^^^^^^^^^^^^

2.1 Load K3S Binaries and Images
""""""""""""""""""""""""""""""""""""

On **all three nodes**, prepare a local K3s installation. These commands copy the air-gapped K3s images, copy the K3s, Helm and k9s programs to ``/usr/local/bin``, and make the install script executable:

.. code-block:: shell

  sudo mkdir -p /var/lib/rancher/k3s/agent/images/
  sudo cp $PKG/files/k3s/k3s-airgap-images-amd64.tar.zst /var/lib/rancher/k3s/agent/images/k3s-airgap-images-amd64.tar.zst
  sudo cp $PKG/files/k3s/k3s /usr/local/bin/k3s && sudo chmod +x /usr/local/bin/k3s
  sudo cp $PKG/files/k3s/helm /usr/local/bin/helm && sudo chmod +x /usr/local/bin/helm
  sudo cp $PKG/files/k3s/k9s /usr/local/bin/k9s && sudo chmod +x /usr/local/bin/k9s
  sudo chmod +x $PKG/install-k3s.sh


2.2 Initialize the First Node
""""""""""""""""""""""""""""""""""""

On the **first node**:

1. Replace 192.168.0.40 with your Kubernetes API VIP.
2. The command below generates a random cluster token, so you don't type one.

.. code-block:: shell

  cd $PKG
  export K3S_TOKEN="$(openssl rand -hex 32)"
  INSTALL_K3S_VERSION=v1.31.5+k3s1 \
  INSTALL_K3S_SKIP_DOWNLOAD=true \
  K3S_KUBECONFIG_MODE="644" \
  INSTALL_K3S_EXEC='server --cluster-init --tls-san 192.168.0.40 --disable=traefik --disable=servicelb' \
  ./install-k3s.sh
  unset K3S_TOKEN

3. Wait approximately a minute, then check the system pods:

.. code-block:: shell

  kubectl -n kube-system get pods

All pods should be in a Running or Completed state.


2.3 Import Container Images on the First Node
"""""""""""""""""""""""""""""""""""""""""""""

On the **first node**, from the package folder:

.. code-block:: shell

  cd $PKG
  gunzip -f images.tar.gz
  sudo ctr images import images.tar


2.4 Configure kube-vip on the First Node
""""""""""""""""""""""""""""""""""""""""

kube-vip holds the KubeAPI VIP. It needs the images from 2.3 to start. On the **first node**:

1. Open ``manifests/kube-vip.yaml`` in the package folder:

   .. code-block:: shell

     vim $PKG/manifests/kube-vip.yaml

2. Scroll to the bottom; you will see the ``address`` and ``vip_interface`` variables. Edit them:

   - ``address``: replace ``192.168.0.40`` with your KubeAPI VIP.
   - ``vip_interface``: specify your network interface where 192.168.0.1 is located (e.g., ``bond0``).

   Example, with this guide's example KubeAPI VIP and interface (use your own):

   .. code-block:: yaml

             - name: address
               value: 192.168.0.40
             - name: vip_interface
               value: bond0

3. Apply the file:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/kube-vip.yaml

4. Check the kube-vip pod is running and the VIP answers:

   .. code-block:: shell

     kubectl -n kube-system get pods -l app.kubernetes.io/name=kube-vip-ds
     ping -c 3 192.168.0.40

   Expected: one kube-vip pod ``Running``, and 3 replies with ``0% packet loss``.

.. dropdown:: Expected output of the check

  .. code-block:: shell

      NAME                READY   STATUS    RESTARTS   AGE
      kube-vip-ds-s8sbn   1/1     Running   0          9s
      ...
      3 packets transmitted, 3 received, 0% packet loss, time 2003ms


2.5 Join the Second and Third Nodes Through the KubeAPI VIP
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Nodes 2 and 3 join through the KubeAPI VIP, using the cluster token that K3s saved on the first node.

.. warning::

   The token printed below is the secret that lets a server join the cluster: do not share it or save it anywhere else.

1. On the **first node**, print the token and copy the output:

   .. code-block:: shell

     sudo cat /var/lib/rancher/k3s/server/token

2. On the **second** and **third nodes**, save the token to a file. Run the first command, paste the token, press Enter, then press Ctrl+D:

   .. code-block:: shell

     cat > ~/k3s-token
     chmod 600 ~/k3s-token

3. On the second and third nodes, check the saved token: print it and make sure it is the same as the output on the first node.

   .. code-block:: shell

     cat ~/k3s-token

4. On the **second node**, from the package folder, run the join command. Replace both ``192.168.0.40`` with your KubeAPI VIP:

   .. code-block:: shell

     cd $PKG
     export K3S_TOKEN="$(cat ~/k3s-token)"
     INSTALL_K3S_VERSION=v1.31.5+k3s1 \
     INSTALL_K3S_SKIP_DOWNLOAD=true \
     K3S_KUBECONFIG_MODE="644" \
     INSTALL_K3S_EXEC='server --server https://192.168.0.40:6443 --tls-san 192.168.0.40 --disable=traefik --disable=servicelb' \
     ./install-k3s.sh
     unset K3S_TOKEN

5. On the **first node**, run ``kubectl get node`` until the second node shows ``Ready``. Then run the same join command on the **third node**.
6. On the **first node**, run ``kubectl get node`` again: all three nodes should be ``Ready``.

.. dropdown:: Expected output

  .. code-block:: shell

      NAME           STATUS   ROLES                       AGE   VERSION
      ctl-ha-node1   Ready    control-plane,etcd,master   10m   v1.31.5+k3s1
      ctl-ha-node2   Ready    control-plane,etcd,master   3m    v1.31.5+k3s1
      ctl-ha-node3   Ready    control-plane,etcd,master   1m    v1.31.5+k3s1


2.6 Import Container Images on the Second and Third Nodes
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""

1. On the **second** and **third nodes**, from the package folder, import the images:

   .. code-block:: shell

     cd $PKG
     gunzip -f images.tar.gz
     sudo ctr images import images.tar

   Until this is done, the kube-vip pod on these nodes shows ``ErrImagePull``; that is expected.

2. On **all three nodes**, check that three kube-vip pods are running, one per node, and that the VIP answers:

   .. code-block:: shell

     kubectl -n kube-system get pods -l app.kubernetes.io/name=kube-vip-ds
     ping -c 3 192.168.0.40

Expected on each node: three kube-vip pods ``Running``, one per node, and ``0% packet loss``.

.. dropdown:: Expected output

  .. code-block:: shell

      NAME                READY   STATUS    RESTARTS   AGE
      kube-vip-ds-88sdw   1/1     Running   0          10m
      kube-vip-ds-cbgz7   1/1     Running   0          3m
      kube-vip-ds-jh494   1/1     Running   0          1m
      ...
      3 packets transmitted, 3 received, 0% packet loss, time 2003ms


2.7 Remove the Token Copies
"""""""""""""""""""""""""""

When all three nodes have joined, delete the token file from your home folder on the **second** and **third nodes** (K3s keeps its own copy):

.. code-block:: shell

  rm ~/k3s-token

.. warning::

   Only delete ``~/k3s-token`` in your home folder. Do not touch ``/var/lib/rancher/k3s/server/token``; K3s needs it.


3. Add Helm Chart Packages to K3S
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Copy your Helm charts to the K3S static files directory on **all three nodes**:

.. code-block:: shell

  sudo cp $PKG/files/charts/* /var/lib/rancher/k3s/server/static/charts/

You can now perform kubectl or helm commands from any node or a remote machine (after adjusting kubeconfig to point to the VIP).


4. Verify and Scale Core K3S Components
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On the **first node**:

1. Check the pods in the cluster:

   .. code-block:: shell

     kubectl get pods -A

2. Scale key default components to three replicas for redundancy:

   .. code-block:: shell

     kubectl -n kube-system scale deploy/local-path-provisioner --replicas=3
     kubectl -n kube-system scale deploy/coredns --replicas=3
     kubectl -n kube-system scale deploy/metrics-server --replicas=3

3. Confirm they have scaled. After a minute, there should be three ``coredns``, three ``local-path-provisioner`` and three ``metrics-server`` pods, all ``1/1 Running``:

   .. code-block:: shell

     kubectl get pods -A

.. dropdown:: Expected output

  .. code-block:: shell

      NAMESPACE     NAME                                      READY   STATUS    RESTARTS   AGE
      kube-system   coredns-ccb96694c-hhrbz                   1/1     Running   0          49m
      kube-system   coredns-ccb96694c-pq57n                   1/1     Running   0          1m
      kube-system   coredns-ccb96694c-tg7jc                   1/1     Running   0          1m
      kube-system   kube-vip-ds-9f7gk                         1/1     Running   0          11m
      kube-system   kube-vip-ds-j8866                         1/1     Running   0          24m
      kube-system   kube-vip-ds-s8sbn                         1/1     Running   0          43m
      kube-system   local-path-provisioner-5cf85fd84d-c7f7r   1/1     Running   0          49m
      kube-system   local-path-provisioner-5cf85fd84d-hg6cx   1/1     Running   0          1m
      kube-system   local-path-provisioner-5cf85fd84d-wq6tz   1/1     Running   0          1m
      kube-system   metrics-server-5985cbc9d7-74j6n           1/1     Running   0          1m
      kube-system   metrics-server-5985cbc9d7-bdldf           1/1     Running   0          49m
      kube-system   metrics-server-5985cbc9d7-bhrd6           1/1     Running   0          1m


5. Deploy Kube-VIP Cloud Controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We need a second VIP for the Netris Controller load balancer. Run this step on the **first node**.

1. On the **first node only**, open ``manifests/kube-vip-cloud-controller.yaml`` in the package folder:

   .. code-block:: shell

     vim $PKG/manifests/kube-vip-cloud-controller.yaml

2. Locate the ConfigMap and change cidr-global from 192.168.0.50/32 to your planned controller VIP.

   Example, with this guide's example controller VIP (use your own):

   .. code-block:: yaml

     apiVersion: v1
     kind: ConfigMap
     metadata:
       name: kubevip
       namespace: kube-system
     data:
       cidr-global: 192.168.0.50/32

3. Apply:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/kube-vip-cloud-controller.yaml

4. Verify three pods are running:

   .. code-block:: shell

     kubectl -n kube-system get pods -l component=kube-vip-cloud-provider

.. dropdown:: Expected output

  .. code-block:: shell

      NAME                                       READY   STATUS    RESTARTS   AGE
      kube-vip-cloud-provider-6b986c69dc-mcvdj   1/1     Running   0          13s
      kube-vip-cloud-provider-6b986c69dc-nkd9z   1/1     Running   0          13s
      kube-vip-cloud-provider-6b986c69dc-qnzbq   1/1     Running   0          13s


.. _North-South-vip:

6. Deploy North-South controller VIP (optional)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. tip:: The North-South VIP is optional and can be configured later. The North-South VIP typically provides access to the Netris API and :doc:`ZTP functionality </installation/ztp>` for endpoints connected to the North-South fabric.

Run this step on the **first node**.

1. Set ``vip_interface`` (North-South NIC name) in ``$PKG/manifests/kube-vip-ns.yaml``:

   .. code-block:: shell

     vim $PKG/manifests/kube-vip-ns.yaml

2. On the **first node only**, apply:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/kube-vip-ns.yaml

3. Set ``cidr-global`` (North-South VIP address) in ``$PKG/manifests/kube-vip-ns-cloud-controller.yaml``:

   .. code-block:: shell

     vim $PKG/manifests/kube-vip-ns-cloud-controller.yaml

4. Apply it:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/kube-vip-ns-cloud-controller.yaml

**Adding the North-South VIP after installation.** If the controller is already installed, complete the steps above, then on the **first node**:

1. Run the upgrade command from the package folder of the installed version. A newer package upgrades the controller. An older package breaks it, because the database cannot be downgraded.

   .. code-block:: shell

     cd ~/netris-controller-ha-v4.x.x
     ./netris upgrade

2. Confirm that the ``traefik-ns`` service exists:

   .. code-block:: shell

     kubectl get svc -n kube-system traefik-ns


7. Deploy the Netris Controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

7.1 Install the MariaDB Operator
""""""""""""""""""""""""""""""""

Run these commands once, from the **first node**. ``kubectl apply`` acts on the whole cluster, so they are not repeated on the other nodes.

1. CRDs:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/netris-controller/mariadb-operator-crds.yaml

2. Namespace:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/netris-controller/ns.yaml

3. Operator:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/netris-controller/mariadb-operator-hc.yaml

4. Check status:

   .. code-block:: shell

     kubectl get pods -n netris-controller

.. dropdown:: Expected output

  .. code-block:: shell

      NAME                                                              READY   STATUS      RESTARTS   AGE
      helm-install-netris-controller-ha-mariadb-operator-sgcn9          0/1     Completed   0          90s
      netris-controller-ha-mariadb-operator-6d49f86bd6-dlf6j            1/1     Running     0          88s
      netris-controller-ha-mariadb-operator-6d49f86bd6-gqz45            1/1     Running     0          88s
      netris-controller-ha-mariadb-operator-6d49f86bd6-lqjhx            1/1     Running     0          89s
      netris-controller-ha-mariadb-operator-cert-controller-79c42dcqh   1/1     Running     0          87s
      netris-controller-ha-mariadb-operator-cert-controller-79c44v4tv   1/1     Running     0          89s
      netris-controller-ha-mariadb-operator-cert-controller-79c4q9l2g   1/1     Running     0          87s
      netris-controller-ha-mariadb-operator-webhook-9b6dcd979-2jtr6     1/1     Running     0          88s
      netris-controller-ha-mariadb-operator-webhook-9b6dcd979-56pxp     1/1     Running     0          89s
      netris-controller-ha-mariadb-operator-webhook-9b6dcd979-cz5cs     1/1     Running     0          88s

Wait until all pods are ready and in a running or completed state.


7.2 Install Netris Controller
"""""""""""""""""""""""""""""

.. note::

   **Reinstalling to restore a backup?** Apply the KMS master key from the backup **before** running ``./netris install``. See :doc:`Netris Controller Maintenance, Backup and Restore <controller-maintenance-backups>`, Restore step 2.

To change component resource settings before installing, see :doc:`controller-ha-tuning`.

1. On the **first node**, from the package folder (``netris-controller-ha-v4.x.x/``), run the installer:

   .. code-block:: shell

     cd $PKG
     ./netris install

2. Wait 5–10 minutes for all pods to initialize.
3. Check:

   .. code-block:: shell

     kubectl get pods -n netris-controller

Look for multiple pods in Running and Completed states (e.g., mariadb, mongodb, redis, nats, seaweedfs, victoriametrics, web-service, etc.).

.. dropdown:: Expected output (about 6 minutes after ./netris install)

  .. code-block:: shell

      NAME                                                              READY   STATUS      RESTARTS        AGE
      helm-install-netris-controller-ha-mariadb-operator-l9lpt          0/1     Completed   0               13m
      helm-install-netris-controller-ha-qpxk2                           0/1     Completed   0               6m38s
      netris-controller-ha-controller-ip-discovery-5l8m8                1/1     Running     0               6m18s
      netris-controller-ha-controller-ip-discovery-7bw7l                1/1     Running     0               6m18s
      netris-controller-ha-controller-ip-discovery-94bc4                1/1     Running     0               6m18s
      netris-controller-ha-grpc-bf79ffcd4-9bddt                         1/1     Running     0               6m18s
      netris-controller-ha-grpc-bf79ffcd4-ms8mz                         1/1     Running     0               6m18s
      netris-controller-ha-grpc-bf79ffcd4-swvz5                         1/1     Running     0               6m18s
      netris-controller-ha-kms-58bdc7cdd-vtz8k                          1/1     Running     0               6m18s
      netris-controller-ha-mariadb-0                                    1/1     Running     0               5m17s
      netris-controller-ha-mariadb-1                                    1/1     Running     0               5m17s
      netris-controller-ha-mariadb-2                                    1/1     Running     0               5m17s
      netris-controller-ha-mariadb-ha-0                                 2/2     Running     0               6m15s
      netris-controller-ha-mariadb-ha-1                                 2/2     Running     0               6m14s
      netris-controller-ha-mariadb-ha-2                                 2/2     Running     0               6m14s
      netris-controller-ha-mariadb-operator-756fd85d9-5n4rg             1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-756fd85d9-ltx54             1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-756fd85d9-z7hnd             1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-cert-controller-756dvqncd   1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-cert-controller-756dx4rzx   1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-cert-controller-756dz6zst   1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-webhook-5d586d6c8d-4l74m    1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-webhook-5d586d6c8d-5ktc9    1/1     Running     0               13m
      netris-controller-ha-mariadb-operator-webhook-5d586d6c8d-lcgcv    1/1     Running     0               13m
      netris-controller-ha-migration-install-dwzzp                      0/1     Completed   0               6m17s
      netris-controller-ha-mongodb-0                                    1/1     Running     0               6m18s
      netris-controller-ha-mongodb-1                                    1/1     Running     0               5m47s
      netris-controller-ha-mongodb-2                                    1/1     Running     0               5m20s
      netris-controller-ha-nats-0                                       2/2     Running     0               6m18s
      netris-controller-ha-nats-1                                       2/2     Running     0               6m18s
      netris-controller-ha-nats-2                                       2/2     Running     0               6m18s
      netris-controller-ha-nats-box-85d7d6676f-nms6v                    1/1     Running     0               6m18s
      netris-controller-ha-radius-agent-fd57f8fd6-cq5g4                 1/1     Running     0               6m18s
      netris-controller-ha-radius-agent-fd57f8fd6-w92m7                 1/1     Running     0               6m18s
      netris-controller-ha-radius-agent-fd57f8fd6-zlgm8                 1/1     Running     0               6m17s
      netris-controller-ha-redis-node-0                                 2/2     Running     0               6m17s
      netris-controller-ha-redis-node-1                                 2/2     Running     0               5m44s
      netris-controller-ha-redis-node-2                                 2/2     Running     0               5m18s
      netris-controller-ha-seaweedfs-admin-0                            1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-filer-0                            1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-filer-1                            1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-filer-2                            1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-master-0                           1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-master-1                           1/1     Running     0               6m16s
      netris-controller-ha-seaweedfs-master-2                           1/1     Running     0               6m16s
      netris-controller-ha-seaweedfs-s3-544d5c47f4-kkx9w                1/1     Running     0               6m18s
      netris-controller-ha-seaweedfs-s3-544d5c47f4-l9vb4                1/1     Running     0               6m18s
      netris-controller-ha-seaweedfs-s3-544d5c47f4-mxffk                1/1     Running     0               6m18s
      netris-controller-ha-seaweedfs-volume-0                           1/1     Running     0               6m17s
      netris-controller-ha-seaweedfs-volume-1                           1/1     Running     0               6m16s
      netris-controller-ha-seaweedfs-volume-2                           1/1     Running     0               6m16s
      netris-controller-ha-seaweedfs-worker-576645f78f-s7jzs            1/1     Running     0               6m18s
      netris-controller-ha-self-monitoring-6bc57f7c5f-d5l9m             1/1     Running     0               6m17s
      netris-controller-ha-self-monitoring-6bc57f7c5f-n5b69             1/1     Running     0               6m17s
      netris-controller-ha-self-monitoring-6bc57f7c5f-qzfxr             1/1     Running     0               6m17s
      netris-controller-ha-self-monitoring-ha-56c97c578d-cjpgv          1/1     Running     0               6m18s
      netris-controller-ha-smtp-5f789dbb58-ckd2z                        1/1     Running     0               6m18s
      netris-controller-ha-telescope-845cd665b5-c8wg7                   1/1     Running     0               6m16s
      netris-controller-ha-telescope-845cd665b5-hb4nk                   1/1     Running     0               6m16s
      netris-controller-ha-telescope-845cd665b5-sgjp8                   1/1     Running     0               6m17s
      netris-controller-ha-telescope-notifier-848b9c9675-n5vpk          1/1     Running     2 (4m28s ago)   6m17s
      netris-controller-ha-vmc-vminsert-775dd67f49-b6srp                1/1     Running     0               6m18s
      netris-controller-ha-vmc-vminsert-775dd67f49-g7ntt                1/1     Running     0               6m18s
      netris-controller-ha-vmc-vminsert-775dd67f49-tkv6l                1/1     Running     0               6m18s
      netris-controller-ha-vmc-vmselect-0                               1/1     Running     0               6m16s
      netris-controller-ha-vmc-vmselect-1                               1/1     Running     0               5m48s
      netris-controller-ha-vmc-vmselect-2                               1/1     Running     0               5m38s
      netris-controller-ha-vmc-vmstorage-0                              1/1     Running     0               6m16s
      netris-controller-ha-vmc-vmstorage-1                              1/1     Running     0               5m41s
      netris-controller-ha-vmc-vmstorage-2                              1/1     Running     0               5m21s
      netris-controller-ha-web-service-backend-694498cff7-c8w6t         1/1     Running     0               6m16s
      netris-controller-ha-web-service-backend-694498cff7-k2cvg         1/1     Running     0               6m16s
      netris-controller-ha-web-service-backend-694498cff7-rg85w         1/1     Running     0               6m17s
      netris-controller-ha-web-service-frontend-68ccd8d486-6njm5        1/1     Running     0               6m17s
      netris-controller-ha-web-service-frontend-68ccd8d486-h6qgx        1/1     Running     0               6m16s
      netris-controller-ha-web-service-frontend-68ccd8d486-nb5l6        1/1     Running     0               6m16s
      netris-controller-ha-web-session-generator-6c6b4d8d44-69g4w       1/1     Running     0               6m16s
      netris-controller-ha-web-session-generator-6c6b4d8d44-b8zqc       1/1     Running     0               6m16s
      netris-controller-ha-web-session-generator-6c6b4d8d44-l6x68       1/1     Running     2 (4m29s ago)   6m16s


.. _install-local-repo:

8. Set Up the Local Netris Repository
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The Netris Local Repository is essential for environments where switches, SoftGates, or other infrastructure devices don't have direct internet access. By setting up a local repository, you ensure that these devices can still download necessary packages and updates through a local APT repository

1. On the **first node**, deploy the local repo manifests:

   .. code-block:: shell

     kubectl apply -f $PKG/manifests/netris-controller/local-repo.yaml

2. On the **first node**, confirm the pods are running:

   .. code-block:: shell

     kubectl -n netris-controller get pods -l app.kubernetes.io/instance=netris-local-repo

   The pods start one at a time. After about two minutes there should be three, all ``1/1 Running``, one per node.

   .. dropdown:: Expected output

     .. code-block:: shell

         NAME                        READY   STATUS    RESTARTS   AGE   IP           NODE                NOMINATED NODE   READINESS GATES
         netris-local-repo-nginx-0   1/1     Running   0          91s   10.42.1.48   ctl-ha-node2        <none>           <none>
         netris-local-repo-nginx-1   1/1     Running   0          76s   10.42.2.48   ctl-ha-node3        <none>           <none>
         netris-local-repo-nginx-2   1/1     Running   0          62s   10.42.0.54   ctl-ha-node1        <none>           <none>

     (Output with ``-o wide`` added, to show the node of each pod.)

3. Wait until all three local repository pods are ``1/1 Running``. Then run these two commands on **all three nodes**, from the package folder (``netris-controller-ha-v4.x.x/``):

   .. code-block:: shell

     export PVC_PATH=$(kubectl get pv $(kubectl get pvc staticsite-$(kubectl -nnetris-controller get pod -l app.kubernetes.io/instance=netris-local-repo --field-selector spec.nodeName=$(hostname | tr '[:upper:]' '[:lower:]') --no-headers -o custom-columns=":metadata.name") -n netris-controller -o jsonpath="{.spec.volumeName}") -o jsonpath="{.spec.local.path}")
     sudo cp -r $PKG/files/repo ${PVC_PATH}

   Then, on **all three nodes**, check that the files are in place:

   .. code-block:: shell

     ls ${PVC_PATH}/repo

   .. dropdown:: Expected output

     .. code-block:: shell

         dellsonic
         dists
         index.html
         isos
         kea-dhcp4.conf
         keyring.gpg
         migrate2ifupdown
         netris-controller-squid.yaml
         pool
         pubkey.gpg
         ...


9. Validate Your Deployment
^^^^^^^^^^^^^^^^^^^^^^^^^^^

- **Access the Netris Controller** via https://192.168.0.50 (or your assigned FQDN).
- **Confirm all services** (web service, GRPC, Redis, DBs) are running. On the **first node**:

  .. code-block:: shell

    kubectl -n netris-controller get pods

  All pods should be ``Running`` or ``Completed``, as in the expected output of step 7.2.

- **Check cluster health**. On the **first node**:

  .. code-block:: shell

    kubectl get pods -A
    kubectl get nodes

  .. dropdown:: Expected output of kubectl get nodes

    .. code-block:: shell

        NAME           STATUS   ROLES                       AGE   VERSION
        ctl-ha-node1   Ready    control-plane,etcd,master   20h   v1.31.5+k3s1
        ctl-ha-node2   Ready    control-plane,etcd,master   75m   v1.31.5+k3s1
        ctl-ha-node3   Ready    control-plane,etcd,master   72m   v1.31.5+k3s1

All nodes should be Ready; all pods should be Running or Completed.

The Netris Controller is now running as a **highly available, air-gapped** deployment on a three-node K3S cluster.


After Installation
------------------

The air-gapped Netris Controller also includes a local repository/registry. This repository provides all the necessary packages and images for installing various types of Netris agents.

Enable the Local Repository in the Netris Controller Web UI under **Settings > General** (as shown in the screenshots below). Netris serves the repository at ``http://<controller-management-address>/repo/``, using the Controller Management Address resolved for each management subnet, and embeds that URL in the agent installation one-liner. See :doc:`IP Address Management (IPAM) </ipam>` for how that address is resolved.

.. image:: ../images/global-setting-local-repo.png
    :align: center

.. raw:: html

   <p style="text-align: center;"><em>Figure: Local Repository toggle in Settings → General</em></p>

.. image:: ../images/global-setting-local-repo-save.png
    :align: center

.. raw:: html

   <p style="text-align: center;"><em>Figure: Saving the Local Repository setting</em></p>

.. image:: ../images/one-liner-with-local-repo.png
    :align: center

.. raw:: html

   <p style="text-align: center;"><em>Figure: Agent installation one-liner pointing to the local repository</em></p>

For issues or additional assistance, contact Netris Support.


See also
--------

- :doc:`controller-ha-upgrade`
- :doc:`controller-maintenance-backups`
- :doc:`controller-ha-server-node`
