# Inleiding tot Docker
Docker is een platform voor het ontwikkelen, verzenden en uitvoeren van applicaties binnen containers. Containers zijn lichtgewicht en draagbare virtuele omgevingen die alles bevatten wat een applicatie nodig heeft om te kunnen draaien, inclusief de benodigde code, runtime, bibliotheken, enzovoort. Docker biedt een eenvoudige manier om applicaties  in te pakken, waardoor ze consistent kunnen worden uitgevoerd op verschillende omgevingen, zoals ontwikkelingsmachines, testomgevingen en productieservers. Waarom gebruiken we docker? Docker wordt gebruikt omdat het helpt om applicaties overal hetzelfde te laten draaien, van de ontwikkelomgeving tot productie. Het is sneller en efficiënter dan virtuele machines en maakt het makkelijk om meerdere applicaties naast elkaar te draaien zonder problemen. Daarnaast kun je applicaties makkelijk schalen en beheren, wat het ideaal maakt voor moderne softwareontwikkeling.

## Belangrijkste concepten van Docker:
 ### Containers
Containers zijn geïsoleerde omgevingen waarin applicaties worden uitgevoerd met hun eigen resources, zoals CPU, geheugen en netwerkinterfaces. Ze zijn gebaseerd op containerimages en kunnen snel worden gestart, gestopt, verplaatst en gekopieerd.

###  Images
Een image is een lichtgewicht, stand-alone en uitvoerbare softwarepakket dat alles bevat wat nodig is om een bepaalde applicatie uit te voeren. Het bevat de code, runtime, bibliotheken, omgevingsvariabelen en configuratiebestanden die nodig zijn om een container te creëren.

###  Dockerfile
Is een tekstbestand waarin de instructies worden gespecificeerd om een Docker-image te bouwen. Het definieert de configuratie van de omgeving waarin de applicatie zal worden uitgevoerd.

###  Docker Hub
Docker Hub is een cloudgebaseerde repository waar Docker-images worden gehost en gedeeld. Het biedt een centrale locatie voor het vinden, delen en opslaan van Docker-images.
# Installatie-instructies
Docker installeren op Windows
Download Docker Desktop: Ga naar Docker Hub en download Docker Desktop voor Windows.
Installeer Docker Desktop: Dubbelklik op het gedownloade bestand en volg de installatie-instructies.
Start Docker: Na de installatie kunt u Docker Desktop starten vanuit het startmenu.
Docker installeren op macOS
Download Docker Desktop: Ga naar Docker Hub en download Docker Desktop voor macOS.
Installeer Docker Desktop: Open het gedownloade .dmg-bestand en sleep het Docker-pictogram naar de applicatiemap.
Start Docker: Na de installatie kunt u Docker starten vanuit de applicatiemap.
Docker installeren op Linux
Update je pakketlijst:
bash
Code kopiëren
sudo apt-get update
Installeer vereiste pakketten:
bash
Code kopiëren
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
Voeg de Docker GPG-sleutel toe:
bash
Code kopiëren
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
Voeg de Docker-repository toe:
bash
Code kopiëren
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
Installeer Docker:
bash
Code kopiëren
sudo apt-get update
sudo apt-get install docker-ce
Controleer de installatie:
bash
Code kopiëren
docker --version
# Basiscommando's

Start een nieuwe container vanuit een image:
`docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`
voorbeeld: `docker run hello-world`

docker build
Bouwt een Docker-image vanuit een Dockerfile:


`docker build [OPTIONS] PATH | URL | -`
voorbeeld: `docker build -t my-image .`


`docker ps`
Geeft een lijst van actieve containers:

`docker images`
Geeft een lijst van alle lokaal beschikbare Docker-images:

