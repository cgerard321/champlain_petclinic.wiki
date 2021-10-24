#  Authentication and Login
* Goal : Authenticate and Login
* Worktime : 6 weeks

## 1. Getting Started

Start by running these commands: <br/>
<code>./gradlew build</code> <br/>
<code>docker-compose build</code> <br/>
<code>docker-compose up -d</code> <br/>

Testing urls:
<br/> http://localhost:8080/#!/owners/
<br/> http://localhost:8080/#!/owners/new
<br/> http://localhost:8080/#!/owners/details/#
<br/> http://localhost:8080/#!/owners/details/#/new-pet

## 2. Implementations
<ul>
<h3> Authentication: </h3>
<li> Registration </li>
<li> Login </li>
<li> Reset Password </li>
</ul>

<!-- <img src="" alt="" width="1000"/> -->

## 3. Technology Used
### <br/> JWT/JWS
<br/> JSON Web Token is a way of representing claims which are name-value pairs into a JSON object. JSON Web Signature is a mechanism for transferring JWT payload between two parties with guarantee for Integrity.
### <br/> BCrypt
<br/> BCrypt was used for password encryption.
### <br/> Spring Security
<br/> Built into Spring, Spring Security was used for the registration and login. 
### <br/> Retrofit 2
