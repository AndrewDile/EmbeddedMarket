# Software Development Plan — Embedded Market

## I. Project Overview

The goal of this project is to develop a software tool that helps embedded system enthusiasts and developers create a bill of materials (BOM), identify component compatibility issues, and compare lower-cost alternatives. The proposed solution organizes component specifications into records and applies rules to check supported voltage, communication interface, and pin requirements. It also explains detected conflicts and flags missing information so that users can make more informed decisions before purchasing components or assembling hardware.

Embedded Market will focus on lower-voltage microcontroller-based projects that are often utilized by hobbyists and college students.

---

## II. Scope

The baseline for this product is the ability to support a set of microcontroller development boards and peripheral modules. Compatibility findings apply to user-declared connections and support rules; the tool will not establish whether a circuit is electrically safe or correct. Price comparison ranks compatible components using recorded prices, without promising a globally optimal BOM.

### 2.1 In Scope (min 5)

| System ID | Requirement Name | Description + Justification |
| :--- | :--- | :--- |
| **SYS-01** | Create + Edit BOM | Users will create or edit a BOM by selecting supported components and inputting acceptable values. Each entry identifies the component and quantity. A structured BOM gives the checker a description without making CAD necessary. |
| **SYS-02** | Component Specs | The system will maintain a structured component record base containing required specifications such as voltage limits, interface options, and required pins. |
| **SYS-03** | Compatibility (Rules Based) | Component connections will be evaluated against voltage, interface, and pin resource rules, with users selecting the supply rail and interface. Rules make initial checking testable and keep the MVP feasible without relying on a validated reasoning model. |
| **SYS-04** | Compatibility Reasoning | The tool will identify the specifications involved in each failed or inconclusive check and categorize results into passed, detected conflicts, and manual review conflicts. Any missing or contradictory information results in a negative compatibility result for the affected connection. |
| **SYS-05** | Price Ranking | The tool will display available prices and rank replacement candidates that pass all checks for declared connections, identifying price, currency, and date, with an attempt to include live pricing given extra time.<br><br>Once component information is stored in a database, this feature can be simplified into gathering components of the same type (ADC, PWM, etc.). Confirmed with Digi-Key's API that `comp-type` is returned, allowing queries by price range and voltages to pre-eliminate options before checking compatibility on up to $x$ components. |

### 2.2 Under Evaluation (min 3)

| System ID | Requirement Name | Description |
| :--- | :--- | :--- |
| **SYS-06** | Automated Datasheet Extraction | Extract relevant information from manufacturer PDF datasheets into a structured schema. Because varying layouts, document types, and specification conditionals can reduce reliability, the team will test ten datasheets against manually reviewed records, requiring at least 90% agreement on present and missing fields. If the test fails, the MVP will fall back to curated records or a stronger parsing tool. |
| **SYS-07** | KiCad BOM Integration | Investigate importing KiCad BOMs and exporting updated BOMs, accounting for limitations from part identifiers, custom fields, and missing information. A prototype will be tested on three BOM exports, requiring accurate retrieval of all valid part identifiers and quantities with no silent mistakes. Some connection information will still require user input within the application. |
| **SYS-08** | Strict Budget Support | Evaluate allowing users to enter a budget and receive compatible replacements for all parts within that amount, accounting for multiple substitutions, quantity pricing, and unavailable pricing. A prototype tested on roughly five small curated test cases must return a correct result or an explicit "no solution" result within five seconds, falling back to an unbudgeted ranking if no solution is possible. |

### 2.3 Out of Scope (min 3)

| System ID | Name | Description |
| :--- | :--- | :--- |
| **SYS-09** | Circuit Simulation | The tool will not simulate analog behavior, timing, thermal performance, or operating conditions, as these require circuit models beyond supported rules. A passed check does not verify safe circuit operation. |
| **SYS-10** | Automated Purchasing | The tool will not place orders, process payments, or manage shipping/returns, as these require external services and account handling unnecessary for demonstrating compatibility checking and price comparison. |
| **SYS-11** | Universal Component and CAD Support | The tool will not guarantee support for every electronic component, datasheet, or CAD tool. Initial support is limited to documented component categories and data fields to validate rules and catalog logic within the timeline, with broader support considered if extra time permits. |

### 2.4 Assumptions (min 2)

| ID | Name | Reasoning |
| :--- | :--- | :--- |
| **ASM-01** | Users can describe the intended connections | Users should understand basic embedded system concepts and be able to identify supply, interface, and pin assignments, since a BOM alone does not describe how components connect. |
| **ASM-02** | Documentation Exists | Manufacturer documents and prices are assumed to be publicly available, and each component is assumed to have some documentation, even if every value is not present. |

### 2.5 Constraints (min 2)

| ID | Name | Reasoning |
| :--- | :--- | :--- |
| **CON-01** | Course Timeline | Development must fit within the senior design schedule and the capacity of a three-person team, limiting the catalog size, number of compatibility rules, and integration scope. |
| **CON-02** | External Data Access | Automated retrieval is limited by what external data providers expose; the MVP will rely on publicly available online data or manually recorded entries. |

---

## III. Software Requirements

### 3.1 Functional Requirements

#### FR-01: Add component to the BOM
* **System Requirement ID:** SYS-01 Creating and Editing BOM
* **Requirement ID:** FR-01
* **Brief Title:** Add component to the BOM
* **Statement:** When a user inputs a supported component identifier and an accepted integer quantity, the tool shall add the BOM entry containing that component identifier and quantity.
* **Rationale:** Having a defined list of components enables the system to evaluate compatibility and component cost.
* **Test Method:** Submit five supported component identifiers with integer quantities `1`, `2`, `3`, `5`, and `8`, verifying that each action creates a visible entry with the exact identifier and quantity and passes all cases.
* **Supporting Context:** A supported component identifier refers to a catalog record, and quantities represent component counts. Validation of invalid entries and editing are covered by later requirements, and UI state and layout do not need to be specified to fulfill this requirement.
* **Trace:** SYS-01 Creating and Editing BOM
* **Priority:** Must Have

#### FR-02: Checking the declared supply voltage
* **System Requirement ID:** SYS-03 Rule based compatibility
* **Requirement ID:** FR-02
* **Brief Title:** Checking the declared supply voltage
* **Statement:** When a user requests a compatibility check for a supply connection with verified voltage specifications, the system will classify the voltage check as **Passed** if the entire supply range is within the supported range, and **Conflict** otherwise.
* **Rationale:** Identifies supply range mismatches prior to hardware selection by evaluating the declared power connection rather than treating overlapping voltage ranges as proof of compatibility.
* **Test Method:** Using a supported range of `1.71V` to `3.60V`, test supply ranges `[3.30, 3.30]`, `[1.71, 3.60]`, `[1.60, 3.30]`, `[3.30, 3.70]`, and `[5.0, 5.0]`. Expected results are `pass`, `pass`, `conflict`, `conflict`, and `conflict`, requiring 100% agreement across all test cases.
* **Supporting Context:** Values are measured in volts at boundary conditions; the supply range is distinct and separate from other compatibility rules. The system checks the selected supply voltage against the component's supported operating voltage range and does not perform circuit simulation or account for additional components (such as resistors) that may alter supplied voltage.
* **Trace:** SYS-03 Compatibility based on Rules
* **Priority:** Must Have

#### FR-03: Checking the communications interface
* **System Requirement ID:** SYS-03 Compatibility based on Rules
* **Requirement ID:** FR-03
* **Brief Title:** Checking the communications interface
* **Statement:** When a user requests a compatibility check for a controller-to-peripheral connection with verified interface records, the system shall classify the interface check as **Pass** only if both endpoints support the selected interface, and **Conflict** otherwise.
* **Rationale:** The peripheral must support the specific interface selected for the controller connection; an interface listed elsewhere in a BOM is insufficient.
* **Test Method:** Using a controller supporting I2C and SPI, test: (1) an I2C peripheral with I2C selected, (2) an SPI peripheral with SPI selected, (3) an SPI-only peripheral with I2C selected, and (4) a UART-only peripheral with SPI selected. Expected results are `pass`, `pass`, `conflict`, and `conflict` with 100% accuracy.
* **Supporting Context:** Passing establishes protocol availability; pins, signal levels, bus addresses, and operating modes require separate checks. After the user creates a BOM and selects components, the system retrieves specifications including operating voltage ranges, communication interfaces, logic levels, pin availability, and power requirements (e.g., a 3.3V microcontroller connected to a 1.8–3.6V sensor passes the supply voltage check).
* **Trace:** SYS-03
* **Priority:** Must Have

#### FR-04: Handling the missing verification data
* **System Requirement ID:** SYS-04 Compatibility Reasoning
* **Requirement ID:** FR-04
* **Brief Title:** Handling the missing verification data
* **Statement:** During a compatibility check, a dedicated section shall flag missing, contradictory, or unverified information, triggering a manual review that displays the missing details and prompts for user input.
* **Rationale:** Incomplete data cannot be treated as a silent pass; missing fields must be surfaced so users have the information needed to proceed.
* **Test Method:** Create four test cases: (1) missing operating supply voltage, (2) missing interface list, (3) contradictory supply range, and (4) unverified pin count. Verify that all four trigger a mandatory manual review and none pass all checks prior to review.
* **Supporting Context:** "Unverified" indicates data not yet accepted through the workflow. Known conflicts remain visible so failed checks are never concealed.
* **Trace:** SYS-04
* **Priority:** Must Have

#### FR-05: Ranking all possible component options by price
* **System Requirement ID:** SYS-05
* **Requirement ID:** FR-05
* **Brief Title:** Ranking all possible component options by price
* **Statement:** The tool shall present all component options that pass every compatibility check, sorted by unit price from least expensive to most expensive.
* **Rationale:** Allows users to compare replacement costs across eligible parts without re-evaluating compatibility manually.
* **Test Method:** Test five candidate options: three passing all checks priced at `$3.00`, `$4.00`, and `$5.00`; one with a voltage conflict; and one with a missing field. Verify the tool returns `$3.00`, `$4.00`, and `$5.00` in order while excluding the two invalid candidates.
* **Supporting Context:** Eligibility does not imply unrestricted drop-in replacement. Displayed records include price source, currency, date, and quantity basis; tie-breaking is left to the implementer.
* **Trace:** SYS-05
* **Priority:** Must Have

#### FR-06: Checking component pin availability
* **System Requirement ID:** SYS-03
* **Requirement ID:** FR-06
* **Brief Title:** Checking component pin availability
* **Statement:** When a user assigns a component to a microcontroller, the system shall flag a conflict if the required number or type of pins are unavailable or already reserved by another component.
* **Rationale:** Prevents users from selecting a microcontroller with insufficient pins or interfaces, or over-allocating shared pins across multiple components.
* **Test Method:** Attempt to assign components requiring more pins than available on a target microcontroller, as well as components colliding on the same required pins (e.g., SPI pins).
* **Supporting Context:** Some interfaces can share bus pins (e.g., I2C), whereas SPI shares bus pins but requires a dedicated chip-select (CS) pin per SPI component.
* **Trace:** SYS-03
* **Priority:** Must Have

#### FR-07: Provide valid reasoning for compatibility check results
* **System Requirement ID:** SYS-04
* **Requirement ID:** FR-07
* **Brief Title:** Provide valid reasoning for compatibility check results
* **Statement:** When displaying compatibility check results, the system shall explicitly identify which exact constraints were violated.
* **Rationale:** Reporting incompatibility without explaining the underlying cause limits the tool's usefulness to the user.
* **Test Method:** Test known compatible and incompatible components and microcontrollers against expected outputs, verifying that the UI renders a reasoning field stating which checks failed.
* **Supporting Context:** Constraints may be project-specific, component-specific, or microcontroller-specific, and either user-defined or specification-defined.
* **Trace:** SYS-04
* **Priority:** Must Have

#### FR-08: Obtaining live pricing and stock data from distributor APIs
* **System Requirement ID:** SYS-05
* **Requirement ID:** FR-08
* **Brief Title:** Obtaining live pricing and stock data from distributor APIs
* **Statement:** When candidate components are displayed, live pricing and current supplier stock levels shall be shown via distributor APIs.
* **Rationale:** Ensures engineers and hobbyists receive accurate, up-to-date pricing and availability data.
* **Test Method:** Trace the full API request lifecycle: querying, receiving, validating, parsing, storing, and rendering in the UI.
* **Supporting Context:** Distributors are suppliers of microelectronic components and microcontrollers offering stock/pricing APIs; specific APIs do not need to be mandated to satisfy this requirement.
* **Trace:** SYS-05
* **Priority:** Should Have

#### FR-09: Exporting BOM in standard format for PCB fabrication softwares
* **System Requirement ID:** SYS-01
* **Requirement ID:** FR-09
* **Brief Title:** Exporting BOM in standard format for PCB fabrication softwares
* **Statement:** When a user finalizes a project, the system shall allow exporting the BOM as a standard CSV file compatible with PCB fabrication software.
* **Rationale:** Provides a standard format that fits directly into typical PCB fabrication workflows.
* **Test Method:** Create and export BOMs, verifying that the resulting CSV contains accurate data and can be ingested by KiCad.
* **Supporting Context:** PCB fabrication/design tools include KiCad, Fritzing, Autodesk EAGLE, and Altium.
* **Trace:** SYS-01
* **Priority:** Should Have

#### FR-10: Support admin updates to adjust data when it is not accurate
* **System Requirement ID:** SYS-02
* **Requirement ID:** FR-10
* **Brief Title:** Support admin updates to adjust data when it is not accurate
* **Statement:** When an administrator needs to correct specification or pricing data, the system shall allow them to update the database accordingly.
* **Rationale:** Enables administrators to quickly correct inaccurate or incomplete records with human-verified data.
* **Test Method:** Update specification or pricing data in the database and query the database to confirm the changes persist.
* **Supporting Context:** Restricting specification and pricing edits to admins maintains catalog trustworthiness while still allowing users to override unconfirmed data locally. An admin refers to an authorized member of the Embedded Market development team responsible for managing component data and maintaining the application.
* **Trace:** SYS-02
* **Priority:** Should Have

#### FR-11: Automated datasheet extraction with PDF/image parsing
* **System Requirement ID:** SYS-06
* **Requirement ID:** FR-11
* **Brief Title:** Automated datasheet extraction with PDF/image parsing
* **Statement:** When a component datasheet is provided to the system, it shall attempt to extract required specifications into a structured database format, marking unfound required fields as `NULL` or missing.
* **Rationale:** Automates data entry across varied datasheet layouts to accelerate catalog population.
* **Test Method:** Run extraction across a test set of manufacturer datasheets and manually verify accuracy against the source documents.
* **Supporting Context:** Required specifications include operating voltage, communication interfaces, and pin details; missing or unverified fields must not be treated as compatible by default. If a component is absent from the database, the system first queries a provider API (such as Digi-Key's API) and falls back to parsing the manufacturer's datasheet for voltage ranges, interfaces, and pin counts using normalized field names, units, and validation rules. The parser will be tested on at least 8 datasheets from 4 manufacturers.
* **Trace:** SYS-06
* **Priority:** Should Have

#### FR-12: Export BOM in readable format for user
* **System Requirement ID:** SYS-01
* **Requirement ID:** FR-12
* **Brief Title:** Export BOM in readable format for user
* **Statement:** When a user chooses to export their BOM, the system shall generate a readable CSV file containing component identifiers, quantities, and available component information for each entry.
* **Rationale:** Allows users to save and inspect their BOM outside of Embedded Market without reopening the application.
* **Test Method:** Create a five-component BOM with varying quantities, export it as a CSV, and verify that all five identifiers and quantities match the application view.
* **Supporting Context:** CSV is widely supported across spreadsheet tools and downstream software.
* **Trace:** SYS-01
* **Priority:** Must Have

#### FR-13: Import existing BOM in readable format for user
* **System Requirement ID:** SYS-07
* **Requirement ID:** FR-13
* **Brief Title:** Import existing BOM in readable format for user
* **Statement:** When a user uploads a BOM CSV file, the system shall parse the components and quantities to populate a new BOM.
* **Rationale:** Saves time for users who already maintain an external BOM by avoiding manual re-entry.
* **Test Method:** Upload three CSV files with different components and quantities and verify that the imported BOM in the application matches each file.
* **Supporting Context:** Uploaded CSV files must follow a supported schema, and users may still need to supply connection details absent from the BOM.
* **Trace:** SYS-07
* **Priority:** Should Have

#### FR-14: Agent using results of compatibility checker and live pricing to recommend components
* **System Requirement ID:** SYS-05
* **Requirement ID:** FR-14
* **Brief Title:** Agent using results of compatibility checker and live pricing to recommend components
* **Statement:** When a user requests component recommendations, the agent shall use compatibility checker outputs and available prices to suggest suitable components.
* **Rationale:** Helps users quickly identify valid components without manually sifting through large catalogs.
* **Test Method:** Provide five candidate components (three passing compatibility checks and two failing) and verify that the agent recommends only the three passing components along with their available prices.
* **Supporting Context:** The agent relies on the deterministic compatibility checker rather than inferring compatibility independently; specific models or providers are not mandated. An agent refers to an AI assistant (such as an Amazon Bedrock Agent) with access to application tools to search for components and retrieve specifications via natural language.
* **Trace:** SYS-05
* **Priority:** Could Have

#### FR-15: Display physical safety constraints and simulation disclaimers
* **System Requirement ID:** SYS-04
* **Requirement ID:** FR-15
* **Brief Title:** Display physical safety constraints and simulation disclaimers
* **Statement:** When compatibility results are displayed, the system shall inform the user that passing checks does not guarantee overall circuit safety or proper electrical operation.
* **Rationale:** Prevents users from assuming that passing rule-based checks constitutes full circuit verification.
* **Test Method:** Run five passing compatibility checks and verify that the disclaimer is displayed alongside the results every time.
* **Supporting Context:** The system validates voltage, interfaces, and pins, but does not perform circuit simulation, thermal analysis, or complete electrical safety verification.
* **Trace:** SYS-04
* **Priority:** Must Have

---

### 3.2 Non-Functional Requirements

#### NFR-01: Replicating the compatibility check results
* **System Requirement ID:** SYS-03
* **Requirement ID:** NFR-01
* **Brief Title:** Replicating the compatibility check results
* **Statement:** Given identical inputs (same BOM and declared connection settings), the tool shall produce identical check classifications and reported reasonings.
* **Rationale:** Deterministic, repeatable outcomes allow defects to be reproduced and verified against expected answers without interference from randomness or unrelated pricing changes.
* **Test Method:** Run saved configurations covering passing and conflicting cases ten times each at random intervals, verifying unanimous agreement across all ten runs (excluding price-based ranking order if prices update).
* **Supporting Context:** The compatibility engine must return identical results for the same BOM regardless of execution time, stock levels, or pricing fluctuations.
* **Trace:** SYS-03
* **Priority:** Must Have

#### NFR-02: Maintain a database of components and reject invalid data
* **System Requirement ID:** SYS-02
* **Requirement ID:** NFR-02
* **Brief Title:** Maintain a database of components and reject invalid data
* **Statement:** The system shall maintain a database of known components and enforce input validation to reject incorrect or malformed data.
* **Rationale:** Ensures component specifications are stored in a standardized schema for reliable rules-engine evaluation.
* **Test Method:** Attempt to insert component records with invalid data types or impossible values and verify that the database rejects the insertions.
* **Supporting Context:** Serves as the boundary between non-standard datasheet ingestion and the deterministic rules engine. When a component has missing specifications that cannot be retrieved via the Component API or datasheet, Embedded Market will attach a `"Manual Review Required"` flag rather than assuming compatibility by default, highlighting missing fields so users can verify and enter them manually.
* **Trace:** SYS-02
* **Priority:** Must Have

#### NFR-03: Validate API results and respect API rate limits
* **System Requirement ID:** SYS-05
* **Requirement ID:** NFR-03
* **Brief Title:** Validate API results and respect API rate limits
* **Statement:** While retrieving live pricing and stock data, the system shall cache responses where appropriate, throttle external API requests within allowed rate limits, and validate that responses originate from the expected source.
* **Rationale:** Ensures compliance with API terms of service, avoids extra fees or penalties, and protects against malformed or malicious payloads.
* **Test Method:** Trigger multiple concurrent price checks and verify that the backend throttles outgoing API requests.
* **Supporting Context:** Specific throttling mechanisms are left to the developer. External APIs refer to component data and datasheet providers, primarily **DigiKey** and/or **Mouser**.
* **Trace:** SYS-05
* **Priority:** Should Have

#### NFR-04: Fail gracefully during API outages
* **System Requirement ID:** SYS-05
* **Requirement ID:** NFR-04
* **Brief Title:** Fail gracefully during API outages
* **Statement:** When an external API is unavailable, the system shall notify the user that the information is temporarily unavailable rather than crashing or displaying inaccurate data.
* **Rationale:** External API outages are outside the team's control and must not render the entire application unusable.
* **Test Method:** Simulate an unavailable external API and a timed-out request, verifying that the application remains stable and notifies the user that data could not be retrieved.
* **Supporting Context:** Specific fallback implementations are flexible, provided outages follow graceful failure paths.
* **Trace:** SYS-05
* **Priority:** Must Have

#### NFR-05: Provide an intuitive and responsive user interface
* **System Requirement ID:** SYS-01
* **Requirement ID:** NFR-05
* **Brief Title:** Provide an intuitive and responsive user interface
* **Statement:** Standard user actions—such as adding a component, editing a BOM, or viewing compatibility results—shall respond within 2 seconds when no external API calls are required.
* **Rationale:** Keeps the application responsive and easy to use for routine workflows.
* **Test Method:** Measure response times for adding, removing, and editing BOM components and opening compatibility results, verifying all complete within 2 seconds.
* **Supporting Context:** The 2-second threshold applies to local application operations; actions dependent on external APIs may take longer.
* **Trace:** SYS-01
* **Priority:** Must Have

#### NFR-06: Provide reasonable compatibility checking response times
* **System Requirement ID:** SYS-03
* **Requirement ID:** NFR-06
* **Brief Title:** Provide reasonable compatibility checking response times
* **Statement:** The system shall complete 95% of compatibility checks within 3 seconds when specifications are already stored, and within 90 seconds when external API calls or PDF parsing are required.
* **Rationale:** Cached specifications enable near-instant checks, whereas fetching and parsing new datasheets requires additional processing time.
* **Test Method:** Benchmark compatibility checks using both pre-stored and newly fetched components, verifying that 95% of stored checks finish within 3 seconds and new checks finish within 90 seconds.
* **Supporting Context:** Because external API latency and PDF parsing times vary, longer-running checks will display a loading indicator.
* **Trace:** SYS-03
* **Priority:** Must Have

* **Project Schedule:** Gantt Chart Link

---

## IV. Development Methodology

The system will follow an **incremental development methodology** structured around four major milestones, adding features progressively until a complete working system is achieved. Comprehensive unit tests will serve as regression tests across milestones:

1. **Milestone 1 — Core Framework:** Build the standalone C++ rules engine, Flask backend with distributor API integration, initial UI pages, and AWS EC2 and RDS instances. Components remain decoupled in this phase and are validated via unit tests.
2. **Milestone 2 — Service Integration & Datasheet Extraction:** Connect internal services so they communicate and persist data to the database, implement datasheet extraction, and introduce inter-service integration tests.
3. **Milestone 3 — Advanced Logic:** Implement the AI component recommendation agent, expand compatibility rules and constraints, and validate workflows using end-to-end tests.
4. **Milestone 4 — System Verification & Polishing:** Optimize performance under load, run full regression suites, and gather verification artifacts for the Requirements Verification Traceability Matrix (RVTM) and Verification & Validation (V&V).

---

## V. Deliverables

1. **Web Application**
   * **Description:** Deployable web application featuring a React frontend and Flask backend capable of accepting user inputs and returning compatibility check results and pricing.
   * **Requirements:** FR-01, FR-04, FR-05, FR-07, FR-15, NFR-05
2. **C++ Compatibility Rules Engine**
   * **Description:** Compiled C++ binary implementing an object-oriented rules engine to deterministically enforce hardware constraints defined at the project, component, and microcontroller levels.
   * **Requirements:** FR-02, FR-03, FR-06, NFR-01
3. **External API Pipeline**
   * **Description:** Backend orchestrator managing all external API requests—including live pricing/stock retrieval and datasheet acquisition/parsing—with rate limiting, authentication, and graceful outage fallbacks.
   * **Requirements:** FR-08, FR-11, NFR-03, NFR-04
4. **File I/O**
   * **Description:** Backend utility service supporting exporting a BOM to CSV and importing a CSV to construct a BOM.
   * **Requirements:** FR-09, FR-12, FR-13
5. **Component Knowledge-Base Database**
   * **Description:** Deployed relational database instance with a strictly typed schema storing component specifications, sources, and pricing, capable of rejecting invalid data and pre-populated with baseline microcontroller and peripheral records for testing.
   * **Requirements:** FR-10, NFR-02
6. **AI Component Recommendation**
   * **Description:** AI agent that assists users in selecting components based on project requirements, leveraging compatibility checker outputs and live pricing/stock context.
   * **Requirements:** FR-14
7. **System & Requirement Validation**
   * **Description:** Verification report compiling automated and unit test results across the entire system and all subsystems, providing direct metrics for all functional and non-functional requirements.
   * **Requirements:** FR-11, NFR-01, NFR-02, NFR-03, NFR-04, NFR-05

---

## VI. Standards

### 1. ISO/IEC 25010:2023 — Software Product Quality Model
* **Applicability:** Defines software quality characteristics critical to Embedded Market—specifically availability, security, and performance—so users can reliably access the platform and receive compatibility and pricing results quickly.
* **Impact on Design & Code:** Guides the architecture of the React frontend, Flask backend, and C++ compatibility engine, emphasizing fault tolerance, API/database protection, and fast search and comparison execution.
* **Compliance Plan:** Conduct integration and load testing across varying dataset sizes and simulate external API outages to verify response times and graceful degradation.

### 2. ISO/IEC 27001:2022 — Information Security Management Systems
* **Applicability:** Focuses on information protection and security risk management, relevant because Embedded Market stores component data and user BOMs while integrating with external APIs.
* **Impact on Design & Code:** Requires strict input validation, secure handling of API keys so they are never exposed to clients, and access controls preventing unauthorized data modification.
* **Compliance Plan:** Test API endpoints with malformed/invalid payloads, audit responses to ensure secrets like API keys are never leaked, and enforce least-privilege database permissions.

### 3. ISO/IEC 5259-1:2024 — Data Quality for Analytics and Machine Learning
* **Applicability:** Addresses data quality standards for analytics and ML workflows, applicable because Embedded Market ingests heterogeneous datasheet and API data for automated comparison.
* **Impact on Design & Code:** Enforces a normalized storage schema for extracted specifications (voltage ranges, communication interfaces, pin requirements) so values from varied datasheet layouts can be reliably compared.
* **Compliance Plan:** Audit extracted database values against original manufacturer datasheets and test edge cases involving missing fields or differing measurement units to ensure the compatibility checker never produces false positives.

### References
* ISO/IEC, *ISO/IEC 25010:2023, Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*, 2023. [Online]. Available: https://www.iso.org/standard/78176.html
* ISO/IEC, *ISO/IEC 27001:2022, Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, 2022. [Online]. Available: https://www.iso.org/standard/27001
* ISO/IEC, *ISO/IEC 5259-1:2024, Artificial intelligence — Data quality for analytics and machine learning (ML) — Part 1: Overview, terminology, and examples*, 2024. [Online]. Available: https://www.iso.org/standard/81088.html