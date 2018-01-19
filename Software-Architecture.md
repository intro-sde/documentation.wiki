The architecture is implemented according to the service oriented design seen below:
![design](https://github.com/intro-sde/documentation/blob/master/architecture_design.png)

The majority of the services are implemented in a RESTful approach, while only the user registration service is a SOAP service.

For more information on individual services, follow the link to the repository of the given service.

## Layers

### Data Layer
We use Recombee API and database to store users, items, preference and ratings. For more details see [Database](https://github.com/intro-sde/documentation/wiki/Database) page.

### Adapter Layer
We use Recombee extensively, therefore we created two adapter services:
1. [storage-ws](https://github.com/intro-sde/storage-ws) for handling the CRUD operation on the collection. It also serves as a wrapper around Recombee Obejcts so that we are not exposed directly to change in the Recombee SDK.
2. [recombee-adapter-ws](https://github.com/intro-sde/recombee-adapter-ws) serves as a wrapper around the Recombee recommendations.

### Business Logic Layer
We created three services to capture the business logic of this application:
1. [user-registration-ws](https://github.com/intro-sde/user-registration-ws) SOAP service to handle user registration.
2. [item-search-ws](https://github.com/intro-sde/item-search-ws) for keyword based searching of items.
3. [recommendation-ws](https://github.com/intro-sde/recommendation-ws) serves as the main recommendation engine.

### Process Centric Layer
The high level work-flow of the application is described in the below BPMN diagram:
![bpmn](https://github.com/intro-sde/documentation/blob/master/Process_centric_BPMN(3).png)

### Recommbot - Telegram bot user interface
??
process centric?



