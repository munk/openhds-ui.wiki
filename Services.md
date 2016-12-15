# Types

There are two types of services

### Domain specific services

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

### Universal services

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

### Sending data 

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

### Receiving data 

Similarly, we sometimes need to reformat the data sent back to us. Each domain service also has a Response function which acts to reformat the response into the model we expect on the front end

    // visit/service.js
    function Response(entity) {
        return {
            uuid: entity.uuid,
            extId: entity.extId,
            location: entity.location,
            visitDate: entity.visitDate,
            collectionDateTime : entity.collectionDateTime
        };
     }

Typically the Response function is passed a parameter into a mapping function 

    service.getByExtId = function(urlBase, responseClass, extId) {
        var url = $rootScope.restApiUrl + urlBase + '/external/' + extId;
        var responsePromise = $http.get(url, service.getHeaders());
        return $q(function(resolve, reject) {
            responsePromise.then(
                function(response) {
                    var entities = response.data.content.map(responseClass);
                    resolve(entities);
                }
            );
        });
     };

# Request Patterns 

The functionality of the front end requires variation in request types

### Basic endpoint

Only the url is required

    service.getHierarchies = function() {
        var url = $rootScope.restApiUrl + "/locationHierarchies/bulk.json";
        return $http.get(url, headers);
    };

### Get by identifier 

Send parameter as part of url to get a specific entity or list of entities 

    service.getHierarchy = function(uuid) {
        var url = $rootScope.restApiUrl + "/locationHierarchies/" + uuid;
        return $http.get(url, headers);
    };

### Variable list

Sometimes we want to send a list of variables of undetermined length. We have two approaches for this 


When searching for an entity, you can specify any number of fields to restrict the search. In the first approach, we concatenate the key value pairs into the url 

    vm.searchByFields = function(){
        if (vm.currentSearch == null){
            return;
        }
        var tmp = "";
        Object.keys(vm.currentSearch).forEach(function(key){
            if (vm.currentSearch[key] != null){
                tmp = tmp.concat(key + "=" + vm.currentSearch[key] + "&");
            }
        });
        tmp = tmp.substring(0, tmp.length-1);

        vm.queryResult.entityType = vm.entityType;

        switch(vm.entityType){
            case null:
                break;
            case 'location':
                LocationService.getBySearch(tmp)
                    .then(function(response){
                        vm.queryResult.data = response;
                        vm.queryResult.displayCollection = [].concat(response);
                    }, errorHandler);
                break;
        ....

The back end then parses the url into a map to find the collection of entities which match the criteria

    @RequestMapping(value = "/search", method = RequestMethod.GET)
    public List<Location> search(@RequestParam Map<String, String> fields) {
        List<QueryValue> collect = fields.entrySet().stream().map(f -> new QueryValue(f.getKey(),
                                                      f.getValue())).collect(Collectors.toList());
        QueryValue[] queryFields = {};
        queryFields = collect.toArray(queryFields);
        return locationService.findByMultipleValues(new Sort("name"), queryFields).toList();
    }


Alternatively, when submitting an edit to an entity, we check which fields have changed and only send those to the server for updating. Our second approach uses a PUT requests to send the variable list as an object to the back end

    service.submitEdited = function (urlBase, model) {
        var url = $rootScope.restApiUrl + urlBase + "/submitEdited/" + model.uuid;
        var request = model;
        return $http.put(url, request, service.getHeaders())
            .then(function(response){
                console.log(response.status);
            });
    };

The back end treats the received object as a map to update the fields 

    @RequestMapping(value = "/submitEdited/{id}", method = RequestMethod.PUT)
    public ResponseEntity editLocation(@PathVariable String id, @RequestBody Map<String,String> locationStub) {
        Location loc = locationService.findOne(id);
        if(loc == null){
            return new ResponseEntity(HttpStatus.NOT_FOUND);
        }
        if(locationStub.containsKey("name")){
            loc.setName(locationStub.get("name"));
        }
        if(locationStub.containsKey("type")){
            loc.setType(locationStub.get("type"));
        }
        if(locationStub.containsKey("status")){
            loc.setEntityStatus(locationStub.get("status"));
        }
        locationService.recordLocation(loc, loc.getLocationHierarchy().getUuid(),
                                         loc.getCollectedBy().getFieldWorkerId());
        return new ResponseEntity(HttpStatus.CREATED);
    }


