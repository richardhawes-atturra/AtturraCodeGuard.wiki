# Interpreting Reports
## PDF Report
**Summary Page**
![Atturra CodeGuard - Report Page 1](images/ACG-PDF-Report-Page1-Numbered.png)
**Component Issues Page**
![Atturra CodeGuard - Report Page 2](images/ACG-PDF-Report-Page2-Numbered.png)
**Components Reviewed Page**
![Atturra CodeGuard - Report Last Page](images/ACG-PDF-Report-LastPage-Numbered.png)

1. **Account Name**
    - This is replaced by the **Account Id** if the **AtomSphere Credentials** does not have Account Privilege
2. **Run Date Time**
    - The initiated **local Run Date Time**.
    - The local date is taken from the query parameter `timezone`. 
      - By default this is `Australia/Melbourne` time.
3. **Account Id**
    - The Boomi Account Id where the review was conducted
4. **Initiated Type**
    - The triggered review type, either by component or by parent component id
5. **Initiated Component**
    - The **name** and **component id** of the component that was used to initiate the review.
    - These values are **hyperlinks** to the component in Boomi.
6. **Folder Path**
    - The folder path where the component initiated in the review sits
7. **Branch**
    - The name of the branch the component was reviewed under
8. **Components Reviewed**
    - The count of components that were brought into the review via initiated component and references
9. **Rules run**
    - The count of the rules identified to be run against the components.
    - The rules are selected based on the component type.
10. **Passed / Failed**
    - Displays the count of components with identified issues.
    - A component is marked as Passed if no rule violations are detected.
11. **Issue Categories Identified**
    - Lists the types of issues detected during the review.
    - Only failed rules are counted as issues.
    - **Warnings** are not considered failures but are highlighted for further review, as they may indicate potential problems.
12. **Components with Issues**
    - Displays the top 10 components with the most issues, ranked in descending order by the number of failures.
13.	**Component Name**
    - The name of the component that was reviewed with issues
14. **Rule Count**
    - Shows the number of **Passed**, **Failed**, **Warnings**, and **Skipped** rules.
    - Skipped rules are those that were not validated because no matching elements were found in the component.
15. **Component Type and Component Id**
    - **Component Type**
    - **Component Id**
      - This is a **hyperlink** to the component in Boomi
16. **Last Modified Metadata**
    - **User** who last modified the component
    - The **date** the component was last modified
17. **Rule number in this report**
18. **The name of the rule**
19. **Category of the Issue**
20. **Step / Component*/*
    - For **process components**, displays the **name of the step** (formerly known as a "Shape") and the icon used in Boomi where the issue was detected. This includes the Display Name used on the step.
21. **Failure Details**
    - Provides a description of why the rule was violated.
    - For specific rules, it also includes the identified value or element that caused the failure
22. Components Reviewed List
    - This is a list of all the components that were pulled into the review by Atturra CodeGuard
    - These are hyperlinks to the components in Boomi

## JUnit XML Report
The XML report is structured in the JUnit XML format, making it compatible with tools and interpreters that process JUnit reports, such as CI/CD frameworks and test automation platforms. This format enables integration into pipelines to track component reviews, validate rule adherence, and report quality issues. Each report provides a detailed breakdown of the tests applied, including passed, failed, and skipped rules, along with component metadata to aid in debugging and improvements.

### Sample:
```xml
<testsuites timestamp="2024-10-21T23:25:16Z" time="23.972347">
  <testsuite name="CG004 - Multiple Connector Calls Scenario" timestamp="2024-10-21T23:25:16Z" tests="0" failures="0" skipped="0">
    <properties>
      <property name="id" value="Rjo2OTgwNDc4" />
      <property name="type" value="Folder" />
      <property name="folderPath" value="ATTURRA/97. CodeGuard Testing/CG004 - Multiple Connector Calls Scenario" />
      <property name="branchName" value="main" />
      <property name="modifiedDate" value="2024-10-21T23:25:15Z" />
    </properties>
  </testsuite>
  <testsuite name="(sub) - [CG] Sub Process 2 with Connector Call" timestamp="2024-10-21T23:25:16Z" tests="33" failures="0" skipped="5">
    <properties>
      <property name="id" value="1c8a0489-3238-49b0-82d9-e39d6b5386ba" />
      <property name="version" value="1" />
      <property name="type" value="process" />
      <property name="folderPath" value="ATTURRA/97. CodeGuard Testing/CG004 - Multiple Connector Calls Scenario" />
      <property name="branchName" value="main" />
      <property name="modifiedDate" value="2024-08-16T00:25:51Z" />
      <property name="modifiedBy" value="richard.hawes@atturra.com" />
    </properties>
    <testcase classname="process.(sub) - [CG] Sub Process 2 with Connector Call" name="[(sub) - [CG] Sub Process 2 with Connector Call] Referenced Connectors Must Be In The Connectors Folder" type="Best Practice">
      <properties>
        <property name="xpathLocation" value="//MetaData/referencedComponents/item[componentId='157e5339-f74e-48c2-af86-f29ddd5c4069' and type='connector-settings'][./name/text()='CONN - HTTP NASA']" />
        <property name="category" value="Best Practice" />
        <property name="condition" value="equalsAnyInVariables" />
      </properties>
    </testcase>
    ...
  </testsuite>
  <testsuite name="OPER - GET.ASTEROIDS| GET" timestamp="2024-10-21T23:25:16Z" tests="15" failures="1" skipped="1">
    <properties>
      <property name="id" value="63e65f53-acd8-4149-bd01-addce9920bef" />
      <property name="version" value="10" />
      <property name="type" value="connector-action" />
      <property name="subType" value="http" />
      <property name="folderPath" value="ATTURRA/Melbourne/MockClient - SpaceStuff Project/03. INTERFACES/INF - 002 Asteroids by id" />
      <property name="branchName" value="main" />
      <property name="modifiedDate" value="2020-01-07T10:31:29Z" />
      <property name="modifiedBy" value="eshan.pandey@anatas.com" />
    </properties>
    <testcase classname="connector-action.OPER - GET.ASTEROIDS| GET" name="[OPER - GET.ASTEROIDS| GET] Component Names Shall Not End With A Tab Character" type="Best Practice">
      <properties>
        <property name="xpathLocation" value="//bns:Component[substring(@name, string-length(@name)) = '&#09;']" />
        <property name="category" value="Best Practice" />
        <property name="condition" value="xpathNotExists" />
      </properties>
    </testcase>
    <testcase classname="connector-action.OPER - GET.ASTEROIDS| GET" name="[OPER - GET.ASTEROIDS| GET] Connector Operation Description Must Not Be Empty" type="Best Practice">
      <properties>
        <property name="xpathLocation" value="/bns:Component/bns:description/text()" />
        <property name="category" value="Best Practice" />
        <property name="condition" value="notEmpty" />
      </properties>
      <failure message="This Connector Operation requires a description.">Type: connector-action
Name: OPER - GET.ASTEROIDS| GET
ID: 63e65f53-acd8-4149-bd01-addce9920bef
Category: Best Practice
XPathLocation:/bns:Component/bns:description/text()
Condition: notEmpty
Not Found</failure>
    </testcase>
    ...
  </testsuite>
</testsuites>
```
### Breakdown
Here’s a structured breakdown of the Junit XML Report:
#### Root Element: `<testsuites>`
- **Attributes**:
  - `timestamp`: Date and time when the report was generated in Zulu time.
  - `time`: Total time taken for the test execution (in seconds).
This element contains multiple `<testsuite>` elements, each corresponding to a component reviewed.

#### Testsuite Element: `<testsuite>`
Represents a single component or folder reviewed.
- **Attributes**:
  - `name`: Name of the component or sub-process.
  - `timestamp`: Timestamp for when this suite of tests was executed.
  - `tests`: Total number of tests executed within the suite.
  - `failures`: Number of failed tests.
  - `skipped`: Number of tests that were skipped.
- **Sub-Element**: `<properties>`
Contains metadata about the component being reviewed:
  - `id`: Unique identifier for the component.
  - `type`: Type of the component (e.g., process, folder, connector-action).
  - `folderPath`: Path of the component within Boomi.
  - `branchName`: Branch associated with the component.
  - `modifiedDate`: Timestamp of the last modification.
  - `modifiedBy`: User who last modified the component.

#### Test Case Element: `<testcase>`
Each `<testcase>` represents an individual rule applied to the component.
- **Attributes**:
  - `classname`: Component name and type where the rule was applied.
  - `name`: Describes the rule being validated.
  - `type`: Category of the rule (e.g., "Best Practice").
- **Sub-Element**: `<properties>`
Provides metadata about the specific rule:
  - `xpathLocation`: XPath pointing to the location within the component where the rule is applied.
  - `category`: Category of the rule (e.g., "Best Practice").
  - `condition`: The matching logic used for validation (e.g., `notEmpty`, `xpathNotExists`).

#### Failure Element: `<failure>` *(Optional)*
Present only if the test failed.
- **Attributes**:
  - `message`: A brief message explaining the failure.
- **Content**:
Provides details about the failure, including:
  - `Type`: Component type.
  - `Name`: Component name.
  - `ID`: Component ID.
  - `Category`: Rule category.
  - `XPathLocation`: XPath for the issue location.
  - `Condition`: Rule condition that failed.
  - `Explanation`: Description of what was expected but not found.

#### Key Considerations
- **Successful Test Cases**:
  - If a rule passes, the `<testcase>` element will not contain a <failure> sub-element.
- **Skipped Tests**:
  - Skipped rules are counted in the skipped attribute of the `<testsuite>`. They do not appear as individual `<testcase>` elements.


[Home](../Home.md) | [Next -> FAQs & Troubleshooting](faqs-troubleshooting.md)