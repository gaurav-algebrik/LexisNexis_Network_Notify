# Fraud Intelligence Score 2.0

**Algebrik AI Integrates LexisNexis® Fraud Intelligence Score 2.0 to Strengthen Fraud Detection**

Algebrik is proud to announce integration with *LexisNexis® Fraud Intelligence Score 2.0* — a cutting-edge fraud risk model leveraging digital identity behaviors, device signals, and ML models. With real-time scoring across Bankcard, Retail, and Synthetic identity fraud categories, credit unions can now proactively intercept fraudulent applications at the point of origination.

This integration enables automated fraud assessment using verified identity inputs and reduces the need for manual reviews — making lending safer, faster, and smarter.

---

#### **Frequently Asked Questions**

**1\. What is Fraud Intelligence Score 2.0?**  
It’s a suite of fraud scores provided by LexisNexis, including:

* **FIBN22303\_0**: Bankcard Fraud  
* **FIRN22303\_0**: Retail Fraud  
* **FISN22303\_0**: Synthetic Identity Fraud

These scores assess fraud risk using identity, behavioral, and digital signals. Higher the score, higher the fraud. 

**2\. Where is it used in Algebrik LOS?**

* As part of pre-qualification and eligibility checks  
* In the Decision Engine as a fraud signal  
* In loan officer UI with risk flags and reason codes

**3\. What inputs are required?**  
The following fields are mandatory for accurate scoring:

* First Name  
* Last Name  
* ZIP Code  
* SSN (if applicable)  
* Home Phone (if provided in test data)  
* **OtherApplicationIdentifier3** (unique ID for each application)

These inputs must match *exactly* with LexisNexis test data during UAT.

**4\. What is the test environment?**

* **URL**: `https://wsonline.seisint.com/WsIdentity/FraudIntel?ver_=3.13`  
* **Username**: `ALBDEVXML`  
* **Password**: `smzD6wxh8zro`  
* **Method**: HTTPS POST  
* **Payload Format**: JSON (sample included in sandbox docs)

**Note \- This is only work from the Remote system as its IP-restricted.** 

**5\. What does the API response contain?**

* Fraud score per model  
* Reason codes  
* Status & response metadata  
  (Full schema will be parsed and mapped in our backend)

**6\. Can credit unions configure thresholds?**  
Yes, they should be able to define thresholds and automate actions like reject, refer, or proceed based on score bands.

**7\. How does it support compliance?**  
Each response includes reason codes and audit trails necessary for adverse action explanations.

**8\. Will this be bundled or an add-on?**  
The Fraud Intelligence Score 2.0 integration will either be **bundled as part of our core platform offering** or leveraged through **existing LexisNexis subscriptions already held by credit unions**, depending on the client’s licensing arrangement. This ensures flexibility and cost efficiency during implementation.

**9\. Any test data available for testing?**  
[Algebrik\_FraudIntelligence2.0Score\_Retail\_Bankcard\_Synthetic\_GenericTestCases\_04182025.xlsx](https://docs.google.com/spreadsheets/d/1xeUoZUCIb5v7nrcqhwF634U6EvBOEAme/edit?usp=drive_link&ouid=113278100923563596850&rtpof=true&sd=true)

**10\. What is the following flow for the LexisNexis? What fields from the LexisNexis need to be stored & passed in the workflow.**   
All three scores need to be stored in the application with their warning indicators. And the scores need to be passed to discreteKernel with appropriate key names.

**Appendix \-**  
API Documentation \- [LexisNexis](https://drive.google.com/drive/folders/15P8UVho-hrgzJvP9pEk6AX9zp2I-qcx8)  
Sample Postman Working Call \- [https://drive.google.com/file/d/1sBfzNDcze4Arc1D8eyJw3B4yXiy6uWpb/view?usp=sharing](https://drive.google.com/file/d/1sBfzNDcze4Arc1D8eyJw3B4yXiy6uWpb/view?usp=sharing)

# Consumer InstantID API

**Algebrik AI Integrates LexisNexis® InstantID® to Help Credit Unions Fight Synthetic Identity Fraud and Accelerate Onboarding**

*Built-in integration delivers real-time identity verification, cuts manual work, and strengthens compliance for U.S. credit unions*

**New York, July 29, 2025** — Algebrik.com, a provider of modern lending technology for credit unions, today announced the integration of **LexisNexis® InstantID®**, a leading identity verification service, into its AI-powered Loan Origination System (LOS). This integration is designed to help U.S.-based credit unions reduce fraud, speed up decisioning, and improve operational efficiency across digital loan applications.

Today, many credit unions rely on time-consuming manual checks or disjointed platforms to verify a member’s identity. Loan officers often juggle between portals, scan physical documents, and perform manual validations — slowing down applications and leaving room for human error. With fraud becoming more sophisticated, especially synthetic identity fraud, the need for real-time, automated verification is more urgent than ever.

The new integration with **LexisNexis® InstantID®** allows credit unions to verify member identities in real time, drawing from a rich set of authoritative data sources including DMV records and global watchlists (like OFAC and Sanctions). Each applicant is scored using a **Comprehensive Verification Index (CVI)**, giving lenders a clear signal on potential fraud risk. Follow-up actions are recommended automatically when risk indicators are flagged.

“This is a big leap forward for our frontline teams,” said Rory Banks, Chief Lending Officer at FairFax Credit Union. “We’re now verifying identity instantly during application — no more waiting, no more switching systems. Our loan officers can focus on decisions, not detective work.”

With the integration being **pre-built and ready to activate**, credit unions using Algebrik’s LOS can go live in a matter of hours — without any development lift. The result is a **faster onboarding experience**, fewer manual reviews, and stronger fraud defenses — all while staying compliant with KYC and AML regulations.

“We believe that fighting fraud shouldn’t slow you down,” said Pankaj Jain, CEO of Algebrik. “This InstantID integration gives credit unions a smarter, faster way to protect their members and approve loans with confidence.”

---

#### 

#### **Frequently Asked Questions**

**1\. What is LexisNexis InstantID?**  
By delivering access to the industry’s most robust identity database, InstantID simplifies compliance with the USA PATRIOT Act (Uniting and Strengthening America by Providing Appropriate Tools Required to Intercept and Obstruct Terrorism Act).

InstantID is designed to offer the following benefits:

* Critical compliance assistance to meet new account opening requirements as outlined in Section 326 of the USA PATRIOT Act  
* Assurance that comprehensive checks have been made against a robust set of databases to authenticate customer identity and information  
* Helps reduce financial fraud and identity theft  
* Checks against current government lists of terrorists

InstantID Solutions validates and verifies a consumer’s identity information (name, address, phone, SSN (Social Security number), and DOB (date of birth)) across multiple databases using a powerful, proprietary search and comparison process. It also identifies potentially high-risk data elements, such as prison addresses, campground addresses, disconnected phone numbers, and Social Security numbers of deceased persons. InstantID Solutions returns the following auditable results:

* Validation and verification of data provided by the applicant  
* Optional results from a check of OFAC (Office of Foreign Assets Control) and other government screening lists  
* Results from an SSN deceased file search  
* Fraud red flag indicators with explanations of the discrepancies that are found

**Note:** *It is not used to find any additional data for the identity. It only verifies the data that is sent in the request.*

**2\. Where is it used in Algebrik LOS?**

* The details that we get from this API will be hosted in the Risk Tab.  
* The results of this API will be passed to the Decision Engine to factor risk & reduce potential fraud. (It will be passed in both Loan Application & Account Opening Flow)

**3\. What inputs are required?**  
The following fields are mandatory for accurate response:

* GLBPurpose  
* DLPurpose  
* First Name  
* Last Name  
* ZIP Code  
* SSN (if applicable)  
* Home Phone (if provided in test data)  
* StreetAddress1  
* City  
* State  
* watchlist

These inputs must match *exactly* with LexisNexis test data during UAT.

**3\. What is GLBPurpose & DLPurpose?**

**GLBPurpose \-** Its an integer value based on the GLBA (Gramm-Leach-Bliley Act) that indicates the reason for the request (see "GLBA Purpose" on [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 320 ). During the contract, it's for LexisNexis purpose, that this value will tell what we are going to use it for. The response value does not change irrespective of the value passed but it is required for LexisNexis to categories the request on their end. 

In sandbox it will always be 0 (i.e., No Permissible Purpose) but when we have an active production account we will be required to send respective values based on our contract. 

**DLPurpose \-** Its an integer value pursuant to the DPPA (Driver’s Privacy ProtectionAct) of 1994 that indicates the reason for the request (see "DPPA Purpose" on [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 321). It's required when you are searching for driver's license records. Unlike GLBPurpose, the response value is dependent on the value passed on DLPurpose. 

In sandbox it will always be 0 (i.e., No Permissible Purpose) but when we have an active production account we will be required to send respective values based on our contract. 

**4\. Does LexisNexis be able to give results if the data sent in the request is a probable match but not exact match?**  
Yes, LexisNexis does the probable match and provides the correct details under the InputCorrected object which the platform can use. If the platform requires an exact match to happen then in the request the RequireExactMatch object needs to be updated correctly i.e., true for exact match. 

"RequireExactMatch": {

        "LastName": false,

        "FirstName": false,

        "FirstNameAllowNickname": false,

        "HomePhone": false,

        "SSN": true,

        "Address": false,

        "DriveLicense": false

      },

**4\. What is the test environment?**

* **URL**: `https://wsonline.seisint.com/WsIdentity/InstantID?ver_=3.44`  
* **Username**: `ALGBDEVXML`  
* **Password**: UITfsxP7BwCf  
* **Method**: HTTPS POST  
* **Payload Format**: JSON (sample included in sandbox docs)

**Note \- This will only work from the Remote system as its IP-restricted.** 

**5\. What does the API response contain?**

* The InputEcho object contains the data sent by us in the request.   
* UniqueId is the key that LexisNexis uses as a primary key attached to an identity record in their database. (*Note: The test seed ids might not have any uniqueId attached to them*).   
* The VerifiedInput object contains the verified data present in the LexisNexis database. If any field is not submitted in the request, for that field, verified data will not be returned.  
* ComprehensiveVerificationIndex is a numeric value that ranges from 00 to 50 and summarizes the results of the NAS index and the NAP index, subject to certain risk condition overrides and optional configuration settings. A value of 50 indicates strong verification of input identity elements with an identity that is on record at LexisNexis Risk Solutions. A value of 00 indicates failure to verify any of the input identity elements. A value of 10 is reserved for contradictory verification results (for example, the input SSN (Social Security number) belongs to a different identity) or certain high-risk conditions (for example, input information matches to an identity that is reported as deceased). Intermediate values of 20, 30, and 40 represent different levels of partial verification success. (Refer [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 328 for value matrix).  
* NameAddressSSNSummary is an index from 0 through 12 that indicates the level of the match of the submitted name, address, and SSN. (Refer [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 329 for value matrix)  
* NameAddressPhone is an index from 0 through 12 that indicates the level of the match of the submitted name, address, and phone number. (Refer [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 329 for value matrix)  
* RiskIndicators object contains a risk code & description. Each code represents a specific description of risk. (Refer [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 353 for code-description mapping)  
* PotentialFollowUpActions contains actions that you can take to perform additional due diligence. (Refer [File](https://drive.google.com/file/d/1jYMkpQ5nTo6oDf6FAXJaM7FoNDXuS9i9/view?usp=sharing) page 335 for value-description mapping)

**6\. Can credit unions configure thresholds?**  
Yes, they should be able to define thresholds and automate actions like reject, refer, or proceed based on different risk matches & response parameters.

**7\. How does it support compliance?**  
Each response includes reason codes and audit trails necessary for adverse action explanations.

**8\. Will this be bundled or an add-on?**  
The InstantID will either be **bundled as part of our core platform offering** or leveraged through **existing LexisNexis subscriptions already held by credit unions**, depending on the client’s licensing arrangement. This ensures flexibility and cost efficiency during implementation.

**9\. Any test data available for testing?**  
[CIID\_FlexID 2023 Test Seed Cases](https://docs.google.com/spreadsheets/d/1qbcqQZCKRufW68Dwx4E2LQu5amHkk0oPtn9Jbei3vik/edit?gid=273381769#gid=273381769)

**10\. What is the following flow for the LexisNexis? What fields from the LexisNexis need to be stored & passed in the workflow.**   
**Refer to the risk tab 2.0 1 Pager Appendix: [Algebrik - I - LO Portal - Risk Tab 2.0 - 1 Pager](https://docs.google.com/document/d/1kTU5DYxSf9UCV-I15hZ71nBz8NmKzOpDA3k5CscXbEE/edit?tab=t.5xbh04ctoz8k)**

**11\. Will this LexisNexis Data be shown anywhere in the LO Portal?**   
Yes, the CVI, Risk Indicators & Potential FollowUp part will be shown in the Risk Tab.   
Figma \- https://www.figma.com/design/31tgFngvWACzfHLfPwtPT3/Pre-qualification-till-disbursal?node-id=27836-202287\&t=L0DORKTH20GsJ9zz-4

**Appendix \-**  
Generate Sample JSONs \- [https://wsonline.seisint.com/WsIdentity/InstantID?ver\_=3.44\&form](https://wsonline.seisint.com/WsIdentity/InstantID?ver_=3.44&form)  
API Documentation \- [InstantID](https://drive.google.com/drive/folders/1v5Kebfk-cvclKT-rpVozBYRfqMkatoO7)  
Sample Postman Working Call \- [InstantID](https://drive.google.com/drive/folders/1v5Kebfk-cvclKT-rpVozBYRfqMkatoO7)

* ReferenceCode is required to departmentalise the billing. It will show in our invoice. A good use case would be to pass Credit Union code into ReferenceCode to know what each credit union uses.   
* BillingCode \- Not really required.  
* QueryId is to identify the request. Application ID should be passed in here.  
* LexisNexis can only verify whether the Passport No is valid or not but it cannot verify the Passport No. belongs to that particular person.  
* PoboxCompliance factors in if a person has a PO Box but does not have an actual house. Example \- a person living in RV has taken a PO Box/Mail Box.

# RV5 & 6 Batch Set Up

When clients provide "through-the-door" applications, such as those up to $250,000 for any period up to three years, we can analyze both approved and rejected applications. If bureau data is attached or available for these applications, we can leverage it.

For approved applications, clients possess performance data. We can then utilize LexisNexis to retrieve retrospective data. This is crucial because for rejected applications, the fate and performance of those applicants remain unknown to the client. LexisNexis, however, holds this information.

By pulling this LexisNexis data, we can conduct a retro test. This test will simulate how rejected applicants would have performed if they had been approved, given the available LexisNexis data. This analysis allows clients to refine their strategies, leading to improved "look-to-book" or "look-to-fund" ratios in the future. Ultimately, this fine-tuning of models and strategies helps increase look-to-fund ratios and drives financial inclusion.

Furthermore, LexisNexis will share 5% to 10% of the revenue generated from what we sell.

This process involves "swap-ins" and "swap-outs." Swap-outs refer to applicants initially approved by the client who ultimately didn't perform well. By demonstrating our seasoning, we can show that these individuals would not have been approved if our methods were applied. Conversely, swap-ins involve applicants rejected by the client who, despite potentially poor bureau data, should have been approved because they would have performed better.

This concept is visualized using a four-by-four quadrant, mapping different approval and rejection scenarios:

* **You Approve, We Approve:** Both parties approve the applicant.  
* **You Approve, We Reject:** The client approves, but we would reject.  
* **You Reject, We Approve:** The client rejects, but we would approve.  
* **You Reject, We Reject:** Both parties reject the applicant.

**Two Versions \-** 

Risk View 5.0 & 6.0. 

**Input \-** 

Unique\_id \- Algebrik’s LOS application id

name\_first

name\_middle

name\_last

name\_full

name\_suffix

ssn

street\_addr1

street\_addr2

city

state

zip

dob

phone

Archive\_date \- The specific date on which we want to see the score (YYYY-MM-DD)

Batch Process \- Send files into SFTP server.  
Encrypted file back & forth

API \- 

SFTP \- 

* Send input file in the with below parameters  
* An output file will be generated & kept in the testing folder

Public Key \- 

* PGP key

Secure Website \- 

100 additionals 

