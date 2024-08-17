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

## Installatie-instructies voor verschillende besturingssystemen 
### Docker installeren op Windows
1.  Download de installer van Docker Desktop voor [Windows](https://docs.docker.com/desktop/install/windows-install/)
2.  Een installeer de installer van Docker Desktop.
3.  Dubbelklik op Docker Desktop Installer.exe om de installatie te starten 
4.  Volg de instructies van de installatiewizard en autoriseer de installatie indien nodig.
4.  Selecteer dan close en start Docker Desktop vanuit het startmenu of bureaublad.




### Docker installeren op macOS
1. Download de installer van Docker Desktop voor [macOS](https://docs.docker.com/desktop/install/mac-install/)
2. Dubbelklik op Docker.dmg en sleep het Docker-pictogram naar de map "Applications".
3. Start Docker door dubbel te klikken op Docker.app in de map "Applications".
4. Accepteer de Docker Subscription Service Agreement om door te gaan.
5. Kies welke instellingen: Aanbevolen instellingen of Geavanceerde instellingen
6. Voltooi de installatie en voer je wachtwoord in als daarom wordt gevraagd.

### Docker installeren op Linux
1. Ga naar de link voor [Linux](https://docs.docker.com/desktop/install/linux-install/)
2. En volg de stappen die van toepassing zijn op jouw Linux-distributie.

### Bronnen voor hulp 
https://docs.docker.com/



## Basiscommando's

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

