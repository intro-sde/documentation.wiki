The architecture is implemented according to the service oriented design seen below:
![design](https://github.com/intro-sde/documentation/blob/master/Architecture_Design(1).png)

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
There are two process centric services, one for activity recommendation and one for restaurants:
1. [activity-rec-pws](https://github.com/intro-sde/activity-rec-pws) for integrating user registration, quote retrieval, activity recommendation and getting feedback from user.
2. [restaurant-rec-pws](https://github.com/intro-sde/restaurant-rec-pws) for integrating user registration, quote retrieval, restaurant recommendation and getting feedback from user.

Now user registration and saving feedback are the same for both types, but if we wanted to extend the application we might need to ask for different data from user during registration or ask for feedback in different ways.

The high level work-flow of the application is described in the below BPMN diagram:
![bpmn](https://github.com/intro-sde/documentation/blob/master/Process_Centric_BPMN.png)

### Recommbot - Telegram bot user interface
This layer collects input from users and transfers user actions to RESTful HTTP requests or SOAP operations that are sent to either of the two process centric services. For more details see [Recommbot-UI](https://github.com/intro-sde/RecommBot-UI).



