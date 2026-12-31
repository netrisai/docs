.. meta::
  :description: Netris Controller Maintenance, Backup and Restore

Netris Controller Maintenance, Backup and Restore
=================================================

.. contents:: Table of Contents
   :local:
   :depth: 4

This page covers day-2 operation of an HA Netris Controller: taking nodes down for maintenance safely, and backing up and restoring the controller: the MariaDB and MongoDB databases and the KMS master key. To install a new controller, see :doc:`Installing HA Netris Controller in Air-Gapped Environments <controller-k3s-air-gap-ha>`. To upgrade an existing one, see :doc:`Upgrading the HA Netris Controller <controller-ha-upgrade>`.

Maintenance Procedures
----------------------

Proper maintenance procedures are critical for ensuring the continued stability and availability of your Netris Controller HA deployment. Improper shutdown or maintenance sequences can lead to database cluster inconsistencies, particularly with MariaDB, potentially resulting in service disruptions or data corruption.

Node Maintenance Best Practices
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Individual Node Maintenance (Recommended Approach)
""""""""""""""""""""""""""""""""""""""""""""""""""

The safest approach is to perform maintenance on one node at a time, keeping the cluster operational throughout the process:

1. **Identify the primary MariaDB node before starting maintenance**:

   .. code-block:: bash

      kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb

   Note the PRIMARY column output (e.g., ``netris-controller-ha-mariadb-ha-0``)

2. **Find which physical node is hosting the primary MariaDB**:

   .. code-block:: bash

      kubectl -nnetris-controller get pod <primary-pod-name> -o wide

   Note the NODE column (e.g., ``ctl-ha-node1``)

3. **Plan your maintenance order**:

   - Start with nodes NOT hosting the primary MariaDB
   - Leave the node hosting the primary MariaDB for last

4. **For each non-primary node**:

   a. **Cordon the node** to prevent new pods from being scheduled:

      .. code-block:: bash

         kubectl cordon <node-name>

   b. **Drain the node** safely to relocate all running pods:

      .. code-block:: bash

         kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

   c. **Verify pods have been relocated**:

      .. code-block:: bash

         kubectl get pods -A -o wide | grep <node-name>

   d. **Perform maintenance** on the node (updates, reboots, etc.)

   e. **Bring the node back online.**

   f. **Verify the node is ready**:

      .. code-block:: bash

         kubectl get nodes

   g. **Uncordon the node**:

      .. code-block:: bash

         kubectl uncordon <node-name>

   h. **Verify cluster health before proceeding to the next node**:

      .. code-block:: bash

         kubectl get pods -n netris-controller
         kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb

5. **For the node hosting the primary MariaDB**:

   a. **Double-check it's still hosting the primary** (as failover might have occurred):

      .. code-block:: bash

         kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb
         kubectl -nnetris-controller get pod <primary-pod-name> -o wide

   b. Follow the same cordon, drain, maintenance, and uncordon steps as above

Full Cluster Maintenance (When All Nodes Need Simultaneous Maintenance)
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

If you need to shut down multiple nodes simultaneously:

1. **Identify the primary MariaDB node**:

   .. code-block:: bash

      kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb

   Note the PRIMARY column output (e.g., ``netris-controller-ha-mariadb-ha-0``)

2. **Find which physical nodes are hosting each MariaDB instance**:

   .. code-block:: bash

      kubectl -nnetris-controller get pod -l app.kubernetes.io/name=mariadb -o wide

3. **Safe node shutdown sequence**:

   a. **Shutdown secondary/replica nodes first**. For each non-primary node, drain it from any node:

      .. code-block:: bash

         kubectl cordon <non-primary-node>
         kubectl drain <non-primary-node> --ignore-daemonsets --delete-emptydir-data

      Wait at least 1 minute. Then, on the **drained node only**, shut it down before moving to the next node:

      .. code-block:: bash

         sudo shutdown -h now

   b. **Shutdown the primary node last**. Run the shutdown on the **primary node only**:

      .. code-block:: bash

         kubectl cordon <primary-node>
         kubectl drain <primary-node> --ignore-daemonsets --delete-emptydir-data
         sudo shutdown -h now

4. **Safe node startup sequence**:

   a. **Start the node that was hosting the primary MariaDB first**

   b. **Wait until it's fully online** (check with ``kubectl get nodes``)

   c. **Start the remaining nodes** one by one, with at least 2 minutes between each

   d. **Uncordon each node after it's online**:

      .. code-block:: bash

         kubectl uncordon <node-name>

5. **Verify cluster health**:

   .. code-block:: bash

      kubectl get nodes
      kubectl -n netris-controller get pods
      kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb


6. **Rebalance pods across all nodes**:

   After all nodes are back online and uncordoned, restart all deployments to ensure even pod distribution:

   .. code-block:: bash

      kubectl -nnetris-controller rollout restart deployment

   Wait for all pods to restart and reach Running state:

   .. code-block:: bash

      kubectl -nnetris-controller get pods

   Verify that pods are now distributed evenly across all nodes:

   .. code-block:: bash

      kubectl -nnetris-controller get pods -o wide

Verifying MariaDB Cluster Health
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

After maintenance, verify the MariaDB cluster is healthy:

1. **Check MaxScale status**:

   .. code-block:: bash

      kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb

   The STATUS should show ``Running``, and a PRIMARY should be identified

2. **Verify all MariaDB pods are running**:

   .. code-block:: bash

      kubectl -n netris-controller get pods -l app.kubernetes.io/name=mariadb

3. **If issues are detected**, check the operator logs:

   .. code-block:: bash

      kubectl -n netris-controller logs -l app.kubernetes.io/name=mariadb-operator

Maintenance Best Practices
^^^^^^^^^^^^^^^^^^^^^^^^^^

1. **Always perform one-node-at-a-time maintenance** when possible
2. **Never power off nodes** without properly cordoning and draining
3. **Always shut down secondary/replica database nodes before the primary**
4. **Always start the primary node first** when bringing the system back online
5. **Verify cluster health after each node** completes maintenance
6. **Rebalance your workloads** by restarting deployments after all maintenance is complete
7. **Schedule maintenance during low-usage periods**
8. **Create a backup before maintenance**
9. **Document all maintenance activities** in a maintenance log

Backups: what to back up
------------------------

A complete controller backup has three parts. Take them together, keep them together, and restore them together:

.. list-table::
   :header-rows: 1
   :widths: 25 55 20

   * - Part
     - What it holds
     - Automatic backup
   * - MariaDB, database ``netris``
     - The controller's settings and objects: users, tenants, VPCs, Dynamic VPC Groups and so on. Some fields hold secrets sealed by KMS (for example RADIUS passwords of Dynamic VPC Groups), stored as ``kms.v1.`` envelopes.
     - Yes, every 12 hours
   * - MongoDB, database ``netris``
     - Audit log, hardware alarms and the KMS keyring (collection ``kms_keyring``): the keys that seal and open those secrets.
     - Yes, every 12 hours
   * - KMS master key, secret ``netris-controller-ha-kms-master-key``
     - The key that encrypts the keyring.
     - No: back it up yourself

.. warning::

   **The three parts only work together.** The keyring cannot be opened without the master key it was encrypted with, and the secrets in MariaDB cannot be opened without the keyring. KMS adds a new key to the keyring every day and keeps the old ones, so take the MongoDB backup at the same time as the MariaDB backup or after it, never before. A new installation generates a new master key unless the old one is restored first (see *Restore*).

The certificates (KMS, NATS, ``spiffe-root-ca``) do not need a backup: a new installation creates its own, and restored data works with them.

Automatic backups
^^^^^^^^^^^^^^^^^

- **MariaDB:** the MariaDB operator takes a backup every 12 hours into three volumes (``netris-controller-ha-mariadb-backup1``, ``2``, ``3``) and into the controller's own SeaweedFS object store (``mariadb-backup-s3``).
- **MongoDB:** the CronJobs ``netris-controller-ha-mongodb-backup-0``, ``-1`` and ``-2``, one per node, run ``mongodump --archive --gzip`` every 12 hours and delete their backups older than 10 days.

Check that they run:

.. code-block:: bash

   kubectl -n netris-controller get backups
   kubectl -n netris-controller get cronjob | grep mongodb-backup

There should be four MariaDB backups and three MongoDB backup CronJobs. After a backup has run, ``COMPLETE`` shows ``True`` and ``LAST SCHEDULE`` shows when. On a new installation they show ``False`` and ``<none>`` until the first run.

.. dropdown:: Expected output (new installation, before the first run)

  .. code-block:: shell

      NAME                                     COMPLETE   STATUS      MARIADB                           AGE
      netris-controller-ha-mariadb-backup-s3   False      Scheduled   netris-controller-ha-mariadb-ha   41m
      netris-controller-ha-mariadb-backup1     False      Scheduled   netris-controller-ha-mariadb-ha   41m
      netris-controller-ha-mariadb-backup2     False      Scheduled   netris-controller-ha-mariadb-ha   41m
      netris-controller-ha-mariadb-backup3     False      Scheduled   netris-controller-ha-mariadb-ha   41m
      netris-controller-ha-mongodb-backup-0    0 */12 * * *   <none>     False     0        <none>          41m
      netris-controller-ha-mongodb-backup-1    0 */12 * * *   <none>     False     0        <none>          41m
      netris-controller-ha-mongodb-backup-2    0 */12 * * *   <none>     False     0        <none>          41m

.. warning::

   **The automatic backups stay inside the cluster.** The volumes are on the nodes' own disks under ``/var/lib/rancher/k3s/storage/``, and SeaweedFS runs in the cluster. Losing a node, or removing K3s from it, removes the backups on it. They do not include the KMS master key. For disaster recovery, take a full backup (below) and copy it to storage outside the cluster.

Take a full backup
------------------

Run steps 1 to 6 on **one controller node** (for example the **first node**), as root. Step 7 copies the result off the nodes.

1. Create a folder only root can read. The backup holds the master key and the database contents.

   .. code-block:: bash

      NS=netris-controller
      BK=/root/netris-backup-$(date +%Y%m%d-%H%M); mkdir -p $BK; chmod 700 $BK; echo $BK

2. Check MariaDB is ready and find the primary. ``READY`` must be ``True``.

   .. code-block:: bash

      kubectl -n $NS get maxscale netris-controller-ha-mariadb
      PRIMARY=$(kubectl -n $NS get maxscale netris-controller-ha-mariadb --no-headers | awk '{print $4}'); echo $PRIMARY

   .. dropdown:: Expected output

     .. code-block:: shell

         NAME                           READY   STATUS    PRIMARY                             AGE
         netris-controller-ha-mariadb   True    Running   netris-controller-ha-mariadb-ha-0   66m
         netris-controller-ha-mariadb-ha-0

3. Back up MariaDB. The last line must be ``-- Dump completed on <date>``; if it is not, take the dump again.

   .. code-block:: bash

      kubectl -n $NS exec $PRIMARY -c mariadb -- sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" --single-transaction --routines --triggers --databases netris' > $BK/mariadb-netris.sql
      tail -1 $BK/mariadb-netris.sql

   .. dropdown:: Expected output

     .. code-block:: shell

         -- Dump completed on 2026-12-17 13:03:40

4. Back up MongoDB, right after MariaDB. The first line finds the MongoDB primary; the dump is taken from it with the same ``mongodump`` the automatic backup runs. The password is read inside the pod and is not shown. The log lines are normal; it must end with ``gzip OK``.

   .. code-block:: bash

      MP=$(kubectl -n $NS exec netris-controller-ha-mongodb-0 -c mongodb -- mongosh --quiet --eval 'db.hello().primary' | cut -d. -f1); echo $MP
      kubectl -n $NS exec $MP -c mongodb -- sh -c 'mongodump --host 127.0.0.1 -u "$MONGODB_ROOT_USER" -p "$(cat $MONGODB_ROOT_PASSWORD_FILE)" --authenticationDatabase admin --db netris --archive --gzip' > $BK/mongodb-netris.gz
      gunzip -t $BK/mongodb-netris.gz && echo "gzip OK"

   .. dropdown:: Expected output

     .. code-block:: shell

         netris-controller-ha-mongodb-0
         ...  writing `netris.kms_keyring` to `archive on stdout`
         ...  done dumping `netris.kms_keyring` (1 document)
         ...  done dumping `netris.audit_log` (1547 documents)
         ...  done dumping `netris.hw_alarms` (25321 documents)
         gzip OK

5. Back up the KMS master key. The second command prints a checksum, not the key; write it down to compare after a restore.

   .. code-block:: bash

      kubectl -n $NS get secret netris-controller-ha-kms-master-key -o yaml | grep -vE '^\s*(resourceVersion|uid|creationTimestamp):' > $BK/secret-kms-master-key.yaml
      kubectl -n $NS get secret netris-controller-ha-kms-master-key -o jsonpath='{.data.master\.key}' | sha256sum

   .. dropdown:: Expected output (your checksum differs)

     .. code-block:: shell

         54ccb5701c171bef5e022f0b95cd1624ed03766d512f9dddb7065b3aadc0bfe1  -

   .. warning::

      Never print the key itself (``-o yaml`` or ``-o jsonpath`` to the screen). Anyone with this file and the database backups can open every secret in them.

6. Record the version and make checksums. The listing shows five files, none of them empty.

   .. code-block:: bash

      { echo "date: $(date -u +%FT%TZ)"; echo "controller chart: $(kubectl -n $NS get deploy netris-controller-ha-grpc -o jsonpath='{.metadata.labels.helm\.sh/chart}')"; } > $BK/backup-info.txt
      chmod 600 $BK/*; cd $BK && sha256sum backup-info.txt mariadb-netris.sql mongodb-netris.gz secret-kms-master-key.yaml > SHA256SUMS && ls -l; cd -

   .. dropdown:: Expected output

     .. code-block:: shell

         -rw------- 1 root root    344 Dec 17 13:03 SHA256SUMS
         -rw------- 1 root root    132 Dec 17 13:03 backup-info.txt
         -rw------- 1 root root 310676 Dec 17 13:03 mariadb-netris.sql
         -rw------- 1 root root 676191 Dec 17 13:03 mongodb-netris.gz
         -rw------- 1 root root   1035 Dec 17 13:03 secret-kms-master-key.yaml

7. Copy the folder off the nodes to a secure place outside the cluster (backup server, NFS, object storage). Then, in the copied folder, check it. Every line must say ``OK``.

   .. code-block:: bash

      sha256sum -c SHA256SUMS

   .. dropdown:: Expected output

     .. code-block:: shell

         backup-info.txt: OK
         mariadb-netris.sql: OK
         mongodb-netris.gz: OK
         secret-kms-master-key.yaml: OK

Rebuild or move a controller
----------------------------

Use this when the controller has to be installed again on the same or new servers, for example to move it to a new subnet. The data comes back from a full backup.

1. **Take a full backup** (above) and copy it off the nodes. Check the copy: every line of ``sha256sum -c SHA256SUMS`` must say ``OK``.
2. **Write down the version** in ``backup-info.txt`` (``controller chart``) and make sure you have the installation package for exactly that version.
3. **Remove the old cluster from all nodes.** Reinstall the operating system, or contact Netris Support.
4. **Finish all network changes before installing.** Set the final node IPs (for example in netplan) on all nodes first. Changing a node's IP, or running ``netplan apply``, after K3s is installed breaks the cluster and removes the VIP from the interface. Check each node has only its new IP:

   .. code-block:: bash

      ip -br -4 addr

5. **Use VIPs in the nodes' subnet.** The KubeAPI VIP and the controller VIP must be free addresses in the same subnet as the nodes. After install step 2.4, every node must answer ``ping`` to the KubeAPI VIP before the other nodes join.
6. **Follow Restore** below, from step 1. Step 9 covers the new controller address and reconnecting the switches and SoftGates.

Restore
-------

This restores a full backup into a newly installed controller, for example after rebuilding the nodes. It replaces the controller's data with the backup. Step 1 follows the install guide, which says which node each part runs on. Run steps 2 to 8 on the **first node**, as root, with the backup folder copied to that node.

.. warning::

   **Restore into the same controller version.** The MariaDB dump contains the database schema version of the controller it came from. Install the version shown as ``controller chart`` in ``backup-info.txt``.

1. Install up to step 7.1. Follow :doc:`Installing HA Netris Controller in Air-Gapped Environments <controller-k3s-air-gap-ha>` to the end of step 7.1 (MariaDB operator). Do not run ``./netris install`` yet.

   .. note::

      If you install from a package folder that was already used for an install, ``gunzip`` in steps 2.3 and 2.6 prints ``images.tar.gz: No such file or directory``. This is expected: the file was unpacked the first time, and the import works from ``images.tar``.

2. On the **first node**, restore the KMS master key, before the install, so the installer keeps it instead of creating a new one. Replace ``<date>`` with your backup folder's name. All files must say ``OK``, and the checksum must match the one taken with the backup.

   .. code-block:: bash

      NS=netris-controller
      BK=/root/netris-backup-<date>
      cd $BK && sha256sum -c SHA256SUMS; cd -
      kubectl apply -f $BK/secret-kms-master-key.yaml
      kubectl -n $NS get secret netris-controller-ha-kms-master-key -o jsonpath='{.data.master\.key}' | sha256sum

   .. dropdown:: Expected output

     .. code-block:: shell

         backup-info.txt: OK
         mariadb-netris.sql: OK
         mongodb-netris.gz: OK
         secret-kms-master-key.yaml: OK
         secret/netris-controller-ha-kms-master-key created
         54ccb5701c171bef5e022f0b95cd1624ed03766d512f9dddb7065b3aadc0bfe1  -

   .. note::

      **If** ``./netris install`` **already ran:** the installer has created a new key. Apply the backup's key now in the same way, check the checksum, and continue with step 4. ``kubectl apply`` prints a warning about a missing ``last-applied-configuration`` annotation and says ``configured``; this is expected. The restart in step 7 makes KMS use the restored key.

3. On the **first node**, install the controller (install guide step 7.2) and wait until all pods are ``Running`` or ``Completed``. Then check the checksum again: it must still match, which shows the installer kept the restored key.

   .. code-block:: bash

      ./netris install
      kubectl -n $NS get pods
      kubectl -n $NS get secret netris-controller-ha-kms-master-key -o jsonpath='{.data.master\.key}' | sha256sum

4. On the **first node**, check MariaDB is ready and find the primary. Proceed only if ``READY`` is ``True``.

   .. code-block:: bash

      kubectl -n $NS get maxscale netris-controller-ha-mariadb
      PRIMARY=$(kubectl -n $NS get maxscale netris-controller-ha-mariadb --no-headers | awk '{print $4}'); echo $PRIMARY

   .. dropdown:: Expected output

     .. code-block:: shell

         NAME                           READY   STATUS    PRIMARY                             AGE
         netris-controller-ha-mariadb   True    Running   netris-controller-ha-mariadb-ha-0   11m
         netris-controller-ha-mariadb-ha-0

5. On the **first node**, restore MariaDB into the primary; the other two replicate it. Expect no output except ``exit: 0``. Then check that all three replicas show the same number of tables and the same schema version.

   .. code-block:: bash

      kubectl -n $NS exec -i $PRIMARY -c mariadb -- sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD"' < $BK/mariadb-netris.sql
      echo "exit: $?"
      for i in 0 1 2; do kubectl -n $NS exec netris-controller-ha-mariadb-ha-$i -c mariadb -- sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -N netris -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE(); SELECT MAX(version_id) FROM goose_db_version;"'; done

   .. dropdown:: Expected output (example from a 4.21 controller; the numbers are tables and views, then the schema version, and depend on the release)

     .. code-block:: shell

         exit: 0
         171
         4210100
         171
         4210100
         171
         4210100

6. On the **first node**, find the MongoDB primary and restore MongoDB into it. The restore must end with ``0 document(s) failed to restore`` and ``exit: 0``.

   .. code-block:: bash

      MP=$(kubectl -n $NS exec netris-controller-ha-mongodb-0 -c mongodb -- mongosh --quiet --eval 'db.hello().primary' | cut -d. -f1); echo $MP
      kubectl -n $NS exec -i $MP -c mongodb -- sh -c 'mongorestore --host 127.0.0.1 -u "$MONGODB_ROOT_USER" -p "$(cat $MONGODB_ROOT_PASSWORD_FILE)" --authenticationDatabase admin --archive --gzip --drop --nsInclude "netris.*"' < $BK/mongodb-netris.gz
      echo "exit: $?"

   **A large database can take several minutes with no output.** After ``restoring netris.audit_log`` the restore may print nothing while it inserts documents and builds indexes. Do not type in that terminal and do not stop it. From another node, check that it is still working (the count grows, then stops when it is done):

   .. code-block:: bash

      kubectl -n $NS exec netris-controller-ha-mongodb-0 -c mongodb -- sh -c 'mongosh --quiet -u "$MONGODB_ROOT_USER" -p "$(cat $MONGODB_ROOT_PASSWORD_FILE)" --authenticationDatabase admin netris --eval "print(db.audit_log.countDocuments({})); print(db.audit_log.getIndexes().length)"'

   If the restore has finished but the terminal still shows nothing, press Ctrl+C: the data is already restored. ``audit_log`` can have a few documents fewer than the dump reported if the controller wrote to it while the backup ran; that is expected.

   Check that the keyring is the one from the backup: ``updated_at`` must be before the backup was taken, not the time of the new installation.

   .. code-block:: bash

      kubectl -n $NS exec $MP -c mongodb -- sh -c 'mongosh --quiet -u "$MONGODB_ROOT_USER" -p "$(cat $MONGODB_ROOT_PASSWORD_FILE)" --authenticationDatabase admin netris --eval "db.kms_keyring.findOne({}, {version: 1, updated_at: 1})"'

   .. dropdown:: Expected output

     .. code-block:: shell

         netris-controller-ha-mongodb-0
         ...  finished restoring `netris.kms_keyring` (1 document, 0 failures)
         ...
         ...  26905 document(s) restored successfully. 0 document(s) failed to restore.
         exit: 0
         {
           _id: 'keyring',
           version: Long('9'),
           updated_at: ISODate('2026-12-16T15:06:57.850Z')
         }

7. On the **first node**, restart KMS first and wait until it reports ``successfully rolled out``. Then restart gRPC and the backend, so they connect to the KMS that has loaded the restored keyring and master key. Then run the keyring check from step 6 again; it must show the same values.

   .. code-block:: bash

      kubectl -n $NS rollout restart deploy/netris-controller-ha-kms
      kubectl -n $NS rollout status deploy/netris-controller-ha-kms --timeout=300s
      kubectl -n $NS rollout restart deploy/netris-controller-ha-grpc deploy/netris-controller-ha-web-service-backend
      for d in grpc web-service-backend; do kubectl -n $NS rollout status deploy/netris-controller-ha-$d --timeout=300s; done

   If the three are restarted at the same time, gRPC can log ``loadDot1xSecrets(), decrypt failed`` for a few seconds while the old KMS pod is still answering. It retries every few seconds and the errors stop once the new KMS pod is serving.

   .. dropdown:: Expected output

     .. code-block:: shell

         deployment.apps/netris-controller-ha-kms restarted
         deployment "netris-controller-ha-kms" successfully rolled out
         deployment.apps/netris-controller-ha-grpc restarted
         deployment.apps/netris-controller-ha-web-service-backend restarted
         deployment "netris-controller-ha-grpc" successfully rolled out
         deployment "netris-controller-ha-web-service-backend" successfully rolled out

8. On the **first node**, check that all certificates are ready and that there are no KMS errors in the logs. Every certificate must show ``True``, and the log check must print only the ``==`` lines.

   .. code-block:: bash

      kubectl -n $NS get certificates
      for p in $(kubectl -n $NS get pods -o name | grep -E 'ha-kms|ha-grpc|web-service-backend'); do echo "== $p"; kubectl -n $NS logs $p --since=15m | grep -iE 'kms|decrypt|keyring' | grep -iE 'error|fail|denied' | tail -5; done

   Then log in to the web UI with an account from before the backup and check the data is there (tenants, VPCs, Dynamic VPC Groups).

   .. dropdown:: Expected output

     .. code-block:: shell

         NAME                                           READY   SECRET                                         AGE
         netris-controller-ha-kms-ca                    True    netris-controller-ha-kms-ca                    30m
         netris-controller-ha-kms-client-controller     True    netris-controller-ha-kms-client-controller     30m
         netris-controller-ha-kms-server                True    netris-controller-ha-kms-server                30m
         netris-controller-ha-nats-agent-ca             True    netris-controller-ha-nats-agent-ca             30m
         netris-controller-ha-nats-client-tls-backend   True    netris-controller-ha-nats-client-tls-backend   30m
         netris-controller-ha-nats-client-tls-natsbox   True    netris-controller-ha-nats-client-tls-natsbox   30m
         netris-controller-ha-nats-cluster-tls          True    netris-controller-ha-nats-cluster-tls          30m
         netris-controller-ha-nats-server-tls           True    netris-controller-ha-nats-server-tls           30m
         netris-controller-ha-spiffe-root-ca            True    netris-controller-ha-spiffe-root-ca            30m
         == pod/netris-controller-ha-grpc-6869df9df9-5c4d6
         == pod/netris-controller-ha-grpc-6869df9df9-np4bh
         == pod/netris-controller-ha-grpc-6869df9df9-vnmch
         == pod/netris-controller-ha-kms-675f8fcd7f-9knc7
         == pod/netris-controller-ha-web-service-backend-54f6c8bb76-6v6jn
         == pod/netris-controller-ha-web-service-backend-54f6c8bb76-c825d
         == pod/netris-controller-ha-web-service-backend-54f6c8bb76-sp5n2

9. Finish the install guide from step 8 (local repository, only needed if switches and SoftGates have no internet access) and step 9. If the controller address changed (see *Rebuild or move a controller*), check in IPAM that each management subnet shows the new **Controller Management Address**, then run the agent install command again on every switch and SoftGate so they connect to the new controller. When you have confirmed the controller works, delete the backup copies on the nodes and any token copies (``~/k3s-token``).

Summary
-------

- A full backup is MariaDB, MongoDB and the KMS master key, taken together. Restore all three together.
- The automatic backups (every 12 hours) cover MariaDB and MongoDB only, and stay on the nodes. Take full backups and copy them off the nodes.
- Check every backup: the dump's last line, the gzip test and the checksums.
- Restore into the same controller version, put the master key back before ``./netris install``, and restore only when MariaDB is READY.

**For serious database issues**, contact Netris support with:

- Output of ``kubectl -nnetris-controller get maxscale netris-controller-ha-mariadb -o yaml``
- Logs from MariaDB pods and operator
