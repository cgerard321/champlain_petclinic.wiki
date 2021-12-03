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
`http://locoalhost:80/api/gateway/owners`
`http://locoalhost:80/api/gateway/owners/{id}`
`http://locoalhost:80/api/gateway/owners/{id}/pets`
`http://locoalhost:80/api/gateway/owners/{id}/pets/visits`
`http://locoalhost:80/api/gateway/owners/{id}/pets/{id}/visits`
http://locoalhost:80/api/gateway/owners/{id}/pets

many more...

## 3. Implementations
Please refer to the other microservices for the different methods.
