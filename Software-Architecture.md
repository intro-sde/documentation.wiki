//  diagram

## Layers

### Data Layer
We use Recombee API and database to store users, items, preference and ratings. For more details see [Database](https://github.com/intro-sde/documentation/wiki/Database) page.

### Adapter Layer
We use Recombee extensively, therefore we created two adapter services:
1. [storage-ws](https://github.com/intro-sde/storage-ws)
2. [recombee-adapter-ws](https://github.com/intro-sde/recombee-adapter-ws)

rest vs soap