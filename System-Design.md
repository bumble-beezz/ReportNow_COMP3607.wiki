## **Architecture**
The system is divided into **three** primary layers:

1. **User Interface Layer:** The BlueJ IDE itself, which generates system events (eg., clicking "Compile", opening a project). ReportNow interacts with this via the BlueJ Extensions API.
2. **Domain Layer:** Contains the application logic and domain objects.
* SessionData acts as the central repository
* Listeners act as controllers that receive system events from the UI layer and translate them into domain objects.
3. **Technical Services Layer:** Handles technical and independent application problems.
* ExportStrategy and its implementations (JsonExporter, PDFExporter) handle serialization and file I/O.
* ConsoleOutputCapture intercepts standard I/O streams.

## **Data Flow**
1. **Session start**:
The ReportNowExtension startup method initializes the Domain layer (creating a SessionData instance) and registers all necessary Observers (listeners) with the BlueJ API.

2. **Event Capture and Storage**:
When a user interacts with BlueJ (eg. triggers a compilation), the BlueJ API fires an event. The corresponding Controller (e.g., RecordCompile) handles the event, parses the data (eg. extracting error messages), and invokes the appropriate domain mutation (eg. data.recordCompile()).

3. **Exportation (via Session Termination or Manually)**:
Upon manual export or graceful shutdown, the ExportContext retrieves the aggregated data from SessionData and delegates the formatting to the Technical Services layer (JSON/PDF).

## **Threading**
* **Main GUI Thread:** This handles BlueJ interactions and menu clicks
* **Background Timers:** Two java.util.Timer daemon threads constantly check for changes. One thread checks the file system for class modifications/deletions, and the other thread scans the open editors for typing changes. These run every second.
* **JavaFX:** BlueJ uses JavaFX. Background timers interact with the UI state using Platform.runLater().
* **I/O Isolation:** Writing to JSON/PDF files is synchronized and executed only when the session is closed or on manual export. This means I/O never interrupts the user's typing.

<img width="1336" height="832" alt="ReportNow Sequence Diagram" src="https://github.com/user-attachments/assets/95ed75fb-8410-47fe-a718-b3fa7ac9778b" />





