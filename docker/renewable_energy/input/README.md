# How to create input data volumes

Input will need to be uploaded to DockerHub following both sets of instructions
because data volumes are mounted to Docker and Apptainer differently.

## Stage the data

The observation data are New York State Mesonet (NYSM) observations
for the days covered by the Renewable Energy simulation
(2025-04-07 to 2025-04-09), provided by Jared Lee and stored on NSF NCAR GLADE:

```
/glade/work/jaredlee/nsf_i-wrf/use_cases/renewable_energy/nysm_obs/standard
/glade/work/jaredlee/nsf_i-wrf/use_cases/renewable_energy/nysm_obs/profiler
```

* Create a working directory
* Under the working directory, create a directory called stage/obs
* Copy the daily files from the standard (surface) network into stage/obs/standard
* Copy the daily files from the profiler network into stage/obs/profiler
* Add the station table files to stage/obs:
  * **nysm.csv** - standard network station locations
  * **profiler.csv** - profiler network station locations,
    used to set the location of each profiler station because the profiler files do not include it
* Add a README file to stage/obs containing the NYSM acknowledgement statement
  (see the NYSM [data policy](http://nysmesonet.org/about/data))

The staging directory should look like this:

```
stage/obs/README
stage/obs/nysm.csv
stage/obs/profiler.csv
stage/obs/profiler/20250407.nc
stage/obs/profiler/20250408.nc
stage/obs/profiler/20250409.nc
stage/obs/standard/20250407.nc
stage/obs/standard/20250408.nc
stage/obs/standard/20250409.nc
```

## Docker

* Copy the Dockerfile into the working directory

```
cp i-wrf/docker/renewable_energy/input/Dockerfile.obs /path/to/working_dir/
```

* Run Docker commands from the working directory to build the image and push it to DockerHub

### Observation input data
```
docker build -t ncar/iwrf-data:renewable_energy-input-obs.docker -f Dockerfile.obs .
docker push ncar/iwrf-data:renewable_energy-input-obs.docker
```

The data volume is mounted at **/data/input**, so the observations are found under **/data/input/obs**.

## Apptainer

Load the apptainer module (on NSF NCAR HPC):
```
module load apptainer
```

### Observation input data

Run from the stage directory:
```
cd stage

mksquashfs obs/ input_obs.squashfs
apptainer sif new input_obs.sif
apptainer sif add --datatype 4 --partarch 2 --partfs 1 --parttype 3 input_obs.sif input_obs.squashfs

apptainer registry login --username MY_USERNAME oras://registry-1.docker.io
apptainer push -U input_obs.sif oras://registry-1.docker.io/ncar/iwrf-data:renewable_energy-input-obs.apptainer
```

The image contains the contents of the obs directory, so bind it to **/data/input/obs** with **image-src=/**:
```
export APPTAINER_BIND="/path/to/data-renewable_energy-input-obs.sif:/data/input/obs:image-src=/"
```
