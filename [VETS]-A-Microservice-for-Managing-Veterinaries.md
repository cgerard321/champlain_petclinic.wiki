#  Vet Service
* Goal : Manage vet information inside the PetClinic web application (crud and extra features)
* Worktime : 6 weeks

## 1. Getting Started

Start by running these commands: <br/>
<code>./gradlew build</code> <br/>
<code>docker-compose build</code> <br/>
<code>docker-compose up -d</code> <br/>
For only testing our vet service implementation in the front-end: <br/>
<code>./gradlew build</code> <br/>
<code>docker-compose build api-gateway</code> <br/>
<code>docker-compose up -d api-gateway</code> <br/>
<code>docker-compose build vets</code> <br/>
<code>docker-compose up -d vets</code> <br/>

## 2. Testing urls (UI)
### Get all vets page
<br/> http://localhost:8080/#!/vets/:<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901903756994674808/unknown.png?width=1865&height=910" alt="Get all vets page" width="1000"/>
### Get specific vet detail page
<br/> http://localhost:8080/#!/vets/details/{vetId}:
<img src="https://media.discordapp.net/attachments/765325264250339401/901904900810760192/unknown.png?width=1865&height=910" alt="Get vet details page" width="1000"/>
### Add vet page
<br/> http://localhost:8080/#!/vets/new:
<img src="https://media.discordapp.net/attachments/765325264250339401/901903595530764328/unknown.png?width=1857&height=910" alt="Add vet page" width="1000"/>
### Edit vet page
<br/> http://localhost:8080/#!/vets/{vetId}/edit
<img src="https://media.discordapp.net/attachments/885906231796068363/901905382249746452/unknown.png?width=1845&height=910" alt="Edit vet page" width="1000"/>
## 3. Implementations (service endpoints)
<h3>All service endpoints:<h3>
<img src="https://media.discordapp.net/attachments/765325264250339401/901907577439420496/unknown.png?width=1440&height=495" width="1000"/>
<ul>
<h3> Vets Methods: </h3>
<li> Get all Vets <b>(GET)</b></li>
http://localhost:8080/#!/vets<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901910084169400330/unknown.png?width=1228&height=676" width="1000"/>
<li> Create Vet <b>(POST)</b></li>
http://localhost:8080/#!/vets<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901910418077909032/unknown.png?width=796&height=676"/>
<li> Get Vet <b>(GET)</b></li>
http://localhost:8080/#!/vets/{vetId}<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901911081038016532/unknown.png?width=1086&height=676" width="1000"/>
<li> Update Vet <b>(PUT)</b></li>
http://localhost:8080/#!/vets/{vetId}<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901911414426468392/unknown.png?width=710&height=676" width="1000"/>
<li> Delete Vet <b>(DELETE)</b></li>
http://localhost:8080/#!/vets/{vetId}<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901911560174329946/unknown.png?width=1440&height=482" width="1000"/>
<li> Disable a Vet <b>(PUT)</b></li>
http://localhost:8080/#!/vets/{vetId}/disableVet<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901911738306424902/unknown.png?width=713&height=676" width="1000"/>
<li> Enable a Vet <b>(PUT)</b></li>
http://localhost:8080/#!/vets/{vetId}/enableVet<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901911869541982208/unknown.png?width=713&height=676" width="1000"/>
<li> Get disabled vets <b>(GET)</b></li>
http://localhost:8080/#!/vets/disableVet<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901912017311527033/unknown.png?width=1240&height=676" width="1000"/>
<li> Get enabled vets <b>(GET)</b></li>
http://localhost:8080/#!/vets/enableVet<br/>
<img src="https://media.discordapp.net/attachments/765325264250339401/901912175323533452/unknown.png?width=1242&height=676" width="1000"/>
</ul>

