# **Testing Strategy**
To ensure the reliability and accuracy of the ReportNow plugin, we implemented comprehensive unit testing using **JUnit 5** and **Mockito**. The testing strategy focuses on isolating internal components from the BlueJ GUI interface. This ensures that telemetry parsing, data aggregation, event listening and file exporting are mathematically and logically accurate.
 
Our suite contains **144 tests** and achieves **85% instruction coverage** and **75% branch coverage**.
 
***
 
## **Code Coverage (JaCoCo)**
 
We utilized the JaCoCo Maven plugin to measure code coverage.
 
<img width="1437" height="402" alt="image" src="https://github.com/user-attachments/assets/c3aec183-e361-4009-b49d-5fbbc9a784cc" />

| Metric | Coverage |
|---|---|
| Instructions | 85% |
| Branches | 75% |
| Lines | 84% (1,015 / 1,208) |
| Methods | 84% (159 / 189) |
 
As shown in the report, the coverage demonstrates strong testing across the core packages:
 
| Package | Instructions | Branches | What is verified |
|---|---|---|---|
| **Config** | 100% | 91% | Student ID loading, prompting, validation and saving |
| **Listener** | 99% | 93% | BlueJ event handling for compiles, runs, edits, classes and projects |
| **Parser** | 97% | 100% | Compiler error parsing and method counting |
| **Storage** | 93% | 85% | Data aggregation and time calculations |
| **Model** | 91% | 50% | Telemetry event structures |
| **Export** | 88% | 70% | JSON and PDF file generation |

 
***
 
## **Test Suite Structure**
The test suite is organized by package. Each major component is evaluated independently.
 
### **1. Storage & State Aggregation (SessionDataTest)**

These tests verify the mathematical calculations and state tracking of the telemetry session.
 
* **Accurate counting:** Ensures successful and failed compiles/runs are counted correctly.

* **Time tracking:** Validates the calculation of Active Time vs. Idle Time.

* **Typing Cadence:** Tests the algorithm that ignores gaps over 3 minutes to determine true typing speed.

* **Project state:** Verifies project tracking transitions.

### **2. Parsers (ParseCompileErrorsTest & MethodCounterTest)**
These tests ensure that raw text from BlueJ is correctly interpreted.
 
* **Error parsing:** Validates that raw compiler output strings are correctly converted into structured CompileError objects.

* **Method counting:** Tests the string analysis logic used to count Java methods in a file to track code progression (MethodAdded/MethodRemoved).

### **3. Data Exporters (JsonExporterTest & PdfExporterTest)**
These tests verify that the generated files are valid and contain the correct data.
 
* **JSON Validation:** Ensures the ObjectMapper correctly serializes SessionData into the expected JSON schema, including metadata and past session data.

* **PDF Generation:** Verifies the OpenPDF library generates a valid file and that it handles empty sessions without crashing.

### **4. BlueJ Listeners**
These tests use Mockito to simulate BlueJ IDE events without needing to open the actual IDE.
 
* **Compilation (RecordCompileTest):** Simulates compile events and checks that errors and warnings are recorded with the correct file name, line number, severity and message, that errors are cleared between compiles, and that missing file information falls back to "unknown".

* **Execution (ExecutionListenerTest):** Simulates NORMAL_EXIT, EXCEPTION_EXIT, TERMINATED_EXIT and UNKNOWN_EXIT and verifies each translates to the correct successful or failed RunEvent.

* **Editing (TrackEditorTest & TrackDocumentEditsTest):** Verifies that edits are recorded only when the editor's text changes, that trackers are attached to open editors and detached when editors close, and that projects that are no longer open are handled safely.

* **Class tracking (ClassLifecycleListenerTest):** Uses temporary project folders to verify that class creation, modification, deletion, renaming and method additions/removals are detected, including classes in subfolders, while non-Java files and BlueJ's internal files are ignored.

* **Project tracking (ProjectLifecycleListenerTest):** Verifies project creation, opening, reopening, closing and deletion events, that duplicate events are not recorded, and that the background timer detects deleted projects and keeps running if a check fails.

* **Error handling:** Every listener is tested with failing BlueJ calls to confirm errors are caught instead of crashing the plugin.

### **5. Configuration (StoreStudentIdTest)**
These tests verify how the student ID is stored and requested. The ID pop-up is replaced with a Mockito static mock and the config file is redirected to a temporary folder, so tests never open a window or touch the real user configuration.
 
* **Saved ID:** A previously saved ID is returned without prompting, and is reused in later sessions.
* **Input validation:** Entered IDs are trimmed before saving, and cancelled or blank entries return UNKNOWN_STUDENT without saving.
* **File errors:** Unreadable or unwritable configuration files are handled without crashing.

### **6. Console Capture (ConsoleOutputCaptureTest)**
These tests verify the custom System.out/System.err interception.
 
* **Capture & Filter:** Ensures standard output is captured while internal plugin messages are successfully filtered out.
* **File writing:** Validates that the captured output is correctly written to a .txt file.
***
 
## **Running the Tests**
To run the entire test suite and generate the coverage report on your own device, execute this command in the project root:
 
> mvn clean test jacoco:report
 
Maven will compile the tests, execute them, and display a success summary. The coverage report will be available at target/site/jacoco/index.html
 
## **Demonstration Video**
* **Video link:** [Group 22 - ReportNow BlueJ Plugin Demo - COMP 3607](https://youtu.be/dgCSEX1ruyk?si=Bch4HhToTdEqBCkr)
 