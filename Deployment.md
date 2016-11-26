## Required software

You'll need [docker](https://docs.docker.com/) version 1.12 or above, [npm](https://docs.npmjs.com/) version 3 or above, [node](https://nodejs.org/en/docs/) version 6 or above, and a complete installation of [OpenHDS Rest] (https://github.com/benjamin-heasly/openhds-rest).

## Configure the application

Edit [app/config.json](https://github.com/munk/openhds-ui/blob/master/app/config.json), changing the `openhdsRest` value to the url for your OpenHDS Rest installation.

## Install node modules

The application has several dependencies that need to be installed before building the container. Run the following command inside the `app` directory.

    npm install

## Build the container

From the root of the repository, run the following command to build an image named `ohdsui`

    docker build -t ohdsui .

## Run the application

This command will run the application on port 8081.

    docker run -p 8081:3000 -it ohdsui

