# Visits Microservice
**Purpose:** A service dedicated to the management and creation of visits.

**Managed by:** Lovepreet Bains, Brandon Thorng, Andrian Zberea, Adam Mihajlovic, Jean-Christophe Benoit, Nicolas Espitalier

**Worktime:** 6 weeks

***

## What is the purpose of the Visits service?
The goal of the visits service is to manage the entire aspect of visits in the PetClinic.

Each pet in the PetClinic is able to have visits assigned, edited or removed from the pet.

**Features of our service include...**
* Adding a new visit
* Deleting an existing visit
* Cancelling an existing visit
* Updating an existing visit
* Viewing existing visits

All of these features are easily accessible through our Add Visit form.

## Definition of done for our service
The criteria for our service to be considered complete are as follows...
* Our service and our form are able to perform all features mentioned above
* The API is able to properly receive requests related to our service
* Errors are handled gracefully
* Requests to our service are handled
* Our service is secured through the use of DTOs
* Our service has full code-coverage
* Our wiki covers the usage of all our features

## Implementation
The Visit service is built on a three-tier micro service architecture using Gradle, SpringBoot and MySQL and it is deployable on Docker.

The main way that our service is used is through the Visit form hosted on the API where you will be able to perform numerous visit-related actions on a specific pet.


The visits are served to other services with the use of DTOs that omit the database ID of a visit and instead opts for a Public Business ID, ensuring that we are safely and securely sending out a visit's information without exposing vital information like the visit's database row.

Unit testing is done and ensured with the use of Jacoco, JUnit 5, Mockito, and Hamcrest libraries. End-to-end testing is accomplished through the use of Selenium.

## Finding the Selenium Tests
The tests for the VISE service can be found at https://github.com/cgerard321/champlain_petclinic_selenium
using the path **champlain_petclinic_selenium/src/test/java/com/petclinic/selenium/seleniumtest/visit/**

In there are included tests for deleting,creating, cancelling as well as for the calendar UI itself. 


Note: For the tests to be run, our service must be built.

## Dependencies
### Required
* API-Gateway service
* Customer service
* Authentication service

### Optional
* Billing service

As the Visits service involves customer's and visits for their pets our main dependency is on the Customer service. The API service is necessary to access our form and to properly send and receive HTTP requests. Authentication service is necessary to log into the website.

While not necessary, creating a visit also entails creating a corresponding bill for a visit, if you wish to observe this feature, the Billing service must be running.

## Swagger
To view the full list of possible API requests, please navigate to `http://localhost:8080/swagger-ui/#/`, otherwise here are all our possible requests from API.

![](https://cdn.discordapp.com/attachments/773692810649927690/901897770670100561/unknown.png)

For our service's requests specifically, please navigate to `localhost:7001/swagger-ui/#` when running the in-memory version.

![](https://cdn.discordapp.com/attachments/773692810649927690/901900639582433411/unknown.png)

# Navigating to our form
If you are accessing the page from the Docker container please use `localhost:8080` to navigate to the homepage

If it is from the in-memory then please use `localhost:7000` instead
### 1. Homepage to Owners
From the navigation bar at the top, select Owners > Owners to navigate to the Owners page

![](https://cdn.discordapp.com/attachments/773692810649927690/901882569782603827/unknown.png)
### 2. Owner's to specific owner
Once here, please select any owner

![](https://cdn.discordapp.com/attachments/773692810649927690/901883205739745411/unknown.png)
### 3. Add Visit on owner's pet
Then, select the Add Visit button under any of the owner's pets

![](https://cdn.discordapp.com/attachments/773692810649927690/901883472682033172/unknown.png)
### 4. Visit Form reached
Congratulations! You have now made it to our form

![](https://cdn.discordapp.com/attachments/773692810649927690/901884412461989898/unknown.png)

# Form features
As mentioned above, the form supports adding a visit, changing its cancellation status, deleting a visit and updating a visit.

## Extra features
### Notifications
An extra feature of the form is the Notification area. Once an action is performed, a notification will appear based on whether the action succeeded or not.

![](https://cdn.discordapp.com/attachments/773692810649927690/901892511436537926/unknown.png)
### Sorting table by column headers
An extra feature of the form is clickable column header's to sort the previous or upcoming visits table

![](https://cdn.discordapp.com/attachments/773692810649927690/901896306975465513/unknown.png)

## Adding a new visit
To add a new visit, you will have to fill out each field on the form before proceeding.
### 1. Select a veterinarian
![](https://cdn.discordapp.com/attachments/773692810649927690/901888970491826206/unknown.png)
### 2. Select a visit type
![](https://cdn.discordapp.com/attachments/773692810649927690/901889082567843850/unknown.png)
### 3. Select a date (temporary)
![](https://cdn.discordapp.com/attachments/773692810649927690/901889335979286568/unknown.png)
### 4. Add a description
![](https://cdn.discordapp.com/attachments/773692810649927690/901889475557347328/unknown.png)
### 5. Click on Add New Visit
![](https://cdn.discordapp.com/attachments/773692810649927690/901889856811200553/unknown.png)
### 6. Confirm the action
![](https://cdn.discordapp.com/attachments/773692810649927690/901892716294725632/unknown.png)
### 7. The visit has now been added
![](https://cdn.discordapp.com/attachments/773692810649927690/901890247489634305/unknown.png)

## Editing a visit
Editing a visit is very easy and intuitive. Simply select 'Edit Visit' on the visit you wish to modify and submit the changed information.
### 1. Navigate to the Upcoming or Previous visits table
![](https://cdn.discordapp.com/attachments/773692810649927690/901893213273591899/unknown.png)
### 2. Select 'Edit Visit' on the visit you wish to update, the form above will be updated to represent the visit
![](https://cdn.discordapp.com/attachments/773692810649927690/901895611576631296/unknown.png)
### 3. Change the information about the visit and then click 'Update Visit'
![](https://cdn.discordapp.com/attachments/773692810649927690/901895497235701760/unknown.png)
### 4. Confirm the action
![](https://cdn.discordapp.com/attachments/773692810649927690/901895860105912370/unknown.png)
### 5. The visit is now updated
![](https://cdn.discordapp.com/attachments/773692810649927690/901895937352413244/unknown.png)

## Deleting an existing visit
Deleting a visit is very simple, simply locate the existing record in the table and select 'Delete visit'.
### 1. Navigate to the Upcoming or Previous visits table
![](https://cdn.discordapp.com/attachments/773692810649927690/901893213273591899/unknown.png)
### 2. Click 'Delete visit' on the visit that you want to delete
![](https://cdn.discordapp.com/attachments/773692810649927690/901893406291263529/unknown.png)
### 3. Confirm the action
![](https://cdn.discordapp.com/attachments/773692810649927690/901893559836356658/unknown.png)
### 4. The visit has now been deleted
![](https://cdn.discordapp.com/attachments/773692810649927690/901893789956841492/unknown.png)

## Cancelling/Reverting cancel on a visit
Cancelling a visit is very similar to deleting it, simply locate the existing record in the table and select 'Cancel' or 'Revert Cancel'.
### 1. Navigate to the Upcoming or Previous visits table
![](https://cdn.discordapp.com/attachments/773692810649927690/901893213273591899/unknown.png)
### 2. Select 'Cancel' on the visit you wish to cancel
![](https://cdn.discordapp.com/attachments/773692810649927690/901894329767972974/unknown.png)
### 3. Confirm the action
![](https://cdn.discordapp.com/attachments/773692810649927690/901894553601208340/unknown.png)
### 4. The visit has now been cancelled
![](https://cdn.discordapp.com/attachments/773692810649927690/901894616561893416/unknown.png)
