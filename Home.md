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

**Design Pattern**

https://howtodoinjava.com/gang-of-four-java-design-patterns/

**Singleton Design Pattern**

https://www.geeksforgeeks.org/singleton-design-pattern/

Factory design pattern : 
https://www.journaldev.com/1827/java-design-patterns-example-tutorial
https://www.journaldev.com/1392/factory-design-pattern-in-java/amp

_**Facade Design Pattern**_: http://www.thejavageek.com/2016/06/21/facade-design-pattern/
http://www.baeldung.com/creational-design-patterns

**Builder Design Patter**

https://howtodoinjava.com/design-patterns/creational/builder-pattern-in-java/#:~:text=The%20builder%20pattern%20is%20a,object%20it%20is%20to%20create.

https://dzone.com/articles/design-patterns-the-builder-pattern

**Decorator patter**

https://dzone.com/articles/decorator-design-pattern-in-java

Stateless and stateful webservices: https://nordicapis.com/defining-stateful-vs-stateless-web-services/

_**Redis**_: Download and run Redis server: https://github.com/ServiceStack/redis-windows

You can run the redis server from gitbash with configuration file like ./redis-server.exe redis.windows.conf

_**Memory Leak in Java**_: In Java, when a developer wants to create and use a new object using, e.g. new Integer(5), he doesn't have to allocate memory – this is being taken care of by the Java Virtual Machine (JVM). During the life of the application JVM periodically checks which objects in memory are still being used and which are not. Unused objects can be discarded and memory reclaimed and reused again. This process is called garbage collection and the corresponding piece of JVM is called Garbage Collector, or GC.

_**Memory leak in Java is a situation where some objects are not used by application any more, but GC fails to recognize them as unused.**_

As a result, these objects remain in memory indefinitely reducing the amount of memory available to the application.

_**Reference**_: https://dzone.com/articles/what-memory-leak-java<br/>
Explain with Diagram and program: https://stackify.com/memory-leaks-java/

_**Garbage Collection Questions**_: http://www.baeldung.com/java-memory-management-interview-questions

_**Cloning**_ : 

**Copy constructor** : https://www.baeldung.com/java-copy-constructor#:~:text=A%20copy%20constructor%20in%20a,copy%20of%20an%20existing%20object.

Volatile keyword: The volatile keyword in Java is used as an indicator to Java compiler and Thread that do not cache value of this variable and always read it from main memory.
 
http://tutorials.jenkov.com/java-concurrency/volatile.html

Finalize() method: https://www.geeksforgeeks.org/g-fact-24-finalfinally-and-finalize-in-java/

Spring Data Repository:

https://thoughts-on-java.org/what-is-spring-data-jpa-and-why-should-you-use-it/#relationship

**To create workflow diagram:** https://www.draw.io

**Abstract class**
1) Abstract class must have only abstract methods. True or false?


 
False. Abstract methods can also have concrete methods.

2) Is it compulsory for a class which is declared as abstract to have at least one abstract method?

Not necessarily. Abstract class may or may not have abstract methods.

3) Can we use “abstract” keyword with constructor, Instance Initialization Block and Static Initialization Block?

No. Constructor, Static Initialization Block, Instance Initialization Block and variables can not be abstract.

4) Why final and abstract can not be used at a time?

Because, final and abstract are totally opposite in nature. A final class or method can not be modified further where as abstract class or method must be modified further. “final” keyword is used to denote that a class or method does not need further improvements. “abstract” keyword is used to denote that a class or method needs further improvements.

5) Can we instantiate a class which does not have even a single abstract methods but declared as abstract?

No, We can’t instantiate a class once it is declared as abstract even though it does not have abstract methods.

6) Can we declare abstract methods as private? Justify your answer?

No. Abstract methods can not be private. If abstract methods are allowed to be private, then they will not be inherited to sub class and will not get enhanced.

7) We can’t instantiate an abstract class. Then why constructors are allowed in abstract class?

It is because, we can’t create objects to abstract classes but we can create objects to their sub classes. From sub class constructor, there will be an implicit call to super class constructor. That’s why abstract classes should have constructors. Even if you don’t write constructor for your abstract class, compiler will keep default constructor.


 
8) Can we declare abstract methods as static?

No, abstract methods can not be static.

9) Can a class contain an abstract class as a member?

Yes, a class can have abstract class as it’s member.

10) Abstract classes can be nested. True or false?

True. Abstract classes can be nested i.e an abstract class can have another abstract class as it’s member.

11) Can we declare abstract methods as synchronized?

No, abstract methods can not be declared as synchronized. But methods which override abstract methods can be declared as synchronized.

12) Can we declare local inner class as abstract?

Yes. Local inner class can be abstract.

13) Can abstract method declaration include throws clause?

Yes. Abstract methods can be declared with throws clause.

_**It’s best of both worlds, you can get the advantage of interface for declaring type, and flexibility of abstract class to implement common behavior in one place.**_

**Immutable Classes**
**Reference** : https://dzone.com/articles/how-to-create-an-immutable-class-in-java

https://www.journaldev.com/129/how-to-create-immutable-class-in-java