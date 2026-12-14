.. _use-case-energy:

Renewable Energy Forecasting
============================

Objective
---------

The Renewable Energy use case demonstrates how a WRF simulation can be
evaluated for wind and solar energy applications.
WRF is run for a 48-hour period over New York State,
starting at 06:00 UTC on April 7, 2025, using initial and lateral boundary
conditions from the High-Resolution Rapid Refresh (HRRR).
METplus then verifies the simulation against station observations from the
`New York State Mesonet <https://nysmesonet.org/>`_ (NYSM),
computing statistics such as the mean absolute error and mean error (bias)
of variables relevant to renewable energy,
both at the surface and at wind turbine hub height.

Version Added
-------------

0.4

Datasets
--------

This use case runs the
`Weather Research & Forecasting (WRF) <https://www.mmm.ucar.edu/models/wrf>`_
and `WRF Pre-Processing System (WPS) <https://github.com/wrf-model/WPS>`_
models with data from
`The High-Resolution Rapid Refresh (HRRR) <https://rapidrefresh.noaa.gov/hrrr/>`_.

The WRF output is verified using observations from two NYSM networks:

* The **standard network** of 127 surface stations,
  used to verify 10-meter wind speed, 2-meter temperature,
  and global horizontal irradiance (GHI).
* The **profiler network** of 17 Doppler lidar stations,
  used to verify wind speed 100 meters above ground level.

The observations are provided in a data container that is downloaded
from DockerHub when running METplus.

**NYS Mesonet Data Policy**

All users of NYSM data must agree to the NYSM
`Data Policy and Terms of Use <http://nysmesonet.org/about/data>`_.
Any publication, in any form, that uses NYSM data must reference
Brotzge et al. (2020) and must include the following acknowledgement statement
(also included in the README file of the observation data container):

  This research is made possible by the New York State (NYS) Mesonet.
  Original funding for the NYS Mesonet (NYSM) buildup was provided by
  Federal Emergency Management Agency grant FEMA-4085-DR-NY.
  The continued operation and maintenance of the NYSM is supported by
  National Mesonet Program, University at Albany, Federal and private grants,
  and others.

**Reference**

Brotzge, J. A., J. Wang, C. D. Thorncroft, E. Joseph, N. Bain, N. Bassill, N. Farruggio, J. M. Freedman, K. Hemker, D. Johnston, E. Kane, S. McKim, S. D. Miller, J. R. Minder, P. Naple, S. Perez, J. J. Schwab, M. J. Schwab, and J. Sicker, 2020: A Technical Overview of the New York State Mesonet Standard Network. Journal of Atmospheric and Oceanic Technology, 37, 1827–1845, https://doi.org/10.1175/JTECH-D-19-0220.1.

Running This I-WRF Use Case
---------------------------

Instructions are provided below for running the Renewable Energy use case
on each :ref:`compute-platform` on which it has been tested.

.. include:: energy/nsf-ncar.rst

.. include:: energy/red-cloud.rst

.. include:: energy/jetstream2.rst
