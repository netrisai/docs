.. meta::
    :description: Maintenance Functions: restart or update the Netris agent, reboot, stop and start configuration enforcement, collect tech-support data, and reprovision switches from the Netris Controller

.. _maintenance-functions:

=====================
Maintenance Functions
=====================

.. contents:: Table of Contents
   :depth: 2
   :local:

Overview
========

Maintenance functions run routine switch maintenance from the Netris Controller: restart or update the Netris agent, reboot the switch, stop and start configuration enforcement, collect tech-support data, and reprovision the switch through ZTP. Run a function on one switch from its menu in Inventory, or on several switches at once with Bulk Action. Each run is a job, and the **Maintenance Function Jobs** page shows its progress and output for every switch.

Netris runs these functions through the RCE agent, a small agent installed on each switch next to the Netris agent. The RCE agent connects to the Controller over mutually authenticated TLS and runs only the functions listed on this page.

Requirements
============

- **Platform.** Switches running NVIDIA Cumulus Linux (NVUE) on amd64 hardware.
- **RCE agent.** The install command in **Network → Inventory → ⋮ → Install Agent** installs the RCE agent together with the Netris agent. After upgrading the Controller to 4.23.0, reinstall the Netris agent once on existing switches with the install command to add the RCE agent. Switches installed or provisioned through ZTP get it automatically. From then on, Netris agent updates run from the Controller with Update Netris Agent.
- **Management VRF.** The ``mgmt`` VRF is configured on the switch. RCE agent setup fails without it.
- **Clock.** The switch clock is synchronized with NTP.
- **Permissions.** The user's permission group has **Edit** on the **Remote Commands** section to run or cancel functions, and **View** to see jobs and their output. Users act only on switches of the tenants they have write access to. Reprovision Node / ZTP also requires the **Permit All** permission group. See :doc:`Accounts <accounts>`.

Running a function
==================

On one switch:

1. Navigate to **Network → Inventory**.
2. Click **⋮** on the switch row and choose the function.
3. Confirm in the dialog. Reboot Node, Update Netris Agent and Reprovision Node / ZTP also ask you to type a word to confirm (see the table below).

.. image:: images/maintenance-functions-row-menu.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Maintenance functions in the Inventory row menu</em></p>

On several switches:

1. Navigate to **Network → Inventory** and select 2 to 20 switches. With more than 20 switches selected, the maintenance functions in **Bulk Action** are unavailable.
2. Click **Bulk Action** and choose the function.
3. The dialog lists the selected switches; remove any you do not want, then confirm once for the whole batch.

.. image:: images/maintenance-functions-bulk-action.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Maintenance functions in Bulk Action</em></p>

A switch runs one function at a time. A function sent to a switch that is already running one is refused with "Agent is already running a maintenance function." Reboot Node is the exception: it stops the running function and reboots the switch.

Bulk Action skips selected switches that cannot run the function and runs it on the rest. The dialog lists the skipped switches with the reason, for example "job already in progress" or "RCE agent offline or unavailable".

Menu items that cannot run on a switch are disabled, and their tooltip gives the reason, for example "RCE agent not enrolled yet" or that the agent is offline.

Functions
=========

.. list-table::
   :header-rows: 1
   :widths: 16 40 18 10 16

   * - Function
     - What it does
     - Confirmation
     - Time limit
     - Can be cancelled
   * - **Restart Netris Agent**
     - Restarts the Netris agent service, including its monitoring. The switch and the RCE agent keep running. Applying configuration and monitoring pause for a short time.
     - Confirm in the dialog
     - 2 minutes
     - Until the agent is confirmed running again
   * - **Update Netris Agent**
     - Installs the Netris agent version you select, higher or lower than the current one. The list shows the versions available for this Controller, per switch operating system. The RCE agent updates itself in the same job.
     - Type ``Update``
     - 10 minutes
     - While the RCE agent is downloading; not once the Netris agent install has started
   * - **Reboot Node**
     - Reboots the switch. A function already running on the switch is stopped after 30 seconds. A switch takes one reboot request at a time; a second one is refused with "Reboot already requested".
     - Type ``Reboot``; a warning appears if the switch is not in Maintenance Mode
     - 10 minutes
     - Until the reboot is issued
   * - **Stop Config Enforcement**
     - The Netris agent keeps generating the switch configuration but stops applying it. See :ref:`maintenance-functions-config-enforcement`.
     - Confirm in the dialog; a warning appears if the switch is not in Maintenance Mode
     - 60 seconds
     - No
   * - **Start Config Enforcement**
     - The Netris agent applies its configuration again.
     - Confirm in the dialog
     - 60 seconds
     - No
   * - **Tech-Support Collect**
     - Collects a tech-support bundle on the switch and uploads it to the Controller. Download it from the job on the Maintenance Function Jobs page.
     - Confirm in the dialog
     - 1 hour
     - Yes, with **Tech-Support Cancel**
   * - **Reprovision Node / ZTP**
     - Wipes the switch and reinstalls it through Zero Touch Provisioning (see :doc:`Zero Touch Provisioning (ZTP) <installation/ztp>`). The switch rejoins the Controller as the same inventory entry, with the Netris agent and the RCE agent installed, and receives its full configuration. No other function runs on the switch until the reprovision ends. A Reboot Node sent during a reprovision waits until the reprovision ends. Inventory shows **Reprovisioning (n sec)** while it runs.
     - Type ``Wipe``
     - 90 minutes
     - No

Tech-support bundles larger than 5 GB are not uploaded, and the job fails. Bundles and job output are kept for 30 days.

Use :doc:`Maintenance Mode <maintenance-mode>` to move traffic off a switch before you reboot it or stop configuration enforcement on it. Maintenance Mode can be turned on and off from the same row menu and Bulk Action.

Confirmation dialogs
--------------------

The dialogs below are for one switch. Bulk Action shows the same dialogs with the selected switches listed.

.. image:: images/maintenance-functions-restart.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Restart Netris Agent confirmation</em></p>

.. image:: images/maintenance-functions-update.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Update Netris Agent, version selection</em></p>

.. image:: images/maintenance-functions-reboot.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Reboot Node confirmation</em></p>

.. image:: images/maintenance-functions-stop-config-enforcement.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Stop Config Enforcement confirmation</em></p>

.. image:: images/maintenance-functions-tech-support-collect.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Tech-Support Collect confirmation</em></p>

.. image:: images/maintenance-functions-reprovision.png
    :align: center
    :class: with-shadow

.. raw:: html

   <p style="text-align: center;"><em>Figure: Reprovision Node / ZTP confirmation</em></p>

.. _maintenance-functions-config-enforcement:

Configuration enforcement
=========================

Stop Config Enforcement holds the switch at its current configuration so you can work on it by hand:

- Changes you make on the switch stay in place.
- Changes saved in the Controller for this switch are kept but not applied.
- Monitoring and telemetry continue.
- The stopped state survives a Netris agent restart and a reboot.

Start Config Enforcement returns the switch to its Netris configuration. On its next run the Netris agent replaces manual changes with the Netris configuration and applies every change saved in the Controller while enforcement was stopped. In Bulk Action, switches with enforcement stopped are selected by default.

Inventory shows the state of each switch in the **Config Enforcement** line:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Value
     - Meaning
   * - Running
     - The Netris agent applies its configuration.
   * - Stopped
     - The Netris agent does not apply its configuration.
   * - Starting (n sec), Stopping (n sec)
     - The function is running.
   * - Unknown
     - The state was not confirmed within 60 seconds, or the RCE agent is offline.

.. tip::
   A switch with enforcement stopped keeps Health OK, and saving a change that uses it gives no warning. Check the Config Enforcement line before you plan changes on a switch.

Maintenance Function Jobs
=========================

Navigate to **Network → Maintenance Function Jobs** to follow every function run. Each job shows its ID, the operation, who started it, when it started, its duration, the nodes, its progress and its status: Queued, Dispatched, Running, Finished, Failed or Cancelled. Filter the list by operation, status and start time, or search by node name, user or operation ID.

Expand a job to see the result for each switch and to open its stdout and stderr output. A Tech-Support Collect job also has a download link for each switch's bundle.

**Cancel** stops a job. It is shown only while the function can still be cancelled (see the table above).

RCE agent certificate
=====================

The RCE agent authenticates with a certificate that is valid for 90 days and renews automatically while the switch can reach the Controller. A switch that cannot reach the Controller for longer than that, for example because it was powered off, needs the RCE agent installed again:

1. In **Network → Inventory**, click **⋮** on the switch row, choose **Install Agent** and copy the install command.
2. Run the command on the switch.

API
===

The same functions are available through the Netris API. Each request creates one job for up to 20 switches, identified by their inventory IDs. A request for more than 20 switches is refused:

.. code-block:: text

   POST /api/v2/remote-commands/jobs
   {"commands":[{"type":"restart-netris-agent"}],"selectionCriteria":{"hwIds":[101, 102]}}

Command types: ``restart-netris-agent``, ``update`` (with ``params.version``), ``reboot``, ``collect-tech-support``, ``stop-config-enforcement``, ``start-config-enforcement``, ``reprovision``, and ``cancel`` (with ``params.jobUuid`` of the job to cancel).

If any switch in the request cannot take the function, for example because it is already running one or its RCE agent is offline, the whole request is rejected and nothing runs on any switch.

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Endpoint
     - Purpose
   * - ``GET /api/v2/maintenance-functions``
     - Functions available and their parameters, including Netris agent versions
   * - ``POST /api/v2/remote-commands/jobs``
     - Start a job
   * - ``GET /api/v2/remote-commands/jobs``, ``GET /api/v2/remote-commands/jobs/{id}``
     - List jobs, read one job and its per-switch results
   * - ``GET /api/v2/remote-commands/agents``
     - RCE agent status of each switch

See Using the Netris API.
