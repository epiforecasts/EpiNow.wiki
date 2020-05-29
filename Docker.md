`{EpiNow}` was developed in a docker container based on the `rocker/geospatial` docker image.

To build the docker image run (from the `EpiNow` directory):

``` bash
docker build . -t epinow
```

Alternatively to use the prebuilt image first login into the GitHub package repository using your GitHub credentials (if you have not already done so) and then run the following:

```bash
# docker login docker.pkg.github.com
docker pull docker.pkg.github.com/epiforecasts/epinow/epinow:latest
docker tag docker.pkg.github.com/epiforecasts/epinow/epinow:latest epinow
```
To run the docker image run:

``` bash
docker run -d -p 8787:8787 --name epinow -e USER=epinow -e PASSWORD=epinow epinow
```

The rstudio client can be found on port :8787 at your local machines ip.
The default username:password is epinow:epinow, set the user with -e
USER=username, and the password with - e PASSWORD=newpasswordhere. The
default is to save the analysis files into the user directory.

To mount a folder (from your current working directory - here assumed to
be `tmp`) in the docker container to your local system use the following
in the above docker run command (as given mounts the whole `epinow`
directory to `tmp`).

``` bash
--mount type=bind,source=$(pwd)/tmp,target=/home/epinow
```

To access the command line run the following:

``` bash
docker exec -ti epinow bash
```