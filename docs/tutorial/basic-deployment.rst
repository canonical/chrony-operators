.. meta::
   :description: A step-by-step tutorial for deploying the Chrony and Chrony client charms for the first time.

.. _tutorial_basic_deployment:

Deploy the Chrony and Chrony client charms for the first time
=============================================================

In this tutorial, we will deploy the Chrony charm and use it as an NTP server
to serve time over the network. We will also deploy the Chrony client to use
the Chrony NTP server we just deployed as its time source.

What you'll do
--------------

1. Set up a Juju model on an LXD controller
2. Deploy the Chrony charm and configure its time sources
3. Deploy the Chrony client charm on an Ubuntu machine
4. Configure the Chrony client charm to use the Chrony charm as its time source

What you'll need
----------------

.. vale Canonical.013-Spell-out-numbers-below-10 = NO

.. SPREAD SKIP

You will need a working station, for example, a laptop, with AMD64 architecture. Your working station
should have at least 4 CPU cores, 8 GB of RAM, and 50 GB of disk space.

.. admonition:: Use an isolated environment

    You can use Multipass to create an isolated environment by running:

    .. code-block::

        multipass launch 24.04 --name charm-tutorial-vm --cpus 4 --memory 8G --disk 50G

    To be able to work inside the Multipass VM, log in with the following command:

    .. code-block:: bash

        multipass shell charm-tutorial-vm

This tutorial requires the following software to be installed on your working station
(either locally or in the Multipass VM):

- Juju 3
- LXD
- ``jq``

Use `Concierge <https://github.com/canonical/concierge>`_ to set up Juju and
LXD:

.. code-block::

    sudo snap install --classic concierge
    sudo concierge prepare -p machine

This first command installs Concierge, and the second command uses Concierge to install
and configure Juju and LXD.

Install ``jq`` to parse the JSON output of Juju commands later in this
tutorial:

.. code-block::

    sudo snap install jq

For this tutorial, Juju must be bootstrapped to an LXD controller.
Concierge should complete this step for you, and you can verify by checking for
``msg="Bootstrapping Juju" provider=lxd controller=concierge-lxd``
in the terminal output and by running ``juju controllers``.

If Concierge did not perform the bootstrap, run:

.. code-block::

    juju bootstrap lxd tutorial-controller

.. SPREAD SKIP END

Set up the environment
----------------------

To manage resources effectively and to separate this tutorial's workload from
your usual work, create a new model in the LXD controller using the following
command:

.. code-block::

    juju add-model chrony-tutorial

Deploy the Chrony charm
-----------------------

First, let's deploy the Chrony charm acting as the NTP server using the
following Juju command:

.. code-block::

    juju deploy chrony

Chrony charms use another NTP server on the network as their own time source.
Let's use Ubuntu's public timeserver as the time source in our tutorial.
Set the ``sources`` configuration of the Chrony charm with:

.. code-block::

    juju config chrony sources=ntp://1.ntp.ubuntu.com,ntp://2.ntp.ubuntu.com

If you want to learn more about the ``sources`` configuration format, you can
read the output of ``juju config chrony`` or check out our guide on
:ref:`how to set up time sources <how_to_setup_time_sources>`.

With ``sources`` configured, Chrony charm units should enter an active state
in the ``juju status`` output.

.. terminal::

    juju status

    Model            Controller  Cloud/Region         Version  SLA          Timestamp
    chrony-tutorial  lxd         localhost/localhost  3.6.28   unsupported  21:50:44+08:00

    App     Version  Status  Scale  Charm   Channel        Rev  Exposed  Message
    chrony           active      1  chrony  latest/stable  115  no

    Unit       Workload  Agent  Machine  Public address  Ports    Message
    chrony/0*  active    idle   0        10.240.160.73   123/udp

    Machine  State    Address        Inst id        Base          AZ           Message
    0        started  10.240.160.73  juju-b068cf-0  ubuntu@24.04  work-laptop  Running

Note down the address of the Chrony charm unit from the ``juju status``
output above. In our example, it's ``10.240.160.73``, but this value might be
different in your deployment.

Deploy the Chrony client charm
------------------------------

Next, we will deploy the Chrony client charm on an Ubuntu machine and use the
Chrony server we just deployed as a time source. First, let's deploy an
Ubuntu machine using the `Ubuntu <https://charmhub.io/ubuntu>`_ charm so it
can be configured with the Chrony client charm.

.. code-block::

    juju deploy ubuntu

Then, deploy the Chrony client charm and attach it to the Ubuntu machine
via a `Juju subordinate relation <https://canonical.com/juju/docs/juju-cli/3.6/reference/relation/#subordinate-relation>`_
using the following Juju command.

.. code-block::

    juju deploy chrony-client
    juju integrate ubuntu chrony-client

Once that succeeds, you should see all units active in the ``juju status``
output.

.. terminal::

    juju status

    Model            Controller  Cloud/Region         Version  SLA          Timestamp
    chrony-tutorial  lxd         localhost/localhost  3.6.28   unsupported  22:15:45+08:00

    App            Version  Status  Scale  Charm          Channel        Rev  Exposed  Message
    chrony                  active      1  chrony         latest/stable  115  no
    chrony-client           active      1  chrony-client  latest/stable   72  no
    ubuntu         24.04    active      1  ubuntu         latest/stable   79  no

    Unit                Workload  Agent  Machine  Public address  Ports    Message
    chrony/0*           active    idle   0        10.240.160.73   123/udp
    ubuntu/0*           active    idle   1        10.240.160.162
      chrony-client/0*  active    idle            10.240.160.162

    Machine  State    Address         Inst id        Base          AZ           Message
    0        started  10.240.160.73   juju-b068cf-0  ubuntu@24.04  work-laptop  Running
    1        started  10.240.160.162  juju-b068cf-1  ubuntu@24.04  work-laptop  Running


By default, the Chrony client charm uses Ubuntu's public NTP server and NTP
pool for time sources. Let's change it to use the Chrony charm we just deployed
as the time source via the ``sources`` configuration of the Chrony client charm.
Here you can use ``jq`` to retrieve the address of the Chrony charm unit from
the ``juju status`` output. If ``jq`` is not installed, you can run
``sudo apt install jq`` to install it.

.. code-block::

    CHRONY_ADDRESS=$(juju status --format json | jq -r '.applications.chrony.units["chrony/0"]["public-address"]')
    juju config chrony-client sources=ntp://$CHRONY_ADDRESS

The Chrony client charm will now configure Chrony on the Ubuntu machine to
use our Chrony charm as the time source. We can confirm this by running the
``chronyc sources`` command inside the Ubuntu machine.

.. terminal::

    juju ssh chrony-client/0 chronyc sources

    MS Name/IP address         Stratum Poll Reach LastRx Last sample
    ===============================================================================
    ^* juju-b068cf-0.lxd             3   6     7    26   -313us[-9430us] +/-  104ms


``juju-b068cf-0.lxd``, which is the hostname of the Chrony charm, confirms that
we are using the Chrony charm as the time source on the machine attached to
the Chrony client. You might see a different hostname in your output as the
hostname are randomly generated by juju.

Clean up the environment
------------------------

Congratulations! You successfully deployed the Chrony charm as an NTP server
and configured the Chrony client charm to synchronize time from it.

You can clean up your environment by following this guide:
`Tear down your test environment <https://documentation.ubuntu.com/juju/3.6/howto/manage-your-juju-deployment/tear-down-your-juju-deployment-local-testing-and-development/>`_

Next steps
----------

You achieved a basic deployment of the charm. If you want to go farther in your deployment
or learn more about the charm, check out these pages:

- Learn :ref:`how to set up time sources <how_to_setup_time_sources>`.
- Learn :ref:`how to enable NTS <how_to_enable_nts>` to secure NTP with Network Time Security (NTS).
