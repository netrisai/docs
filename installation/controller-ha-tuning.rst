.. meta::
  :description: Tuning HA Netris Controller Components

Tuning HA Netris Controller Components
======================================

.. contents:: Table of Contents
   :local:
   :depth: 2

This page covers changing the resource settings of components bundled with the HA Netris Controller, such as MongoDB and Redis. It applies to controllers installed with the Netris installer (``./netris install``).

When to change the defaults
---------------------------

.. list-table::
   :header-rows: 1
   :widths: 60 40

   * - Symptom or need
     - Setting
   * - MongoDB pods reach their CPU limit, or the web console is intermittently unavailable
     - ``mongodb.resourcesPreset``
   * - Redis pods need more resources
     - ``redis.sentinel.resourcesPreset``

       ``redis.replica.resourcesPreset``
   * - RADIUS must be reachable on the North-South VIP
     - ``radius-agent.additionalServices``

All settings live in one ``HelmChartConfig`` named ``netris-controller-ha``, stored in ``/opt/netris/helmchartconfig-netris-controller-ha.yml`` on the first node. Keep every customization in that file, including a custom TLS certificate. ``./netris upgrade`` replaces the values in the cluster with the values in this file.

Check whether MongoDB is throttled
----------------------------------

A MongoDB pod that reaches its CPU limit is throttled and can fail its readiness probe. The default ``large`` preset limits each MongoDB pod to 1.5 CPU (``1500m``).

Run these commands on the **first node**.

1. Look for a MongoDB pod that is not ready or is restarting:

   .. code-block:: shell

      kubectl -n netris-controller get pods -o wide | grep mongodb

2. Compare CPU usage with the limit. A pod at or near ``1500m`` is at its limit:

   .. code-block:: shell

      kubectl -n netris-controller top pod | grep mongodb

3. Confirm throttling. Run this twice, a minute apart, for each MongoDB pod (``-0``, ``-1``, ``-2``). The pod is throttled if ``nr_throttled`` and ``throttled_usec`` keep rising:

   .. code-block:: shell

      kubectl -n netris-controller exec netris-controller-ha-mongodb-0 -- cat /sys/fs/cgroup/cpu.stat

4. Check that every node has room for a larger preset:

   .. code-block:: shell

      kubectl describe node <node> | grep -A6 -E '^Capacity|^Allocatable'
      kubectl describe node <node> | grep -A10 'Allocated resources'
      kubectl top node

Choose a preset
---------------

.. list-table::
   :header-rows: 1
   :widths: 28 18 18 18 18

   * - Preset
     - CPU request
     - CPU limit
     - Memory request
     - Memory limit
   * - ``large`` (default)
     - 1
     - 1.5
     - 2 GiB
     - 3 GiB
   * - ``xlarge``
     - 1
     - 3
     - 3 GiB
     - 6 GiB
   * - ``2xlarge``
     - 1
     - 6
     - 3 GiB
     - 12 GiB

Values are per pod. MongoDB and Redis replicas default to ``large``, and Redis Sentinel to ``small``.

Set values before installation
------------------------------

1. On the **first node**, open the configuration file in the package folder before running ``./netris install``:

   .. code-block:: shell

      cd netris-controller-ha-v4.x.x
      vim installer/src/hcfg-netris-controller-airgap.yml

2. Uncomment the component and set its value. Keep the indentation:

   .. code-block:: yaml
      :dedent: 0

        valuesContent: |-
          mongodb:
            resourcesPreset: 2xlarge

3. Save the file and continue with step 7.2 of :doc:`Installing HA Netris Controller in Air-Gapped Environments <controller-k3s-air-gap-ha>`.

Change values after installation
--------------------------------

1. On the **first node**, open the configuration file:

   .. code-block:: shell

      vim /opt/netris/helmchartconfig-netris-controller-ha.yml

   If the file does not exist, do not create it by hand. Run ``./netris upgrade`` from the package folder of the running version first. It creates the file and keeps any existing values.

2. Set the values and keep any that are already there. This example raises the MongoDB preset:

   .. code-block:: yaml

      apiVersion: helm.cattle.io/v1
      kind: HelmChartConfig
      metadata:
        name: netris-controller-ha
        namespace: netris-controller
      spec:
        failurePolicy: abort
        valuesContent: |-
          mongodb:
            resourcesPreset: 2xlarge

3. Apply the change from the package folder of the Netris Controller version that is currently running. A newer package upgrades the controller. An older package breaks it, because the database cannot be downgraded.

   .. code-block:: shell

      cd ~/netris-controller-ha-v4.x.x
      ./netris upgrade

   The kube-vip and MongoDB pods restart one at a time, and no maintenance window is needed. A mistake in the configuration file makes the upgrade fail.

4. Verify the new requests and limits:

   .. code-block:: shell

      kubectl get sts -n netris-controller netris-controller-ha-mongodb -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\t"}{.resources}{"\n"}{end}'

5. Confirm that all MongoDB pods return to ``Running`` and ready:

   .. code-block:: shell

      kubectl -n netris-controller get pods | grep mongodb

Values in this file persist across Netris Controller upgrades.
