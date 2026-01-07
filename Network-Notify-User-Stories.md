### **Story 1: Create Network Notify Service Method**

**Story ID:** CFS-XX-1

**User Story:**
As a System Integrator, I want to call a dedicated service method for Network Notify submissions so that applicant data from in-person verifications (Set B) can be contributed to the LexisNexis network, strengthening the fraud model.

**Acceptance Criteria:**
1.  **Given** the `lexis-nexis-integration` module, **when** a new feature is implemented for Network Notify, **then** a public method `FraudIntelResponse submitNetworkNotify(FraudIntelRequest request)` SHALL be present in `src/main/java/com/algebrik/service/LexisNexisService.java` and implemented in `src/main/java/com/algebrik/service/impl/LexisNexisServiceImpl.java`.
2.  **Given** the `submitNetworkNotify` method, **when** it is invoked, **then** it SHALL accept an instance of `FraudIntelRequest` (or the equivalent LexisNexis request model used by `LexisNexisValuationClient`).
3.  **Given** the `submitNetworkNotify` method, **when** it completes successfully, **then** it SHALL return an instance of `FraudIntelResponse` (or the equivalent LexisNexis response model returned by `LexisNexisValuationClient`).
4.  **Given** the `submitNetworkNotify` method in `LexisNexisServiceImpl.java`, **when** the method is executed, **then** it SHALL internally invoke the `performFraudCheck` method (or equivalent) on the injected `LexisNexisValuationClient` (`src/main/java/com/algebrik/client/LexisNexisValuationClient.java`).
5.  **Given** an incoming `FraudIntelRequest` with any existing product code (e.g., `FIBN22303_0`), **when** `submitNetworkNotify` is called and delegates to `LexisNexisValuationClient`, **then** the `productCode` field within the `WorkFlow` section of the payload sent to `LexisNexisValuationClient` SHALL be explicitly set to `NETN22303_0`, while all other fields in the request object remain unchanged from the input `FraudIntelRequest`.
6.  **Given** the `submitNetworkNotify` method, **when** the `LexisNexisValuationClient` invocation throws an exception (e.g., `FeignException`), **then** the `submitNetworkNotify` method SHALL catch this exception and re-throw a `VendorApiException`, encapsulating the original cause.
7.  **Given** the `submitNetworkNotify` method in `LexisNexisServiceImpl.java`, **when** the code is reviewed, **then** it SHALL have comprehensive Javadoc comments detailing its purpose, parameters, return value, and exceptions thrown.
8.  **Given** the `submitNetworkNotify` method is invoked, **when** it starts execution, **then** an `INFO` level log entry SHALL be generated indicating the start of the Network Notify submission, including a key identifier from the request (e.g., account number). **When** the method completes successfully, **then** an `INFO` level log entry SHALL be generated indicating successful submission. **When** the method encounters an error, **then** an `ERROR` level log entry SHALL be generated, detailing the failure including the exception message.
9.  **Given** the `submitNetworkNotify` method, **when** unit tests are executed, **then** all logical paths, including happy path, product code modification, and exception handling, SHALL be covered, and assertions SHALL verify the product code manipulation and client interaction.
10. **Given** the `submitNetworkNotify` method implementation, **when** the method is reviewed, **then** it SHALL NOT introduce any new request or response model classes, relying solely on the existing `FraudIntelRequest` and `FraudIntelResponse` (or equivalent) models located typically in `lexis-nexis-integration/src/main/java/com/algebrik/model/algebrik/`.

**Technical Implementation Notes:**
- **Leverage Existing:** `lexis-nexis-integration` module, `LexisNexisService` (`src/main/java/com/algebrik/service/LexisNexisService.java`), `LexisNexisServiceImpl` (`src/main/java/com/algebrik/service/impl/LexisNexisServiceImpl.java`), `LexisNexisValuationClient` (`src/main/java/com/algebrik/client/LexisNexisValuationClient.java`), and all associated Fraud Intelligence data models (e.g., `FraudIntelRequest`, `FraudIntelResponse` typically in `lexis-nexis-integration/src/main/java/com/algebrik/model/algebrik/`).
- **Custom Build:** A single new method `submitNetworkNotify` will be added to the `LexisNexisService` interface and its `LexisNexisServiceImpl` implementation.
- **Integration:** This service method will be consumed by the new API endpoint defined in a subsequent story.
- **AI Acceleration:**
    - **Claude generates:** The `submitNetworkNotify` method in the interface and implementation, the complete Javadoc, and a full suite of JUnit 5 tests covering all acceptance criteria. **Estimated time: 15 minutes.**
    - **Engineer focus:** Validating the generated code against the acceptance criteria, ensuring it correctly integrates with the existing client, and confirming logging and exception handling patterns are identical to the surrounding code. **Estimated time: 1-2 hours.**

**Testing Strategy:**
- **Unit Test (Happy Path):** Verify that a valid `FraudIntelRequest` to `submitNetworkNotify` results in a successful mock call to `LexisNexisValuationClient` with the `productCode` correctly set to `NETN22303_0`.
- **Unit Test (Error Case):** Verify that if `LexisNexisValuationClient.performFraudCheck` throws an exception, `submitNetworkNotify` correctly catches it and re-throws a `VendorApiException`.
- **Unit Test (Boundary Case):** Verify the method's behavior when the input `FraudIntelRequest` is `null` or critical fields within it (like `WorkFlow`) are `null`.
- **Integration Test:** (To be covered in Story 4) An integration test will confirm the flow from the controller to this service, including actual client interaction (if mocking client is not preferred for IT).

**Definition of Done:**
- [ ] All 10 acceptance criteria are verified.
- [ ] Unit tests are written and passing, achieving 100% coverage for the new method.
- [ ] A mock of `LexisNexisValuationClient` is used to validate the payload sent to it in tests.
- [ ] Code is peer-reviewed, adheres to existing coding standards, and is merged to the `develop` branch.
- [ ] Javadoc for the new method is complete and accurate.

**Dependencies:**
- None. This is the foundational story.

**Story Points:** 2

**Priority:** Highest

**Sprint:** Sprint 1

**AI Acceleration Example:**
```java
// Claude generates this method and its interface counterpart in minutes.
// Located in: lexis-nexis-integration/src/main/java/com/algebrik/service/impl/LexisNexisServiceImpl.java

/**
 * Submits applicant data to the LexisNexis Network Notify service.
 * This service is used to contribute data from verified applications
 * to enhance the LexisNexis fraud detection network. It uses the same
 * schema as the Fraud Intelligence check but targets a different product code.
 *
 * @param fraudIntelRequest The request object containing applicant details.
 * @return The response from LexisNexis.
 * @throws VendorApiException if the call to the LexisNexis API fails.
 */
@Override
public FraudIntelResponse submitNetworkNotify(FraudIntelRequest fraudIntelRequest) {
    // Log start of submission with a key identifier (assuming getAccountNumber exists)
    log.info("Initiating LexisNexis Network Notify submission for account: {}", fraudIntelRequest.getAccountNumber());

    // Defensive check: ensure WorkFlow is not null before accessing
    if (fraudIntelRequest.getWorkFlow() == null) {
        log.error("FraudIntelRequest WorkFlow is null, cannot set product code for Network Notify.");
        throw new IllegalArgumentException("WorkFlow object in FraudIntelRequest cannot be null.");
    }
    
    // Set the specific product code for Network Notify
    fraudIntelRequest.getWorkFlow().setProductCode("NETN22303_0");

    try {
        // Delegate to the existing LexisNexisValuationClient
        FraudIntelResponse response = lexisNexisValuationClient.performFraudCheck(fraudIntelRequest);
        log.info("Successfully completed LexisNexis Network Notify submission.");
        return response;
    } catch (Exception e) {
        // Log error and re-throw as VendorApiException as per pattern
        log.error("LexisNexis Network Notify call failed: {}", e.getMessage(), e);
        throw new VendorApiException("Error during LexisNexis Network Notify submission.", e);
    }
}

// Claude also generates JUnit 5 tests to verify the product code is set correctly
// and that exceptions are handled as expected, including null WorkFlow scenarios.
```

**Anti-Pattern Warning:**
- **Anti-Pattern:** An engineer spending 1-2 days manually writing the method, painstakingly crafting unit tests from scratch, and generating verbose documentation without AI assistance. This leads to slower development cycles and potential missed edge cases in testing.
- **Expected Pattern:** An engineer prompts Claude with the detailed requirements, swiftly obtains the code implementation, Javadoc, and a comprehensive set of unit tests (including edge cases like null `WorkFlow`) within 30 minutes. The engineer then focuses their expertise on validating the AI-generated output for architectural alignment, integrating with existing services, and ensuring production readiness.

---

### **Story 2: Expose Network Notify REST Endpoint**

**Story ID:** CFS-XX-2

**User Story:**
As a Loan Origination System, I want to send Network Notify requests via a dedicated REST endpoint so that applicant data from in-person verifications can be easily contributed to the LexisNexis network.

**Acceptance Criteria:**
1.  **Given** the `LexisNexisController` (`lexis-nexis-integration/src/main/java/com/algebrik/controller/LexisNexisController.java`) is deployed, **when** a client makes a `POST` request, **then** a new endpoint `/v1/lexis-nexis/network-notify` SHALL be available.
2.  **Given** the new `/v1/lexis-nexis/network-notify` endpoint, **when** a `POST` request is received with a JSON payload, **then** the endpoint SHALL accept a request body of type `FraudIntelRequest` and map it to the parameters of the controller method.
3.  **Given** a valid `POST` request to `/v1/lexis-nexis/network-notify` with a `FraudIntelRequest` payload, **when** the endpoint processes the request, **then** it SHALL invoke the `submitNetworkNotify` method of the injected `LexisNexisService` with the received `FraudIntelRequest`.
4.  **Given** the `LexisNexisService.submitNetworkNotify` method returns a `FraudIntelResponse`, **when** the endpoint receives this response, **then** it SHALL return an HTTP `200 OK` status with the `FraudIntelResponse` as the JSON body.
5.  **Given** the endpoint, **when** an invalid `FraudIntelRequest` (e.g., missing mandatory fields, malformed JSON) is provided in the request body, **then** it SHALL return an appropriate HTTP error status (e.g., `400 Bad Request`) with a standardized error response body, leveraging the existing global exception handling mechanism (`GlobalExceptionHandler`).
6.  **Given** the endpoint, **when** the `LexisNexisService.submitNetworkNotify` method throws a `VendorApiException`, **then** the endpoint SHALL catch this exception and return an appropriate HTTP error status (e.g., `500 Internal Server Error` or a more specific `424 Failed Dependency` if configured) with a standardized error response.
7.  **Given** the `LexisNexisController`, **when** the new endpoint is implemented, **then** it SHALL include appropriate `INFO` level logging for incoming requests and outgoing responses, consistent with existing controller logging patterns (e.g., `log.info("Received Network Notify request...")`).
8.  **Given** the new endpoint, **when** the application's security configuration is active, **then** it SHALL enforce the same authentication and authorization policies as other LexisNexis endpoints (e.g., requiring a valid JWT and specific roles to access `/v1/lexis-nexis/**`).
9.  **Given** the new controller method, **when** the code is reviewed, **then** it SHALL have comprehensive Javadoc comments explaining its purpose, accepted parameters, and possible responses.
10. **Given** the new endpoint, **when** integration tests are executed, **then** a test SHALL verify the end-to-end functionality of this endpoint by making an actual HTTP request and asserting the correct service invocation, response mapping, and error handling.

**Technical Implementation Notes:**
- **Leverage Existing:** `lexis-nexis-integration` module, `LexisNexisController` (`src/main/java/com/algebrik/controller/LexisNexisController.java`), Spring `@RestController`, `@PostMapping` annotations, `@RequestBody` for request mapping, `GlobalExceptionHandler` (`cibil-data-common/src/main/java/com/algebrik/exceptions/GlobalExceptionHandler.java`), and existing security configurations.
- **Custom Build:** A single new public method within `LexisNexisController.java` to handle the `POST` request.
- **Integration:** This endpoint directly calls the `LexisNexisService.submitNetworkNotify` method created in Story 1.
- **AI Acceleration:**
    - **Claude generates:** The new controller method with correct annotations, request body mapping, and Javadoc. It also generates the integration test structure to verify the endpoint. **Estimated time: 15-20 minutes.**
    - **Engineer focus:** Validating the generated code for adherence to security policies, ensuring proper error responses from `GlobalExceptionHandler` are returned, and verifying the endpoint's integration with the `LexisNexisService` method. **Estimated time: 1.5-2 hours.**

**Testing Strategy:**
- **Integration Test (Happy Path):** Make a `POST` request to `/v1/lexis-nexis/network-notify` with a valid `FraudIntelRequest` and assert a `200 OK` status and a `FraudIntelResponse` in the body.
- **Integration Test (Bad Request):** Make a `POST` request with an invalid or incomplete `FraudIntelRequest` and assert a `400 Bad Request` status with an appropriate error message.
- **Integration Test (Service Failure):** Mock the `LexisNexisService` to throw a `VendorApiException` and assert that the endpoint returns a `5xx` status with a standardized error.
- **Security Test:** Attempt to access the endpoint without proper authentication/authorization and assert a `401 Unauthorized` or `403 Forbidden` status.
- **Logging Test:** Verify that appropriate log messages are generated when the endpoint is hit.

**Definition of Done:**
- [ ] All 10 acceptance criteria are verified.
- [ ] A new endpoint `/v1/lexis-nexis/network-notify` is implemented in `LexisNexisController`.
- [ ] Integration tests are written and passing for the new endpoint, covering success, validation, and service failure scenarios.
- [ ] Code is peer-reviewed, adheres to existing coding standards, and is merged to the `develop` branch.
- [ ] Javadoc for the new controller method is complete and accurate.

**Dependencies:**
- Story 1 (CFS-XX-1): `Create Network Notify Service Method` must be completed and deployed.

**Story Points:** 3

**Priority:** Highest

**Sprint:** Sprint 1

**AI Acceleration Example:**
```java
// Claude generates this method and its Javadoc in minutes.
// Located in: lexis-nexis-integration/src/main/java/com/algebrik/controller/LexisNexisController.java

@RestController
@RequestMapping("/v1/lexis-nexis")
public class LexisNexisController {

    private final LexisNexisService lexisNexisService; // Injected service from Story 1

    public LexisNexisController(LexisNexisService lexisNexisService) {
        this.lexisNexisService = lexisNexisService;
    }

    /**
     * Accepts a request to submit applicant data to the LexisNexis Network Notify service.
     * This endpoint facilitates contributing data from physically verified applications (Set B)
     * to enhance the LexisNexis fraud detection network.
     *
     * @param request The FraudIntelRequest containing applicant details.
     * @return A ResponseEntity containing the FraudIntelResponse from LexisNexis
     *         or an error response if the submission fails.
     */
    @PostMapping("/network-notify")
    public ResponseEntity<FraudIntelResponse> submitNetworkNotify(
            @Valid @RequestBody FraudIntelRequest request) { // @Valid for request body validation
        log.info("Received POST request for /network-notify for account: {}", request.getAccountNumber());
        try {
            FraudIntelResponse response = lexisNexisService.submitNetworkNotify(request);
            log.info("Successfully processed Network Notify request for account: {}", request.getAccountNumber());
            return ResponseEntity.ok(response);
        } catch (VendorApiException e) {
            log.error("Vendor API Exception during Network Notify for account {}: {}", request.getAccountNumber(), e.getMessage());
            // GlobalExceptionHandler will catch and return appropriate HTTP status (e.g., 500 or 424)
            throw e; 
        } catch (Exception e) {
            log.error("Unexpected error during Network Notify for account {}: {}", request.getAccountNumber(), e.getMessage());
            // GlobalExceptionHandler will catch and return 500 Internal Server Error
            throw e;
        }
    }

    // Other controller methods...
}

// Claude also generates integration tests (using MockMvc or TestRestTemplate)
// to simulate HTTP calls and verify behavior.
```

**Anti-Pattern Warning:**
- **Anti-Pattern:** Engineers manually configuring Spring annotations, writing repetitive input validation, and crafting verbose error handling logic that could be automated. This leads to boilerplate fatigue and potential inconsistencies in API behavior.
- **Expected Pattern:** Engineers leverage Claude to generate the controller method and its basic integration tests, significantly reducing boilerplate. Their focus shifts to verifying `@Valid` annotations correctly trigger validation, ensuring the `GlobalExceptionHandler` provides consistent error responses, and confirming the endpoint's behavior under various load and failure conditions.

---

### **Story 3: Implement End-to-End Integration Test for Network Notify**

**Story ID:** CFS-XX-3

**User Story:**
As a Developer, I want a comprehensive integration test for the Network Notify feature so that I can ensure the end-to-end flow from the API endpoint to the service layer works correctly, prevent future regressions, and have confidence in its deployment.

**Acceptance Criteria:**
1.  **Given** the `cibil-data-service` is running in a test context (`@SpringBootTest`), **when** the integration test is executed, **then** a test instance of the application with the `/v1/lexis-nexis/network-notify` endpoint SHALL be available.
2.  **Given** a valid `FraudIntelRequest` JSON payload, **when** a `POST` request is made to the endpoint using `MockMvc` or `TestRestTemplate`, **then** the response SHALL have an HTTP `200 OK` status and the body SHALL be a valid `FraudIntelResponse` JSON object.
3.  **Given** the service call is successful, **when** the response body is inspected, **then** the mock client's `performFraudCheck` method SHALL be verified to have been called exactly once.
4.  **Given** the mocked `LexisNexisValuationClient`, **when** its `performFraudCheck` method is called, **then** the `FraudIntelRequest` argument captured SHALL have the `productCode` field correctly set to `NETN22303_0`.
5.  **Given** the `LexisNexisValuationClient` mock is configured to throw a `FeignException`, **when** a `POST` request is made to the endpoint, **then** the response SHALL have an HTTP status of `5xx` or `424` (as defined by `GlobalExceptionHandler`) and the response body SHALL contain a standardized error message.
6.  **Given** a request body with malformed JSON, **when** a `POST` request is made to the endpoint, **then** the response SHALL have an HTTP `400 Bad Request` status.
7.  **Given** a request body where a field with a `@Valid` annotation is null (e.g., `workFlow` is null), **when** a `POST` request is made to the endpoint, **then** the response SHALL have an HTTP `400 Bad Request` status.
8.  **Given** a test running with Spring Security enabled, **when** a request is made to the endpoint without a valid authentication token, **then** the response SHALL have an HTTP `401 Unauthorized` status.
9.  **Given** a successful request, **when** the application logs are captured by the test framework, **then** they SHALL contain the `INFO` level messages from both the controller and the service layer for the Network Notify flow.
10. **Given** an unsuccessful request due to a service-level exception, **when** the application logs are captured, **then** they SHALL contain the `ERROR` level log message from the service layer, including the exception details.
11. **Given** the input `FraudIntelRequest` contains other data (e.g., account number, name), **when** the request is captured at the mocked client, **then** all fields other than `productCode` SHALL be verified to be identical to the original input.

**Technical Implementation Notes:**
- **Leverage Existing:** Spring Boot's testing framework (`@SpringBootTest`, `@AutoConfigureMockMvc`), `MockMvc`, Mockito (`@MockBean`), and assertion libraries like AssertJ. The test will reside in the `src/test/java` directory of the `lexis-nexis-integration` module.
- **Custom Build:** A new test method, or several, within a test class like `LexisNexisControllerIT.java` dedicated to the Network Notify endpoint.
- **Integration:** This test validates the integration between the Controller (Story 2) and the Service (Story 1), as well as the correct invocation of the (mocked) Feign client.
- **AI Acceleration:**
    - **Claude generates:** The complete integration test class (`LexisNexisControllerIT`), including setup with `@SpringBootTest` and `@MockBean`, and test methods for each of the scenarios described in the acceptance criteria. **Estimated time: 30 minutes.**
    - **Engineer focus:** Running the generated tests, debugging any environment-specific issues, and ensuring the assertions are robust and accurately reflect the desired behavior. **Estimated time: 2-3 hours.**

**Testing Strategy:**
- This entire story is a testing strategy. It creates an automated test that covers the full "steel thread" of the feature, providing a safety net against regressions.

**Definition of Done:**
- [ ] All 11 acceptance criteria are verified.
- [ ] A new integration test for the `/v1/lexis-nexis/network-notify` endpoint is implemented.
- [ ] The test covers happy path, error handling (4xx, 5xx), security, and logging.
- [ ] The test successfully runs as part of the `mvn clean install` build cycle.
- [ ] Code is peer-reviewed, adheres to existing testing standards, and is merged to the `develop` branch.

**Dependencies:**
- Story 1 (CFS-XX-1): `Create Network Notify Service Method`
- Story 2 (CFS-XX-2): `Expose Network Notify REST Endpoint`

**Story Points:** 3

**Priority:** Highest

**Sprint:** Sprint 1

**AI Acceleration Example:**
```java
// Claude generates this integration test structure in minutes.
// Located in: lexis-nexis-integration/src/test/java/com/algebrik/controller/LexisNexisControllerIT.java

@SpringBootTest
@AutoConfigureMockMvc
public class LexisNexisControllerIT {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private LexisNexisValuationClient lexisNexisValuationClient;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void whenPostToNetworkNotify_withValidRequest_thenReturns200() throws Exception {
        // Given
        FraudIntelRequest request = new FraudIntelRequest(/*... valid data ...*/);
        FraudIntelResponse mockResponse = new FraudIntelResponse(/*... success data ...*/);
        
        when(lexisNexisValuationClient.performFraudCheck(any(FraudIntelRequest.class)))
            .thenReturn(mockResponse);

        // When & Then
        mockMvc.perform(post("/v1/lexis-nexis/network-notify")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.someResponseField").value("someValue"));

        // Verify productCode was set correctly
        ArgumentCaptor<FraudIntelRequest> captor = ArgumentCaptor.forClass(FraudIntelRequest.class);
        verify(lexisNexisValuationClient, times(1)).performFraudCheck(captor.capture());
        assertEquals("NETN22303_0", captor.getValue().getWorkFlow().getProductCode());
    }

    @Test
    void whenClientThrowsException_thenReturns500() throws Exception {
        // Given
        FraudIntelRequest request = new FraudIntelRequest(/*... valid data ...*/);
        when(lexisNexisValuationClient.performFraudCheck(any(FraudIntelRequest.class)))
            .thenThrow(new RuntimeException("Connection timed out"));

        // When & Then
        mockMvc.perform(post("/v1/lexis-nexis/network-notify")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isInternalServerError()); // Or isFailedDependency() etc.
    }

    // ... Other test cases for 400, 401, etc.
}
```

**Anti-Pattern Warning:**
- **Anti-Pattern:** Manually writing each integration test case, leading to significant time spent on test setup and boilerplate. This often results in incomplete test coverage, missing crucial edge cases like security or specific validation rules.
- **Expected Pattern:** An engineer uses Claude to generate the full test class with scenarios for success, validation failure, server errors, and security. The engineer's time is then spent on refining the mock behavior and assertions, ensuring the tests are truly comprehensive and robust.
