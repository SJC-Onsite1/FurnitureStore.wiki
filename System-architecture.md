For the realization of the shop, which can set up and assembly furniture, we should think over the architecture of the future system. Because of our shop is a web application, we should split our system on three different parts:
- A layer for saving and working with data;
- A layer for processing the data and user's requests;
- A layer for representing the data;

## A layer for saving and working with data.
For working with data and making different operations on it, we decided to use a relational database management system MySQL. For possibility of using different kinds of mapping the data there was selected a storage engine for MySQL InnoDB.

A design pattern DAO is used in our application to provide an abstract interface to some type of data in our database.
Hiernate is used as a framework for mapping an object-oriented domain model to a traditional relational database. To save Java-objects in database Java Persistence API is used.

## A layer for processing the data and user's requests.
Spring framework was chosen as a framework to process the data and user's requests. In our case we use such elements as Spring MVC and Spring Security.

Spring Movel-View-Controller is an HTTP- and servlet-base framework providing hooks for extension and customization for web applications and Web services.

Spring Security is a framework for configuring security processes of authentication and authorization.

## A layer for representing the data
For the realization of user interface and processing the dynamic data on pages we decided to use such technologies as JSP and DHTML.
We use Apache Tiles to realize The Composite View pattern to make pages that share similar structures.
## UML diagram 
![Class diagram](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/ClassDiagramBuisnessModel.jpg)

P.S Our project consists of some separated modules. All of them will be loaded with the help of Maven.
