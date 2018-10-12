## **Testing Guideline**

**Start and Test API**

In this testing guideline document we have mentioned 2 approach to start the API.

* **Setup Local developer workspace:**
 
 Clone the project into eclipse and start the API by running PublisherRestApiStarter.java class, this is spring boot 
 application starter class that launch the Api on embedded tomcat server on default port 8080.
 the application started successfully, you are ready to consume the API.

* **Start executable jar:**
  it will launch the Api on embedded tomcat server and on default port 8080, please find the command and jar details.
please download the jar from below git location

https://github.com/rahulmahajan131/eb_publisher_service/blob/master/test_Jar/eb_publisher_service-0.0.1.jar

Command: `java -jar eb_publisher_service-0.0.1.jar`

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/start_jar.PNG)

After successfully start of server use postman to test API

**Test the API using postman chrome plugin:**

Fetch topic by Id:

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/topic_by_id.PNG)

Fetch topic by class name:

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/topic_by_class.PNG)

Fetch all topics:

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/all_topic.PNG)

Topic not found:

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/topic_not_found.PNG)

Invalid class name:

![](https://github.com/rahulmahajan131/eb_publisher_service/blob/master/src/main/resources/docs/invalid_class.PNG)


