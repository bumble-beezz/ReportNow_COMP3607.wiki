 # **Project Overview:**

ReportNow is a Java-based telemetry data analytics extension developed for BlueJ IDE.

The ReportNow extension collects, formats, and analyses telemetry data generated when a user creates a Java project, interacts with the GUI, types, compiles, and runs their program. It also produces PDF and JSON file reports containing the collected data.

***

## **How we implemented the project requirements:**

To integrate ReportNow with BlueJ, we used the BlueJ Extensions API. This allowed us to create listeners that respond to different activities taking place within BlueJ. We separated the tracking functionality into different Java classes so that each class could focus on a particular responsibility. 

We did this by separating the project and class lifecycle functionality into two separate listeners, ProjectLifecycleListener.java and ClassLifecycleListener.java, which records when a project and class are created, modified, and deleted. We also created the compilation and execution listeners to compile and run all the data recorded. When an activity is detected, ReportNow records relevant information such as the type of event, project name, and timestamp. This is then stored during the session and included in the generated PDF and JSON reports.

### **What worked:**
* Project creation, opening, and modification were recorded.
* Class creation, modification and deletion were recorded.
* Successful and failed compilation attempts were detected
* Detects program executions and runtime exceptions
* PDF and JSON exports

### **What did not work fully:**
* Project deletion is not reliably detected.
* Execution duration is not recorded properly.
* Console output is not automatically captured.
* Type cadence does not record keystrokes accurately


***


## **1. Project Lifecycle Tracking:**
We implemented project lifecycle tracking using listeners, ProjectLifecycleListener.java. This class monitors activities involving BlueJ projects and records information such as the project name, the type of activity, and the time it occurred.
ReportNow successfully recorded project creation, opening, and modification during testing.

However, Project deletion was not reliably detected. Although ReportNow could recognize other project activities, it could not consistently determine when a BlueJ project folder had been deleted. Instead, it would consider when a project is renamed as because the original project path would be changed.

### **How it could have been improved:**
With more time and research, we could have used different java api’s such as https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/WatchService.html
However, we were unsure how to implement it exactly and ran out of time.


***

## **2. Class Lifecycle Tracking:**
We implemented class lifecycle tracking using ClassLifecycleListener.java.This class monitors changes made to Java classes in BlueJ and records activities such as creating, modifying, and deleting classes. Each event is stored with a timestamp so that it can be included in the generated reports. The progression section also displays certain class modifications as Method/Class edits. However, a class modification does not necessarily mean that a method was added or changed. 

### **How it could have been improved:**
To improve this, we would require additional and more in-depth analysis of Java source code to generate more precise method definition tracking.


***

## **3. Editor Activity and Typing Cadence:**
We implemented editor activity tracking using listeners, TrackEditor.java and TrackDocumentEdits.java. ReportNow checks the BlueJ editor at regular intervals and compares the current number of characters with the previous number. When the text length changes, a timestamp is recorded. These timestamps are used to calculate typing cadence and edits per minute.

ReportNow successfully detected editing activity and recorded timestamps when changes were identified. The collected information was included in the session statistics.

### **How it could have been improved:**
However, Typing cadence did not accurately record individual keystrokes. The current implementation only detects changes in text length, meaning some editing actions are missed. For example, replacing one character with another does not change the total number of characters. Therefore, ReportNow may not detect that an edit occurred. Another limitation is that the editor is checked approximately once per second rather than after every keystroke. As a result, the calculated typing cadence does not always represent the actual time between typing actions and may sometimes display 0 ms. Unfortunately, we could not figure out how to accurately capture every keystroke between checks.


***


## **4. Active and Idle Time tracking:**
ReportNow also tracks active and idle time during a programming session. The system uses detected editing activity to estimate when a student is actively working and when they have been inactive. These values are included in the session summary and displayed in the PDF using a horizontal bar chart. The chart uses dark blue for active time and light blue for idle time, with percentages shown inside each section. ReportNow successfully recorded active and idle time values and displayed them in the PDF report. 

### **How it could have been improved:**
However these are just estimates as they're based off the editing activity so once we improve editor detection then these measurements would be updated accurately.

***


## **5. Compilation tracking:**
We implemented compilation tracking using RecordCompile.java and ParseCompileErrors.java. RecordCompile.java collects information about compilation attempts, including whether a compilation succeeded or failed, its duration, and any errors produced. ParseCompileErrors.java processes compilation messages using regular expressions to extract details such as the filename, line number, error type, and error message. The information is stored in the session data and included in both JSON and PDF reports. The PDF also contains a Compilation Error Frequencies section showing how often particular errors occurred. This works successfully in the project.


***

## **6. Program execution tracking:**
We implemented program execution tracking using ExecutionListener.java. This class detects when a program or method finishes executing in BlueJ and records information about the execution. The results are stored in RunEvent objects and included in the Execution Summary section of the PDF. ReportNow successfully detected program executions and recorded whether they completed normally or resulted in runtime exceptions.

### **How it could have been improved:**
Execution duration was not recorded accurately. Although ReportNow detected the execution events, their duration consistently displayed 0 ms rather than the actual time taken to execute. This happened because the information collected by our implementation did not provide a reliable starting timestamp for the execution. We could of improved it properly if we had recorded the time an execution starts and compare it to when it finishes but we did not have enough time to implement and test this.


***

## **7. Console output summary:**
We implemented a console output summary using ConsoleSummary.java. When a student executes a Java program in BlueJ, the output appears in the BlueJ Terminal. In our current implementation, the student must manually save this output as a text file named console-output.txt in the report output folder. ReportNow then reads the file and creates a summary containing the total number of output lines and a preview of the first five lines. The summary is included in the JSON and PDF reports.

### **How it could have been improved:** 
Console output is not automatically recorded as we implemented it to record manually where you have to save the output to a txt. We ran out of time and testing to implement an automatic recording of this.
We could of improved it by doing more research of Java API's and changing how ReportNow executes programs.


***

## **8. JSON and PDF report generation:**
ReportNow implements two exporters: JsonExporter.java generates a JSON file containing the recorded session information, and PdfExporter.java generates a PDF report containing session statistics, tables, and visual summaries. 
The PDF includes the Session Summary, Active vs Idle Time chart, Compilation Error Frequencies, Compilation Summary, Class & Method Progression, Execution Summary, Console Output Summary, and Past Sessions, using OpenPDF to format the PDF’s headings, tables, and bar chart.


***


## **9. Previous Session history:**
ReportNow stores summary information about earlier programming sessions so students can review previous activity. The past sessions section of the PDF includes details such as the project name, session date, duration, compilation results, and active time.


***

## **Software Design, Testing and Project Management:**

ReportNow was developed in Java 17 and packaged as a Maven Project. The project was organized into separate packages and hierarchies for config, exports, listeners, models, parsers, and storage. This helped keep a clean and well-organized hierarchy and layout of the project.
JUnit 5 test classes were developed to test 75% of the components of the plugin. The project was managed through GitHub, which allowed group members to collaborate, maintain source code, and document the application.


***

## **Overall Conclusion:**

ReportNow successfully collected programming activities in BlueJ, including project and class lifecycle events, editor interactions, compilation results, program executions, runtime exceptions, and active and idle time. The collected data produces the JSON and PDF reports.
However, we experienced some difficulties as a group implementing all the functionality, as some did not work or were not implemented properly such as Project deletion, typing cadence, execution duration and console output.

Despite these limitations, the ReportNow plugin shows how Java and BlueJ extensions API can collect, analyze, and report student programming activity. With more time and research, improvements could have been made.



