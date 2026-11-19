
This section provides step-by-step instructions for installing, configuring, and running the ReportNow extension in BlueJ. It also explains how to export the generated session reports and resolve common issues.


## **Requirements**
Before installing and running ReportNow, ensure that the following software is available:

- BlueJ IDE (version 6.0.1).
- Java Development Kit (JDK), compatible with the project.
- Apache Maven (version 3.10.0) for building the project.
- Git for cloning or downloading the project repository.

## **Installing ReportNow**
Follow these steps to download, build, and install ReportNow:
1. Open the ReportNow GitHub repository: https://github.com/bumble-beezz/ReportNow_COMP3607
2. Clone the repository to your computer using Git. Open PowerShell and run:
**git clone https://github.com/bumble-beezz/ReportNow_COMP3607.git**
3. Navigate into the downloaded project folder: **cd ReportNow_COMP3607.** Ensure that you are in the project folder containing pom.xml.
6. Build the project by running: **mvn clean package**
7. Once the build completes successfully, locate the generated JAR file in the project's target folder. It should be named **bluej-reportnow-1.0-SNAPSHOT.jar.**
8. Close BlueJ if it is currently running.
9. Create the BlueJ extensions folder if it does not already exist: **New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bluej\extensions2"**
10. Copy the generated JAR file into the BlueJ extensions folder: **Copy-Item -Force ".\target\bluej-reportnow-1.0-SNAPSHOT.jar" "$env:USERPROFILE\bluej\extensions2\"**
11. Proceed to the next section to open BlueJ and verify the installation.

<img width="1583" height="402" alt="image" src="https://github.com/user-attachments/assets/319740e3-150a-4005-9e75-e03c9e6c0e17" />


## **Opening BlueJ and Loading the Extension**
After installing the ReportNow JAR file:

1. Open BlueJ.
2. The first time ReportNow runs, a "ReportNow Setup" window asks for your Student ID. Enter your ID and click OK.
* The ID is saved in %USERPROFILE%\.reportnow\config.properties and is not requested again.
* If you click Cancel or leave the field blank, reports are labelled UNKNOWN_STUDENT, and you will be asked again the next time BlueJ starts.
* To change a saved ID, close BlueJ, delete config.properties, and reopen BlueJ.
3. Allow BlueJ to finish loading.
4. Navigate to Help → Installed Extensions.
5. Check that ReportNow Telemetry appears in the list of installed extensions. If it does, the extension is loaded and is collecting telemetry data for this session.

> **Note:** If ReportNow does not appear, close BlueJ and check that the JAR file was copied into the correct extensions folder. Restart BlueJ after correcting the installation.


<img width="500" height="368" alt="image" src="https://github.com/user-attachments/assets/51c9a183-a534-48ba-a3be-49a3ab34b9f4" />

***
<img width="692" height="367" alt="image" src="https://github.com/user-attachments/assets/ce3408d6-7f8e-4715-922d-d23d5022eeff" />



## **Running ReportNow**
Once ReportNow has been installed and loaded in BlueJ:
1. Launch BlueJ with the ReportNow extension installed. The plugin automatically begins tracking the session.
2. Open an existing BlueJ project or create a new project.
3. Work on the project as usual. ReportNow records supported activities, including:
* Creating, modifying and deleting classes.
* Adding and removing methods.
* Editing source code.
* Compiling classes, including successful and failed attempts.
* Running programs, including successful and failed executions.
4. Continue working normally while ReportNow monitors editor changes and calculates active and idle time.
5. Idle time is estimated using a three-minute (180,000 millisecond) threshold between detected editing activities.
6. The collected information is stored for the current session and used to generate the JSON and PDF reports.
7. When finished, close BlueJ to end the session and allow ReportNow to save the session data.

## **Exporting JSON and PDF Reports**
ReportNow allows users to export their collected session data into JSON and PDF formats. 
Follow these steps to export the reports:
1. Open the BlueJ project containing the session data.
2. Navigate to the Tools menu.
3. Select **Export ReportNow...** from the Tools menu.
4. A folder selection window will appear.
5. Choose the folder where you want to save the reports.
6. Confirm your folder selection.
7. ReportNow will generate both a JSON file and a PDF file containing the collected session information.
8. Once the export is successful, a confirmation message will display the locations of the generated files.
9. Navigate to the selected folder and open the files.
10. The selected output folder will contain the generated JSON and PDF reports, organized in a project-specific folder.

**Generated Reports:**
* JSON Report: Contains structured session data, including telemetry metrics, compilation and execution records, and other collected information.
* PDF Report: Provides a formatted summary of the session, including tables and a chart comparing active and idle time.

Both files are generated automatically when the export is successful.

<img width="1132" height="328" alt="image" src="https://github.com/user-attachments/assets/bb2fcdc0-37e3-4823-b20e-e59a22b80f3d" />


## **Troubleshooting**
If you encounter problems while installing or using ReportNow, refer to the following troubleshooting guide:

| **Problem** | **Possible Solution** |
|---|---|
| ReportNow does not appear under Installed Extensions. | Check that the JAR file is in the correct BlueJ extensions folder and restart BlueJ. |
| Maven build fails. | Ensure that the correct JDK and Maven versions are installed and that the terminal is open in the project folder containing `pom.xml`. |
| The Student ID window does not appear. | An ID is already saved. Delete `%USERPROFILE%\.reportnow\config.properties` to be asked again. |
| Reports show `UNKNOWN_STUDENT`. | The Student ID window was cancelled or left blank. Restart BlueJ and enter your ID. |
| JSON or PDF reports are not generated. | Check that a valid output folder was selected and that you have permission to save files there. |
| Exported reports contain incomplete session data. | Ensure that ReportNow was loaded before performing project activities and that the session was saved correctly. |
| The exported PDF cannot be opened. | Check that the export completed successfully and try generating the report again. |

