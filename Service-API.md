# ErrorObject
{

  "message": "Validation Error",

  "statusCode" : 401,

  "fields": {

     "groupId": ["Should not be null"]

   },

  "httpResponse": {}

}

* **Error message template for empty fields:**
{

  "message": "Argument Error",

  "statusCode" : ,

  "fields": {

     "groupId": ["groupId is required"]

   },

  "httpResponse": {}

}


# AuthService
* **login**(userName, password)
    return { tokenId: }
* **logout**()

# UserService
* **changeUserPassword**(passwordChangeModel)
Parameters
  passwordChangeModel = 
	{
	 newPassword : "newPassword",
	 oldPassword : "oldPassword"
	}

Return HttpStatus.OK
{
	userName : "userName",
	password : null,
	role : null
}

* **createUser**(userResource)
Parameters
  userResource = 
  {
	userName : "userName",
	password : "password",
	role : "ADMIN" || "USER"
  }

Return HttpStatus.CREATED
	CREATED with location like this "http://localhost:8080/users/1"
	
* **getUsers**()
Parameters
	N/A

Return HttpStatus.OK
  {
	userName : "userName",
	password : "password",
	role : "ADMIN" || "USER"
  }
  
* **getUser**(userId)
Parameters
	userId is a string in pathvariable
	
Return HttpStatus.OK
  {
	userName : "userName",
	password : "password",
	role : "ADMIN" || "USER"
  }

* **setRole**(userId, role)
Parameters
	userId is a string in pathvariable
        role is either "ADMIN" or "USER"
	
Return HttpStatus.OK
	

# ContactService
* **getContact**(groupId, contactId)  return promise

    resolve: contact

    reject: errorObject
* **getContactByExample**(groupId, contact)  return promise

    resolve: [contact]

    reject: errorObject
* **getContactsInGroup**(groupId)  return promise

    resolve: [contact]

    reject: errorObject
* **addContactToGroup**(groupId, contact)  return promise

    resolve: contact

    reject: errorObject
* **updateContact**(groupId, contact)  return promise

    resolve: {}

    reject: errorObject
* **deleteContact**(groupId, contactid) 

    resolve: {}

    reject: errorObject
* **validateContact**(contact)  return promise

    resolve: {}

    reject: errorObject

# ContactGroupService

* groupObject:  {
                 "name": "name",
                 "displayName": "displayName"
                }

* **listGroups**()  return promise
    
    resolve: [groupObject]

    reject: errorObject


* **createGroup**(name, displayName) return promise

    resolve: groupObject

    reject: errorObject



* **renameGroup**(name, newDisplayName) return promise
 
    resolve: newGroupObject 

    reject: errorObject