
# Welcome to the ReportNow Wiki!

ReportNow is a BlueJ extension that collects, analyses, and reports on student coding telemetry during BlueJ sessions.

> Live API documentation: https://bumble-beezz.github.io/ReportNow_COMP3607/ 

***


## Wiki Pages

- [Project Requirements](https://github.com/bumble-beezz/ReportNow_COMP3607/wiki/Project-Requirements)
- [Design Patterns and Principles](https://github.com/bumble-beezz/ReportNow_COMP3607/wiki/Design-Patterns-and-Principles)
- [How to Run & Setup](https://github.com/bumble-beezz/ReportNow_COMP3607/wiki/How-to-Run-&-Setup)
- [Testing and Evaluation](https://github.com/bumble-beezz/ReportNow_COMP3607/wiki/Testing-and-Evaluation)


***

## **1. Project Overview**

ReportNow is a data-analytics plugin built for the BlueJ IDE using the BlueJ Extensions API (v5.2.0). It runs silently alongside the user as they create projects, write code, compile, and run their programs; capturing the entire session as structured telemetry data without disrupting the normal BlueJ workflow.

At the end of a session (or on manual export), ReportNow produces:

* **A structured JSON report** — machine-readable session metadata, event logs, aggregated statistics, and past session history.

* **A stylized PDF report** — an easily understandable summary with tables and an active-vs-idle time bar chart.

* **A captured console output file** — filtered program output for the current project.

The plugin is developed as a Maven project (Java 17), follows SOLID principles, implements multiple design patterns, and is backed by a JUnit 5 + Mockito test suite with JaCoCo coverage reporting.

***


## **2. Team Information**
**Name**| **Student ID** | **GitHub Username**
-- | -- | --
Chelsea Pollard | 816044172 | [bumble-beezz](https://github.com/bumble-beezz)
Lara-Lee Mc Alister | 816039066 | [laraxlee21-spec](https://github.com/laraxlee21-spec)
Danielle Browne | 400017923 | [daniellebrowne](https://github.com/daniellebrowne)
	

***

## **3. Project Roles & Contributions**
> Multiple files were worked on by multiple members.

### **Chelsea Pollard**
Student ID: 816044172

**Primary responsibilities:**

* **Project Setup** — created pom.xml, configured Maven, JavaFX, Jackson, OpenPDF, JUnit 5, Mockito, JaCoCo, and the Shade plugin.

* **Extension Starting Point** — implemented ReportNowExtension.java.

* **Storage Layer** — implemented SessionData.java and ConsoleOutputCapture.java.

* **Model Layer** —  implemented compileEvent, ClassEvent, CompileError, ProjectEvent, SessionSummary and RunEvent; co-designed the TelemetryEvent abstract hierarchy.

* **Listeners** — contributed to ClassLifecycleListener.

* **Parsers** — implemented ParseCompileErrors and MethodCounter.

* **Export** — implemented JsonExporter and LoadPastSessions.

* **Testing contributions:** PdfExporterTest, JsonExporterTest, LoadPastSessionsTest, ExportContextTest, ConsoleSummaryTest, TrackEditorTest, TrackDocumentEditsTest, MethodCounterTest, SessionDataTest, ConsoleOutputCaptureTest, StoreStudentIdTest.


***
### **Lara-Lee Mc Alister** 
Student ID: 816039066

**Primary responsibilities:**

* **Test Suites** — created and maintained the majority of JUnit 5 test classes across every package.

* **Exportation** — co-authored ExportStrategy and ExportException; contributed to JsonExporter and LoadPastSessions.

* **Listener** — contributed to TrackEditor and TrackDocumentEdits.

* **Parser** — contributed to ParseCompileErrors.

* **Session Model** — contributed to SessionData.

* **Main Extension** — contributed to ReportNowExtension.

* **Testing contributions:** PdfExporterTest, JsonExporterTest, TrackEditorTest, TrackDocumentEditsTest, RecordCompileTest, ProjectLifecycleListenerTest, ExecutionListenerTest, ClassLifecycleListenerTest, ParseCompileErrorsTest, SessionDataTest.


***

### **Danielle Browne**
Student ID: 400017923

**Primary responsibilities:**

* **Model Layer** — contributed to the TelemetryEvent.

* **Parsers** — contributed to ParseCompileErrors.

* **Listeners** — implemented ProjectLifecycleListener, ClassLifecycleListener, ExecutionListener, RecordCompile, TrackDocumentEdits, and TrackEditor.  

* **Storage** — contributed to SessionData and ConsoleOutputCapture.

* **Config** - implemeneted the StoreStudentId

* **Export** — contributed to ConsoleSummary, ExportException, PdfExporter, JsonExporter, and LoadPastSessions.

* **Main Extension** — contributed to ReportNowExtension.

* **Testing contributions** — RecordCompileTest, ProjectLifecycleListenerTest, ExecutionListenerTest, ClassLifecycleListenerTest.

* **API Documentation** — implemented JavaDoc comments


***
## **4. Scope Objectives**

### **Project Purpose**
ReportNow answers the question: what does a user actually do while coding? Instead of seeing only the final artifact, users see the full process: compilations attempted, how errors evolved, when the user was active vs. idle, which methods were added or removed, how many runs failed and why, and what was printed to the console. 
This data allows the user to reflect on their coding process, and make and track improvements over multiple sessions.

***

## **Comprehensive Scope**
ReportNow tracks when the user opens and closes a session; project and class creation, modification and deletion; method additions and removals; and compilation and execution events, including the filtered console output. It does not capture general menu navigation or cursor activity. It records editor interactions by detecting text edits and recording their timestamps. The plugin estimates active and idle time from the gaps between user activities (edits, compilations, runs, and class and project changes), using a three-minute idle threshold. It logs successful and failed compilation attempts, specific error messages, the affected lines, and the timestamp of each attempt. Compilation durations are calculated by measuring the time between the start and end of a compilation attempt.

The plugin exports the collected telemetry data in a JSON file containing key-value pairs such as student_id, project_name, session_id, session_start_ms, session_duration_ms, active_time_ms, idle_time_ms, typing_cadence_ms, edits_per_minute, total_compilations, successful_compilations, failed_compilations, total_execution_attempts, successful_executions, and failed_executions. The JSON file also includes active versus idle time percentages, compilation error frequencies, compilation summaries, class and method progression, execution summaries, a console output summary, and past session data when available. Individual compilation and execution records include timestamps, outcomes, durations, and relevant error or message details. The PDF report includes a session summary, a compilation error frequency table, a compilation summary table, a class and method progression table, an execution summary table, a console output summary, and past session history when available. It also contains a horizontal stacked bar chart comparing active and idle time percentages.

ReportNow integrates with BlueJ using the Extensions API to track project, class, compilation, editing, and execution activities without disrupting the user's experience. Telemetry data is stored in a synchronised, in-memory SessionData object to avoid frequent file operations. Background timers check for project and class changes every second, while editor checks run on the JavaFX application thread for safe access. A session starts when the extension loads and ends when BlueJ closes. When BlueJ shuts down, ReportNow stops its timers and removes its listeners. Reports are created by manual export from the Tools menu, which saves them into a project-specific folder inside a location chosen by the user. Users can export at any time during a session and should export before closing BlueJ, because closing a project or BlueJ does not currently create the reports.


