There are two types of services

#### Domain specific services

- domain/
  - location/
    - service.js

A service that is specific to a particular entity type (e.g. getVisitByExtId)

#### Universal services

- domain/
  - entity/
    - service.js

A service that applies to all entity types. Typically the entity type is specified by passing the url as a parameter


   service.getExtId = function(urlBase, type, data) {`
        `var config = service.getHeaders();`
        `data.type = type;`
        `return $http.post($rootScope.restApiUrl + urlBase + "/generateExtId", data, config);`
    `};

