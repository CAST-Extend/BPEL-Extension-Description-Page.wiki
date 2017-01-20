Welcome to the BPEL-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users 'BPEL Extension' by IT professionals experienced in operating CAST AIP platform for Application analysis.

***

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
The Extension should be used in the following situations:
AI Admins who need to analyze applications which use BPEL script and WSDL service file. BPEL script is a language to specify BPEL processes. It provides a compact syntax inspired by scripting languages such as JavaScript and Ruby and a full coverage of all features provided by BPEL.

If your application contains BPEL script  source code and WSDL  web service file and you want to view these object types and their links with other objects, then you should install this extension.

## 1.1 Version
The table below indicates the current version of the Extension and history of versions.

* Version: 1.2
* Date: 15 Sep 2016 
* Key notes: Current version

## 1.2 Use Cases
* Technology: BPEL
* Techno type: Process Execution
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented: 

* CAST AIP release: 8.1
* Has previously worked: Yes
* In Version of Extension: Current version (V1.2)

---

* CAST AIP release: 8.0
* Has previously worked: Yes
* In Version of Extension: Current version (V1.2)8.0

## 2.2 Other Technology Compatibility
No additional information is available 

## 2.3 Recent Implementation

* Date: July 2010
* CAST Version: V6.4
* Extension Version: V0.5
* Key Notes: Turkcell

---

* Date: April 2015
* CAST Version: v7.3.x (CSS and ORA)
* Extension Version: V1.1
* Key Notes: DoS (Department of State), AT&T, Many GAIC implementations, mostly for WSDL analysis

---

* Date: July 2015
* CAST Version: v7.3.x (CSS and ORA)
* Extension Version: V1.2
* Key Notes: DoS (Department of State)

---

* Date: November 2016
* CAST Version: 7.3.x,8.1.x
* Extension Version: V1.2
* Key Notes: Current version

# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:

* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* If your application contains BPEL script  source code and WSDL  web service file and you want to view these object types and their links with other objects, then use this extension
* The Extension will analyze BPEL and Wsdl objects and the links between them
* You can create a user defined universal analyzer job by selecting SOA UA Assistant technology from the list

## 4.2 Analysis Strategy
Nothing specific.

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

The source code for BPEL/WSDL need to be delivered with the following file extensions:

* Source code type: BPEL XML file
* Required extension: *.bpel
* M/O (Mandatory/Optional): Mandatory
* Comments: None

---

* Source code type: BPEL XML extension file
* Required extension: *.bpelex
* M/O (Mandatory/Optional): Optional
* Comments: Must be delivered if exists

---

* Source code type: WSDL file
* Required extension: *.wsdl
* M/O (Mandatory/Optional): Optional
* Comments: Must be delivered if exists. The package also handle the WSDL

### Pre-processors for UAs/UIs
Not applicable

## 4.4 Documentation History
No additional information is available

# 5. What results can be expected
Once the analysis/snapshot generation has completed, you can view the results in the normal manner. After analysis, you should get the list of all object types in module section. The following objects will be displayed in CAST Enlighten.

## 5.1 Outputs
No additional information is available

## 5.2 Objects
* SQA UA BPEL Process
* SQA UA BPEL Partner Set
* SQA UA BPEL Partner Link
* SQA UA BPEL Variable Set
* SQA UA BPEL Fault Handlers
* SQA UA BPEL Variable
* SQA UA BPEL Sequence
* SQA UA BPEL Receive
* SQA UA BPEL Invoke
* SQA UA BPEL Catch All
* SQA UA BPEL Catch
* SQA UA BPEL Assign
* SQA UA BPEL If Construct
* SQA UA BPEL On Message
* SQA UA BPEL Alarm
* SQA UA BPEL Loop Construct
* SQA UA BPEL Switch Construct
* SQA UA BPEL Case Construct
* SQA UA BPEL Name Space
* SQA UA BPEL Java Code Section
* SQA UA BPEL Extension Model
* SQA UA BPEL Extension
* SQA UA WSDL Port Type
* SQA UA WSDL Port Type Operation
* SQA UA WSDL Binding
* SQA UA WSDL Binding Operation
* SQA UA WSDL Service

## 5.3 Links
No additional information is available

## 5.4 Quality Rules
* BPEL: Avoid processes with high depth
* BPEL: Avoid Interruptible Processes
* BPEL: Minimize the Number of BPEL Variables
* BPEL: New diag
* BPEL: Avoid Using Invoke Without Catch
* BPEL: Avoid missing OTHERWISE in SWITCH statements
* BPEL: Avoid Large Java Snippets

To set up the knowledge base, please go through the following document:
* com.castsoftware.uc_bpel.1.2.0\documentation\BPEL_UA_Installation_Instructions.txt

# 6. Known Limitations
Nothing specific 

## 6.1 Limitations
No additional information is available

## 6.2 Possible Evolutions
No additional information is available

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.

* SOA_UA_AssistantMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* SOA_UA_AssistantLanguagePattern.xml : This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.