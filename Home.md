Welcome to the com.castsoftware.uc.RapidDiscoveyConfig wiki!

`Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.`
`The extension is published under GNU LGPL v3 open-source license`

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP Console compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to execute from CLI](#Bat)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Version](#VR)
- [Release Notes](#RN)

## **Introduction**

This extension provides two consolidated discovery reports. An Excel document that identifies the number of database artifacts and detect potential isolated technologies, and a PowerPoint document that includes information such as file extensions and count, technology/frameworks identified, database artifacts and Entry/End Points for transactions.

<a name="situation"></a>
##  In what situation should you install this extension?
1. When you have to share the application architecture details with application team
2. When you want to understand the frameworks used by the application.
3. When the scope of analysis is to cover function points 

<a name="AIPcompatibility"></a>
## AIP Console compatibility

This extension has been tested in AIP Console 1.14.x on AIP 8.3.x 

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation:
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
* No further configuration is required to run the extension
* Follow source preparation and analysis configuration instructions required for application technologies

<a name="Analysis"></a>
### Analysis processing
The extension will be executed automatically during analysis/snapshot generation.

<a name="Checks"></a>
###  Checks to be performed upon analysis

The extension will produce 2 reports as output. Validate that the 2 reports were generated.

If using AIP Console, reports will be available in the Application Details page, under the Reports section.
[Reports section](https://doc.castsoftware.com/download/attachments/289546339/worddavacfddb0a338be6bc010b658e1c1308c8.png?version=1&modificationDate=1556007193960&api=v2)
https://doc.castsoftware.com/display/HOWTO/How-to+use+overview%2C+logs%2C+and+reports+in+AIP+Console#How-touseoverview,logs,andreportsinAIPConsole-Reportssection
![Reports](https://doc.castsoftware.com/download/attachments/289546339/worddavacfddb0a338be6bc010b658e1c1308c8.png?version=1&modificationDate=1556007193960&api=v2)

If using CAST-MS, reports will be available in the "Execute" tab of application in the "Reports and Logs" section. It contains a link to open the report directly along with the path information.
![Reports and Logs](https://doc.castsoftware.com/download/attachments/264220777/tabs_reports.jpg?version=1&modificationDate=1549300742517&api=v2)

<a name="expect"></a>
## What results can you expect?

Two files will be generated :
1. A PowerPoint document with below details:  
    * File extensions and their file count delivered → Collected from DMT reports
    * Technology/Framework Identified → Collected from DMT reports
    * DB Artifacts and their count  → Consolidated based on analysis results
    * List of System Entry Points  → Identified by the product out-of-the-box using standard configuration kit
    * List of Custom Entry Points  → Identified by the extension using pre-defined logic as part of the extension
    * List of System End Points    → Identified by the product out-of-the-box using standard configuration kit
    * List of Custom End Points    → Identified by extension using pre-defined logic as part of the extension

2. An Excel document with below details:
    * **Total DB Artifacts**: Number of database artifacts (if any)
    * **Technologies not interacting with others**: Audit that detects if there are isolated technologies, which means technologies that don't interact with others.
      * Audit result text would be 
        * FAILED if there is at least one technology not interacting with others
        * PASSED otherwise
      * Audit result color would be
        * Green if all detected technologies interact with others
        * Amber if any of the detected technologies are:
          * PowerCenter
          * GenericReportExtn
          * Remedy
          * XMLHandler
          * Web Services Assistant
          * ABAP
          * WSDL Operation
        * Red if there are detected technologies (other than mentioned in Amber list) that have no interaction with others

<a name="Bat"></a>
## How to execute from CLI
If the extension has been installed after the execution of analysis/snapshot, it can be executed via CLI using an included BAT tool:
1. Edit the file **onboarding.bat** located in folder com.castsoftware.uc.RapiddiscoveryReport in extension folder (named com.castsoftware.uc.RapiddiscoveryReport.X.X.X, where X.X.X represents current installed version, typically located at %PROGRAMDATA%\CAST\CAST\Extensions)
2. Specify the following details:
    * **python_abs_path**: Path to python.exe, located under CAST AIP installation folder
    * **schema_prefix**: Prefix of the schema triplet used in the analysis/snapshot
    * **host**: Name of the host or IP address of CSS Server
    * **port**: Port number for CSS Server (2082 for CSS3)
    * **usr**: User to connect to CSS (typically operator)
    * **pwd**: Password to connect to CSS
    * **log_path**: Path to log folder. It can point to the Log folder located in the same path as the BAT file being edited.
2.8 **main.py**: Path to main.py program. It is located in the same folder as the BAT file being edited.
Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.castsoftware.uc.RapidDiscoveyConfiguration".
3. Save the file and execute it (using CMD or by double-clicking the file)
4. Generated reports will be located in the LISA folder (exact folder is shown in the output of the execution or in the log file in the line starting with "Report saved path")

<a name="KnownIssues"></a>
## Known issues
None reported yet. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
Add any if known enhancement

<a name="RN"></a>
##  Release Notes

<a name="VR"></a>
## Versions
### Version 1.0.0 
### Version 1.0.1
  - Fixed the formatting and details reports issue.
### Version 1.0.2
### Version 1.0.3


 





