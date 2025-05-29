# CMS (WordPress)

## Waarom WordPress?
Ik koos voor WordPress omdat het meest bekende en gebruikte CMS is. WordPress in Docker biedt verschillende voordelen, waaronder een consistente ontwikkelomgeving en een eenvoudige implementatie. Het heeft ook een grote community die actief bezig is met het beter maken van WordPress.

### Consistente ontwikkelomgeving
- docker zorgt ervoor dat je WordPress omegeving, inclusief het besturingssysteem, PHP versie, database plugins, consistent is op alle ontwikkelmachines.
### Eenvoudige implementatie en schaling
- Docker vereenvoudigt de implementatie door je de mogelijkheid te geven om je WordPress applicatie en alle afhankelijkheden te verpakken in een container.
Deze container kan vervolgens eenvoudig worden ingezet op verschillende hostingsomgevingen of worden opgehaald om meer verkeer aan te kunnen.
### Betere samenwerking
- Met Docker kun je containers delen met je team, zodat iedereen met dezelfde, consistente omgeving werken.
### Efficiënte beheer van bronnen
- Docker containers zijn licht en efficiënt in het gebruik van bronnen, waardoor je meerdere WordPress websites op één server kan laten draaien. Omdat elk container geïsoleerd is en niet interfeert met het ander.
### Versiebeheer
- Dockerfiles en Docker Compose bestanden kunnen versiebeheer krijgen met systemen als GIT, waardoor het gemakkelijk wordt om veranderingen in je omgeving bij te houden en terug te keren naar de oudere versie.
### Migratie
- Docker maakt het eenvoudig om WordPress websites te migreren naar een nieuwe omgeving of cloud providers, door simpelweg de site te verpakken in een container en deze uit te rollen.

## Belangrijke concepten van WordPress

### Programmeertalen:
WordPress is normaal geschreven in PHP, een programmeertaal die is ontworpen voor websites. Het gebruikt ook MySQL databank om gegevens op te slaan en op te halen. Het gebruikt ook JavaScript voor functies, HTML en CSS worden ook gebruikt bij de ontwikkeling van WordPress websites.

### Editor - Gutenberg
Gutenberg is de codenaam voor de nieuwe blokgebaseerde editor die in WordPress 5 wordt geïntroduceerd. Het vervangt de klassieke WordPress editor die gebouwd was op TinyMCE.

Het is een belangrijke verandering in de manier waarop inhoud wordt gemaakt. Met Gutenberg kan je meerdere mediatypen toevoegen en de layout binnen de editor regelen met behulp van blokken.

### (populaire) Websites die WordPress gebruiken
* TechCrunch 
* Microsoft
* BBC America
* Nasa
* The Walt Disney Company
* ...
***

# Installatie WordPress
## WordPress opzetten via Docker

1. Maak een nieuwe map aan:
> bv: "wordpress-docker"

![Screenshot 2025-05-29 163536](https://github.com/user-attachments/assets/d13fca14-95dd-47d0-a159-08cbbdc4d701)

2. Open uw Visual Studio Code
>  Open het map die u hebt aangemaakt, en maak een nieuwe file aan genaamd "docker-compose.yml"

Zodat u een Docker Compose bestand hebt, en dan kan je dit later openen in uw Docker Desktop
![Screenshot 2025-05-29 164833](https://github.com/user-attachments/assets/87784c33-95af-43fd-9222-0f81b75460f5)

3. Open Docker Desktop
> Navigeer naar de locatie van uw map die u hebt aangemaakt, via de terminal

Bij mij ligt dat in Downloads folder

![Screenshot 2025-05-29 165434](https://github.com/user-attachments/assets/f070f0f0-3b73-4974-9d49-58efccdbaa8b)

4. Start uw container via terminal
> Type "docker compose up -d" en dan start uw container automatisch op

![Screenshot 2025-05-29 165950](https://github.com/user-attachments/assets/9e7f8d29-0ecf-40a0-ac5a-09ad71bc99c1)
![Screenshot 2025-05-29 165848](https://github.com/user-attachments/assets/8d39864a-80b4-4dba-8663-e034b06ec250)
Zoals u ziet, is mijn wordpress-docker container is actief bezig, en kan u naar uw WordPress website navigeren
> http://localhost:8000

## WordPress website
Na het openen van het link -> http://localhost:8000. Begeeft u zich op deze scherm.

Kies uw geschikte taal

![Screenshot 2025-05-29 171355](https://github.com/user-attachments/assets/5feabdb0-9313-4c73-8e6e-e036a84831e7)

Na het kiezen van uw taal, moet u allerlei informatie opgeven
* Titel website
* Gebruikersnaam
* Wachtwoord
* Uw e-mailadres

![Screenshot 2025-05-29 171529](https://github.com/user-attachments/assets/00fec80a-2b34-4bb2-9d78-d02361e2020c)

Na het invullen van uw informatie, drukt u op "WordPress installeren". 

![Screenshot 2025-05-29 171927](https://github.com/user-attachments/assets/436ee399-c9e1-48f0-a760-6ea3bf50eec6)

Na het aanmelden, is uw WordPress website klaar en draait het volledig. 

![Screenshot 2025-05-29 172208](https://github.com/user-attachments/assets/ab617ed7-9bcc-427d-9d7f-864c31455ba6)


### Hier is mijn eind resultaat van mijn CV in WordPress
![Screenshot 2025-05-29 172628](https://github.com/user-attachments/assets/647d10ea-f271-42a4-867d-930f6042571e)
##
## Problemen tijdens deze proces?
### Bronnen
- Docker Hub WordPress: (https://hub.docker.com/_/wordpress)
- Officiële WordPress: (https://wordpress.org/support)












