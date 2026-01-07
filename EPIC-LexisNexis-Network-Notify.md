# EPIC X: LexisNexis Network Notify Integration for Contributor Data

## **Epic Title**
CFS-XX: Implement LexisNexis Network Notify for Contributor Data Submission

## **Epic Description**
This epic covers the implementation of the LexisNexis "Network Notify" feature. Currently, loan applications processed in-person (Set B) are not screened for fraud via LexisNexis because physical verification is performed. This represents a missed opportunity to contribute valuable applicant data back to the LexisNexis network, which would help enhance the precision of their fraud detection models for the entire ecosystem.

The key deliverable is a new service that sends applicant data from these "Set B" applications to the LexisNexis Network Notify product code (`NETN22303_0`). This will be accomplished by reusing the existing Fraud Intelligence integration (`LexisNexisValuationClient`) and its corresponding request schema, simply targeting the new product code. This ensures every in-person application becomes a data point that strengthens our collective fraud prevention capabilities.

**CRITICAL PRINCIPLE: Vertical Slice Delivery** - Each sprint must deliver a complete "steel thread" that users can use in production, not horizontal component layers.

## **Business Value**
- **Current Pain:** We are not contributing applicant data from our physically verified "Set B" loans to LexisNexis. This starves their fraud models of valuable data, potentially limiting the effectiveness of the fraud checks we run for our "Set A" digital loans.
- **Post-Implementation:** Every "Set B" loan application will be programmatically submitted to the LexisNexis Network Notify service in real-time.
- **Impact:** Strengthens our data partnership with LexisNexis and contributes to more robust fraud models, which in turn will improve the accuracy of our primary fraud screenings and reduce potential fraud losses over the long term.

## **Success Metrics**
- **100% Submission Rate:** 100% of newly created "Set B" applications are successfully submitted to the Network Notify endpoint.
- **Real-time Performance:** API response times for Network Notify submissions are under 1,500ms (p95).
- **Zero Errors:** The service maintains a 99.9% success rate for submissions, with clear alerting for any failures.
- **Partner Confirmation:** LexisNexis confirms the successful receipt and processing of the contributed data into their network.

## **Scope (In/Out)**
**IN SCOPE:**
- A new service method within `LexisNexisService` to handle Network Notify logic.
- A new, secured REST endpoint in `LexisNexisController` to expose this functionality.
- Reusing the existing `LexisNexisValuationClient` and the associated Fraud Intelligence request/response models.
- Unit and integration tests to ensure the new endpoint functions correctly and sends the proper product code (`NETN22303_0`).

**OUT OF SCOPE (Future Epics):**
- The monthly SFTP batch upload of contributor data (to be handled in a separate epic).
- Any modifications to the calling client (Loan Origination System). This service assumes the client will be updated to call this new endpoint.
- Any changes to the existing Fraud Intelligence (`FIBN22303_0`) service or endpoint.

## **Technical Approach**
- **Leverage Existing (`cibil-data-service`):**
    - The implementation will reside entirely within the `lexis-nexis-integration` module.
    - It will reuse the existing OpenFeign `LexisNexisValuationClient` and its configuration, ensuring consistency with current communication patterns to LexisNexis.
    - The exact same request/response data models used for the Bankcard Fraud check will be used, ensuring zero changes to the common data contract.
    - Existing exception handling (`VendorApiException`), logging (SLF4J), and security patterns will be applied to the new service method and endpoint.

- **Custom Build:**
    - A new method (`submitNetworkNotify`) will be added to `LexisNexisServiceImpl`. This method's sole responsibility is to set the product code to `NETN22303_0` and delegate the call to the existing valuation client.
    - A corresponding new REST endpoint (`POST /v1/lexis-nexis/network-notify`) will be added to the `LexisNexisController`.

- **Integration:**
    - The feature will be exposed as a synchronous REST API endpoint.
    - The calling system (Loan Origination System) will be responsible for calling this endpoint in real-time upon the creation of a "Set B" application.

- **Security:**
    - The new endpoint will be secured under the same configuration as the existing endpoints in `cibil-data-service`. Access will be restricted to authenticated and authorized internal clients.

- **Performance:**
    - The service is expected to handle the additional load from "Set B" applications without performance degradation. The end-to-end latency for the API call should meet the `< 1500ms` P95 target.

## **Dependencies**
- **External (Loan Origination System):** The successful rollout of this feature is dependent on the Loan Origination System (LOS) development team integrating their system to call the new `/v1/lexis-nexis/network-notify` endpoint for every "Set B" application.
- **LexisNexis Configuration:** The existing connectivity, base URL, and credentials for the LexisNexis production environment must be valid and accessible from the `cibil-data-service`. No new configuration is required.

## **Delivery Plan - Vertical Slices**
This epic represents a single "steel thread." The goal is to deliver a complete, testable, and usable endpoint in one sprint.

- **Sprint 1 (1 week):** **End-to-End Network Notify Endpoint**
    - **Deliverables:**
        - Create the `submitNetworkNotify` service method and controller endpoint.
        - Implement comprehensive unit and integration tests.
        - Deploy the service to the UAT environment.
    - **Outcome:** A fully functional and documented `/v1/lexis-nexis/network-notify` endpoint is available in UAT for the Loan Origination System (LOS) team to begin their integration work immediately.

- **Total:** 1 week, with a working, demo-ready feature available for the consuming team.

## **Target Sprint**
Sprint X (1 Week)

## **Estimated Effort - AI-Assisted Development**
**1 week** with 1 dedicated engineer + **Claude Code as a force multiplier.**

**AI Acceleration Strategy:**
- **Sprint 1 (1 week):**
    - **Claude generates:** The complete `LexisNexisController` endpoint, the `LexisNexisService` method, Javadoc, and a full suite of JUnit 5 tests (unit and integration skeletons) in **under 2 hours.**
    - **Engineer focuses on:** Validating the AI-generated code against project conventions, refining integration tests with mocks, performing end-to-end testing in a live environment, and providing integration support to the LOS team.

**Quality Assurance with AI:**
- **Golden Dataset:** A standard JSON request payload for a typical "Set B" applicant will be used as the test oracle.
- **AI-Driven QA:** Claude will be used to generate a Postman collection with multiple test cases (happy path, invalid product code, missing auth) to validate the endpoint in UAT.
- **Automated Test Suite:** The AI-generated JUnit tests will cover all acceptance criteria, ensuring the product code is correctly set and errors are handled gracefully.

**Expectation Setting for Engineers:**
Engineers should:
1.  **NOT spend days** manually writing the boilerplate for the controller, service, and unit tests.
2.  **DO use Claude** to generate the initial implementation and test suite in a few hours.
3.  **DO spend the majority of the week** validating the code, ensuring it adheres to existing patterns, and supporting the consuming LOS team to ensure successful integration.

**Anti-Pattern:** An engineer spending 3-4 days manually coding and testing this simple pass-through endpoint.
**Expected Pattern:** An engineer generates the code with AI in hours on Day 1, and the endpoint is deployed and ready for the LOS team by Day 2, leaving the rest of the week for collaborative testing and support.

## **Parallelization Analysis**
**Could we go faster with more engineers?**
- **Sprint 1:** **NO**. This is a small, single-threaded task. A second engineer would have no work to parallelize and would not accelerate delivery.

---
## **User Stories**
[Stories to be detailed below]
---

**Status:** Draft
**Created:** 2026-01-06
**Owner:** Ashwin Sekar (CTPO)
**Last Updated:** 2026-01-06
