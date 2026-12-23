.. meta::
  :description: Adding and Removing a Server Node (HA Netris Controller)

Adding and Removing a Server Node (HA Netris Controller)
========================================================

.. contents:: Table of Contents
   :local:
   :depth: 3

An HA Netris Controller runs on three servers (nodes) in one K3s cluster. This page explains how to change which servers are in that cluster without stopping the controller:

- **Add a server node:** join a new server to the running cluster through the KubeAPI VIP, with the same token and images as the existing servers.
- **Replace a server node:** add the new server first, then remove the old one, so the cluster never has fewer than three servers.
- **Remove a server node:** take a server out safely, move its workloads, rebuild the database copies that were stored on it, and keep the backups working.

Use this page when a server fails or is being retired, when moving the controller to new hardware, or when growing the cluster from three to five servers. For maintenance on a node that stays in the cluster (patching, reboots), see :doc:`Netris Controller Maintenance, Backup and Restore <controller-maintenance-backups>`. To move the whole controller to new servers or a new subnet, see *Rebuild or move a controller* on that page.

Before you start
----------------

- **Keep an odd number of servers** (3 or 5). The cluster datastore (etcd) needs a majority of servers to keep working: with 3 servers, it survives losing 1.
- **Never go below 3 servers.** To replace a server, add the new one first, then remove the old one.
- **Change one server at a time**, and check the cluster is healthy before the next change.
- **Take an etcd snapshot** first and copy it off the node:

  .. code-block:: bash

     sudo k3s etcd-snapshot save --name before-node-change

- **Take a full backup** and copy it off the nodes: MariaDB, MongoDB and the KMS master key, taken together. Follow *Take a full backup* in :doc:`Netris Controller Maintenance, Backup and Restore <controller-maintenance-backups>`. The automatic backups are stored on the nodes' own disks (under ``/var/lib/rancher/k3s/storage/``), so removing a node also removes the backup copies on it, and they do not include the KMS master key.

.. _controller-ha-add-server-node:

Add a server node
-----------------

1. Prepare the **new node** as in the install guide's **Prerequisites** (size, AVX, a fixed IP on the same network as the other nodes).
2. On the **new node**, run install steps **1** (copy and extract the package) and **2.1** (load K3s binaries).
3. Copy the cluster token. On an **existing node**, print it and copy the output. The token is the secret that lets a server join the cluster: do not share it or save it anywhere else.

   .. code-block:: bash

      sudo cat /var/lib/rancher/k3s/server/token

   On the **new node**, save it to a file: run the first command, paste the token, press Enter, then press Ctrl+D. Then print it and make sure it is the same as the output on the existing node:

   .. code-block:: bash

      cat > ~/k3s-token
      chmod 600 ~/k3s-token
      cat ~/k3s-token

4. On the **new node**, join through the KubeAPI VIP. ``PKG`` is the package folder you set in install step **1**. Replace ``192.168.0.40`` with your KubeAPI VIP:

   .. code-block:: bash

      cd $PKG
      export K3S_TOKEN="$(cat ~/k3s-token)"
      INSTALL_K3S_VERSION=v1.31.5+k3s1 \
      INSTALL_K3S_SKIP_DOWNLOAD=true \
      K3S_KUBECONFIG_MODE="644" \
      INSTALL_K3S_EXEC='server --server https://192.168.0.40:6443 --tls-san 192.168.0.40 --disable=traefik --disable=servicelb' \
      ./install-k3s.sh
      unset K3S_TOKEN

   Using the VIP means you don't need to know which server is up: any running server answers.

5. On the **new node**, import the container images (install step **2.6**) and copy the Helm charts (install step **3**). Until the images are imported, kube-vip and some other pods on the new node show ``ErrImagePull``; that is expected.
6. Check from **any node**:

   .. code-block:: bash

      kubectl get nodes -o wide
      kubectl -n kube-system get pods -o wide | grep kube-vip

   The new node should be ``Ready`` and have a kube-vip pod (added automatically).

7. If a local repository pod (``netris-local-repo-nginx-*``) runs on the new node, copy the repository files on the **new node** (install step **8**, item 3).

**Finally, remove the token copy.** Once the new node is ``Ready``, delete ``~/k3s-token`` from your home folder on the **new node**. K3s keeps its own copy, so it is no longer needed:

.. code-block:: bash

   rm ~/k3s-token

.. warning::

   Only delete ``~/k3s-token`` in your home folder. Do not touch ``/var/lib/rancher/k3s/server/token``; K3s needs it.

Remove a server node
--------------------

Each step says where to run it. A **node that stays** is any node that remains in the cluster. In the examples, ``<NODE>`` is the node you remove.

1. Find what is stored on the node
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On a **node that stays**. Most Netris Controller databases keep their data on the node's own disk (K3s ``local-path`` storage). That data cannot move to another node. Each pod that stores data there will stay ``Pending`` after the node is removed until you rebuild it (step 5). List the volumes on the node and the claims they belong to:

.. code-block:: bash

   kubectl get pv -o custom-columns=PV:.metadata.name,CLAIM:.spec.claimRef.name,NODE:.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0] | grep <NODE>

Also check for backup jobs pinned to the node:

.. code-block:: bash

   kubectl -n netris-controller get cronjob -o custom-columns=NAME:.metadata.name,NODE:.spec.jobTemplate.spec.template.spec.nodeSelector | grep <NODE>

2. Drain the node
^^^^^^^^^^^^^^^^^

On a **node that stays**:

.. code-block:: bash

   kubectl drain <NODE> --ignore-daemonsets --delete-emptydir-data

3. Stop K3s on the node
^^^^^^^^^^^^^^^^^^^^^^^

On the **removed node**:

.. code-block:: bash

   sudo /usr/local/bin/k3s-killall.sh

This stops K3s and its containers but leaves the node's files in place. kube-vip may leave one of your VIP addresses behind on the node's interface. Still on the **removed node**, check, and remove any VIP that is still there (replace ``bond0`` and the address with yours):

.. code-block:: bash

   ip -4 addr show bond0
   sudo ip addr del 192.168.0.50/32 dev bond0

From a **node that stays**, check that both VIPs answer (``ping``), and that the controller web UI still loads.

4. Delete the node from the cluster
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On a **node that stays**:

.. code-block:: bash

   kubectl delete node <NODE>

K3s then removes the node from etcd by itself (the K3s log shows ``Removing etcd member from cluster due to node delete``). Confirm:

.. code-block:: bash

   kubectl get nodes

5. Rebuild the pods that were on the node
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On a **node that stays**, list pods stuck in ``Pending``:

.. code-block:: bash

   kubectl -n netris-controller get pods --field-selector=status.phase=Pending

For each pod that belongs to a StatefulSet (MariaDB, MaxScale, MongoDB, Redis, NATS, SeaweedFS, VictoriaMetrics, local repository), delete its claim and the pod. The StatefulSet recreates both on a live node:

.. code-block:: bash

   kubectl -n netris-controller delete pvc <CLAIM> --wait=false
   kubectl -n netris-controller delete pod <POD>

Do them one at a time and wait for each pod to be ``Running``. The databases copy their data from the other replicas. Then:

- **MariaDB:** check ``kubectl -n netris-controller get mariadb`` shows ``True / Running``.
- **Local repository (nginx):** the new volume is empty. Copy the repository files again (install step **8**, item 3) on the **node where the new pod runs**.
- **VictoriaMetrics:** metric history that was stored only on the removed node is lost.

6. Fix the backup claims and jobs
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Run all of this step on a **node that stays**.

.. warning::

   **Backups stop silently if this step is skipped.** The backup storage (the backup claims) and the MongoDB backup jobs are tied to a node by name. Nothing moves them when a node is removed, and re-running ``./netris install`` does not fix them either.

1. Recreate each backup claim found in step 1 (*Find what is stored on the node*), for example ``netris-controller-ha-mariadb-backup1`` or ``netris-controller-ha-mongodb-backup-0``. The commands save a clean copy, delete the claim and create it again, keeping its Helm labels and annotations. Wait for the ``delete`` to finish before running ``apply``:

   .. code-block:: bash

      CLAIM=<CLAIM>
      kubectl -n netris-controller get pvc $CLAIM -o json | python3 -c 'import json,sys
      d=json.load(sys.stdin); m=d["metadata"]
      for k in ("uid","resourceVersion","creationTimestamp","finalizers","managedFields"): m.pop(k,None)
      a=m.get("annotations",{})
      for k in list(a):
          if k.startswith(("pv.kubernetes.io","volume.kubernetes.io","volume.beta.kubernetes.io")): a.pop(k)
      d["spec"].pop("volumeName",None); d.pop("status",None)
      print(json.dumps(d))' > $CLAIM.json
      kubectl -n netris-controller delete pvc $CLAIM
      kubectl -n netris-controller apply -f $CLAIM.json

2. Point each MongoDB backup CronJob pinned to the removed node at a node that stays (replace the names):

   .. code-block:: bash

      kubectl -n netris-controller patch cronjob <CRONJOB> --type merge -p '{"spec":{"jobTemplate":{"spec":{"template":{"spec":{"nodeSelector":{"kubernetes.io/hostname":"<NEW-NODE>"}}}}}}}'

3. Test each backup once instead of waiting for the schedule. The job should be ``Complete`` and the claim ``Bound``. Delete the test job afterwards:

   .. code-block:: bash

      kubectl -n netris-controller create job --from=cronjob/<CRONJOB> test-<CRONJOB>
      kubectl -n netris-controller get job test-<CRONJOB>

Check the backup claims and jobs again after an upgrade too: an upgrade creates the MongoDB backup jobs again, one per node, and can renumber them.

7. Clean up
^^^^^^^^^^^

On a **node that stays**. Volumes from the removed node stay behind as ``Released``. Delete the ones that were on that node:

.. code-block:: bash

   kubectl get pv | grep Released
   kubectl delete pv <PV>

Delete any leftover ``helper-pod-delete-pvc-*`` pods that are stuck because they target the removed node:

.. code-block:: bash

   kubectl -n kube-system get pods | grep helper-pod-delete-pvc
   kubectl -n kube-system delete pod <POD>

8. Final check
^^^^^^^^^^^^^^

On a **node that stays**:

.. code-block:: bash

   kubectl get nodes
   kubectl get pods -A | grep -v -E 'Running|Completed'
   kubectl -n netris-controller get mariadb

All nodes ``Ready``; the second command shows only its header line; MariaDB ``True / Running``. Save a small change in the controller web UI to confirm writes work.

9. Retire the removed host
^^^^^^^^^^^^^^^^^^^^^^^^^^

K3s is only stopped on the removed node (step 3). Its files and data are still on the disk, and it starts again if the host reboots.

**Want to remove K3s fully?** Run this on the **removed node**. Check the hostname first, so you don't run it on a node that stays:

.. code-block:: bash

   hostname
   sudo /usr/local/bin/k3s-uninstall.sh

To add the same host back to the cluster later, follow :ref:`Add a server node <controller-ha-add-server-node>`.
