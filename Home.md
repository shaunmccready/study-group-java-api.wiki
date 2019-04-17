# *DISCLAIMER*
This project was created simply as a side project in order to try out new technologies, architectures and just playing around with code.

Some of the design might seem odd or incorrect with respect to architecture, however that was the intention. 
***
## Description of this project
An app that helps students form study groups and organize meeting times for those groups. 
* A student can belong to one or more groups and groups can have an unlimited number of meetings.
* Members can freely join or leave groups.
* Members of the group must indicate whether they will be attending the meeting or not.
* Meetings can be created by any member of the group.
* Groups can only be terminated by the owner of the group.
* Group owners can relinquish group ownership to any other member
***
### This is the current architecture of the app and will be updated as features are added

![Architecture](https://imgur.com/H2Ft9A1.png)


***
## Example Payloads

### UserDTO   
```js
{
  "id": "google-oauth2|1123456789",
  "email": "example@gmail.com",
  "emailVerified": true,
  "name": "Shaun McCready",
  "givenName": "Shaun",
  "familyName": "McCready",
  "picture": "https://pic.googleusercontent.com/photo.jpg",
  "created": "2019-03-06T21:53:23.766+0000",
  "modified": "2019-03-15T20:19:59.765+"
}
```
### GroupDTO
```js
{
  "id": 
  "name": "Example Group",
  "ownerId": "google-oauth2|123456789",
  "created": "2019-03-28T00:27:54.837+"
  "modified": "2019-03-28T00:27:54.837+"
}
```


## End-point descriptions

*  **POST** 	_/user_ `Returns a UserDTO`	- create user from access token (if not already created)  
*  **GET** 	_/user/{id}_ `Returns a UserDTO`	- get a single user's info.
*  **PUT** 	_/user/{id}_	`Returns a UserDTO`		- Update certain fields of a user's info.
*  **GET** 	_/user/{id}/group_ `Returns a List<GroupDTO>`	- get all groups that the user belongs to

*  **POST** 	_/group_	`Returns a GroupDTO`			- create a new group and add the person associated with the access token as owner/admin
*  **GET** 	_/group/{id}_ `Returns a GroupDTO`- get a single group's info
*  **POST** 	_/group/{id}/join_ `Returns a GroupDTO`	- User associated with the access token requests to join group with that id
*  **POST** 	_/group/{id}/leave_ `Returns a GroupDTO` - User associated with the access token leaves group with that id  		
*  **POST** 	_/group/{id}/delete_ `Returns a GroupDTO` - Delete the group with that id, only if you are the admin/owner of the group
*  **POST** 	_/group/{id}/changeOwner/{id}_ `Returns a GroupDTO` - Change ownership of group to the one specified by ID. ADMIN only
