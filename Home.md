#Welcome to the Coffee-Finder-360 wiki!

Welcome to the wiki for the Coffee Finder 360 app development team. We are commited to the developmennt of a high quality sample application based on Java/Postgreql.


Our team will offer a website for coffee shop reviews. We plan to include searching by name, physical location, coordinate location, vicinity, and a general name search. We also plan to include a review system that incorporates food quality, beverage quality, and value. This review system will be searchable as well by a few different methods. 

##Group Members

Calvin Gunther

Clayton Blair

Athena Castillo

Zach Wingo

##Coffee Finder 360 Application
[Users Deployment Link](https://safe-sea-61961.herokuapp.com/tcss360/users)  
[Shops Deployment Link](https://safe-sea-61961.herokuapp.com/tcss360/shops)  
[Reviews Deployment Link](https://safe-sea-61961.herokuapp.com/tcss360/reviews)

##Available Service Endpoints
###\**Shops Service**

Create: [Create Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/create_shop.sh)    
Test data object: [metro.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/metro.json)

Update: [Update Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/update_shop.sh)   
Test data object: [boogy_update.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/boogy_update.json)


Delete: [Delete Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/delete_shop.sh)  
Test data Object: [metro_delete.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/metro_delete.json)

###\**User Service**

Create: [Create Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/create_user.sh)  
Test data object: [mark.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/mark.json)


Read: [Read Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/get_users.sh)


Update: [Update Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/update_user.sh)  
Test data object: [fred_update.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/fred_update.json)


Delete:[Delete Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/delete_user.sh)  
Test data Object: [fred_delete.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/fred_delete.json)


###\**Review Service**
Create: [Create Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/create_review.sh)    
Test data object: [metro.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/review_ex.json)

Update: [Update Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/update_review.sh)  
Test data object: [boogy_update.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/review_ex_update.json)


Delete: [Delete Test Script](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/delete_review.sh)
Test data object: [boogy_update.json](https://github.com/NomBytes/Coffee-Finder-360/blob/master/src/scripts/review_ex_delete.json)

##Pivotal Tracker Project Management

https://www.pivotaltracker.com/n/projects/1959729


##Showcase Feature Description
The user will have the ability to not only search by name and several different variations on location, but they will also be able to search by latitude and longitude.

##Public API

Status: Finished

Definition: A public API used to retrieve coffee shop data.

Endpoint: /api/shops

Format:JSON

    {

     name: string

     city: string

     state: string

     zip: long

     phone: long

     openTime: int (0-2400)

     closeTime: int (0-2400)

     description: string

    }


##Meeting Minutes
##First meeting
2 hours- went over phase 1 requirements, set up Pivotal Tracker, divided subtasks to different group members.
 
Set up some different tasks on Pivotal Tracker. 

Set up a Google Doc 

##Second Meeting
2 hours- continued working on phase 1, added more tasks to Pivotal Tracker, went over existing code.

Divided remaining subtasks.

Finished up phase 1.

##Third Meeting
3 hours- made UML diagram for tasks. 

Decided on remaining tasks and who would accomplish them.

Added showcase feature

Updated Pivotal Tracker with progress

Went over how to use different services

Split Model class

##Fourth Meeting
3 hours- Finished api and html pages

Functionality of CRUD Operations complete on User, Shop, and Review Classes in pages

Tested CRUD operations in all 3 classes
