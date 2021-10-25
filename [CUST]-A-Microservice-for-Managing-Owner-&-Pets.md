#  Customer Service
* Goal : Manage owner and pet information inside the PetClinic
* Worktime : 6 weeks

## 1. Getting Started

Start by running these commands: <br/>
<code>./gradlew build</code> <br/>
<code>docker-compose build api-gateway</code> <br/>
<code>docker-compose up -d api-gateway</code> <br/>
<code>docker-compose build customers</code> <br/>
<code>docker-compose up -d customers</code> <br/>

## 2. Implementations
### Testing URLs:
http://localhost:8080/#!/owners - **GET ALL OWNERS**
<br/> <img alt="owners" src="https://imgur.com/JeainJK.png" height="420">
<br/><br/> http://localhost:8080/#!/owners/new - **CREATE OWNER**
<br/> <img alt="owners-new" src="https://imgur.com/KmnXqL4.png" height="420">
<br/><br/> http://localhost:8080/#!/owners/details/1 - **GET OWNER**
<br/> <img alt="owners-details" src="https://imgur.com/Ic9x1GW.png" height="420">
<br/><br/> http://localhost:8080/#!/owners/1/edit - **EDIT OWNER**
<br/> <img alt="owners-edit" src="https://imgur.com/UCN8Ic6.png" height="420">
<br/><br/> http://localhost:8080/#!/owners/1/delete - **DELETE OWNER**
<br/> <img alt="owners-delete" src="https://imgur.com/sfbSAdP.png" height="420">
<br/><br/> http://localhost:8080/#!/owners/1/pet/1 - **DELETE PET**
<br/> <img alt="pet-delete" src="https://imgur.com/jIUxRp6.png" height="420">
