## Initalizing the docker image
1. Make sure that docker desktop is running
2. Download the ubuntuwithgo image (found in the [Useful Links](https://github.com/Inventhrice/GroundStation_CNDH/wiki/Useful-Links) page)
3. Open a command line to where the image is stored
4. `docker load < ubuntuwithgo.tar`

## Running the container
1. Make sure that docker desktop is running
2. Open a command line in the git foler
3. Run `run.bat`
4. You should be good!

NOTE: The link provided for the image is for developers only. When this semester ends, we will look into either making a build file on making the image or hosting the image itself somewhere.

## Update the image
1. Make a container that has all the changes you wish to implement.
2. Stop the container
3. `docker ps -a`
4. Note the ID of the container
5. `docker commit [ID of container] [name of image]`


## Export a docker image
1. `docker save [image name] > [image name].tar`