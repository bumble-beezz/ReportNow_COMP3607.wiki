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

<img width="748" height="503" alt="Strategy Class Diagram" src="https://github.com/user-attachments/assets/be0a020c-beff-418f-b3cc-e6bb32602e77" />


* **Open/Closed Principle:** New export formats (e.g., XML, CSV) can be added by creating a new class that implements ExportStrategy, without modifying ExportContext or the main extension class.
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
<img width="728" height="466" alt="Screenshot 2026-11-17 214451" src="https://github.com/user-attachments/assets/d51dfae7-1158-432e-a1c0-44f9d84e1b87" />

## UML Class Diagram


* **Loose Coupling:** The BlueJ API does not need to know about RecordCompile or SessionData. It only knows it has a list of CompileListener objects to notify.
* **Event-Driven:** The plugin reacts instantly to IDE events (compiling, running) without constantly checking the system for changes.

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

<img width="1251" height="655" alt="image" src="https://github.com/user-attachments/assets/46d4ed6f-d6aa-41c2-a7a5-10d2ca253cab" />

* **Code Reuse:** The logic for generating timestamps is written exactly once in the superclass.
* **Enforces Consistency:** It is impossible to create a new event type without providing a timestamp. The superclass constructor enforces it.
* **Hollywood Principle:** The superclass calls the subclass's getType() method. This ensures the invariant step (timestamp generation) is never bypassed.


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



