ARG METPLUS_TAG=6.0.0

FROM dtcenter/metplus-analysis:${METPLUS_TAG}

# Install wrf-python from its GitHub release tag because releases after
# 1.3.4.1, which does not build with newer Python, are not on PyPI.
# Install it without its dependencies because it requires basemap,
# which does not support Python 3.14 and is not used by the I-WRF plotting
# scripts (wrf-python only uses basemap if it is installed).
# Install the other wrf-python dependencies that are not already available.
RUN python3 -m pip install --upgrade pip \
  && python3 -m pip install wrapt \
  && python3 -m pip install --no-deps git+https://github.com/NCAR/wrf-python.git@v1.4.2 \
  && python3 -m pip install cartopy
