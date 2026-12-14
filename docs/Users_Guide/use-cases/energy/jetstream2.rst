.. _energy-jetstream2:

On Jetstream2
^^^^^^^^^^^^^

Follow the compute platform instructions for :ref:`compute-platform-jetstream2`
to secure access to and log in to Jetstream2.

The steps below run the Renewable Energy use case on a Jetstream2 instance
using applications containerized with `Docker <https://www.docker.com/>`_.
It is recommended that you follow the instructions in each section
in the order presented.

.. dropdown:: Instructions

  .. dropdown:: Prepare the Instance and Run WRF

    .. TODO: Add instructions to configure the instance, install Docker,
       clone the I-WRF repository, and run WPS and WRF.

    Instructions for preparing the instance and running WPS and WRF will be added soon.
    They will install Docker, clone the I-WRF repository into **~/i-wrf**,
    and define the **WRF_TOP_DIR** environment variable,
    all of which are used in the METplus steps below.

  .. include:: energy/common/metplus-docker.rst
