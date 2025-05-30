# MongoDB
## Wat is MongoDB?
MongoDB is een open-source document georiënteerde NoSQL-database en is geschreven in C++. Gebruikers kunnen opslaan met behulp van het documentmodel. 

Het documentmodel is een term die wordt gebruikt om een database te beschrijven waarin gegevens voornamelijk worden opgeslagen in documenten en verzamelingen. De gegevens die in documenten worden opgeslagen, worden meestal opgeslagen in hiërarchische structuren zoals: JSON, BSON en YAML.


## Voordelen NoSQL-database
NoSQL biedt meer vrijheid, snelheid en flexibiliteit om zowel schema's als query's aan te passen aan gegevensvereisten, zijn schaalbaarder en hebben superieure prestaties.

### Schaalbaarheid
- NoSQL is ontworpen met schaalbaarheid als prioriteit. NoSQL kan een uitstekende keuze zijn voor enorme datasets die over meerdere servers en locaties gedistribbueerd moeten worden

### Flexibiliteit
- In tegenstelling tot een relationele database hebben NoSQL databases geen schema nodig. Dit betekent dat NoSQL ongestructureerde of half gestructureerde gegevens in verschillende formaten kan verwerken.

### Goede ervaring
- NoSQL vereist minder organisatie en laat ontwikkelaars dus meer focussen op het gebruik van de gegevens dan op het uitzoeken hoe ze die moeten opslaan.

## Toepassingen MongoDB
### 1. Real Time Analytics
> Door MongoDB kunnen bedrijven alle gegevens ter plekke analyseren en in realtime inzichten leveren. Dat geeft organisaties nieuwe mogelijkheden waaronder:

* Het vastleggen van alle soorten streaming of batchgegevens zonder overmatige datamapping.
* Gegevens eenvoudig en intuïtief analyseren met een ingebouwd aggregatieraamwerk.
* Snel en eenvoudig inzichten in gegevens leveren op schaal.
### 2. IoT (Internet of Things)
> Versnel de levering en vereenvoudig de werking van IoT-toepassingen. Het moderne, multi-cloud databaseplatform van MongoDB ondersteunt de volledige levenscyclus van IoT-gegevens, van opname, opslag, quer's, real-time analyse en visualisatie tot online archivering.

## Installatie MongoBD (Docker)

1. Maak een nieuwe map aan
> ![Screenshot 2025-05-30 134129](https://github.com/user-attachments/assets/db76e469-5abe-4b8c-864c-7af9dab474dd)
2. Open uw Visual Studio Code, en open het aangemaakte map
- maak nieuwe file aan 'docker-compose.yml'
> ![Screenshot 2025-05-30 150756](https://github.com/user-attachments/assets/8e0b76f7-d384-48e6-be4e-139e7f0dacfd)
3. Open Docker Desktop, open de terminal en navigeer naar de pad waar u de map heb aangemaakt
- En als u in de pad zit van uw map:

> typt u "docker-compose up -d" in terminal

> ![Screenshot 2025-05-30 135648](https://github.com/user-attachments/assets/48613f62-84ec-4f8e-9907-faa85ea7d5a7)
4. Als de container gestart is, gaat u naar dit URL http://localhost:8081/
> ![Screenshot 2025-05-30 142732](https://github.com/user-attachments/assets/65bd0ed3-f874-4ba5-8fd9-349b09ff3cb8)
- Nu kan u allerlei informatie bekijken: admin, config, local, server status, databases aanmaken en veel meer.

## Docker commando's voor MongoDB
### 1. docker ps
> Bekijk uw actief bezige containers

### 2. docker logs mongodb
> Logs van MongoDB

### 3. docker restart mongodb
> MongoDB wordt herstart

### 4. docker stop mongodb
> MongoDB wordt gestopt
##

# Beheer
## Basisbeheeracties MongoDB

## Back-ups maken
1. mongodump
- docker exec <mongodb container> sh -c 'mongodump --archive' > db.dump
2. mongorestore
- docker exec -i <mongodb container> sh -c 'mongorestore --archive' < db.dump

## Schaalbaarheid

Er zijn verschillende manieren van schalen:

### Wat is database schaalbaarheid?
Database schaalbaarheid is de mogelijkheid om de capaciteit van systeelbronnen uit te breiden of in te krimpen om het veranderende gebruik van je applicatie te ondersteunen. Dit kan zowel betrekking hebben op toenemend als afnemend gebruik van de applicatie. Toenemend gebruik van je applicatie brengt drie grote uitdagingen met zich mee voor je databaseserver:

* CPU en/of het geheugen raken overbelast, en de databaseserver kan niet reageren op alle verzoeken of kan dit niet binnen een redelijke tijd doen.

* Uw databaseserver heeft te weinig opslagruimte en kan dus niet alle gegevens opslaan

* De netwerkinterface is overbelast en kan niet al het netwerkverkeer aan.

### Wat is horizontaal en verticaal schalen?

Verticaal schalen:
- Verwijst naar het vergoten van de verwerkingskracht van een enkele server of cluster. Zowel relationele als niet-relationele databases kunnen opschalen, maar uiteindelijk zal er limiet zijn in termen van maximale verwerkingskracht en doorvoer.

Horizontaal schalen:
- Ook bekend als scale-out, verwijst naar het inschakelen van extra nodes om de belasting te delen.

MongoDB Atlas maakt het eenvoudig om naar behoefte verticaal of horizontaal te schalen. Je kunt zelfs automatisch schalen inschakelen, zodat je beschikbare bronnen altijd voldoen aan je behoeftes


### Docker volumes (persistente opslag)
Docker volumes zijn persistente gegevensopslagplaatsen voor containers, aangemaakt en beheerd door Docker. Je kunt een volume expliciet aanmaken met het docker volume create commando, of Docker kan een volume aanmaken tijdens het aanmaken van een container of service.
> docker volume create

### Wanneer volumes gebruiken
Volumes zijn een goede keuze voor de volgende use cases:

* Volumes zijn gemakkelijker te back-uppen of migreren dan bind mounts.
* Je kan volumes beheren met Docker CLI commando's of de Docker API.
* Volumes werken op zowel Linux als Windows containers.
* Volumes kunnen veiliger gedeeld worden tussen meerdere containers.
* De inhoud van nieuwe volumes kan vooraf ingevuld worden door een container of build
* Wanneer uw toepassing een krachtige I/O vereist.






