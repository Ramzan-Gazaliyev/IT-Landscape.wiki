# CI/CD
## Wat is CI/CD?
**CI** (Continuous Integration) / **CD** (Continuous Deployment):

### Continuous Integration:
- Is een ontwikkelingspraktijk waarbij ontwikkelaars regelmatig nieuwe code aan een gedeelde repository toevoegen. Elke keer dat er code wordt toegevoegd, wordt er automatisch een reeks tests uitgevoerd om ervoor te zorgen dat de nieuwe code geen bestaande functionaliteit verstoort. Het doel van CI is om frequente en consistente integratie van code te garanderen, waardoor teams snel en zonder conflicten kunnen samenwerken aan projecten.

### Continuous Deployment:
- Gaat een stap verdan dan CI en omvat het automatisch implementeren van elk successvolle code integratie naar de productieomgeving. Met CD wordt elke wijziging die door het CI-proces is gegaan, direct beschikbaar gemaakt voor gebruikers. Dit betekent dat nieuwe functies en updates snel en zonder handmatige tussenkomst aan de eindgebruikers worden geleverd.


## Voordelen van CI/CD

* **Snellere ontwikkelingscycli**
> Door regelmatige integratie en automatische implementatie kunnen teams sneller nieuwe functies en updates aan gebruikers leveren.

* **Minder fouten en bugs**
> Automatische tests verminderen de kans op fouten en helpen bij het snel identificeren van problemen.

* **Betere samenwerking**
> CI/CD bevordert samenwerking tussen teamleden door frequente en consistente integratie mogelijk te maken.

* **Betere softwarekwaliteit**
> Automatische tests en monitoring zorgen voor een hogere softwarekwaliteit en een betere gebruikerservaring.

##

## Het opzetten van CI/CD - stap 1
### Opzetting van de app
1. Navigeer naar deze website: https://github.com/docker/getting-started-app/tree/main en clone de repository in Visual Studio Code.
- Of als een alternatief kan u ook simpelweg deze commando in de terminal in Visual Studio Code typen.
> git clone https://github.com/docker/getting-started-app.git
2. Bekijk de inhoud van het cloned repository, u zou de volgende bestanden en submappen moeten zien:

![Screenshot 2025-05-31 013443](https://github.com/user-attachments/assets/76057d1d-f4e5-4978-9c1a-826f10b70973)

### Build de app's image
Om het image te kunnen bouwen, moet je een Dockerfile gebruiken. Een Dockerfile is gewoon een tekstbestand zonder bestandsextensie dat een script met instructies bevat. Docker gebruikt dit script om een container image te bouwen.

3. In de map **getting-started-app**, dezelfde locatie als het package.json bestand, maakt u een bestand aan met de naam Dockerfile met de volgende inhoud.

![Screenshot 2025-05-31 015316](https://github.com/user-attachments/assets/5c519887-43f6-4d71-b88c-c9f6a535ec35)

Deze Dockerfile begint met een **node:Its-alpine** base image, een lichtgewicht Linux image dat wordt geleverd met **Node.js** en de **Yarn package manager** voor geïnstalleerd. Het kopieert alle broncode naar het image, installeert de benodigde afhankelijkheden en start de applicatie op.

4. Bouw de image met de volgende commando's:

- Zorg ervoor dat u in de terminal in de getting-started-app pad bent. Vervang /path/to/getting-started-app door het pad naar uw getting-started-app locatie.

> cd /path/to/getting-started-app

Bouw de image
> docker build -t getting-started .

Het docker build commando gebruikt de Dockerfile om een nieuwe image te bouwen. Je hebt misschien gemerkt dat Docker veel "lagen" heeft gedownload. Dit komt omdat u de builder hebt geïnstrueerd dat u wilde starten vanaf het **node:Its-alpine** image. Maar omdat u dat niet op je machine had, moest Docker het image downloaden.

Nadat Docker het image heeft gedownload, kopiëren de instructies uit het Dockerbestand uw applicatie en gebruiken ze Yarn om de afhankelijkheden van uw applicatie te installeren. de CMD richtlijn specificeert het standaard commando dat moet worden uitgevoerd bij het starten van een container vanaf dit image.

Met de vlag **-t** kan je uw image een label geven. Zie dit als een menselijk leesbare naam voor de uiteindelijke image. Omdat u de image **getting-started** hebt genoemd, kan u naar die image verwijzen als u een container draait.

De **.** aan het einde van het docker build commando vertelt Docker dat het moet zoeken naar het Dockerbestand in de huidige map.

### Start uw app container
Nu u een image hebt, kan u de applicatie draaien in een container met het commando docker run

5. Voer uw container uit met het commando docker run en geef de naam op van de image die u zojuist hebt aangemaakt.
> docker run -d -p 127.0.0.1:3000:3000 getting-started

Als u naar uw container wilt gaan kijken, kan u deze commando uitvoeren in de terminal
> docker ps

![Screenshot 2025-05-31 021035](https://github.com/user-attachments/assets/91e727c8-8e62-4f9d-8a0d-45a2b8d2a722)

Na een paar seconden, open uw browser op naar http://localhost:3000/. 
- Je zou uw app moeten zien.

![Screenshot 2025-05-31 021435](https://github.com/user-attachments/assets/6f757ad3-3e7d-4470-8c4d-47f8ac3fbd61)
##
## Het opzetten van CI/CD - stap 2
### CI/CD pipeline maken
Ga naar **Github** -> **uw repository** en daarna naar **Actions**, u maakt een nieuwe action aan, normaal gezien is dat een YAML bestand.

De inhoud ziet er zo uit:

```
#
name: Create and publish a Docker image

# Configures this workflow to run every time a change is pushed to the branch called `release`.
on:
  push:
    branches: ['main']

# Defines two custom environment variables for the workflow. These are used for the Container registry domain, and a name for the Docker image that this workflow builds.
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# There is a single job in this workflow. It's configured to run on the latest available version of Ubuntu.
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Sets the permissions granted to the `GITHUB_TOKEN` for the actions in this job.
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
      #
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      # Uses the `docker/login-action` action to log in to the Container registry registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # This step uses [docker/metadata-action](https://github.com/docker/metadata-action#about) to extract tags and labels that will be applied to the specified image. The `id` "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # This step uses the `docker/build-push-action` action to build the image, based on your repository's `Dockerfile`. If the build succeeds, it pushes the image to GitHub Packages.
      # It uses the `context` parameter to define the build's context as the set of files located in the specified path. For more information, see [Usage](https://github.com/docker/build-push-action#usage) in the README of the `docker/build-push-action` repository.
      # It uses the `tags` and `labels` parameters to tag and label the image with the output from the "meta" step.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: ./getting-started-app
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      
      # This step generates an artifact attestation for the image, which is an unforgeable statement about where and how it was built. It increases supply chain security for people who consume the image. For more information, see [Using artifact attestations to establish provenance for builds](/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds).
      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v2
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```
## Pipeline test
Wijzig een bestand in uw map (bijvoorbeeld README.md), commit en push de wijziging naar de **main** branch. De pipeline wordt automatisch gestart omdat er een wijziging is gebeurt in uw map. 
En maakt het een nieuwe image in **uw repository** -> **Packages**.

## Resultaat
### Pipeline:
![Screenshot 2025-05-31 024530](https://github.com/user-attachments/assets/1c29041a-7e20-4612-b4e2-67c70494b5f4)

### Package:
![Screenshot 2025-05-31 025322](https://github.com/user-attachments/assets/127e7c03-a186-4cd6-8257-35dec150e7f9)

