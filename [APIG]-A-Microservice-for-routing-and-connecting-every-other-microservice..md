# What is the API-Gateway Microservice?
* Goal: Manage the API for the other microservices.
* Worktime: 6 weeks.

## 1. Getting Started
Start by running these commands:<br/>
`./gradlew build`<br/>
`docker-compose build`<br/>
`docker-compose up -d`<br/><br/>
For testing the composite, you may run the test_all.bash:<br/>
`./test_all.bash`<br/>

## 2. Some urls:
Get All Owners: `http://localhost:8080/api/gateway/owners`<br/>
Get owner by id: `http://localhost:80/api/gateway/owners/{id}`<br/>
Get pets with owner id: `http://localhost:80/api/gateway/owners/{id}/pets`<br/>
Get visits with pet id: 

## 3. Implementations
Please refer to the other microservices for the different methods.
