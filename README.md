# Employee Data Synchronization — SAP Integration Suite

An SAP Cloud Integration (SAP Integration Suite) iFlow that retrieves employee records from SAP SuccessFactors, maps and creates corresponding records in an SAP OData V2 service, consolidates the processed employee data, generates a payroll CSV file, and transfers that file to an SFTP server.

The flow also sends a success email after the file transfer and uses an exception subprocess to send failure notifications with the exception message and timestamp.

> **Environment note:** This repository contains the integration project artifacts, configuration screenshots, and supporting submission documents. The screenshots show a training/demo landscape. Replace tenant URLs, service endpoints, filters, credentials, file paths, and mail settings with values from your own SAP environment before deploying. No passwords or private keys belong in this repository.

## Integration overview

![Employee Data Synchronization iFlow](Screenshots/IFlow_Image.png)

### End-to-end flow

\`\`\`mermaid
flowchart LR
    A[Timer Start] --> B[Fetch employees<br/>SuccessFactors OData V2]
    B --> C[General Splitter<br/>XPath: /User/User]
    C --> D[Message Mapping]
    D --> E[Create employee record<br/>SAP OData V2]
    E --> F[Gather employee records]
    F --> G[XML to CSV Converter]
    G --> H[Set payroll filename]
    H --> I[Upload payroll CSV<br/>SFTP]
    I --> J[Success notification]
    J --> K[Send success email]

    E -. exception .-> X[Exception Subprocess]
    I -. exception .-> X
    X --> Y[Build failure notification]
    Y --> Z[Send failure email]
\`\`\`

The exception subprocess is configured as a separate error path in the iFlow. It builds a failure message containing \`\${exception.message}\` and a timestamp, then sends that message through the Mail adapter.

## Processing steps

| Step | Integration component | What it does |
|---|---|---|
| 1 | Timer Start | Starts the integration flow. The captured configuration uses a simple schedule with **Schedule: On Deployment** and **Repeat: None**. |
| 2 | SuccessFactors OData V2 | Executes a GET request against the \`User\` resource to retrieve selected employee attributes. |
| 3 | General Splitter | Splits the \`/User/User\` collection into individual employee records. Streaming is enabled; parallel processing is disabled; stop-on-exception is enabled in the captured configuration. |
| 4 | Message Mapping | Maps the employee payload into the target employee structure used by the SAP OData service. |
| 5 | SAP OData V2 receiver | Uses a POST / Create operation on the \`EmpdetailsSet\` resource to create employee detail records in the target SAP system. The captured adapter uses an on-premise proxy configuration. |
| 6 | Gather | Combines the processed \`/EmpdetailsSet/Empdetails\` elements into an \`/EmpdetailsSet\` structure. |
| 7 | XML to CSV Converter | Converts the gathered employee XML records into comma-separated values, using an XML-based CSV header configuration. |
| 8 | Content Modifier | Sets the \`CamelFileName\` message header for the outbound payroll file. The screenshot shows \`BezawadaHemanthChowdary.csv\` as the configured example filename. |
| 9 | SFTP receiver | Uploads the generated CSV file to the configured SFTP directory. The captured configuration uses \`/AEH\`; update this path for your environment. |
| 10 | Mail adapter | Sends a success notification after the SFTP upload step completes. |

## Data and service configuration

### Source: SAP SuccessFactors

The captured SuccessFactors adapter uses OData V2:

- Operation: **Query (GET)**
- Resource: \`User\`
- Selected attributes shown in the query: \`userId\`, \`firstName\`, \`lastName\`, \`country\`, and \`city\`
- Pagination: **Server Snapshot-Based**

The query screenshot also contains a filter for two sample user IDs. Replace sample IDs and query options with the employee-selection criteria required by your tenant.

### Target: SAP OData V2 service

The target receiver is configured for:

- Operation: **Create (POST)**
- Resource path: \`EmpdetailsSet\`
- Fields shown in the receiver configuration: \`Mandt\`, \`Participantid\`, \`Sfempname\`, \`City\`, and \`Country\`
- Proxy type: **On-Premise**
- Authentication: **Basic**

The actual endpoint and credential alias are environment-specific and are intentionally not reproduced here.

### Aggregation and CSV output

The Gather step uses the **Combine at XPath** strategy:

- Source XPath: \`/EmpdetailsSet/Empdetails\`
- Target XPath: \`/EmpdetailsSet\`

The XML to CSV Converter reads \`/EmpdetailsSet/Empdetails\` and uses a comma as the field separator. The output filename is set through the \`CamelFileName\` header before the SFTP receiver runs.

### SFTP delivery

The SFTP receiver configuration shown in the repository uses:

- Directory: \`/AEH\`
- Authentication: username/password stored in SAP security material
- A configured reconnect policy

Use your own host, port, directory, user, password, and known-host entry. Do not copy demonstration connection values into a production landscape.

## Notifications and exception handling

### Success path

After the SFTP upload step, the flow creates a success message containing a completion statement and timestamp, then sends it through the Mail adapter.

### Failure path

The Exception Subprocess contains:

1. An Error Start event.
2. A failure-notification Content Modifier.
3. A Mail step that sends the failure message.

The configured failure body includes the exception text using \`\${exception.message}\` and a timestamp. This gives the recipient a useful starting point for diagnosing a failed run.

The captured Mail adapter uses SMTP with STARTTLS. Configure the sender, recipient, SMTP host, and authentication in your own environment.

## Repository contents

- \`Screenshots/\` — iFlow overview and adapter/configuration evidence.
- \`Step-by-Step Implementation Guide.docx\` — implementation walkthrough.
- \`Submission.zip\` — project submission archive.
- \`Submission/Bezawada_Hemanth_Chowdary_P2012774593.zip\` — submitted integration package.
- \`Submission/EMPLOYEE DATA SYNCHRONIZATION PROJECT DOCUMENTATION.docx\` — project documentation.
- \`Submission/Employee Data Synchronization Presentation.pptx\` — project presentation.

Useful screenshots:

- [Overall iFlow](Screenshots/IFlow_Image.png)
- [Message Mapping](Screenshots/MessageMapping.png)
- [General Splitter configuration](Screenshots/GeneralSplitter_Configuration.png)
- [Gather configuration](Screenshots/Gather_Configuration.png)
- [XML to CSV configuration](Screenshots/XMLtoCSV_Configuration.png)
- [SFTP receiver configuration](Screenshots/SFTP%20Receiver_Configuration.png)
- [Exception Subprocess](Screenshots/Exception%20Subprocess%20IFlow.png)

## Deploying in your SAP environment

This repository documents an SAP Integration Suite flow; it is not a standalone application that can be started with a local package manager.

Before deploying:

1. Import the submitted integration package into the appropriate SAP Integration Suite / Cloud Integration tenant.
2. Configure the SuccessFactors OData V2 endpoint and create the required security material entry.
3. Configure the target SAP OData V2 service, network route, on-premise connectivity (including Cloud Connector where required), and credentials.
4. Configure the SFTP endpoint, directory, user credentials, and known-host trust.
5. Configure SMTP connectivity and the success/failure email recipients.
6. Update the SuccessFactors query filter and target field mapping for the employee data in your tenant.
7. Deploy the iFlow and monitor the message processing logs in Cloud Integration.

### Important scheduling detail

The Timer Start screenshot shows **Simple Schedule → Repeat: None → Schedule: On Deployment**. This is a deployment-triggered, one-time schedule in the captured configuration; it is **not** evidence of a recurring daily/hourly synchronization. Configure a repeat interval or an advanced schedule if the business requirement is recurring synchronization, then redeploy and verify the runtime behavior.

## Security and data handling

Employee records are personal data. Keep real employee payloads, payroll exports, credentials, private keys, and unredacted connection details out of Git.

Use SAP security material for credentials, restrict access to the SFTP destination, and review screenshots before publishing them. Some configuration screenshots in this repository were captured from a personal/training environment; redact personal email addresses, tenant-specific URLs, usernames, and other environment identifiers before sharing the repository broadly.

## Technology and integration components

- SAP BTP — Integration Suite / Cloud Integration
- SAP SuccessFactors — OData V2
- SAP OData V2 receiver service
- Timer Start, General Splitter, Message Mapping, Gather
- XML to CSV Converter and Content Modifier
- SFTP adapter
- Mail adapter (SMTP / STARTTLS)
- SAP security material for connection credentials

## Project evidence

The repository includes the implementation guide, project documentation, presentation, submitted package, and screenshots of the integration flow and its adapter configuration. These materials are the source of truth for the current implementation; environment-specific values must be validated against the SAP tenant in which the flow is deployed.
