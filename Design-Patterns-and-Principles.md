# Design Patterns and Principles

## 1. System Design and Class Diagrams

### 1.1 Report and Export

The Report and Export section is responsible for generating the PDF and JSON reports in ReportNow. It uses the information collected during a student's coding session, such as compilation attempts, errors, program executions, class changes, and previous session data.

ReportNowExtension manages the report generation process, while ExportContext uses the ExportStrategy interface to generate reports through either JsonExporter or PdfExporter. Other classes, such as LoadPastSessions and ConsoleSummary, help provide additional information for the reports.

<img width="736" height="642" alt="reporting class diagram" src="https://github.com/user-attachments/assets/ab540a00-ece0-448e-a686-c1364b62f8cc" />

* Separation of Concerns: Report generation is kept separate from the collection of coding activities, making ReportNow easier to maintain and update.

* Encapsulation: Classes such as SessionData and ExportContext manage their own data and provide methods for other classes to access their functionality.

* Code Reusability: Both JsonExporter and PdfExporter use the session information stored in SessionData, allowing the same data to be used to generate reports in different formats.

***
# Design Patterns Implemented

## 1. **Strategy Pattern**

The ExportContext is the context object that delegates the task of writing a report to a concrete strategy (JsonExporter or PdfExporter). ReportNowExtension calls export() without needing to know which format is being generated.

### **Annotated Code Snippet:** 
* **API Reference:** [ExportContext.java](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportContext.html)

public class ExportContext {
    // Holds a reference to the Strategy interface
    private ExportStrategy strategy;

    // The strategy can be changed at runtime
    public void setStrategy(ExportStrategy strategy) {
        this.strategy = strategy;
    }

    public void export(SessionData data, File file) throws ExportException {
        if (strategy == null) {
            throw new IllegalStateException("No ExportStrategy set");
        }
        // Delegates the algorithm to the concrete strategy
        strategy.export(data, file);
    }
}

***

### UML Class Diagram


<img width="748" height="503" alt="Strategy Class Diagram" src="https://github.com/user-attachments/assets/a3b60838-249a-487b-b97d-d9210be9ca5e" />


* **Open/Closed Principle:** Open/Closed Principle: New export formats (e.g., XML, CSV) can be added by creating a new class that implements ExportStrategy, without modifying ExportContext.
* **Eliminates Conditional Logic:** Avoids monolithic if/else or switch statements in the export method.
* **Separation of Concerns:** The export formatting logic is completely decoupled from the telemetry data collection.

***

## 2. **Observer Pattern**
The BlueJ IDE acts as the Subject, and the plugin’s listener classes act as Observers. They are registered using bluej.add...Listener() and are notified when events occur.

###  **Annotated Code Snippet:** 
* **API Reference:** [RecordCompile.java](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/listener/RecordCompile.html)

// Implements the observer interface
public class RecordCompile implements CompileListener {
    private final SessionData data;
    private long startTimeMs;

    @Override
    public void compileStarted(CompileEvent event) {
        startTimeMs = System.currentTimeMillis();
    }

    @Override
    public void compileSucceeded(CompileEvent event) {
        // The Subject (BlueJ) calls this method to notify the observer
        long duration = System.currentTimeMillis() - startTimeMs;
        data.recordCompile(data.getCurrentProjectName(), true, duration, new ArrayList<>());
    }
}

***
<img width="647" height="619" alt="Screenshot 2026-11-19 001540" src="https://github.com/user-attachments/assets/8f60e76b-1c3f-46fe-bd8e-baf0888b6e25" />


## UML Class Diagram


*  **Loose Coupling:** BlueJ communicates with the listeners through the `PackageListener` and `CompileListener` interfaces without needing to know how each listener processes the events.

*  **Event-Driven Programming:** ReportNow responds to BlueJ events, such as opening or closing projects and compiling code. The listeners record these activities in `SessionData`.

*  **Separation of Concerns:** Each listener has its own responsibility. `ProjectLifecycleListener` handles project activities, `TrackEditor` monitors editing activity, and `RecordCompile` tracks compilation results.


***

## 3. **Template Method Pattern**
The TelemetryEvent abstract class enforces that every event must have a timestamp. It provides the invariant steps (timestamp generation) and leaves the getType() method abstract for subclasses to implement.

### **Annotated Code Snippets:** 
* **API References:** [TelemetryEvent.java](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/model/TelemetryEvent.html) and [CompileEvent.java](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/model/CompileEvent.html)

// The abstract class defining the skeleton
public abstract class TelemetryEvent {
    private final long timestampMs;
    private final String timestampIso;

    // All subclasses must execute this logic
    protected TelemetryEvent(long timestampMs) {
        this.timestampMs = timestampMs;
        this.timestampIso = Instant.ofEpochMilli(timestampMs).toString();
    }

    // The variant step that subclasses must override
    @JsonProperty("event_type")
    public abstract String getType();
}

// Concrete subclass
public class CompileEvent extends TelemetryEvent {
    
    // Redefines the specific step for CompileEvents
    @Override
    public String getType() {
        return "COMPILATION"; 
    }
}


***

## UML Class Diagram

<img width="979" height="397" alt="Template ClassDiagram" src="https://github.com/user-attachments/assets/676506d8-9c1c-4109-ac71-99873072df60" />


*  **Inheritance:** `CompileEvent`, `RunEvent`, `ClassEvent`, and `ProjectEvent` extend the abstract `TelemetryEvent` class. This allows them to share common properties such as timestamps.

*  **Polymorphism:** Each event subclass provides its own implementation of `getType()`, allowing different events to be identified and handled through the common `TelemetryEvent` type.

*  **Code Reusability:** Common timestamp attributes and methods are defined in `TelemetryEvent`, reducing the need to repeat the same code in each event subclass.

*  **Encapsulation:** The timestamp attributes are private and accessed through getter methods, helping to protect the event data.

***

## **SOLID Principles Applied**
* **Single Responsibility Principle (SRP):** 
[ParseCompileErrors](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/parser/ParseCompileErrors.html) is strictly responsible for parsing.
[SessionData](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/storage/SessionData.html) 
handles state aggregation.
[PdfExporter](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/PdfExporter.html) handles PDF formatting.

* **Open/Closed Principle (OCP):** 
The system is open for extension but closed for modification. A new export format (eg. XML) can be added by creating a new class implementing 
[ExportStrategy](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportStrategy.html) without modifying 
[ExportContext](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportContext.html).

* **Liskov Substitution Principle (LSP):** 
[JsonExporter](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/JsonExporter.html) and 
[PdfExporter](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/PdfExporter.html) can easily replace 
[ExportStrategy](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportStrategy.html) in the ExportContext without breaking the application. Any TelemetryEvent subclass can also replace the base class.

* **Interface Segregation Principle (ISP):** 
The BlueJ API uses specific listener interfaces (eg. CompileListener only has compile-related methods). This prevents classes like 
[ExecutionListener](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/listener/ExecutionListener.html) from being forced to implement empty compile methods.

* **Dependency Inversion Principle (DIP):** 
The 
[ExportContext](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportContext.html) module does not depend on the concrete 
[JsonExporter](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/JsonExporter.html) or 
[PdfExporter](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/PdfExporter.html). 
Both depend on the 
[ExportStrategy](https://bumble-beezz.github.io/ReportNow_COMP3607/com/group22/reportnow/export/ExportStrategy.html) abstraction.



