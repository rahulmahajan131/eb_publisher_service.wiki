                                     ### Encyclopedia Britannica Publisher Service

**What is EB publisher service**

Eb publisher service is spring boot restful webservice that use to retrieve the published topics based on "topicId" and "class-name".
All the published topics are saved in a XML file, this service run on embedded tomcat server on default port 8080 and parse xml data using StAX parser and fetch all topics also expose Api to fetch topic based on topiic id and class name.
****
**Technology Used:** Spring boot Rest API,Java,Gradle,StaX Parser.

**API Methods:**

Eb publisher Api expose 3 services and based on the request the response get sent back to caller in XML format.
* **Fetch topic by Id**: This service fetch topic based on topicId, request url for this API is "eb/topic/{topicId}".Example: To retrieve topic for id 257, GET request url will be "eb/topic/257".

* **Fetch topics by class-name**: This service fetch all the topics of given class name,request url for this request is
"ed/class/{className}".
Example: To retrieve the topics of science class name GET request url will be "eb/class/science"

* Fetch all topics: This service fetch all the topics from xml, request url for this service is "eb/all/topic".

**Validation**

* Empty and null validation for topic Id, API send proper error response for topic id that not found in xml.
* class name validation, API check the valid class name from list and for invalid request proper error response sent back to user.
valid class name [animal,art,biography,event,place,plant,science,sport,technology,topic]






