.. dropdown:: Run METplus

  METplus compares the WRF output to the New York State Mesonet observations.
  The METplus software and the observation data are each provided
  as a container image.

  .. dropdown:: Define Environment Variables for METplus

    Define the paths to the METplus configuration files and the directory
    that will hold the verification output::

        METPLUS_CONFIG_DIR=${WORKING_DIR}/i-wrf/use_cases/Renewable_Energy/METplus
        METPLUS_OUTPUT_DIR=${WORKING_DIR}/metplus_out

    Create the output directory::

        mkdir -p ${METPLUS_OUTPUT_DIR}

  .. dropdown:: Get the METplus and Data Container Images

    Pull the METplus software container and the observation data container::

        apptainer pull ${WORKING_DIR}/iwrf-metplus.sif docker://ncar/iwrf-metplus:latest
        apptainer pull ${WORKING_DIR}/data-renewable_energy-input-obs.sif oras://registry-1.docker.io/ncar/iwrf-data:renewable_energy-input-obs.apptainer

    Processing the METplus software image can take up to 15 minutes.

    .. note::

      If an error is displayed when attempting to pull the images,
      you may need to authenticate with DockerHub::

          apptainer remote login --username {USERNAME} docker://docker.io

      where **{USERNAME}** is your DockerHub username.

  .. dropdown:: Configure Container Data Bindings

    Apptainer uses bind mounts to make local directories and container images
    available inside the running container.
    Set the bindings for METplus::

        export APPTAINER_BIND="${WORKING_DIR}/data-renewable_energy-input-obs.sif:/data/input/obs:image-src=/,${WRF_TOP_DIR}:/data/input/wrf,${METPLUS_CONFIG_DIR}:/config,${METPLUS_OUTPUT_DIR}:/data/output,${APPTAINER_TMPDIR}:${APPTAINER_TMPDIR}"

    This configuration provides the container with access to:

    * Observation data from the ``data-renewable_energy-input-obs.sif`` container image at ``/data/input/obs``
    * WRF output at ``/data/input/wrf``
    * METplus configuration files from the I-WRF repository at ``/config``
    * Output directory for writing verification results at ``/data/output``
    * Temporary directory for Apptainer operations

  .. dropdown:: Run METplus Verification

    Run METplus::

        apptainer exec ${WORKING_DIR}/iwrf-metplus.sif /metplus/METplus/ush/run_metplus.py /config/PointStat_renewable_energy.conf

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
