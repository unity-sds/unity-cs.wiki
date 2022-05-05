The following approaches can be used to get JWT tokens in command line, for a user created in a Cognito User Pool.

## Prerequisites Related with the App Client Configured Under the Cognito User Pool

* When creating an App Client under the Cognito User Pool, make sure to select the option: `"Don’t generate a client secret"` (this cannot be changed after creating the App Client).
* Make sure that the `ALLOW_USER_PASSWORD_AUTH` option is enabled for this App Client.

## Approach 1: Using Curl Command

1) Create a JSON file as follows called `auth.json` as follows with, 
   * The username and password of the user
   * The ClientId of the related App Client configured 

Replace `<CLIENT_ID>`, `<USER_NAME>` and the `<USER_PASSWORD>` with correct values.

`auth.json`
```json
{
   "AuthParameters" : {
      "USERNAME" : "<USER_NAME>",
      "PASSWORD" : "<USER_PASSWORD>"
   },
   "AuthFlow" : "USER_PASSWORD_AUTH",
   "ClientId" : "<CLIENT_ID>"
}
```

2) Execute the curl command as follows (make sure to use the correct AWS Region instead of the `<AWS_REGION>` below).

```bash
curl -X POST --data @auth.json \
-H 'X-Amz-Target: AWSCognitoIdentityProviderService.InitiateAuth' \
-H 'Content-Type: application/x-amz-json-1.1' \
https://cognito-idp.<AWS_REGION>.amazonaws.com/
```

## Approach 2: Using AWS CLI

1) Make sure that the AWS CLI is [installed](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and configured in your local environment.

2) Execute the following command (Replace `<CLIENT_ID>`, `<USER_NAME>`, `<USER_PASSWORD>` and `<AWS_REGION>` with correct values).

```bash
aws cognito-idp initiate-auth --region <AWS_REGION> --auth-flow USER_PASSWORD_AUTH --client-id <CLIENT_ID> --auth-parameters USERNAME=<USER_NAME>,PASSWORD=<USER_PASSWORD>
```


## Approach 3: Using Python Requests (in Jupyter Notebooks etc.)

1) Create a JSON file as follows called `auth.json` as follows with, 
   * The username and password of the user
   * The ClientId of the related App Client configured 

Replace `<CLIENT_ID>`, `<USER_NAME>` and the `<USER_PASSWORD>` with correct values.

`auth.json`
```json
{
   "AuthParameters" : {
      "USERNAME" : "<USER_NAME>",
      "PASSWORD" : "<USER_PASSWORD>"
   },
   "AuthFlow" : "USER_PASSWORD_AUTH",
   "ClientId" : "<CLIENT_ID>"
}
```

2) If using a Jupyter Notebook, upload the above `auth.json` to Jupyter Notebook.

3) Execute the following python code to get the token (make sure to use the correct AWS Region instead of the `<AWS_REGION>` below).

```python
import requests
import json

url     = 'https://cognito-idp.<REGION>.amazonaws.com'

# Read auth.json file
auth_file = open("auth.json")
payload = json.load(auth_file)

# Set headers
headers = {
    'X-Amz-Target': 'AWSCognitoIdentityProviderService.InitiateAuth',
    'Content-Type': 'application/x-amz-json-1.1'
}

# POST request
res = requests.post(url, json=payload, headers=headers)

# Print all tokens
print(res.json())

# Print only access token
access_token = res.json()['AuthenticationResult']['AccessToken']
print(access_token)

```


## Results

The both of above approaches will return a response similar the following response with a `access_token`, `id_token` and a `refresh_token` for the given user.

```json

"AuthenticationResult": {
        "AccessToken": "eyJsdhjdsjjkkjkjhjk.........",
        "ExpiresIn": 3600,
        "TokenType": "Bearer",
        "RefreshToken": "eyJjwdwd............",
        "IdToken": "eyGhjwm....."
}
```


