Welcome to the com.castsoftware.uc.spdb.cpecqr wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

# Table of Content
* [Introduction](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki#introduction)
* [In what situation should you install this extension?](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#in-what-situation-should-you-install-this-extension)
* [CAST AIP versions compatibility](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#cast-aip-compatibility)
* [Supported DBMS servers](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#supported-dbms-servers)
* [Configuration instructions](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#configuration-instructions)
* [Operation instructions](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#operation-instructions)
* * [Analysis processing](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#analysis-processing)
* * Checks to be performed upon analysis
* [What results can you expect?](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#what-results-can-you-expect)
* [Known issues](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#known-issues)
* [Limitations and potential enhancements](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#limitations-and-potential-enhancements)
* [Versions](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#versions)
* [Release Notes](https://github.com/ThangaArchi/com.castsoftware.uc.spdb.cqr/wiki/com.castsoftware.uc.spdb.cqr_Documentation#release-notes)

## Introduction
The extension contains SPDB customer specific quality rules for C, Header, Pc and Ec files that will detecets and report as violation. The list of the rules are defined below.

## In what situation should you install this extension?
This extension should be used compulsorily for every application which will be scanned through CAST AIP. It become more critical when the scope is Function Point.

## CAST AIP compatibility
This extension is tested on 8.3.x

## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):
CAST AIP release 	CSS 	Oracle 	Microsoft
All supported releases 	Supported 		

## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here : https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

## Operation instructions
Source preparation and analysis configuration instructions FP supported license key to be used

## Analysis processing
The extension will work at application level (after all analyzers)

## What results can you expect?
This extension contains a set of rules which will be run against the Schema of an application and the output will be captured in dashboard.
* [9-1-3] Initialize the variable while defining it.
* [12-2-5] Return statement cannot return a "pointer" to "stack memory" because that memory exists and is destroyed automatically at the end of the function body.
* [14-1-1] Once you apply for memory with malloc, you should immediately check whether the pointer value is NULL.
* [14-1-5] Set the pointer to NULL immediately after freeing memory with free to prevent "wild Pointers."
* [10-3-1] Boolean variables cannot be compared directly to true, false, or 1, 0.
* [10-3-2] The integer variable should use  "==" or "! = " directly compared to 0.
* [10-3-3] Cannot compare a floating point variable to any number with an “==”or "!=".
* [10-3-4] Pointer variables should use "==" or "! = "compared with NULL.
* [10-5-3] Each case branch of the switch statement should have comments.
* [16-2-10] Do not access freed memory
* [16-3-9] Security code to consider guarding against SQL injection vulnerabilities
* [9-4-2] You cannot convert a pointer to a non-pointer type or vice versa.
* [16-3-17] Close and release file handle, heap memory, database cursor and other system resources in time to avoid system resource exhaustion attack.
* [16-2-12] Ensure that file handler/pointer will be closed as soon as they are no longer needed
* [5-2-1]To Prevent duplicate references to header files, the #ifndef/#define/#endif structure should be used to create pre-processing blocks.
* [14-1-3] Avoid array or pointer indices that cross boundaries.
* [14-1-4] Dynamic memory requests and releases must be matched to prevent memory leaks.

## Known issues
none reported. Please report the issues to tooling team

## Limitations and potential enhancements
add any if known enhancement
Below rules will not violate for all client as this implementation is specific to Client.
* Close and release file handle, heap memory, database cursor and other system resources in time to avoid system resource exhaustion attack.
* Security code to consider guarding against SQL injection vulnerabilities.

## Versions
Version 1.0.0

## Release Notes
SPDB Custom Quality rules - C, pc, ec



***