UserService
* 

ContactService
* 

ContactGroupService
* listGroups():
    HTTP request: 'GET' 
    URI: '/groups' 
    HEADERS: 'Authorization' 
    REQUEST BODY: empty
    returns: HttpStatus 200 OK
             [{
                 name: name,
                 displayName: displayName
             } {
                 name: name2,
                 displayName: displayName2
             }  { ...     
             }]
