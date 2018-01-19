For storage we used Recombee's catalog listing to store users and items, Bookmarks for preferences and Rating.

The Logical Data Model diagram for our application:
![LDM](https://drive.google.com/open?id=1TzIKuz3hZKl4bk2ts_wB4isRVoMbBqzp)

## Items
Majority of the items are located in Italian cities. We collected the data from two external APIs and uploaded to Recombee database:
- Activity Search v2 for activities,
- Zomato for restaurants.

### Activity data
Code repository available at [intro-sde/populate-activities](https://github.com/intro-sde/populate-activities).
119 records within Italy.

Retrieving data from Activity Search v2 API with following parameters: 
- Category = event
- start_date = "2018-01-01.."
- country = Italy

Saving to "activity.csv" and after manually correcting some data errors populating Recombee items table with the following properties:
- id (string)
- type (string)
- name (string)
- city (string)
- topic (string)
- from (string)
- to (string)

### Restaurant data
Code repository available at [intro-sde/populate-restaurants](https://github.com/intro-sde/populate-restaurants)

## Users
30 fictive Users are initialized in the database with:
- firstname
- lastname
- email
- birthyear.

## Preferences
Every initial user in the database has 

## Reference:
- Recombee API (version 1.6.0), Available at: https://docs.recombee.com/api.html.
- ACtivitySearch v2 API, Available at: http://developer.active.com/docs/read/v2_Activity_API_Search.