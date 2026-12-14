.. _energy-nsf-ncar:

On NSF NCAR HPC
^^^^^^^^^^^^^^^

Follow the compute platform instructions for :ref:`compute-platform-nsf-ncar`
to secure access to and log in to NSF NCAR HPC.

The steps below run the Renewable Energy use case on NSF NCAR HPC systems
using applications containerized with `Apptainer <https://apptainer.org/>`_.
It is recommended that you follow the instructions in each section
in the order presented.

.. dropdown:: Instructions

  .. dropdown:: Run WRF

    .. TODO: Add instructions to set up the environment and run WPS and WRF.

    Instructions for running WPS and WRF will be added soon.
    They will define the **WORKING_DIR**, **WRF_TOP_DIR**, and **APPTAINER_TMPDIR**
    environment variables and clone the I-WRF repository into **${WORKING_DIR}/i-wrf**,
    all of which are used in the METplus steps below.

  .. include:: energy/common/metplus-apptainer.rst
