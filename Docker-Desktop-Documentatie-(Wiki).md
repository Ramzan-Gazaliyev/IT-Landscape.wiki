# Docker

## Wat is Docker?
Docker is een open-source softwareplatform waarmee je snel applicaties kunt bouwen, testen en implementeren. Docker verpakt software in gestandaardiseerde eenheden, containers genaamd, die alles bevatten wat de software nodig heeft om te draaien, inclusief bibliotheken, systeemtools, code en runtime.

## Waarom Docker gebruiken?
Docker wordt gebruikt om softwarepakketten uit te voeren die "Containers" worden genoemd.

### Containers
Containers zijn geïsoleerd van elkaar door middel van containervirtualisatie, en bundelen hun eigen applicaties, tools, bibliotheken en configuratiebestanden. Ze kunnen met elkaar communiceren via gedefinieerde kanalen. All containers worden uitgevoerd door enkel een kernel van het besturingssyteem en zijn dus lichter dan virtuele machines.

Containers worden gemaakt van "Images" die hun precieze inhoud specificeren. Images worden vaak gemaakt door standaard images te combineren en te wijzigen die zijn gedownload van openbare archieven.

### Kernel
Een kernel oftewel core is het centrale deel van een besturingssysteem.

### Geschiedenis 
dotCloud Inc werdt opgericht door Kamel Founadi, Solomon Hykes en Sebastien Pahl tijdens de "Y Combinator Summer" 2010 startup incubator groep en gelanceerd in 2011, en omgedoopt in Docker Inc in 2013.

De startup was ook een van de 12 startups in Frankrijk als een intern project binnen dotCloud Inc, een platform-as-a-service bedrijf.

Docker debuteerde voor het eerst publiek in Santa Clara tijdens PyCon in 2013. In maart 2013 werd het vrijgegeven als open-source.
Op dat moment gebruikte het LXC als standaarduitvoeringsomgeving. Een jaar later, met de release van versie 0.9, verving Docker LXC door zijn eigen component, libcontainer. Die was geschreven in het programmeertaal Go.

In 2017 creëerde Docker een project genaamd Moby-Project voor open onderzoek en verdere ontwikkelingen.

##
### Installatie
> 1 - Ga naar https://www.docker.com/

> 2 - Druk op het knop "Download Docker Desktop"
1. Installeer voor uw respectievelijke versie van uw besturingssysteem:

- Windows
- Mac
- Linux

![Screenshot 2025-05-28 133012](https://github.com/user-attachments/assets/0a6e2c3b-5a60-40ac-8a33-ef16c3d87ea6)


> 3 - Installeer en herstart indien nodig

> 4 - Open Docker Desktop

***

# Basiscommando’s 
## Essentiële commando's
> docker --version
- Toont de huidige versie van Docker

![Screenshot 2025-05-28 141453](https://github.com/user-attachments/assets/ea5d9338-1f93-4e07-84cb-628254154b98)

> docker run
- Start een nieuwe container

![Screenshot 2025-05-28 143339](https://github.com/user-attachments/assets/98e0b648-971a-4b43-ba46-31c4fa83ff13)

> docker ps
- Toont uw actief bezige containers

![Screenshot 2025-05-28 142250](https://github.com/user-attachments/assets/efab7e46-e9a6-4a1e-9156-d7c7d9cc8223)

> docker images
- Toont uw afbeeldingen die opgeslagen zijn.

![Screenshot 2025-05-28 143535](https://github.com/user-attachments/assets/5aeebe00-4a6a-4f66-bb9d-00464ddc8fd7)

> docker pull
- Wordt gebruikt om Docker-images te installeren van een register, zoals Docker Hub of u eigen register.

![Screenshot 2025-05-28 143717](https://github.com/user-attachments/assets/6ea46a2e-a628-4737-ab36-032a8aaf7e1c)

> docker build
- Wordt gebruikt om een Docker Image te maken van een Dockerfile.



> docker stop
- Stopt een actieve container.

![Screenshot 2025-05-28 145048](https://github.com/user-attachments/assets/942c43ab-99eb-4a8e-9781-ab99f26dca0c)

> docker rm
- Wordt gebruikt om een container te verwijderen.

![Screenshot 2025-05-28 145639](https://github.com/user-attachments/assets/aac406c5-a393-4c45-ae08-b62737cb562a)

> docker rmi
- Wordt gebruikt om een Docker Image te verwijderen.

![Screenshot 2025-05-28 145540](https://github.com/user-attachments/assets/aa0c947a-3a7e-4cfa-879d-1be43ebaee5c)
***

# Dockerfile
### Wat is Dockerfile?
Een Dockerfile is een tekstbestand met instructies voor het bouwen van je broncode. De Dockerfile-instructiesyntaxis wordt gedefinieerd door de specificatiereferentie in de Dockerfile-referentie. Definieert een basis voor je image. Voert alle opdrachten uit in een nieuwe laag bovenop de huidige image en commit het resultaat.

![Screenshot 2025-05-28 152119](https://github.com/user-attachments/assets/50edad5b-55f0-48c7-ae6b-a32b39c077e4)

> FROM: (image) - Specificieert de basisimage die de build zal uitbreiden.

> WORKDIR: (path) - Specificieert de "werkmap" of het pad in de image waar bestanden worden gekopieerd en commando's worden uitgevoerd.

> COPY: (host-path), <image-path> - Vertelt de bouwer om bestanden van de host te kopiëren en ze in de container image te zetten.

> RUN: (command) - Vertelt de bouwer om het opgegeven commando uit te voeren.

> EXPOSE: (port-number) - Stelt een configuratie in op de image die een poort aangeeft die de image wil blootstellen

> USER: (user-or-uid) - Stelt de standaard gebruiker in voor alle volgende instructies.

> CMD: ("command","arg1") - Stelt het standaardcommando in dat een container met deze image zal uitvoeren.

# Docker Compose
### Wat is Docker Compose?
Docker Compose is een hulpprogramma voor het definiëren en uitvoeren van Docker-applicaties met meerdere containers. Het gebruikt YAML-bestanden om de services van de applicatie te configureren en voert het creatie- en opstartproces van alle containers uit met één enkel commando.


Met het Docker Compose CLI-hulpprogramma kunnen gebruikers commando's uitvoeren op meerdere containers tegelijk, bijvoorbeeld: images bouwen, containers schalen, gestopte containers uitvoeren en nog veel meer...

Commando's met betrekking tot beeldmanipulatie of gebruikersinteractieve opties zijn niet relevant in Docker Compose omdat ze zich richten op één container. 

Het Docker Compose.yml bestand wordt gebruikt om de services van een applicatie te definiëren en bevat verschillende configuratieopties. De build-optie definieert bijvoorbeeld configuratieopties zoals het Dockerfile-pad, met de command optie kan men standaard Docker commando's overschrijven, en veel meer. 


De eerste publieke betaversie van Docker Compose werd uitgebracht op 21 december 2013. De afgemaakte versie werd beschikbaar gemaakt op 16 oktober 2014.


## Docker Compose voorbeeld
![Screenshot 2025-05-28 155206](https://github.com/user-attachments/assets/40d35667-8823-4235-a8bf-a8793e1f5576)

In dit voorbeeld wordt WordPress uitgevoerd in een geïsoleerde omgeving, gebouwd met Docker-containers. Maak om te beginnen een lege map aan en geef die een naam. Nadat je die map hebt geopend, maak je een docker-compose.yml bestand aan.

Dit bestand start de WordPress blog en een aparte MySql instantie met een volume voor data persistance.



