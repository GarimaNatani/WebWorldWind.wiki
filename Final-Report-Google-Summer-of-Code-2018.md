***
##  NASA-ESA WebWorldWind;Support for WFS Project
* Author : Garima Natani
* Mentor 1 : Jakub Balhar
* Mentor 2 : Gabriele Prestifilippo
* Organization : [OSGeo](http://www.osgeo.org/), [NASA WorldWind](https://worldwind.arc.nasa.gov/)

## Abstract
OGC Web Feature Service allows a client to retrieve and update geospatial data encoded in Geography Markup Language (GML) from multiple Web Feature Services. WFS Server supports various operations like Get Feature, Describe Feature Type, Lock feature and Transaction Operations. 

Transaction operation is an optional operation which allows the feature instances and their properties to be updated or deleted and it can also be used to insert new features. Each transaction will consist of zero or more Insert, Update, and Delete elements, with each transaction element performed in order. The Transaction operation request will contain transformation operations like create, Update and Delete and web accessible feature instances in which operations need to be applied. When the transaction will complete, a web feature service will generate an XML response document indicating the completion status of the transaction.

In this project, classes are created which supports Web Feature Service[WFS] operation like Get Capability, Get Feature and Transaction Operation by using WFS standard request and response. It also supports Creation, Updation and deletion of the transaction request by providing shapes as an object.

## The state of the art BEFORE your GSoC
Web WorldWind is a free, open-source virtual globe for web pages. Written in JavaScript, Web WorldWind enables web page and application builders to quickly create interactive visualizations of geographic information on an interactive 3D globe or 2D map. Web WorldWind provides an API that enables JavaScript programs to control every detail of visualization and interaction. This can be Used to embed a globe in a web page or create various application. Web WorldWind runs on all major operating systems, desktop and mobile devices, and web browsers.

Web World wind provides facility to display and interact with data. It provides interactive features such as shapes and paths, as well as standard protocols developed by the OGC (Web Coverage Service, Web Map Service).  Before GSoC 2018, Web Feature Service and its operations are not supported.

## The addition that my project brought to the software. 
* With the code that I created, 'Get Capability' operation request and response parsing of Web Feature Service can be done for versions 1.0.0, 1.1.0 and 2.0.0 
* With the Code that I created, now it is possible to use 'Get Feature' and 'Transaction' operations of Web Feature Service, as request/response parsing is done
* After selecting feature from the feature list, Vector Layer features can be displayed on the 3D Globe or map.
* Creation, updation and deletion operation of the Transaction operation request xml can be created on providing shapes, schema and feature type as input.


## Changes through this project:
Following classes are created

| Class Name    | Description | Karma Test file   |
| ------------- | ------------- |------|
| [WfsCapabilities.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/WfsCapabilities.js)| This class takes Get Capability response XML and parsed all elements. Version 1.0.0 1.1.0 and 2.0.0 of Get Capability response parsing is supported.  |  [wfsCapabilities.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/): This file covers test cases of various scenario like parsing different versions and different elements of the response.|
| [WfsGetFeature.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/WfsGetFeature.js)  | This class takes 'Get Feature' operation response XML as a input and parse various elements.| [getFeature.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/getFeature.test.js) This file covers test cases of different type of 'Get Feature' response(Multipolygon, Multisurface) and testing of various elements of request |
|[WfsTransaction.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/WfsTransaction.js) | This class is used to parse Transaction operation response |[wfsTransaction.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfsTransaction.test.js):this files cover tests for the transaction response parsing|
|[InsertXmlBuilder.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/InsertXmlBuilder.js)|This class is used to create element of insert request for 'Transaction operation'|[transactionInsDelUp.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/transactionInsDelUp.test.js): It covers test cases for creating insert xml. It takes Shape, schema and the feature to be modified |
|[UpdateXmlBuilder.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/UpdateXmlBuilder.js)|This class is used to create update request for 'Transaction operation'|[transactionInsDelUp.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/transactionInsDelUp.test.js)|
|[DeleteXmlBuilder.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/DeleteXmlBuilder.js)|This class is used to create delete for 'Transaction operation'|[transactionInsDelUp.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/transactionInsDelUp.test.js)|
|[ShapeTransformer.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/ShapeTransformer.js)|This class take shape as an input and return type and coordinates of that shape|[shapeTransform.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/shapeTransform.test.js): To test shape to type and coordinate conversion file |
|[WfsService.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/ogc/wfs/WfsService.js)|To Crate 'Get Capability' request and then parse response|It is used by other class|
|[WfsGetFeature.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/examples/WfsGetFeature.js)|This is the example of 'Get Feature' layer display on the globe|[WfsGetFeature.html](https://github.com/GarimaNatani/WebWorldWind/blob/develop/examples/WfsGetFeature.html): HTML file used to display 'Get feature' Layer response on globe|
|[Wfs.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/apps/Wfs/Wfs.js) and [Wfs](https://github.com/GarimaNatani/WebWorldWind/tree/develop/apps/Wfs)|On passing web feature Server Url its display list of the features supported by that server, on selecting a particular server from the list it will build 'Get Feature' Url and will send to that server. 'Get Feature' Response will be displayed on the 3D Globe.|[Wfs.html](https://github.com/GarimaNatani/WebWorldWind/blob/develop/apps/Wfs.html) File to test Ge Feature request builder and display reponse|
|[WfsUrlBuilder.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/util/WfsUrlBuilder.js)|This class is can be used to build 'Get Feature' request Url|[buildUrl.test.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/buildUrl.test.js) Test for GetFeature URL builder|

### Below files are also updated  
* [WorldWindow.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/src/WorldWindow.js)
* [karma.conf.js](https://github.com/GarimaNatani/WebWorldWind/blob/develop/karma.conf.js)

### Below are sample test xmls
* [GetCapabilities : version 1.0.0](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfs100GetCapabilities.xml)
* [Get Capabilities : version 1.1.0](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfs110GetCapabilities.xml)
* [Get capabilities : version 2.0.0](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfs201GetCapabilities.xml)
* [wfsGetFeature response](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfsGetFeature.xml)
* [Wfs GetFeature Response2](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfsGetFeatureMember.xml)
* [Wfs GetFeature Response3](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfsGetFeatureMemberMultiSurface.xml)
* [Transaction Response](https://github.com/GarimaNatani/WebWorldWind/blob/develop/test/ogc/wfs/wfsTransactionAll.xml)

![](https://github.com/GarimaNatani/WebWorldWind/commit/90b88d19202712232feb81e944616da09118c6d0#diff-dc0b99ddda3c4bde8d884071ccec62bb)
### Link to commit history
All the changes made by me during GSoC 2017 can be followed through the below link, which redirects to commit history. [Commit History](https://github.com/GarimaNatani/WebWorldWind/commits/develop)
### Link to [Wiki](https://wiki.osgeo.org/wiki/GSoC_2018_NASA-ESA_WebWorldWind_Support_for_WFS_Format) and [Repository](https://github.com/GarimaNatani/WebWorldWind)

## What Left
Classes are created that can create a request by passing shape as the object. Classes that take direct input from input from the globe can be added

## Future Scope:

Below Operations of WFS can be implemented by drawing a shape on the globe. 
* GetPropertyValue	
* GetFeatureWithLock	
* CreateStoredQuery	
* DropStoredQuery	
* ListStoredQueries	
* DescribeStoredQueries



