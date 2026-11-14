# Overview
ReportNow is a plugin that operates passively in the background. It intercepts IDE events during a session to build a session profile, which is serialized into JSON and PDF formats.

## **Architecture**
The system is divided into **four** subsystems:

1. **Event Listeners:** Used to capture IDE state changes such as project open and close, compilation, runtime, and editor updates.
2. **Data Storage:** A centralized storage system that aggregates telemetry data, calculates active vs. idle time and holds the current session state for future use.
3. **Export System:** An independent module that is responsible for taking the data given by the data storage system and formatting it into JSON or PDF.
4. **Console Interceptor:** A standard I/O stream handler that captures user program output while filtering out BlueJ's internal network and debug logs.

## **Data Flow**
1. **Session start**:
When the user opens BlueJ, the BlueJ API loads the ReportNow extension and calls the startup() method. The system then creates a SessionData object, which generates a unique session_id and records the start_ms. The system then prompts for (or loads) the Student ID, starts the ConsoleOutputCapture, and registers all the event listeners (Package, Class, Compile, and Execution) with the BlueJ API.

2. **Event Capture and Storage**:
As the user interacts with BlueJ (eg. clicking "Compile" or running a program), the BlueJ API triggers the corresponding listener. The listener parses the event data (e.g., extracting specific error lines from a failed compilation) and stores it in the in-memory SessionData cache. At the same time, background timers continuously check the file system to track when classes are added, modified, or deleted and open editors to record typing cadence.

3. **Exportation (via Session Termination or Manually)**:
When a user manually selects "Export ReportNow.." via the Tools dropdown menu or closes BlueJ, the system stops the background timers and stops capturing the console. The system passes the generated SessionData to the ExportContext, which uses the ExportStrategy pattern to generate the final JSON and PDF files.

## **Threading**
* **Main GUI Thread:** This handles BlueJ interactions and menu clicks
* **Background Timers:** Two java.util.Timer daemon threads constantly check for changes. One thread checks the file system for class modifications/deletions, and the other thread scans the open editors for typing changes. These run every second.
* **JavaFX:** BlueJ uses JavaFX. Background timers interact with the UI state using Platform.runLater().
* **I/O Isolation:** Writing to JSON/PDF files is synchronized and executed only when the session is closed or on manual export. This means I/O never interrupts the user's typing.

<img width="1336" height="832" alt="ReportNow Sequence Diagram" src="https://github.com/user-attachments/assets/95ed75fb-8410-47fe-a718-b3fa7ac9778b" />





