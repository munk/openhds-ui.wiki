## Required software

You'll need [docker](https://docs.docker.com/) version 1.12 or above and a complete installation of [OpenHDS Rest] (https://github.com/benjamin-heasly/openhds-rest).

## Configure the application

Edit [app/config.json](https://github.com/munk/openhds-ui/blob/master/app/config.json), changing the `openhdsRest` value to the url for your OpenHDS Rest installation.

## Clean dependencies

If you do not have a clean checkout of the repository, you'll need to clean the directory first by removing node_modules.

    rm -rf node_modules app/node_modules

## Build the container

From the root of the repository, run the following command to build an image named `ohdsui`

    docker build -t ohdsui .

## Run the application

This command will run the application on port 8081.

    docker run -p 8081:3000 -it ohdsui

When you start it, the output may say `OpenHDS UI listening on port 3000!`. This is the port used inside the docker container. The above command maps that to 8081 on the host machine.