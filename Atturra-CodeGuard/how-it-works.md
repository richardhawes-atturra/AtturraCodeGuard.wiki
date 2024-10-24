# How It Works
Atturra CodeGuard operates as a cloud-hosted service managed by Atturra, providing seamless integration with Boomi AtomSphere for code reviews. Here is a high-level overview of how it works:
- **Hosted by Atturra**: The service runs on infrastructure managed by Atturra, ensuring reliable performance and support.
- **Authentication and Data Access**: Atturra CodeGuard utilises the provided AtomSphere API credentials to authenticate and access relevant data from the Boomi platform.
- **API Calls for Component Data**: It performs multiple API calls to retrieve the Component XML and metadata of each component involved in the review.
- **API Call Volume**: For interfaces with medium complexity, the review process may involve around **200 Internal API calls** to gather all necessary information.
- **Processing Time**: Depending on the complexity of the interface and AtomSphere’s rate limits, the review process may take **20 seconds to a few minutes** to complete.
- **In-Memory Data Handling**: All review data is processed in memory and **is not stored** to maintain security and efficiency.
- **Continuous Improvement**: Atturra CodeGuard follows a **monthly release cycle**, delivering new features, improvements, and fixes to enhance its capabilities.

## Architecture
### Atturra CodeGuard Architecture Diagram
![Atturra CodeGuard Architecture Diagram](images/AtturraCodeGuard-Architecture_Diagram.png)

### Atturra CodeGuard Sequence Diagram
![Atturra CodeGuard Sequence Diagram](images/AtturraCodeGuard-HighLevelArchitecture.png)

[Home](../Home.md) | [Next -> Getting Started](getting-started.md)