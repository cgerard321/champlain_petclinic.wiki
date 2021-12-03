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

## 2. Testing urls
Getting in JSON Format
`http://locoalhost:80/api/gateway/owners`<br/>
`http://locoalhost:80/api/gateway/owners/{id}`<br/>
`http://locoalhost:80/api/gateway/owners/{id}/pets`<br/>
`http://locoalhost:80/api/gateway/owners/{id}/pets/visits`<br/>
`http://locoalhost:80/api/gateway/owners/{id}/pets/{id}/visits`<br/>
`http://locoalhost:80/api/gateway/owners/{id}/pets`<br/>

many more...

## 3. Implementations
Please refer to the other microservices for the different methods.
