# ErrorObject
{

  "message": "Validation Error",

  "statusCode" : 401,

  "fields": {

     "groupId": ["groupId should not be null"]

   },

  "httpResponse": {}

}

* **Error message template for empty fields:**
{

  "message": "Argument Error",

  "fields": {

     "groupId": ["groupId is required"]

   },

}


# AuthService
* **login**(loginModel)
Parameters
 loginModel = 
{
 userName : "userName",
 password: "password"
}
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
* **updateContact**(groupId, contactId, contact)  return promise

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
                    "id": {
                        "userName":"Admin",
                        "contactGroupName":"name1"
                    },
                    "displayName":"displayName1"
                };

* **listGroups**()  return promise
    
    resolve: [groupObject]

    reject: errorObject


* **createGroup**(groupObject) return promise

    resolve: groupObject

    reject: errorObject



* **renameGroup**(groupObject) return promise
 
    resolve: groupObject

    reject: errorObject

# Rest API return values and status codes
Retruns


* /login - authenticate - POST
	status:  HttpStatus.OK
	body: {
		tokenId,
		role
	}
	
	status: HttpStatus.UNAUTHORIZED, HttpStatus.BAD_REQUEST
	
* /groups - createGroup - POST, PUT
	status: HttpStatus.OK
	body: {
		name,
		displayName
	}
	URL location
	
	
* /groups/{groupId}/contacts - GET, POST
	status: HttpStatus.CREATED, HttpStatus.OK
	body: {
		firstName,
		lastName,
		homeEmail,
		workEmail,
		nickName,
		jobTitle,
		contactGroups: [
			{
				name,
				displayName
			}
		]
	}
	URL location

* /groups/{groupId}/contacts/{contactId} - GET, PUT, DELETE
	status: HttpStatus.OK
	body: {
		firstName,
		lastName,
		homeEmail,
		workEmail,
		nickName,
		jobTitle,
		contactGroups: [
			{
				name,
				displayName
			}
		]
	}
	
* /search - POST
	status: HttpStatus.OK
	body: {
		firstName,
		lastName,
		homeEmail,
		workEmail,
		nickName,
		jobTitle,
		contactGroups: [
			{
				name,
				displayName
			}
		]
	}
	
* /users/changepassword - PUT
	status: HttpStatus.OK, HttpStatus.NOT_ACCEPTABLE
	body: {
		userName,
		password,
		role
	}
	
* /users/create - POST
	status: HttpStatus.FORBIDDEN
	URL location
	
* /users/ - GET
	status: HttpStatus.OK
	body: [
		{
			userName,
			password,
			role
		}
	]
	
* /users/{userId} - GET
	status: HttpStatus.OK, HttpStatus.NOT_FOUND, HttpStatus.FORBIDDEN
	body: {
			userName,
			password,
			role
	}
	
	
	
	