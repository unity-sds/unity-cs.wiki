# How to Get Cognito JWT Tokens in Command Line

The following approaches can be used to get JWT tokens in command line, for a user created in a Cognito User Pool.

## Prerequisites Related with the App Client Configured Under the Cognito User Pool

* When creating an App Client under the Cognito User Pool, make sure to select the option: "Don’t generate a client secret" (this cannot be changed after creating the App Client).
* Make sure that the ALLOW_USER_PASSWORD_AUTH option is enabled for this App Client.

## Approach 1: Using Curl Command

1) Create a JSON file as follows called `auth.json` as follows with, 
   * The username and password of the user
   * The ClientId of the related App Client configured 

`auth.json`
```json
{
   "AuthParameters" : {
      "USERNAME" : "tempuser",
      "PASSWORD" : "TempPassword^1"
   },
   "AuthFlow" : "USER_PASSWORD_AUTH",
   "ClientId" : "27pg890k87o2nhd6p8puashvs1"
}
```