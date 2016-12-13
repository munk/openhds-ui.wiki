# Architecture Overview

The entry point for the OpenHDS-UI application is app/index.js. This defines the routes and other configuration. In particular, it handles the CORS configuration that allows us to talk to OpenHDS-REST without an intermediate backend controller.

### components.js

This application reuses a few input components throughout the various forms it uses. In order to simplify the development of views, these were moved to custom directives that handle common patterns.  

### validation.js

One component, `extidinput`, may require project specific validation. This file handles that as a custom directive. Other project specific custom validation directives should be included here.

### config.json

This is for application specific configuration. At the moment it only contains a single value, `openhdsRest`, which is the url of the backend server you wish to develop or deploy against.

### locales

This module is data for translations. To include a new translation, create a json file called `<locale>/translation.json` with all of the fields from `dev/translation.json`.

The configuration for this is an inline script in `index.html`.

### core

### auth

### baseline

### update

### audit

### domain

# Making a change

### Adding a new javascript file

Don't forget to include it in app/index.html!

# Testing

Unit tests are located under `/test`. In general, they are driven from the controller layer, but some services have tests as well. They are run with `Karma` using the `Jasmine` framework. The coverage threshold is 80%. If test coverage falls below that, the build will fail.

Acceptance tests are located under `/e2e-tests`. They use `protractor` and `requests`.

# Known bugs
