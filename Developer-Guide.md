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

This module is the home of several common views. Currently, this consists of the nav bar and some debugging partials. If there are other common parts of the application that do not belong to specific domain entities, they should be placed here.

### auth

This module is responsible for authenticating against openhds-rest. Hopefully you will not have to modify this.

### baseline

This module contains the controller logic for the baseline visit, as well as the associated views. It has dependencies on the domain module.

### update

This module contains the controller logic for the update round, as well as the associated views. It has dependencies on the domain module.

### audit

This module contains the controller logic for auditing and updating existing entities, as well as the associated views. It has dependencies on the domain module. This is only visible to users with the Data Manager role.

### domain

This module contains domain specific services and the views specific to them. Each service is responsible for making http calls to openhds-rest. Common http operations are under the entity submodule. 

Services are responsible for providing request and response object constructors for EntityService. Entity service will use this to correctly serialize a request and response to and from the backend as appropriate.

# Making a change

The most common change will be updating a view or adding a new service call to openhds-rest.

### Updating a view

### Updating a service

Don't forget to include any new javascript files in app/index.html!

# Testing

Unit tests are located under `/test`. In general, they are driven from the controller layer, but some services have tests as well. They are run with `Karma` using the `Jasmine` framework. The coverage threshold is 80%. If test coverage falls below that, the build will fail.

Acceptance tests are located under `/e2e-tests`. They use `protractor` and `requests`.

# Reporting Bugs

To report a bug or feature request, add a new issue on the github issue tracker.
