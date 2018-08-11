***
* Title: NASA-ESA WebWorldWind;Support for WFS Project
* Author : Garima Natani
* Mentor 1 : Jakub Balhar
* Mentor 2 : Gabriele Prestifilippo
* Organization : [OSGeo](http://www.osgeo.org/), [NASA WorldWind](https://worldwind.arc.nasa.gov/)

## Abstract
OGC Web Feature Service allows a client to retrieve and update geospatial data encoded in Geography Markup Language (GML) from multiple Web Feature Services. WFS Server supports various operations like Get Feature, Describe Feature Type, Lock feature and Transaction Operations. 

Transaction operation  is optional operation which allows the feature instances and their properties to be updated or deleted and it can also be used to insert new features. Each transaction will consist of zero or more Insert, Update, and Delete elements, with each transaction element performed in order. The Transaction operation request will be contain transformation operations like create, Update and Delete and web accessible feature instances on which operations needs to be applied. When the transaction will complete, a web feature service will generate an XML response document indicating the completion status of the transaction.

In this project, OGC format Web Feature Service [WFS] client will be created which will support Transaction Operation on features by using WFS standard request and response. Goal is to parse Get capability request and to identify capability of server. And proposed client will support Creation, Updation and deletion of the features instance using the shapes drawn on the Globe.

## The state of the art BEFORE your GSoC
Web WorldWind is a free, open-source virtual globe for web pages. Written in JavaScript, Web WorldWind enables web page and application builders to quickly create interactive visualizations of geographic information on an interactive 3D globe or 2D map. Web WorldWind provides an API that enables JavaScript programs to control every detail of visualization and interaction. This can be Used to embed a globe in a web page or create various application. Web WorldWind runs on all major operating systems, desktop and mobile devices, and web browsers.

Web World wind provide facility to display and interact with data. It provide interactive features such as shapes and paths, as well as standard protocols developed by the OGC (Web Coverage Service, Web Map Service).  Before GSoC 2018, Web Feature Service and its operations are not supported.

## The addition that my project brought to the software. 
With the Code that I created, now it is possible to use get feature and transaction operations of web feature service
Vector Layer features after selecting feature from the list can be display on the 3D Globe
With the code that I created Web Feature Service, Get capability and Get Feature, Transaction operation request and response parsing can be done for version for 1.0.0,1.1.0 and 2.0.0
 Creation, Updating and deletion operation of the Features can be done on providing shapes .

Changes through this project:
Following classes are created


| Class Name    | Description | How to test   |
| ------------- | ------------- |------|
| [WfsCapabilities.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/WfsCapabilities.js)| This Class take input Xml of Get Capability request and parse this xml into various parts. It can parsees various version( 1.0.0 1.1.0 and 2.0.0)of Get Capability request.  |  [wfsCapabilities.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/) This file covers test cases of various scenario like parsing different versions and testing of various elements.|
| Content Cell  | Content Cell  |      |


## What Left
Classes are created that can create request by passing shape as object. Classes that take direct input from input from the globe can be added


