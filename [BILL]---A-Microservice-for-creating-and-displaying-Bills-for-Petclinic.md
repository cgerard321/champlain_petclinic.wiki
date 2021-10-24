# Billing Microservice

## What is the billing microservice?

* Bill is all about the creation, deletion and retrieval of any bills for Petclinic. The purpose is to allow certain other microservices a way to allow customers to see what payments they have made/need to be made.

## Why is it in the project?

* The reason why this microservice exists is that it simply is an essential component that many businesses use to better gauge how they're endeavors are fairing and to allow their customers an essential quality of life improvement. By streamlining the process, customers are more inclined to visit the site regularly as it would act as the one-stop shop to manage their business affairs related to the clinic.

## How does it integrate with the rest of the microservices?

* The billing service is meant to be used along with the Auth & Vise microservices.

### Auth

* In order to make sure a customer only sees what they should see, the bill service is meant to use information passed by the Auth service to filter out any bills that does not belong to them. This prevents a customer from seeing sensitive information or accidently deleting a bill that isn't theirs

### Vise

* Lastly Bill service is linked with the Vise service by way of allowing a to provide a customer to create a new bill by calling our service. This is meant to be like this since it realistically makes no sense to have a client generate their own bill through say the history page.

## 1. Getting started

1. build up the project
    * If running on git bash, go to where the root directory of where `champlain_petclinic` resides and run `./gradlew build`
2. create a docker container
    * In the same root folder, run `docker-compose build; docker-compose up -d`
3. Access the container through localhost
    * Use the URL "http://localhost:8080/"
    > ![Default localhost URL](https://media.discordapp.net/attachments/887047711667404871/901646811687714836/localhost_image.png?width=157&height=36)
    * This should bring you to a login page
    > ![Login Page](https://media.discordapp.net/attachments/887047711667404871/901646935226728488/unknown.png?width=720&height=363)
4. Enter the info to login and navigate to the bills tab and click the bills link
    * ![Bills link](https://cdn.discordapp.com/attachments/887047711667404871/901646837159710751/unknown.png)

## 2. Functionalities

* Get a view of all the bills for a customer
* Create a bill when registering a new visit
* Delete a bill for when it has been payed