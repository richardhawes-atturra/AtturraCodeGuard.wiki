# Using CodeGuard
This section outlines practical ways to use Atturra CodeGuard, focusing on obtaining PDF reports for comprehensive insights or **JUnit XML reports** for automated quality checks. These scenarios cover usage with Postman, Newman, and CI/CD frameworks.
## Using Postman for Comprehensive Reports
Use Postman to easily trigger code reviews and retrieve detailed PDF reports.
1. **Initiate Review**:
    1. Send a **GET** or **POST** request to the appropriate CodeGuard API endpoint, providing the **component ID**.
    2. Ensure the **Accept** header is blank or set to application/pdf
2. **Receive PDF Report**:
    1. The API will return a **PDF report** detailing any issues, bad practices, and recommendations for improvements.

![Atturra CodeGuard PDF Report](images/ACG-PDF-Report-Page1.png)

## Using Postman/Newman for JUnit XML Reports
Follow a similar approach to obtain JUnit XML reports, useful for automated testing.
1. **Initiate Review**:
    1. Send the review request using Postman.
    2. Use the same API endpoints as in the previous scenario.
    3. Set the Accept header to application/xml to receive the response in JUnit XML format.
2. **Receive JUnit XML Report**:
    1. The API returns a **JUnit XML report**
3. **Postman Tests**:
    1. Set up Postman Tests to automatically validate the report and identify any code quality issues. (See Postman Test Script for a sample test script below)
4. **Using Newman**:
    1. Run automated tests with Newman.

<details>
  <summary>Postman Test Script</summary>
    
This script can be used on the JUnit XML if you are preparing your review to be used with Newman:

```javascript
const xml2js = require('xml2js');

// Add a test to check for a 200 response status
pm.test("Response status code is 200", function () {
  pm.response.to.have.status(200);
});

let responseBody = pm.response.text();

xml2js.parseString(responseBody, { mergeAttrs: true }, (err, result) => {
  if (err) {
    pm.expect.fail(`Error parsing XML: ${err}`);
  } else {
    // Check if the result has testsuites
    if (result.testsuites && result.testsuites.testsuite) {
      result.testsuites.testsuite.forEach(suite => {
        // Access the suite name properly
        let suiteName = suite.name ? suite.name[0] : 'Unknown Suite';
        if (suite.testcase) {
          suite.testcase.forEach(test => {
            // Access the test case name properly
            let testName = test.name ? test.name[0] : 'Unknown Test Case';

            pm.test(testName, function () {
              if (test.failure && test.failure.length > 0) {
                let failureMessage = test.failure[0].message ? test.failure[0].message[0] : 'Unknown failure message';
                pm.expect.fail(`FAILED: ${failureMessage}`);
              }
            });
          });
        } else {
          pm.test(`Component: ${suiteName} should have no failures`, function () {
            // Check if the suite has failures
            let suiteFailures = suite.failures ? parseInt(suite.failures[0], 10) : 0;
            pm.expect(suiteFailures).to.equal(0, `Component: ${suiteName} has ${suiteFailures} failures`);
          });
        }
      });
    } else {
      pm.expect.fail("No test suites found in the response.");
    }
  }
});
```
</details>

### Atturra CodeGuard Postman JUnit XML Report
![Atturra CodeGuard Postman JUnit XML Report](images/PostmanJUnitXMLReport.png)

## Integration with CI/CD Frameworks
Integrate Atturra CodeGuard with your CI/CD pipeline to enforce code quality checks automatically.
1. **CI/CD Pipeline Setup**:
    1. Add the Atturra CodeGuard API call to your pipeline (e.g., Azure DevOps, Jenkins).
        - See Azure DevOps Pipeline Sample below for a sample DevOps pipeline file.
    2. Set the Accept header to `application/xml` to receive the response in JUnit XML format.
    3. Use a **GET** or **POST** request to retrieve the JUnit XML report for automated validation.
2. **Handling Reports in CI/CD**:
    1. **JUnit XML-Compatible Frameworks**:
        - If your CI/CD tool supports JUnit XML reports, use the report directly as a quality gate to enforce standards.
    2. **Non-Compatible Frameworks**:
        - If the framework doesn’t natively support JUnit XML, use Newman or other plugins to parse and validate the report.

<details>
  <summary>Azure DevOps Pipeline Sample</summary>
    
The following DevOps pipeline can be used to call the Atturra CodeGuard API, including the calling of the Authentication service to obtain an access token. Note, this is a sample which passes in the parent component id using a parameter.  Please adapt this to your own CI/CD pipeline.

```yaml
trigger:
- main

parameters:
  - name: parentComponentId
    displayName: 'Parent Component ID'
    type: string

pool:
  vmImage: 'ubuntu-latest'

variables:
  - group: atturra-codeguard-v1  # This is the linked variable group containing your credentials

stages:
- stage: AtturraCodeGuardReview
  displayName: "Atturra CodeGuard Review"
  jobs:
  - job: InvokeAPI
    displayName: "Invoke Atturra CodeGuard Review API"
    steps:

    - task: UsePythonVersion@0
      inputs:
        versionSpec: '3.x'
        addToPath: true

    - script: |
        echo "Fetching OAuth 2.0 token..."
        response=$(curl -X POST "$(atturra-codeguard-access-token-url)" \
          -H "Content-Type: application/x-www-form-urlencoded" \
          -d "client_id=$(atturra-codeguard-client-id)&client_secret=$(atturra-codeguard-client-secret)&scope=$(atturra-codeguard-scope)&grant_type=$(atturra-codeguard-grant-type)")
        token=$(echo $response | python -c "import sys, json; print(json.load(sys.stdin)['access_token'])")
        echo "Token fetched: $token"

        echo "Invoking API..."
        apiUrl="$(atturra-codeguard-host)/codeGuard/v1/accounts/$(atturra-codeguard-boomi-account-id)/components/parent/${{ parameters.parentComponentId }}/review"
        junitFileName="${{ parameters.parentComponentId }}-codeguard-review-report.xml"
        status_code=$(curl -o $junitFileName -w "%{http_code}" -X GET "$apiUrl" \
          -H "Authorization: Bearer $token" \
          -H "Accept: application/xml" \
          -H "API-Key: $(atturra-codeguard-api-key)" \
          -H "AS-Authorisation: $(atturra-codeguard-boomi-atomsphere-basic-auth)")
        
        echo "Status code: $status_code"
        if [ "$status_code" -ne 200 ]; then
          echo "API call failed with status code $status_code"
          cat $junitFileName
          exit 1
        fi
      displayName: 'Fetch OAuth Token and Invoke API'

    - task: PublishTestResults@2
      inputs:
        testResultsFiles: '${{ parameters.parentComponentId }}-codeguard-review-report.xml'
        testResultsFormat: 'JUnit'
        failTaskOnFailedTests: true
      condition: succeeded()
      displayName: 'Publish Test Results'
```
</details>

### Atturra CodeGuard - Azure DevOps Test Results
![Atturra CodeGuard - Azure DevOps Test Results](images/AzureDevOpsTestResults.png)


[Home](../Home.md) | [Next -> Interpreting Reports](interpreting-reports.md)