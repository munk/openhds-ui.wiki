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

 service.submit = function(fieldWorker, collectionDate, visit, outcome, child, event) {
        var model = {
            fieldWorker: fieldWorker,
            collectionDate: collectionDate,
            visit: visit,
            pregnancyOutcome: outcome,
            child: child,
            event: event
        };
        return EntityService.submit(urlBase, Request, model);
    };

