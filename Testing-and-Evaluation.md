# **Testing Strategy**
To ensure the reliability and accuracy of the ReportNow plugin, we implemented comprehensive unit testing using **JUnit 5** and **Mockito**. The testing strategy focuses on isolating internal components from the BlueJ GUI interface. This ensures that telemetry parsing, data aggregation, and file exporting are mathematically and logically accurate.

We achieved 90 tests with an overall **77%** instruction coverage.

***

## **Code Coverage (JaCoCo)**

We utilized the JaCoCo Maven plugin to measure code coverage.

<img width="1356" height="327" alt="image" src="https://github.com/user-attachments/assets/e82072b7-88fd-43a2-9e8c-fba5a9cf4949" />

As shown in the report, the coverage demonstrates strong testing across the core packages:

* **Parser (97%):** Parsing logic is thoroughly validated.
* **Storage (90%):** Data aggregation and time calculations are heavily tested.
* **Export (88%):** File generation and serialization (JSON/PDF) are verified.
* **Model (86%):** Telemetry event structures are confirmed to behave correctly.

***

## **Test Suite Structure**
The test suite is organized by package. Each major component is evaluated independently.

1. **Storage & State Aggregation (SessionDataTest)**
These tests verify the mathematical calculations and state tracking of the telemetry session.

* **Accurate counting:** Ensures successful and failed compiles/runs are counted correctly.

* **Time tracking:** Validates the calculation of Active Time vs. Idle Time.

* **Typing Cadence:** Tests the algorithm that ignores gaps over 3 minutes to determine true typing speed.

* **Project state:** Verifies project tracking transitions (eg. switching from Project A to Project B).

# 
2. **Parsers (ParseCompileErrorsTest & MethodCounterTest)**
These tests ensure that raw text from BlueJ is correctly interpreted.

* **Error parsing:** Validates that raw compiler output strings (eg. "Foo.java:15: error: cannot find symbol") are correctly converted into structured CompileError objects.

* **Method counting:** Tests the string analysis logic used to count Java methods in a file to track code progression (MethodAdded/MethodRemoved)

# 
**3. Data Exporters (JsonExporterTest & PdfExporterTest)**
These tests verify that the generated files are valid and contain the correct data.

* **JSON Validation:** Ensures the ObjectMapper correctly serializes SessionData into the expected JSON schema, including metadata and the past session's data.

* **PDF Generation:** Verifies the OpenPDF library generates a valid file (checking the %PDF file signature) and that it handles empty sessions without crashing.

# 

**4. BlueJ Listeners (RecordCompileTest, ExecutionListenerTest, ProjectLifecycleListenerTest)**
These tests utilize Mockito to simulate BlueJ IDE events without needing to open the actual IDE.

* **Compilation:** Simulates a compileFailed event and ensures the listener correctly extracts the error count and line numbers.

* **Execution:** Simulates a NORMAL_EXIT vs EXCEPTION_EXIT and verifies it translates to a successful or failed RunEvent.

* **File tracking:** Creates mock file directories to verify that ClassLifecycleListener detects file modifications and deletions.

# 

**5. Console Capture (ConsoleOutputCaptureTest)**
These tests verify the custom System.out/System.err interception.

* **Capture & Filter:** Ensures standard output is captured while internal BlueJ warnings (eg. [ReportNow] internal message) are successfully filtered out.

* **File writing:** Validates that the captured output is correctly written to a .txt file.


***

## Running the Tests
To run the entire test suite and generate the coverage report on your own device, execute this command in the project root:
`mvn clean test jacoco:report`

Maven will compile the tests, execute them, and display a success summary. The coverage report will be available at `target/site/jacoco/index.html`

## Demonstration Video
* **Video link:** soon
* **Video Description:** soon

