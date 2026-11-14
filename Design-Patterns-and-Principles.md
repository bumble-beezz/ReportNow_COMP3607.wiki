# Design Patterns Implemented

## 1.  **Strategy Pattern**
The export functionality requires generating reports in multiple formats (JSON and PDF) without coupling the data collection to the formatting logic.

* **Context:** ExportContext is the context object configured with a ConcreteStrategy object.
* **Strategy Interface:** ExportStrategy defines the standard interface method export().
* **Concrete Strategies:** JsonExporter and PdfExporter implement the ExportStrategy interface, encapsulating the specific algorithms for their respective file formats.
<img width="1111" height="357" alt="image" src="https://github.com/user-attachments/assets/195d5a22-118f-48fa-845b-681647deb6d4" />

## 2. **Observer Pattern**
The plugin must react to IDE events without constantly checking the entire system.

* **Observer Interface:** BlueJ defines listener interfaces (e.g., CompileListener, PackageListener, InvocationFinishedListener).
* **Concrete Observers:** Our classes (RecordCompile, ProjectLifecycleListener, ExecutionListener) implement these interfaces and are registered with the BlueJ API by using bluej.add...Listener(). When an event occurs (e.g., a compile finishes), the BlueJ API notifies the Observer by invoking the callback method (e.g., compileSucceeded()).

## 3. **Template Method Pattern**
This is used for modelling the telemetry events. All events share common data (the timestamp) but require different event types.
* **Abstract Class:** TelemetryEvent defines the skeleton. Its constructor automatically generates timestampMs and timestampIso for every event.
*  **Template Method:** The abstract method getType() acts as a placeholder that must be supplied by the client subclass.
* **Concrete Subclasses:** CompileEvent, RunEvent, ProjectEvent, and ClassEvent inherit the invariant timestamp logic but implement their own unique getType() (eg. returning "COMPILATION" or "EXECUTION").

<img width="1251" height="655" alt="image" src="https://github.com/user-attachments/assets/46d4ed6f-d6aa-41c2-a7a5-10d2ca253cab" />

## **SOLID Principles Applied**
* **Single Responsibility Principle (SRP):** ParseCompileErrors is strictly responsible for parsing. SessionData handles state aggregation, and PdfExporter handles PDF formatting.
* **Open/Closed Principle (OCP):** A new export format (e.g., XML) can be added by creating a new class implementing ExportStrategy without modifying ExportContext.
* **Liskov Substitution Principle (LSP):** JsonExporter and PdfExporter can easily replace ExportStrategy in the ExportContext without breaking the application. Any TelemetryEvent subclass can also replace the base class.
* **Interface Segregation Principle (ISP):** The BlueJ API uses specific listener interfaces (e.g., CompileListener only has compile-related methods), preventing classes like ExecutionListener from being forced to implement empty compile methods.
* **Dependency Inversion Principle (DIP):** The ExportContext module does not depend on the concrete JsonExporter or PdfExporter. Both depend on the ExportStrategy abstraction.



