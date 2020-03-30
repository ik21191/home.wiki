_**N-Tier architecture**_ :  N-tier architecture is also called multi-tier architecture because the software is engineered to have the processing, data management, and presentation functions physically and logically separated.  That means that these different functions are hosted on several machines or clusters, ensuring that services are provided without resources being shared and, as such, these services are delivered at top capacity.  The “N” in the name n-tier architecture refers to any number from 1.

_**Reference**_ : https://stackify.com/n-tier-architecture/

Difference between n-Tier and MVC architecture application: https://www.quora.com/What-is-the-difference-between-MVC-and-N-Tiered-architecture

Project architecture: https://stackoverflow.com/questions/286846/describe-the-architecture-you-use-for-java-web-applications

More definition of web architecture: https://stackify.com/web-application-architecture/

Whey use Unit test case
https://stackoverflow.com/questions/10858990/why-use-junit-for-testing

Thread: https://beginnersbook.com/2015/01/what-is-the-difference-between-a-process-and-a-thread-in-java/

Inserting billions of records in map
http://kotek.net/blog/3G_map

**Microservices architecture vs monolithic architecture**
First, let’s compare microservices vs monolithic architecture.  A monolithic application is built as a single unit. Enterprise Applications are built in three parts: a database (consisting of many tables usually in a relational database management system), a client-side user interface (consisting of HTML pages and/or JavaScript running in a browser), and a server-side application. This server-side application will handle HTTP requests, execute some domain-specific logic, retrieve and update data from the database, and populate the HTML views to be sent to the browser. It is a monolith – a single logical executable. To make any alterations to the system, a developer must build and deploy an updated version of the server-side application.
Resource: https://www.mulesoft.com/resources/api/microservices-vs-monolithic

_**Micro Services**_: Microservices, or microservice architecture, is an approach to application development in which a large application is built as a suite of modular components or services.

Each module supports a specific task or business goal and uses a simple, well-defined interface, such as an application programming interface (API), to communicate with other sets of services.

Each module communicate with lightweight mechanisms, often an HTTP resource API.

In microservice architecture, an application is divided into services. Each service runs a unique process and usually manages its own database. A service can generate alerts, log data, support user interfaces (UIs), handle user identification or authentication, and perform various other tasks.

https://jaxenter.com/introduction-microservices-java-136067.html








https://medium.com/koderlabs/introduction-to-monolithic-architecture-and-microservices-architecture-b211a5955c63

Restful Webservices:<br/>
https://www.guru99.com/restful-web-services.html

Spring security with struts2<br/>
https://deepeshdarshan.wordpress.com/2014/08/07/struts2-spring-security-custom-form-example/

Spring4 security with xml and Spring MVC

http://www.codejava.net/frameworks/spring/spring-web-mvc-security-basic-example-part-1-with-xml-configuration

JDBC connection pooling using tomcat7 : https://www.journaldev.com/2513/tomcat-datasource-jndi-example-java

https://developer.jboss.org/wiki/UsingHibernateWithTomcat

http://www.jcombat.com/core-java/understanding-connection-pooling

https://wiki.apache.org/tomcat/TomcatHibernate

Factory design pattern : 
https://www.journaldev.com/1827/java-design-patterns-example-tutorial
https://www.journaldev.com/1392/factory-design-pattern-in-java/amp
_**Facade Design Pattern**_: http://www.thejavageek.com/2016/06/21/facade-design-pattern/
http://www.baeldung.com/creational-design-patterns

Stateless and stateful webservices: https://nordicapis.com/defining-stateful-vs-stateless-web-services/

_**Redis**_: Download and run Redis server: https://github.com/ServiceStack/redis-windows

You can run the redis server from gitbash with configuration file like ./redis-server.exe redis.windows.conf

_**Memory Leak in Java**_: In Java, when a developer wants to create and use a new object using, e.g. new Integer(5), he doesn't have to allocate memory – this is being taken care of by the Java Virtual Machine (JVM). During the life of the application JVM periodically checks which objects in memory are still being used and which are not. Unused objects can be discarded and memory reclaimed and reused again. This process is called garbage collection and the corresponding piece of JVM is called Garbage Collector, or GC.

_**Memory leak in Java is a situation where some objects are not used by application any more, but GC fails to recognize them as unused.**_

As a result, these objects remain in memory indefinitely reducing the amount of memory available to the application.

_**Reference**_: https://dzone.com/articles/what-memory-leak-java<br/>
Explain with Diagram and program: https://stackify.com/memory-leaks-java/

_**Garbage Collection Questions**_: http://www.baeldung.com/java-memory-management-interview-questions

Volatile keyword: The volatile keyword in Java is used as an indicator to Java compiler and Thread that do not cache value of this variable and always read it from main memory.
 
http://tutorials.jenkov.com/java-concurrency/volatile.html

Finalize() method: https://www.geeksforgeeks.org/g-fact-24-finalfinally-and-finalize-in-java/

Spring Data Repository:

https://thoughts-on-java.org/what-is-spring-data-jpa-and-why-should-you-use-it/#relationship

**To create workflow diagram:** https://www.draw.io