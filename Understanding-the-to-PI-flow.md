### Using PI Web API
![](https://raw.githubusercontent.com/langanjp/PI-NodeRED/master/images/webapiflow.jpg)  
The PI Web API requires the use of a WebId for most calls.  The WebId can represent one or multiple tags and/or attributes.  This flow takes information about the element, parent element and template.  It checks to see if there is an existing WebId for the element in memory; if there is, it separates the message into individual attributes and sends it to write to PI.  If there is no WebId, it checks to see if the element WebId exists.  If it does, it stores the element's WebId into a global variable and goes to write to pi; if not, it finds the parent webid, and with the referenced AF element template, and automatically creates the new AF element and associated attributes. It is then able to get a WebId and write the data to PI.

Note: this flow should be improved to include error handling and some sort of caching / buffering for communication errors

### Global variables
Node-RED allows for the use of global variables or functions. The globals init tab runs a function that sets a number of global variables, objects and functions on start-up.  These globals can be used in any of the flows, but do not persist once Node-RED is shut down.  For the data that is written to the PI System, there is a representation of the AF template stored in the globals.  This maps the data sources to the AF elements.  See this link for more information on globals: https://nodered.org/docs/writing-functions#storing-data

### Why PI Web API and Node-RED?
For web and IOT data sources and json manipulation, I find Node-RED a lot easier to work with than something like the PI UFL Interface or PI UFL Connector.  Since a lot of IOT and web feeds that I am dealing with are in json (or something like XML that can easily be converted to json), JavaScript is a great language when working with json.  The basic parsing ability of the PI UFL is fine for delimited text files and even some simple xml and json; however, when needing to any more advanced functions (e.g. looping through a file with hundreds of inputs to break into multiple values, or trying to do a look-up to map a json key value pair automatically to an AF Element), it falls short (or needs a lot of IF statements!).  The PI UFL Connector does offer a REST client to poll a web api endpoint, however, it is limited to http(s) "get"; it does not appear to yet support authentication or more advanced settings (like oauth2 or additional headers) or channel/pub-sub functionality like websockets or http streaming.

For delivery into the PI System, with many of the data sources use a REST endpoint or a similar delivery, the PI Web API seemed to be an obvious choice.  The same skills/mechanisms to gather the data are the same being used to write it to the PI System.  However, in the future, it might be worth looking at a hybrid approach.  Using Node-RED for all of the gathering and transformation of the messages from the various system, and PI UFL as the input mechanism to the PI System (either via the PI UFL Connector's REST endpoint or by using formatted text files). PI UFL has been around a long time and is very tried and true.

### JSON messages from the Raspberry PI - PI Sense HAT
![](https://raw.githubusercontent.com/langanjp/PI-NodeRED/master/images/sensehat-toPi.jpg)  
This is a pretty simple flow that takes the json output from a PI Sense HAT, separates the "environment" readings, slows down the scan rate, associates them with the right AF / global variables template and sends them to PI

### XML messages from National Weather Service (weather.gov) weather stations
![](https://raw.githubusercontent.com/langanjp/PI-NodeRED/master/images/NWStopi.jpg)  

