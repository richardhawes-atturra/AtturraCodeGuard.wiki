# Getting Started with Atturra CodeGuard

## Prerequisites:
Before using Atturra CodeGuard, ensure the following:
- **Boomi AtomSphere API Credentials**: Customers need Boomi credentials with at least “API Access privilege”. It is recommended also to use API Tokens rather than passing through actual credentials (see https://help.boomi.com/docs/Atomsphere/Platform/int-Adding_API_tokens_d788aee3-026f-41c5-bebb-bf7f94500db3). Account Priviledge is Optional, it is used to get the name of the account for PDF reports.  The tool will still work without Account access, the account id will be used instead.
- **Atturra CodeGuard API Credentials**: Obtain these from Atturra to access the Atturra CodeGuard services.
- **Atturra CodeGuard API Key**: Obtain these from Atturra to access the Atturra CodeGuard API.
- **Network and Firewall Settings**: Ensure that your network allows connections to the Atturra CodeGuard API endpoint.
  - Host: https://customers.atturra-api.com

## Accessing Atturra CodeGuard
This section provides step-by-step instructions for accessing the Atturra CodeGuard API using OAuth 2.0 authentication and making requests with the necessary headers and parameters.

### Step 1: Obtain an Access Token via OAuth 2.0
Use the authentication details in an OAuth 2.0 request.
#### Request Details
- **Grant Type**: `client_credentials`
- **Scope**: `api://AtturraCodeGuard/.default`
- **Client ID**: (from prerequisites)
- **Client Secret**: (from prerequisites)

#### Sample Request
```
POST /oauth2/v2.0/token HTTP/1.1  
Host: https://login.microsoftonline.com/71c964d0-4ac9-4f3c-bea3-56d60395c6a8  
Content-Type: application/x-www-form-urlencoded  

grant_type=client_credentials  
&client_id=xxxxxxxxxx  
&client_secret=xxxxxxxxxx  
&scope=api://AtturraCodeGuard/.default  
```

#### Response Example
```json
{
  "token_type": "Bearer",
  "expires_in": 3600,
  "access_token": "eyJhbGciOi..."
}
```
Once the access token is obtained, it will be used in the Authorization header for all subsequent API requests.

### Step 2: Create Headers for API Requests
#### Authorization Header
Use the access token as a Bearer Token.
```
Authorization: Bearer <access_token>
```

#### API Key Header
Include the API key obtained from prerequisites.
```
API-Key: <your-api-key>
```

#### Boomi AtomSphere Authorization Header
Concatenate your Boomi username and password as `username:password`, then base64 encode the result. Pass it in the `AS-Authorisation` header.

##### Example
```sh
echo -n "username:password" | base64  
```

If the encoded value is `dXNlcm5hbWU6cGFzc3dvcmQ=`, the header will be:
```
AS-Authorisation: dXNlcm5hbWU6cGFzc3dvcmQ=
```

#### Boomi Account ID
Find the account ID from the Boomi platform URL:

- Example: `https://platform.boomi.com/AtomSphere.html#build;accountId=acmeAccountId12345`
- Here, the **Account ID** is `acmeAccountId12345`.

### Step 3: Make a Request to Atturra CodeGuard API
Below is an example of a request to review a Boomi component.
#### Sample Request
```
GET /codeGuard/v1/accounts/acmeAccountId12345/components/c6d0c5cb-a4b6-4663-aa45-fbeecb883c0c/review HTTP/1.1  
Host: https://customers.atturra-api.com  
Authorization: Bearer <access_token>  
API-Key: <your-api-key>  
AS-Authorisation: dXNlcm5hbWU6cGFzc3dvcmQ=  
```

To retrieve a Component Id to be used in the review, click on the **Revision History** on the bottom right of the canvas, locate the field **Component ID** and copy the UUID.

![Boomi Component Id](images/BoomiComponentId.png)

### API Endpoints for Code Reviews
#### Review a Single Component
The review is initiated from a **single component** only, including that component and any **subcomponents referenced** by it.

`GET /codeGuard/v1/accounts/{accountId}/components/{componentId}/review`
`POST /codeGuard/v1/accounts/{accountId}/components/{componentId}/review`

#### Review a Component Folder
The review is initiated by a **component**, but it **retrieves all components within the same folder** for review, regardless of whether they are referenced by the initial component or not, then follows the same review flow as the Single Component review.

`GET /codeGuard/v1/accounts/{accountId}/components/parent/{componentId}/review`
`POST /codeGuard/v1/accounts/{accountId}/components/parent/{componentId}/review`

- **GET** requests will retrieve the review results.
- **POST** requests allow sending additional parameters in the payload

### Payload for POST Requests
Use the following JSON format for POST requests:
```json
{
  "connectorsLocation": "ACME Account/Connectors Folder",
  "allowedComponentLocations": [
    "ACME Account/Common",
    "ACME Account/Frameworks",
    "ACME Account/Interfaces"
  ],
  "excludeReviewedComponentLocations": [
    "ACME Account/Frameworks"
  ]
}
```

- **connectorsLocation**: Specifies where common connectors are placed.
- **allowedComponentLocations**: List of folders where components are allowed.
- **excludeReviewedComponentLocations**: List of folders to exclude from the review.

### Optional Parameters / Headers
#### timezone – Query Parameter
For timezone formatting in the generated PDF report (e.g., Australia/Melbourne).
```
timezone=Australia/Melbourne
```

#### Accept - Heaeder
To specify the response format (default is application/pdf for **PDF** reports). For **JUnit XML**, use:
```
Accept: application/xml
```

[Home](../Home.md) | [Next -> Using CodeGuard](using-codeguard.md)