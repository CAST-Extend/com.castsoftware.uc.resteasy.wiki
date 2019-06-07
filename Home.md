Welcome to the com.castsoftware.uc.resteasy wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [REASTEasy versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension adds support for a simple pattern of JBoss RESTEasy client application.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application makes usage of JBoss REASTEasy client API. This extension will **analyze the java source files** and create Web service objects for call to the API `org.jboss.resteasy.client.ClientRequest.ClientRequest(p1,p2)`, that will be linked to REST Operation by the Web Service Linker, allowing end to end transaction identification.


<a name="compatibility"></a>
# RESTEasy versions compatibility

This extension is compatible with following versions of JBoss RESTEasy :

| RESTEasy version | Date | Supported | Comment                                                                         |
|:----------------:|:----:|:---------:|:--------------------------------------------------------------------------------|
| v4.0             | 2017 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | JAX-RS 2.1|
| v3.6             | 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |
| v3.5             | 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |
| v3.1             | 2016 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |
| v3.0             | 2013 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |
| v2.0             | 2010 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |
| v1.0             | 2009 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |


<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.2.0 to 8.3.8, and will be also in future versions.

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 & 3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.


* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique **Import Assessment Model** is sufficient (AIP 8.2.x).        
For AIP 8.3.x, this is no more required.

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* This extension will run on the selected JEE source code, and save web service objects in the Analysis Service.
  * This task writes in the JEE log file, accessible from CMS GUI, and important to check.            
     
    
Sample AU content:


<a name="expect"></a>
# What results can you expect?

Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects

| ID          | icon     | Custom object type                 |  Comment              | 
| ------------|:--------:|:-----------------------------------|:----------------------|
| 2058010| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_GetXMLHttpRequestService.ICO" width="32" height="32">        |RESTEasy GET resource service    | |
| 2058012| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_PostXMLHttpRequestService.ICO" width="32" height="32">         |RESTEasy POST resource service  | |
| 2058011| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_UpdateXMLHttpRequestService.ICO" width="32" height="32">         |RESTEasy PUT resource service | |
| 2058013| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_DeleteXMLHttpRequestService.ICO" width="32" height="32">         |RESTEasy DELETE resource service | |


## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | Java method calling `org.jboss.resteasy.client.ClientRequest.ClientRequest`  | RESTEasy POST resource service |                               |

<a name="graphical"></a>
## Sample graphical view in Enlighten



<a name="knownissues"></a>
# Known issues

- only post operations are created.

<a name="limitations"></a>
# Limitations and potential enhancements

- Support of all operations    
- Support of annotations     
- Support of RESTEasy integration with Spring     

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.0
Initial public version, based on field prototype.

## Version 1.0.1
Fixed issue in Metamodel file, reported by the field : thanks !
