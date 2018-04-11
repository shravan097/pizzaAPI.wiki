Welcome to the pizzaAPI wiki! You will find all the API routes documentation here:
## Table of Contents

- [Users](#user)
- [Manager](#manager)
- [Chef](#chef)
- [Customer](#customer)
- [Delivery](#delivery)


# Users
##  /login
**Type of Request: POST**
<br>
This route can be used to login an user. If logged in succesfully, a **token** will be provided as output that will be valid for **1h**. The token will be used as authentication for any privilledged acess.
<br>
**NOTE**: TOKEN must be kept secured and should be added on HEADER as following to do any privillege actions for certain user.
` key: authorization, value: Bearer TOKEN_HERE`
<br>

**Input:**
``` javascript
{
	"email": "test@test.com", //Type: String, Required
	"password":"test", //Type: String, Required
	"typeOfUser":"Manager" //Type: String, Required
	"store_affiliated_with":"ABC 50th Street Pizza"  //Type: String, Required
}
```

**Output:**
``` javascript
//IF SUCCESSFUL
{
    "message": "Auth Successful",
    "token": "SOME_TOKEN_HERE"
}
```

``` javascript
//IF Authentication Fail
{
    "message": "Auth Failed!"
}
```
``` javascript
// IF NOT VALID, ERROR IS THROWN
{
    "error": "User Invalid!"
}
```
##  /signup
**Type of Request: POST**
<br>
This route can be used to sign up a user.
<br>
**Input:**
``` javascript
{
	"email": "jk@test.com", //Type: String, Required
	"password":"password",  //Type: String, Required
	"typeOfUser":"Manager",  //Type: String, Required
	"name": "Jack",          //Type: String, Required
	"store_affiliated_with":"ABC Pizza Store"  //Type: String, Required
}
````
**Output:**
``` javascript
// IF USER DOES NOT EXIST AND EVERYTHING IS VALID
{
    "message":"User Created"
}
```
``` javascript
// IF USER ALREADY EXISTS
{
    "message":"User Exists!"
}
```
``` javascript
// IF NOT VALID, ERROR IS THROWN
{
    "error":{ ... }
}
```
# Manager

# Chef
## chef/addRecipe
Adds Recipe
Chef must be autheticated with token
Input: 
``` javascript
	"email": "chef1@test.com",
	"recipe":{
		"name":"Apple Pizza",
		"price":18.00,
		"description":"Pizza topped with tomato sauce, cheese, pineapple, and Canadian bacon or ham. Some versions may include peppers, mushrooms, or bacon"
	}		

```
Output: 
` Adds that recipe to the chef's menu `
# Customer


# Delivery
