The backend of the mobile application is built using serverless technologies on AWS. It is composed by an AWS Lambda function, written in TypeScript, responsible for processing incoming requests and interacting with other AWS services as needed.

## Architecture and API Management
Our backend follows the **Chain of Responsibility** architectural pattern to manage the API routes effectively. 

It consists of the RouteChain class that represents the chain of handlers (RouteMapper). The chain is constructed using an array of RouteMapper objects, and when the invoke() method is called, it iterates through the RouteMapper objects and calls the mapRoute() method on each of them.

The chain of handlers is used to manage requests coming from the handler function, which is the entry point for the Lambda. The handler function receives an APIGatewayEvent and a Context, then it creates a new instance of RouteChain, passing an array containing a BookRouteMapper object (a specific implementation of RouteMapper), and calls the invoke() method on it. The RouteChain iterates through the BookRouteMapper and similar objects, attempting to handle the request and returning an appropriate response.

This pattern is useful when you want to separate request handling logic into different stages and make the chain flexible so that you can add or remove handlers without affecting the client. In the context of a serverless application based on AWS Lambda, it could be used to handle different API routes in a modular and extensible manner.

## Service and DAO Layers for DynamoDB Access
To ensure a clean separation of concerns and promote maintainability, the backend adopts the Service and Data Access Object (DAO) layers when interacting with the DynamoDB.

Service Layer: The Service layer encapsulates the business logic of our application. Each Lambda function acts as a service, containing the logic to process incoming requests, validate input data, and coordinate with the DAO layer for data retrieval or manipulation.

DAO Layer: The Data Access Object (DAO) layer abstracts the interaction with the DynamoDB. It provides a clear and consistent interface for accessing the database without exposing implementation details to the Service layer. The DAOs handle tasks such as reading from and writing to the DynamoDB table.

The Service layer focuses on the application's logic, while the DAO layer takes care of data access, allowing us to easily maintain and extend the backend as the application grows.

## API Endpoints
The backend exposes the following API endpoints to interact with the mobile application:

* POST /books : Creates a new book record.
* GET /books/{id} Retrieves the details of a specific book.
* GET /books Retrieves a list of all available books.
* PUT /books/{id} Updates an existing book record.
* DELETE /books/{id} Deletes a book record.