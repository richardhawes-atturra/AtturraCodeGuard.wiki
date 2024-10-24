# FAQs & Troubleshooting
## Questions
Frequently Asked Questions and Troubleshooting
### Does Atturra CodeGuard store or log my AtomSphere API credentials?
**Answer**: No, *we do not* store or log any credentials. The logs generated (only in debug mode) relate to the backend functionality of CodeGuard. No payloads or sensitive information, such as API credentials, are captured.

### How long does a typical review take?
**Answer**: Review duration varies based on the complexity of the interface. For medium complexity interfaces, it may involve around **200 API calls** and take between **20 seconds to a few minutes**, subject to AtomSphere API rate limits.

### What data does CodeGuard store during or after a review?
**Answer**: All review data is processed **in memory only**, and no component XML, metadata, or reports are saved or persisted after the review completes.

*Future Enhancement*: A future version may include an option for **asynchronous invocation**. With this feature, reports would be **securely stored for a short duration**, allowing you to retrieve them later. More on this coming soon.

### How often is the product updated?
**Answer**: CodeGuard follows a **monthly release cycle**, with regular updates introducing new features, improvements, and fixes.

### Can I integrate CodeGuard with my CI/CD pipeline?
**Answer**: Yes! CodeGuard’s API generates JUnit XML reports that can be integrated into CI/CD platforms such as Azure DevOps. If your platform doesn’t support JUnit XML natively, tools like Newman can help interpret the results.

### Can I customise the rules checked during a review?
**Answer**: Currently, customisation of rules is not available. However, customised naming standards rulesets are coming soon. Please contact Atturra to discuss your specific requirements and explore customisation options.

### What happens if my API credentials expire or are invalid?
**Answer**: CodeGuard will return an authentication error if the API credentials are expired or incorrect. Ensure your credentials are valid and have appropriate permissions for the components under review.

### What should I do if I encounter unexpected failures or incorrect results?
**Answer**: Review the JUnit XML or PDF report for detailed information about any failures. If the issue persists, reach out to Atturra support with the relevant component details and error logs.

### Can CodeGuard review nested sub-processes within a parent process?
**Answer**: Yes, CodeGuard traverses and reviews all* referenced sub-processes and components, ensuring comprehensive analysis of the entire process.

\* Default depth is `10`, however this can be overriden by setting the `reviewDepth` query parameter.

### What if my CI/CD pipeline does not support JUnit XML reports?
**Answer**: If your CI/CD platform lacks native JUnit XML support, you can use tools like Postman or Newman to run automated tests and validate CodeGuard’s output.

### How do I report an issue or request a feature?
**Answer**: You can submit a support request through the provided Atturra support channels or log a feature request via the feedback mechanism included with the product.

## Troubleshooting
### What if the Review Takes Too Long?
#### Cause
The review might take longer for complex interfaces with many components, especially due to AtomSphere API rate limits.
#### Solution:
Wait for the process to complete (could take up to several minutes).
A future enhancement may allow asynchronous report generation, where the report can be securely stored and retrieved later for a limited time.

### **Why am I receiving timeout errors during a review?**
#### Cause
Timeouts may occur if the interface being reviewed is extremely large.

#### Solution
- You can try reviewing components in smaller batches or ensure your API client has the appropriate timeout set.
- Use the POST option and ensure frameworks are not included in the review. Common code may also need to be excluded from the review and reviewed separetly.
- The query parameter `reviewDepth` is defaulted to `10`. This may need to be set to a smaller value

### Error Codes and Solutions
#### `ATT.API.CODEGUARD.400` - "Missing Parent Component ID parameter"
##### Cause
The request is missing the Parent Component ID.
##### Solution
Ensure that the Parent Component ID is included in the request.

#### `ATT.API.CODEGUARD.400` - "Parent Component ID is invalid"
##### Cause
The provided Parent Component ID is not recognised.
##### Solution
Double-check that the ID matches the component in your AtomSphere account.

#### `ATT.API.CODEGUARD.400` - "Invalid Value"
##### Cause
The `reviewDepth` parameter is provided, but the value is not numeric.
##### Solution
Ensure that the `reviewDepth` is a valid number.

#### `ATT.API.CODEGUARD.400` - "Invalid timezone: *{timezone_provided}*"
##### Cause
The provided timezone is invalid or unrecognised.
##### Solution
Use a valid timezone identifier, such as `UTC` or `Australia/Sydney`.

#### `ATT.API.CODEGUARD.404` - "Not Found: componentId"
##### Cause
The provided component ID was not found in the given account, or the component may have been deleted.
##### Solution
- Verify that the component ID is correct.
- Ensure the component hasn't been deleted or renamed.
- Check that the AtomSphere API Account ID and API credentials are accurate.

#### `ATT.API.CODEGUARD.500` - "Internal Server Error: *{error message}*"
##### Cause
An unexpected issue occurred on the server.
##### Solution
Contact Atturra Support with the error details for further assistance.

[Home](../Home.md) | [Next -> Release / Change Log](Atturra-CodeGuard/change-log.md)