# **EPIC 2: Monthly SFTP Contributor Data Upload to LexisNexis**

## **Epic Title**
CFS-35: Implement Automated Monthly Contributor Data Upload to LexisNexis

## **Epic Description**
This epic details the development of a fully automated, scheduled process within the `cibil-data-service` to fulfill our data contribution requirements with LexisNexis. Currently, this process is undefined and would require manual developer intervention each month, posing a significant operational risk and consuming valuable engineering time.

This feature will create a "fire-and-forget" monthly job that queries all loan application outcomes (both Set A and Set B) from the previous month, formats them into a CSV file according to the LexisNexis specification, encrypts the file using PGP/GPG, and securely uploads it to a designated LexisNexis SFTP server. This ensures timely, reliable, and secure compliance with our partnership agreement with zero manual effort post-deployment.

**CRITICAL PRINCIPLE: Vertical Slice Delivery** - Each sprint must deliver a complete "steel thread" that provides incremental value and can be validated, rather than building horizontal component layers.

## **Business Value**
- **Current Pain:** Without this feature, a developer would need to spend an estimated 4-6 hours each month manually querying data, formatting it, encrypting it, and performing the upload. This process is error-prone, insecure, and not scalable.
- **Post-Implementation:** The process will be fully automated, requiring zero man-hours per month. It ensures we meet our contractual obligations with LexisNexis reliably and on time.
- **Impact:** Eliminates the risk of non-compliance, frees up ~6 hours of senior developer time per month, and strengthens our strategic partnership with LexisNexis by providing consistent, high-quality data.

## **Success Metrics**
- **On-Time Delivery:** The contributor data file is successfully generated and uploaded to the LexisNexis SFTP server by the 2nd calendar day of each month, verified by job logs and SFTP server file timestamps.
- **100% Automated:** The entire process runs end-to-end with no manual intervention required.
- **Data Integrity:** LexisNexis successfully ingests the file with zero format, content, or encryption errors for three consecutive months.
- **Operational Excellence:** The job's success or failure is clearly logged, and alerts are configured in Prometheus/Grafana to notify the on-call team of any failures within 15 minutes of occurrence.

## **Scope (In/Out)**
**IN SCOPE:**
- A scheduled job that runs on the first day of every month.
- Querying all required loan outcome data from the preceding month.
- Generating a CSV file matching the structure of `Sample_ContributorDataFile_Fraud_Template 1.txt`.
- Encrypting the CSV file using PGP/GPG with LexisNexis's public key.
- Naming the output file `LNRSContributorData_FamilyFinancialCreditUnion_YYYYMMDD_FRAUD.gpg`.
- Securely uploading the final file to the designated LexisNexis SFTP server.
- Secure management of all required credentials (database, PGP keys, SFTP).

**OUT OF SCOPE (Future Epics):**
- A UI or dashboard for monitoring job status or triggering it manually.
- A backfill mechanism for months prior to the feature's go-live.
- Real-time data contribution via API (covered by Network Notify Epic).
- Handling or processing of any response files from LexisNexis.

## **Technical Approach**
- **Leverage Existing:** The feature will be built within the existing `cibil-data-service` Spring Boot application. It will use the application's existing database connection pools and logging infrastructure (`SLF4J`).
- **Custom Build:**
    - **Scheduler:** A `@Scheduled` method in a new Spring service class will trigger the job.
    - **Data Query:** A new repository method (e.g., using Spring Data JPA) to fetch loan outcomes within a date range.
    - **CSV Generation:** A service component using a library like `opencsv` to map the query results to the specified CSV format.
    - **Encryption:** A service component using the Bouncy Castle library (`bcpg-jdk18on`) for PGP/GPG encryption.
    - **SFTP Upload:** A client component using a library like `JSch` to handle the SFTP connection and file transfer.
- **Integration:** One-way integration with the LexisNexis SFTP server. All required credentials (host, port, user, password/SSH key) will be managed via the Spring environment configuration.
- **Security:** All secrets (database credentials, PGP keys, SFTP credentials) MUST be stored in AWS Secrets Manager and accessed via the Spring Cloud AWS integration. No secrets will be stored in source code or property files.

## **Dependencies**
- **From LexisNexis:** SFTP server hostname, port, username, password/SSH key, and their public PGP key.
- **From InCred DevOps:** AWS Secrets Manager setup for storing and accessing the required credentials.
- **From InCred Data Team:** Final confirmation of the database schema and tables required to query all loan outcomes for Sets A and B.

## **Delivery Plan - Vertical Slices**
- **Sprint 1 (1 week):** **Generate Correct Unencrypted File.** Build the scheduled job, data query, and CSV generation logic. The job will run, query data, and save a correctly formatted but **unencrypted** CSV file to a local/temporary directory. **Outcome:** A developer can verify the CSV structure and content are 100% correct against the template.
- **Sprint 2 (1 week):** **Generate Correct Encrypted File.** Add the PGP/GPG encryption layer. The job will now produce the final, encrypted `.gpg` file in the local directory. **Outcome:** A sample encrypted file can be manually sent to LexisNexis to validate their ability to decrypt it.
- **Sprint 3 (1 week):** **Automate Upload & Deploy.** Add the SFTP upload logic, integrate credential management from AWS Secrets Manager, and deploy the full feature. **Outcome:** The feature is live and fully automated.

- **Total:** 3 weeks with 1 dedicated engineer.

## **Target Sprint**
Sprint 2-4 (Phase 1)

## **Estimated Effort - AI-Assisted Development**
**3 weeks** with 1 dedicated engineer + **Claude as a force multiplier**.

**AI Acceleration Strategy:**
- **Sprint 1 (1 week):** Claude generates the Spring `@Scheduled` service, the Spring Data JPA repository method for the query, and the `opencsv` mapping logic in a few hours. **Engineer focuses on** validating the SQL query's correctness and ensuring the CSV output format precisely matches the `Sample_ContributorDataFile_Fraud_Template 1.txt`.
- **Sprint 2 (1 week):** Claude generates the PGP/GPG encryption service using the Bouncy Castle library. **Engineer focuses on** integrating the secure key management and testing the encrypted output.
- **Sprint 3 (1 week):** Claude generates the SFTP upload client using the `JSch` library, including connection and error handling logic. **Engineer focuses on** integrating credentials from AWS Secrets Manager and performing end-to-end integration testing.

**Quality Assurance with AI:**
- **Golden Dataset:** The `Sample_ContributorDataFile_Fraud_Template 1.txt` file serves as the structural and formatting oracle.
- **AI-Driven QA:** Claude will generate JUnit 5 tests for each component:
    - A test for the CSV generation service that asserts the output matches an expected string.
    - A test for the encryption service that encrypts and decrypts data to ensure integrity.
    - An integration test using `testcontainers-java` to mock an SFTP server and verify the upload logic.

**Expectation Setting for Engineers:**
This epic involves integrating standard Java libraries for common tasks (CSV, PGP, SFTP). Engineers should:
1. **NOT spend days coding boilerplate** for these libraries. Claude excels at this.
2. **DO spend their time** on the crucial "glue" logic, secure credential management, robust error handling, and end-to-end testing that ensures the process is production-ready.
3. **DO validate** each AI-generated component against the requirements.

**Anti-Pattern:** Engineer manually writing a PGP encryption function or an SFTP client from scratch. This is a 3-4 day task with high risk of error.
**Expected Pattern:** Engineer prompts Claude: "Generate a Java service using Bouncy Castle to PGP-encrypt a file stream with a public key." Claude provides the code in <1 hour. The engineer integrates this into the main job service.

## **Parallelization Analysis**
**Could we go faster with more engineers?**
- **NO.** The work is highly sequential (Data Fetch → CSV → Encrypt → Upload). Adding a second engineer would not significantly accelerate the delivery of the core vertical slices. One engineer, leveraged with AI, is the most efficient allocation for this epic.

---
**Status:** Draft
**Created:** 2026-01-06
**Owner:** incred-pm-writer
**Last Updated:** 2026-01-06