## Prerequisites:
Before using Atturra CodeGuard, ensure the following:
- **Boomi AtomSphere API Credentials**: Customers need Boomi credentials with at least “API Access” and “Build Read Access” privileges. It is recommended also to use API Tokens rather than passing through actual credentials (see https://help.boomi.com/docs/Atomsphere/Platform/int-Adding_API_tokens_d788aee3-026f-41c5-bebb-bf7f94500db3). Account Privilege is Optional, it is used to get the name of the account for PDF reports.  The tool will still work without Account access, the account id will be used instead.
- **Atturra CodeGuard API Credentials**: Obtain these from Atturra to access the Atturra CodeGuard services.
- **Atturra CodeGuard API Key**: Obtain these from Atturra to access the Atturra CodeGuard API.
- **Network and Firewall Settings**: Ensure that your network allows connections to the Atturra CodeGuard API endpoint.
  - Host: https://customers.atturra-api.com
- (_Optional_) **Download the prepopulated Postman Environment and Collection** (using your api key) from https://customers.atturra-api.com/codeGuard/postman/v1/collection?api-key={{api-key}} and https://customers.atturra-api.com/codeGuard/postman/v1/environment?api-key={{api-key}} - Using the Prepopulated Collection and Variables means you do not need to setup any other requests, the pre-request script handles authentication. All you need to do is fill in the Environment Variables.

## Accessing Atturra CodeGuard Component Review API
This section provides step-by-step instructions for accessing the Atturra CodeGuard Component Review API using OAuth 2.0 authentication and making requests with the necessary headers and parameters.

### Step 1: Obtain an Access Token via OAuth 2.0
Use the authentication details in an OAuth 2.0 request, against the Microsoft OAuth 2.0 end point `https://login.microsoftonline.com/71c964d0-4ac9-4f3c-bea3-56d60395c6a8/oauth2/v2.0/token`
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
AS-Authorisation: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

#### Boomi Account ID
Find the account ID from the Boomi platform URL:

- Example: `https://platform.boomi.com/AtomSphere.html#build;accountId=acmeAccountId12345`
- Here, the **Account ID** is `acmeAccountId12345`.

### Step 3: Make a Request to Atturra CodeGuard Component Review API
Below is an example of a request to review a Boomi component.
#### Sample Request
```bash
POST /codeGuard/v1/accounts/acmeAccountId12345/components/c6d0c5cb-a4b6-4663-aa45-fbeecb883c0c/review HTTP/1.1  
Host: https://customers.atturra-api.com  
Authorization: Bearer <access_token>  
API-Key: <your-api-key>  
AS-Authorisation: dXNlcm5hbWU6cGFzc3dvcmQ=
Content-Type: application/json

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

To retrieve a Component Id to be used in the review, click on the **Revision History** on the bottom right of the canvas, locate the field **Component ID** and copy the UUID.

![Boomi Component Id](https://raw.githubusercontent.com/wiki/richardhawes-atturra/AtturraCodeGuard/Atturra-CodeGuard/images/BoomiComponentId.png)

### API Endpoints for Code Reviews
#### Review a Single Component
The review is initiated from a **single component** only, including that component and any **subcomponents referenced** by it.

##### Request Payload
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

#### customRulesetOverride – Query Parameter

Apply custom rulesets if it's not already associated with your Boomi account id. This will allow you to apply Atturra Naming Standards validation to your review, or you can work with Atturra to have your own rules established.

For *Atturra Naming Standards*, pass in the value of `atturra`:
```
customRulesetOverride: atturra
```

#### branchName – Query Parameter

Initiate a review on a particular Boomi Branch where branching is enabled.

Pass in the name of the branch as it's defined in Boomi:
```
branchName: jira1234-myFeature-int001
```

#### Accept - Header
To specify the response format (default is application/pdf for **PDF** reports). For **JUnit XML**, use:
```
Accept: application/xml
```

#### Ruleset-Version - Header

To run your review against a particular release ruleset, pass in the release id (found on the [Change Log](6.-Change-Log) page i.e. `DEC24`).

This is ideal to use for CI/CD so that the introduction of new rules do not immediately break your pipeline.
```
Ruleset-Version: DEC24
```

#### Applied-Ruleset-Version - Outbound Header

When running a review, the version of the RuleSet being used is returned in this header.
```
Applied-Ruleset-Version: FEB25
```

#### Current-Ruleset-Version - Outbound Header

When running a review, the version of the current RuleSet is returned in this header. This will not change even if the the inbound header `Ruleset-Version` has been set.
```
Current-Ruleset-Version: FEB25
```

## Accessing Atturra CodeGuard Component Review Ruleset API
The Accessing the **Atturra CodeGuard Component Review Ruleset API** uses the same OAuth and API Key is the **Atturra CodeGuard Component Review API**.

### Step 3: Make a Request to Atturra CodeGuard Component Review API
Below is an example of a request to review a Boomi component.
#### Sample Request
```bash
GET /codeGuard/v1-preview/accounts/:accountId/rules HTTP/1.1  
Host: https://customers.atturra-api.com  
Authorization: Bearer <access_token>  
API-Key: <your-api-key>  
```

### Optional Parameters / Headers

#### Accept - Header
To specify the response format (default is application/json for **JSON** response). For **CSV**, use:
```
Accept: text/csv
```

#### customRulesetOverride – Query Parameter

Apply custom rulesets if it's not already associated with your Boomi account id. This will allow you to apply Atturra Naming Standards validation to your review, or you can work with Atturra to have your own rules established.

For *Atturra Naming Standards*, pass in the value of `atturra`:
```
customRulesetOverride: atturra
```

#### Ruleset-Version - Header

To run your review against a particular release ruleset, pass in the release id (found on the [Change Log](6.-Change-Log) page i.e. `DEC24`).

This is ideal to use for CI/CD so that the introduction of new rules do not immediately break your pipeline.
```
Ruleset-Version: DEC24
```


[Home](Home) | [Next -> Using CodeGuard](3.-Using-CodeGuard)