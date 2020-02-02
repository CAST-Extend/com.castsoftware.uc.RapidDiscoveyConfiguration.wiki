Welcome to the com.castsoftware.uc.RapidDiscoveyConfig wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Use cases](#cases)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Version](#VR)
- [Release Notes](#RN)

## **Introduction**

This extension provides a consolidated app discovery report. It manages the following aspects:
* File extensions and their file count delivered
* Technology/Framework Identified
   → Above details are obtained from DMT reports
* DB Artifacts and their count
* List of System Entry Points
* List of Custom Entry points
* List of System End Points
* List of Custom End points
       → Above details are obtained based on analysis results and data present in knowledge base
* TCC configuration file to be used for configuring transactions 
     → Above file is generated based on system/custom entry/end points identified in above set


<a name="situation"></a>
##  In what situation should you install this extension?
1. When you have to share the application architecture details with application team
2. When you want to understand the frameworks used by the application.
3. When the scope of analysis is to cover function points 

<a name="cases"></a>
## Use cases
This extension provides the following support:
* **Agile Onboarding** : this extension can be used in accounts with Agile Onboarding use case which needs quick TAT to app team.
* **Standard Onboarding (transactions):** this extension can be used in account with Standard Onboarding use case with transaction configuration in scope.
* **Quality analysis:** this extension should not be used when the scope of analysis.

<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.5

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers)

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
Two files will be generated :
1. A power point document with below details :  
    * File extensions and their file count delivered → Collected based on DMT reports
    * Technology/Framework Identified → Collected based on DMT reports
    * DB Artifacts and their count  → Consolidated based on analysis results
    * List of System Entry Points  → Identified by product out-of-the-box using standard configuration kit
    * List of Custom Entry points  → Identified by extension using pre-defined logics as part of extension
    * List of System End Points    → Identified by product out-of-the-box using standard configuration kit
    * List of Custom End points    → Identified by extension using pre-defined logics as part of extension

  → This document can be used by AIA while discussing architecture details with app team / consultant
2. TCC configuration file to be used for configuring transactions  
 → Above file should be imported by AIA into TCC and then FP should be computed.

<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output.
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.castsoftware.uc.AppBoundariesEntry-EndPoints".
2. In this folder "onboarding.bat" file available. 
3. Right click and open in notepad++.
4. Provide the required details and then execute it.

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.0 

<a name="RN"></a>
##  Release Notes

 





