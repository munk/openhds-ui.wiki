# Types

There are two types of services

## Domain specific services

- domain/
  - visit/
    - service.js

A service that is specific to a particular entity type. 

These functions can communicate with the server directly

     service.getHierarchy = function(uuid) {
         var url = $rootScope.restApiUrl + "/locationHierarchies/" + uuid;
         return $http.get(url, headers);
     };

Or serve to specify the domain before passing the request along to an entity service

     var urlBase = "/visits";

     service.getVisitByExtId = function(extId) {
         return EntityService.getByExtId(urlBase, Response, extId);
     };

## Universal services

- domain/
  - entity/
    - service.js

A service that applies to all entity types. Typically the entity type is specified by a urlBase parameter

    service.getExtId = function(urlBase, type, data) {
        var config = service.getHeaders();
        data.type = type;
        return $http.post($rootScope.restApiUrl + urlBase + "/generateExtId", data, config);
    };



# Formatting 

Often times we need to manipulate the format of data to properly communicate with the back end 

## Sending data 

Each domain service contains a Request function that changes the entity into the format the back end expects

    // visit/service.js
    function Request(model) {
        return {
            collectedByUuid: model.fieldWorker.uuid,
            locationUuid: model.location.uuid,
            visit: {
                extId: model.entity.extId,
                visitDate: model.collectionDate,
                collectionDateTime: model.collectionDate
            }
        };
    }

Which is then used by a separate function to send the request

    service.submit = function (urlBase, requestClass, model) {
        var url = $rootScope.restApiUrl + urlBase;
        var request = requestClass(model);
        return $http.post(url, request, service.getHeaders());
    };
