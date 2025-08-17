# IT Landscapes Wiki 2025

## Docker
### Inleiding
- Docker is een open-source platform waarop men gemakkelijk containers kan opbouwen, delen en opstarten.
- Voordelen van Docker zijn:
1. Consistent en geïsoleerd: Elke container zijn volledig self-contained.
1. Efficiency: Docker containers zijn sneller om op te starten dan virtuele machines.
1. Scaling: gemakkelijk om meerdere containers te maken.
1. Portability: Docker containers kunnen op elk platform draaien waarop docker staat geïnstalleerd.
1. Eenvoudige configuratie: Docker zorgt er altijd voor dat je de juiste versie hebt van wat je nodig hebt.
1. Controle over resources: De containers hebben minder resources nodig dan virtuele machines.
- Het is een reeks Platform as a Service ([PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service)) producten die gebruik maken van
virtualisatie op [OS-niveau](https://en.wikipedia.org/wiki/OS-level_virtualization) om software in pakketten te leveren.
- Docker debuteerde publiek voor het eerst in Santa Clara op PyCon in 2013
- Docker Inc (vroeger dotCloud Inc) was opgericht door Kamel Founadi, Solomon Hykes en Sebastien Pahl tijdens de Y Combinator startup incubatorgroep in de zomer van 2010, en werd gelanceerd in 2011.
In 2013 werd het bedrijf hernoemd naar Docker Inc.
- Docker-containers kunnen gemakkelijk worden opgestart op een apparaat met docker geïnstalleerd ongeacht de onderliggende infrastructuur.
- Docker-containers moeten eerst worden gemaakt voordat ze gebruikt kunnen worden.
Dit kan worden gedaan door gebruik te maken van een dockerfile. Dit bestand bevat instructies om een ​​image te bouwen.
Een Docker-image kan vervolgens worden gestart. Een gestarte image staat dan bekend als een container.
- Docker kan tegenwoordig ook worden gebruikt om CI/CD pipelines, microservices op te zetten.
### Docker Image
- Docker-images zijn read-only templates waarmee Docker-containers gemaakt kunnen worden.
- Docker-images vormen de basis van Docker-containers.
- Images bevatten de applicatiecode, runtime, bibliotheken, dependencies en andere configuratiebestanden die nodig zijn om een ​​applicatie te draaien.
### Docker Container
- Docker-containers zijn draagbare, uitvoerbare eenheden die gebaseerd zijn op Docker-images. Elke container is geïsoleerd van andere containers en bevat alles wat nodig is om een ​​specifieke applicatie te draaien, inclusief de runtime, bestanden en resources.
### Installatie Prerequisites
- Windows: Windows Subsystem for Linux versie 2 (WSL2).
- macOS: macOS 10.14 of latere versies.
- Linux: 64-bit versie van Ubuntu (16.04) of later
### Installatie
- Docker heeft installatie-instructies gemaakt voor [Mac](https://docs.docker.com/desktop/install/mac-install/), [Windows](https://docs.docker.com/desktop/install/windows-install/) en [Linux](https://docs.docker.com/desktop/install/linux-install/) voor het geval dat er problemen zijn met de installatie.

- Download de Docker desktop variant voor jouw besturingssysteem [hier](https://www.docker.com/products/docker-desktop/), let op dat je de juiste versie neemt!

_! Op foto had de site automatisch het besturingssysteem gevonden, dit geld niet voor iedereen._

![Docker](https://github.com/user-attachments/assets/fe324bac-d58a-409e-a1d3-e542bf98e61e)

- Rechts klik op het gedownloade installatiebestand en laat de file open als administrator

![image](https://github.com/user-attachments/assets/3c9725ce-3b25-4f5e-b2ad-be5e13b0b235)

- klik op OK om verder de gaan

![Docker_wininstall1](https://github.com/user-attachments/assets/81f0886f-3596-4753-ad54-f5f3057bcd49)

- De uit-pakking en installatie word nu uitgevoerd

![Docker_wininstall2](https://github.com/user-attachments/assets/36e08cc1-4afe-48ab-90eb-7ec39490519f)

- klik nu op "close and restart" om de installatie te voltooien.

![Docker_wininstall3](https://github.com/user-attachments/assets/f3567378-208c-444d-ae96-bbb730468581)

- nu moeten de settings worden gekozen, het is best de recommended settings te gebruiken.
- druk daarna op "Finish" om te installatie volledig te voltooien.

![Docker_wininstall4](https://github.com/user-attachments/assets/6d7cb626-c9c6-4603-83d9-de1eb8d44c60)

### Basiscommando's
- Docker build: Het aanmaken van een nieuw image.
- Docker start: Starten van een bestaand container.
- Docker run: Maakt een nieuw container aan en start het op.
<img alt="image" src="https://github.com/user-attachments/assets/6da4fc6a-1a19-427e-9cf8-01f9e6cea5ff" />

<img alt="image" src="https://github.com/user-attachments/assets/cbe402af-5592-4fec-b53c-2906f47db721" />

- -d: opent in detached mode (in de achtergrond).
- -p: De poort die word gebruikt, bv. -p80:80.
- Docker version: toont welke versie van docker op jouw apparaat staat.
- Docker images: Geeft een lijst van al de docker images.
- Docker pull: haalt een image of een repository op uit een register.
- Docker push: Brengt een image of repository naar een register.
- Docker ps: toont alle containers die aan het runnen zijn.
- Docker ps -a: toont alle containers, ook die dat niet runnen.
- Docker stop: stopt de container (de container-id moet worden meegegeven).
- Docker rm: verwijderd een container (de container-id moet worden meegegeven, werkt alleen met gestopte containers).
- Docker rm -f: stopt en verwijderd een container (de container-id moet worden meegegeven).
- Docker rmi: verwijderd een image.
- Docker commit: maakt een nieuwe image van de veranderingen in de container.
- Docker exec: start een nieuw commando in een opgestarte container.
- Docker exec -it: Docker opent een terminaltoegang tot de container, zodat je commando's kunt uitvoeren.
- Docker logs: geeft alle vorige logs op.
- Docker logs -f: volgt de output van de logs op.
- Docker inspect: gedetailleerde  informatie weergeven op een of meerdere containers.
- Docker volume ls: geeft een lijst van volumes.
- Docker volume rm: verwijderd een of meerdere volumes.
- Docker network ls: geeft een lijst van de netwerken.
- Docker network create: maakt een nieuw netwerk aan.

_2 voorbeelden van een container in detached mode_

`Docker run -d -p 80:80 docker/getting-started`

<img alt="image" src="https://github.com/user-attachments/assets/9ea55cba-36ae-4175-b220-53ddb739432a" />


![Command Prompt](https://github.com/user-attachments/assets/be847c9e-a57c-4b69-8844-bf861e78f007)

### Dockerfile
- Een Dockerfile is een tekstbestand met instructies voor het bouwen van een Docker-image. Het bevat alle stappen die nodig zijn om de omgeving te configureren, de applicatie te bouwen en de image te maken die nodig is om de applicatie in een container uit te voeren.
- Een Dockerfile vormt de basis van moderne containerisatie, waardoor ontwikkelaars containerimages met precisie en herhaalbaarheid kunnen definiëren, bouwen en beheren.
- Dockerfile gebruikt [CLI](https://nl.wikipedia.org/wiki/Command-line-interface) commando's om de creatie van de image te automatiseren.
- Dockerfile kan overal worden gebruikt waar docker word ondersteunt waardoor het makkelijk is om een programma op meerdere toestellen te hebben.

_Voorbeeld Dockerfile_

***

![Dockerfile - Docker - Visual Studio Code](https://github.com/user-attachments/assets/0a6ba731-3455-433d-bb56-4a0eda139c2f)

***

- FROM: Dit specificeert de base image die de build zal uitbreiden
- WORKDIR: Deze instructie specificeert de "Working Directory" of het pad in de afbeelding waar bestanden worden gekopieerd en commando's worden uitgevoerd.
- COPY: Deze instructie vertelt de builder om bestanden van de host te kopiëren en in de container image te plaatsen.
- RUN: Met deze instructie wordt de builder verteld om de opgegeven opdracht uit te voeren.
- CMD: Met deze instructie wordt de standaard commando ingesteld die een container met deze image zal uitvoeren.

***

### Docker compose
- Docker compose is een tool waarmee men simpel multi-container aplicaties kan aanmaken en beheren door het gebruik van een YAML-config file.
Met Docker Compose kunnen verschillende services, netwerkinstellingen, volumes en andere configuratie-opties worden gespecificeerd, waardoor het eenvoudiger wordt om complexe applicatiestacks te bouwen en te implementeren.
- docker-compose.yml: is een [YAML](https://en.wikipedia.org/wiki/YAML) configuratie bestand dat de services, netwerk settings, volumes en andere configuratie opties van jouw applicaties definieert.
- Compose is een declaratief hulpmiddel dat moet worden gedefinieerd en dan kan worden gebruikt.
- Veranderingen aan jouw docker compose kunnen worden opgeslagen door `docker compose up -d` te gebruiken.

_YAML link gaat naar de Engelstalige pagina, de Nederlandstalige pagina is gebrekkig aan informatie zie: [YAML](https://nl.wikipedia.org/wiki/YAML)_

_Voorbeeld yml_

![Docker-compose yml - Docker - Visual Studio Code](https://github.com/user-attachments/assets/d83baae9-05e2-45c9-a710-caa4ddb5d798)

### Compose commands
- `docker compose up`: om alle services te starten die zijn gedefinieerd in uw compose.yml file.
- `docker compose down`: om al de services te stoppen die bezig zijn.
- `docker compose logs`: om de output te kunnen monitoren.
- `docker compose ps`: om een lijst op te vragen met al de services die momenteel bezig zijn.

## CMS (Content Management System)

### Drupal
- Drupal werd gekozen omdat het bekend staat voor robuustheid en ideaal is voor complexe websites.
- Openbare aankondigingen van het Drupal security team worden gedaan wanneer de dreiging is aangepakt en er een beveiligde versie beschikbaar is, en om paniek te vermijden vragen ze om mogelijke dreigingen direct naar het security team te sturen en het confidentieel te houden.
-Uit de drie keuzes voor CMS, sprak drupal mij het meest aan. Drupal heeft ook een heel groot aanbod aan documentatie om ontwikkelaars te helpen.
Buiten de meer technische argumenten, mag een beetje chauvinisme ook wel, gezien de originele ontwikkelaar een belg is.
### Inleiding
- Drupal: Drupal is een gratis open-source content management systeem ontwikkeld door Dries Buytaert. het is geschreven in PHP en word gedistribueerd
onder het GNU General Public License. Het word gebruikt in 0,8-1,2% van alle websites in de wereld. 
_(https://themeisle.com/blog/cms-market-share/)_

- Drupal draait op Linux, Windows ,macOS en elk ander platform dat Apache,IIS, NGinx en PHP ondersteund.
- Toegang tot een database zoals [MySQL](https://en.wikipedia.org/wiki/MySQL) of [PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL)is nodig om drupal te kunnen gebruiken.
- De basis van Drupal wordt Drupal Core genoemd waarin al de basis behoeftes van een CMS staan.

- Drupal is officieel erkend als een [Digital public good](https://en.wikipedia.org/wiki/Digital_public_goods).
- NASA, Nokia, UNICEF, De Olympische spelen en Het Smithsonian gebruiken Drupal voor hun websites.
- Drupal werd in 2001 een open-source project.
- De interesse voor Drupal kreeg een aanzienlijke boost in 2003 toen het hielp bij het bouwen van "DeanSpace" voor Howard Dean, een van de kandidaten in de primaire campagne van de Amerikaanse Democratische Partij voor de Amerikaanse presidentsverkiezingen van 2004.
- De Ucll website en het Ucll intranet zijn ook gemaakt op drupal.
- Drupal heeft ook modules, themas en distributies om jouw site te veranderen.
- Drupal is gebaseerd op het Presentation Abstraction Control ([PAC](https://en.wikipedia.org/wiki/Presentation%E2%80%93abstraction%E2%80%93control)) architectuur.
- Drupal bouwt voort op de beste ondersteunende technologieën uit het open source ecosysteem: Composer, Symfony, Twig, PHPUnit en PHPStan ook bevatten Drupal-releases updates voor deze systemen, waardoor je site up-to-date, stabiel en veilig blijft en profiteert van nieuwe mogelijkheden.
### Opstart/Instructies
- Zorg ervoor dat docker gedownload is en dat je docker compose hebt.
- Maak een docker compose file aan via bv. notepad.

![image](https://github.com/user-attachments/assets/64f979c5-2b62-46b9-b2da-684be41bdd9e)

- Sla deze file op als docker-compose.yml
- Open een command prompt en voer onderstaande code in

![image](https://github.com/user-attachments/assets/e112898a-8f06-4d96-987c-56a8ccd7fbbe)

![image](https://github.com/user-attachments/assets/b68af252-68ba-4fc6-8d69-19feb1ba1bae)

![image](https://github.com/user-attachments/assets/5790a605-1805-4f5c-9fea-a4387308bf7b)

- Drupal kan ook worden geïnstalleerd via Docker Desktop

Hulpbronnen: [the Docker Community Slack⁠](https://dockr.ly/comm-slack), [Server Fault⁠](https://serverfault.com/help/on-topic), [Unix & Linux⁠](https://unix.stackexchange.com/help/on-topic), or [Stack Overflow⁠](https://stackoverflow.com/help/on-topic).

***

## Databases
### MongoDB
- MongoDB is een [NoSQL](https://nl.wikipedia.org/wiki/NoSQL) open-source cross-platform document-georiënteerd databaseprogramma dat gratis kan worden gedownload.
- NoSQL-databases zoals MongoDB kunnen ongestructureerde of semi-gestructureerde gegevens opslaan zonder een vooraf gedefinieerd schema, waardoor ze aanpasbaar zijn aan snelle ontwikkelingen en veranderingen.
- Ontwikkeld door 10gen (nu [MongoDB Inc.](https://en.wikipedia.org/wiki/MongoDB_Inc.)) in 2007 als component voor een gepland PaaS product, in 2009 is het bedrijf over gegaan naar een open-source development model.
- MongoDB is door een aantal grote websites en diensten, waaronder MetLife, Barclays, ADP, UPS, Viacom en de New York Times, als backend-software geadopteerd.
- Sinds mei 2025 is MongoDB de vijfde meest populaire database software

### Installatie
- Zorg ervoor dat docker desktop geïnstalleerd is. zie [Docker](https://github.com/SkyRat77/IT-Landscape-2025/wiki/#docker)
- Maak een compose file aan.

![image](https://github.com/user-attachments/assets/8bf44501-23a1-48ce-9154-6f7eed28888d)

- Sla het bestand op als docker-compose.yml

![image](https://github.com/user-attachments/assets/e98468c5-d04e-42d1-9bb5-6055ceacafcc)

- in command prompt typ je deze code

![image](https://github.com/user-attachments/assets/fdd399a1-74b6-4790-94a9-8da8f315491b)

![image](https://github.com/user-attachments/assets/b4f0bced-3e92-4d2d-ad8b-f05a75ef55ca)

- als dit gedaan is druk je op de container en ga je naar EXEC en vul je de volgende code in

![image](https://github.com/user-attachments/assets/b33f9bfb-6e21-49ba-af67-473eab7277de)

### Commando's

`mongosh "mongodb://localhost:27017"` 

### Beheer

- Om jouw mongoDb te beheren kun je best [MongoDB Compass](https://www.mongodb.com/products/tools/compass) Installeren.

<img alt="image" src="https://github.com/user-attachments/assets/c4d17ba0-dc56-44f3-ad02-e20dd426ee5c" />

<img alt="image" src="https://github.com/user-attachments/assets/1517ea4a-79ae-4306-aedd-3e9ce7fd8bd1" />

- Na het downloaden van de installer volg je de installatie instructies.
- Open MongoDB Compass en zorg ervoor dat het aan het runnen is op Docker.

<img alt="image" src="https://github.com/user-attachments/assets/42647586-aa67-4f79-9714-8235eee8c30c" />

<img alt="image" src="https://github.com/user-attachments/assets/a774b0c9-76b5-48d1-9270-903c056464e4" />


- Nu kan je jouw MongoDB volledig beheren

- Hulpbron commando's [Database](https://www.mongodb.com/docs/manual/reference/command/)
***

## CI/CD
### Inleiding
- CI/CD: Continue integratie en continue levering (Continuous integration and continuous delivery/deployment).
- Continue integratie automatiseert het proces van het bouwen, testen en verpakken van de code zodra deze door de developers is vastgelegd in de coderepository. Zodra de CI-stap is voltooid, wordt de code geïmplementeerd in de testomgeving, waar deze verder wordt getest via automatisering.
Uiteindelijk wordt het geïmplementeerd in de productieomgeving voor de definitieve release van het product.
Als de implementatie naar de productieomgeving manueel wordt gedaan dan spreken we over Continuous delivery anders als het geautomatiseerd word is het Continuous deployment.

### Opzet

- Zorg ervoor dat je een project hebt met een Dockerfile in en andere files die nodig zijn om een docker build te doen.
- onderstaand document voert actions uit.

<img alt="image" src="https://github.com/user-attachments/assets/62b4c664-809d-43f5-8f99-a188b9e19099" />

<img alt="image" src="https://github.com/user-attachments/assets/53afeee9-500f-40b7-a584-b479269f2b7b" />

<img alt="image" src="https://github.com/user-attachments/assets/74b18641-d896-4f34-824d-b50f9d37dbdc" />


***

Extra Bronnen: https://www.knowledgehut.com/blog/devops/why-use-docker, https://docs.docker.com/, https://new.drupal.org/home, https://en.wikipedia.org/wiki/Platform_as_a_service, https://en.wikipedia.org/wiki/OS-level_virtualization, https://docs.docker.com/desktop/install/mac-install/, https://docs.docker.com/desktop/install/windows-install/, https://docs.docker.com/desktop/install/linux-install/, https://www.docker.com/products/docker-desktop/, https://nl.wikipedia.org/wiki/Command-line-interface, https://en.wikipedia.org/wiki/YAML, https://nl.wikipedia.org/wiki/YAML, https://themeisle.com/blog/cms-market-share/, https://en.wikipedia.org/wiki/MySQL, https://en.wikipedia.org/wiki/PostgreSQL, https://en.wikipedia.org/wiki/Digital_public_goods, https://en.wikipedia.org/wiki/Presentation%E2%80%93abstraction%E2%80%93control, https://dockr.ly/comm-slack, https://serverfault.com/help/on-topic, https://unix.stackexchange.com/help/on-topic, https://stackoverflow.com/help/on-topic, https://nl.wikipedia.org/wiki/NoSQL, https://en.wikipedia.org/wiki/MongoDB_Inc, https://www.mongodb.com/docs/manual/reference/command/

***