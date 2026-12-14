.. dropdown:: Run METplus

  METplus compares the WRF output to the New York State Mesonet observations.
  The METplus software and the observation data are each provided
  as a Docker image on DockerHub.

  .. dropdown:: Define Environment Variables for METplus

    Set environment variables to define paths and Docker image names::

        METPLUS_IMAGE=ncar/iwrf-metplus:latest
        OBS_DATA_VOL=renewable_energy-input-obs
        OBS_DATA_IMAGE=ncar/iwrf-data:${OBS_DATA_VOL}.docker
        METPLUS_CONFIG_DIR=~/i-wrf/use_cases/Renewable_Energy/METplus
        METPLUS_OUTPUT_DIR=~/metplus_out

    Create the output directory::

        mkdir -p ${METPLUS_OUTPUT_DIR}

  .. dropdown:: Get METplus Docker Images

    Pull the METplus software image and the observation data image,
    then create a Docker data volume from the observation data image::

        sudo docker pull ${METPLUS_IMAGE}
        sudo docker pull ${OBS_DATA_IMAGE}
        sudo docker create --name ${OBS_DATA_VOL} ${OBS_DATA_IMAGE}

  .. dropdown:: Run METplus Verification

    Run METplus::

        sudo docker run --rm -it \
          --volumes-from ${OBS_DATA_VOL} \
          -v ${WRF_TOP_DIR}:/data/input/wrf \
          -v ${METPLUS_CONFIG_DIR}:/config \
          -v ${METPLUS_OUTPUT_DIR}:/data/output \
          ${METPLUS_IMAGE} \
          /metplus/METplus/ush/run_metplus.py /config/PointStat_renewable_energy.conf

    The command has several arguments and options, which do the following:

    * ``--volumes-from`` makes the observation data available at ``/data/input/obs``.
    * The ``-v`` options map the WRF output, the METplus configuration files,
      and the output directory on the instance to paths within the container.
    * ``${METPLUS_IMAGE}`` is the Docker image to use when creating the container.
    * ``/metplus/METplus/ush/run_metplus.py`` runs METplus with the configuration file
      for this use case.

    METplus runs PointStat twice for each forecast hour:
    once to compare the WRF output to the standard (surface) network observations,
    and once to compare it to the profiler network observations
    at 100 meters above ground level.

  .. dropdown:: Verify Output Generation

    Check that the PointStat output was generated::

        ls -1 ${METPLUS_OUTPUT_DIR}/point_stat

    This should list files ending in ``.stat`` that contain the verification
    statistics in text format.
    Files with names starting with ``point_stat_surface`` contain the statistics for the
    standard network and files starting with ``point_stat_profiler`` contain the statistics
    for the profiler network.
