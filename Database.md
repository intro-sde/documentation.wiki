For storage we used Recombee's catalog listing to store users and items, Bookmarks for preferences and Rating.

The Logical Data Model diagram for our application:

![LDM](https://github.com/intro-sde/documentation/blob/master/LDM.png)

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

Pulling 120 records of restaurant data from four European cities (Roma, Milano, Paris, Brussels) and one Indian city (Mysore) and uploading to Recombee database.

Retrieving from Zomato API:
    
- /GET/search
    
        user-key = Zomato API-key
        entity_id = city_id in Zomato
        entity_type= city

        (e.g. GET --header "Accept: application/json" --header "user-key: <Zomato API-key>" "https://developers.zomato.com/api/v2.1/search?entity_id=<city_id>&entity_type=<city>")
    
    
- To get city_id in Zomato
    
        /GET/cities
         
        user-key= Zomato API-key
        q = city name (e.g. Rome)

        (e.g. GET --header "Accept: application/json" --header "user-key: <Zomato API-key>" "https://developers.zomato.com/api/v2.1/cities?q=<city name>")

Saving to "restaurants.csv" and after manually formatting data populating Recombee items table with the following properties:

- id (string)
- type (string)
- name (string)
- city (string)
- topic (string)
- address (string)
- rating (string)
    
    *address and rating are new property items added to the Recombee database. Other property items are not added again as they were already created as part of activities data upload to Recombee database. 
    
    *From and to property items which were created for activities data are automatically set to null for all the restaurants data that has been uploaded to Recombee database.

## Users
30 fictive Users are initialized in the database with:
- firstname
- lastname
- email
- birthyear.

## Preferences
Every initial user in the database has some preferences, which can be used for item based recommendation when the user doesn't have ratings yet. Preferences are stored using the Bookmarks from Recombee. (https://docs.recombee.com/api.html#user-item-interactions) Preferences don't have an id, but a time stamp for identification.

## Ratings
Ratings can take floating point values between -1 and 1. Ratings are stored using the Ratings from Recombee. (https://docs.recombee.com/api.html#user-item-interactions) Ratings don't have an id, but a time stamp for identification.

## Reference:
- Recombee API (version 1.6.0), Available at: https://docs.recombee.com/api.html.
- ACtivitySearch v2 API, Available at: http://developer.active.com/docs/read/v2_Activity_API_Search.
- Zomato API, Available at: https://developers.zomato.com/api#headline1.