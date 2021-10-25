#  Authentication and Login
* Goal : Authenticate and Login
* Worktime : 6 weeks

## 1. Getting Started

Start by running these commands: <br/>
<code>./gradlew build</code> <br/>
<code>docker-compose build</code> <br/>
<code>docker-compose up -d</code> <br/>

Testing urls:
<br/> http://localhost:8080/users/
<br/> http://localhost:8080/users/1
<br/> http://localhost:8080/api/gateway/users 
<br/> http://localhost:8080/api/gateway/users/1

```zsh
apk add curl
apk add jq

//auth
http://localhost:8080/users/-1
curl http://localhost:8080/users/1 == /get
curl http://localhost:8080/users == /getAll
curl -X POST http://localhost:8080/users -H 'Content-Type: application/json' -d '{"username":"jaylapuck","password":"Cyberlife24$","email":"wons1941@gmail.com"}'
curl -X POST http://localhost:8080/users -H 'Content-Type: application/json' -d '{"username":"trilikin","password":"Cyberlife24$","email":"jes123@gmail.com"}'
curl -X POST http://localhost:8080/users -H 'Content-Type: application/json' -d '{"username":"json","password":"Cyberlife24$","email":"kaoal@gmail.com"}'
curl -X PUT http://localhost:8080/users/1 -H 'Content-Type: application/json' -d '{"username":"jaylapuckUpdated","password":"Cyberlife24$","email":"kaoal@gmail.com"}'

// API
curl http://localhost:8080/api/gateway/users 
curl http://localhost:8080/api/gateway/users/1
curl -X DELETE http://localhost:8080/api/gateway/users/1
curl -X PUT http://localhost:8080/api/gateway/users/1 -H 'Content-Type: application/json' -d '{"username":"jaylapuckUpd","password":"Cyberlife23$","email":"kaoal@gmail.com"}}'
curl -X POST http://localhost:8080/api/gateway/users -H 'Content-Type: application/json' -d '{"username":"jaylapuckUpdated","password":"Cyberlife24$","email":"kaoal@gmail.com"}'
curl http://localhost:8080/users/verification/<JWT>

```
## 2. Implementations
<ul>
<h3> Authentication: </h3>
<li> Registration </li>
<li> Login </li>
<li> Reset Password </li>
</ul>

<a href="https://ibb.co/56C7jP1"><img src="https://i.ibb.co/9NBM47p/signup.png" alt="signup" border="0"></a>

## 3. Technology Used
### <br/> JWT/JWS
JSON Web Token is a way of representing claims which are name-value pairs into a JSON object. JSON Web Signature is a mechanism for transferring JWT payload between two parties with guarantee for Integrity.
### <br/> BCrypt
BCrypt was used for password encryption.
### <br/> Spring Security
Built into Spring, Spring Security was used for the registration and login. 
### <br/> Retrofit 2
Retrofit turns your HTTP API into a Java interface. It allows to make a synchronous or asynchronous HTTP request to the remote webserver.

<a href="https://ibb.co/w4BMRPc"><img src="https://i.ibb.co/rHF4mzd/users.png" alt="users" border="0"></a>
<a href="https://ibb.co/cYrvnqR"><img src="https://i.ibb.co/J3sdJZ8/admins.png" alt="admins" border="0"></a>
<a href="https://ibb.co/qJ4xwKG"><img src="https://i.ibb.co/Y0KbGm9/info.png" alt="info" border="0"></a>


