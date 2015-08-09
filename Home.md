# Customer Repository Rest Application

A Rest application which exposes CRUD operations for a Customer entity.

# Frameworks

This application has been built using Spring Data JPA and Spring Boot, where exposing Restful data repositories is just a matter of defining the entity and having a repository interface. Spring Data takes care of generating the related CRUD operations for the entity and is available for use.

Spring Boot gives us the capability to run a web application without the need for creating a war file and having a web server. This has tomcat embedded within and hence is by itself a standalone application which can be executed anywhere.

# Database

The application uses the default configuration, which uses H2, which is a in-memory database. Everytime the application is restarted, the data is cleaned up as spring data wipes out the entire database.


# Integration Testing

The application has Integration Tests, but no unit tests. There was no point in mocking out the repository methods. 

#Acceptance Testing

This application has acceptance tests backed by cucumber. The split between the Acceptance and Integration tests is that the Integration Tests will have all corner cases included, but the Acceptance tests would include specific business scenarios. The idea is to test as much as possible with smaller tests and keep the big tests for clear end to end scenarios.

## Get the source code
[Download](https://github.com/vjragav7/customer-repository/archive/master.zip) and unzip the source for this application, or clone it using Git: 

`git clone https://github.com/vjragav7/customer-repository.git`

`cd customer-repository` 

## Running the application

To run the application, execute:

`mvn package && java -jar target/customer-repo-0.0.1-SNAPSHOT.jar `
or
`mvn spring-boot:run`

## Accessing the Rest API

The Rest API is based on [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) and returns content in [HAL](http://stateless.co/hal_specification.html) format. To access the api,

### Create Customer

`curl -i -X POST -H "Content-Type:application/json" -d '{  "firstName" : "Scott",  "lastName" : "Hodder" ,"address" :"Auckland","telephoneNumber":"0210443424"}' http://localhost:8080/customers/`

### Retrieve a Customer

To retrieve a customer with customer id=1, execute

`curl http://localhost:8080/customers/1`

and if you have a customer with id =1, the response will be something like below.

`{`
  `"firstName" : "Scott",`
  `"lastName" : "Hodder",`
  `"address" : "Auckland",`
  `"telephoneNumber" : "0210443424",`
  `"_links" : {`
    `"self" : {`
      `"href" : "http://localhost:8080/customers/1"`
    `}`
  `}`
`}`
 
### List all Customers

This should return the list of customers in the system. If this is the first time you are executing the application,there will be no customers. 

`curl http://localhost:8080/customers`

### Update Customer

To update the customer details, fire a PUT request with updated customer details. In the example below, we are updating the details of a customer with id=1. 

``curl -i -X PUT -H "Content-Type:application/json" -d '{  "firstName" : "Scott",  "lastName" : "Hodder" ,"address" :"Auckland","telephoneNumber":"0210243424"}' http://localhost:8080/customers/1``

### Delete Customer
To delete a customer with id=1, execute 

`curl -i -X DELETE  http://localhost:8080/customers/1`



## Running the cucumber tests

After running the application and ensuring that it has launched successfully, to run the cucumber test, execute:

`mvn -Dtest=RunCustomerCukes test`

### Cucumber Reports
The cucumber test reports can be viewed from `target/cucumber/index.hmtl`