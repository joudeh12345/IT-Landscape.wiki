
![image](https://github.com/user-attachments/assets/d55f9cca-09d8-4cfa-957c-dcf782c14454)

# WordPress
Ik heb gekozen voor WordPress om dat het flexibel en de meest populaire blogsysteem is op het web.
WordPress is een open-source content management systeem (CMS) dat voornamelijk wordt gebruikt voor het publiceren van blogs en websites. Het is gebaseerd op PHP en MySQL. 
### Editors
* Gutenberg Editor
Is de standaard blok-editor van WordPress die een moderne benadering biedt voor het bouwen van pagina's en berichten. Deze editor gebruikt een systeem van blokken—zoals paragrafen, afbeeldingen, en knoppen voor complexe layouts samen te stellen zonder diepgaande kennis van HTML of CSS.
* Classic Editor
Een traditionele WYSIWYG-editor, die beschikbaar is via een plugin. Het biedt een eenvoudige tekstverwerker interface waar gebruikers direct HTML en shortcodes kunnen toevoegen, ideaal voor diegenen die de voorkeur geven aan een meer standaard manier van werken.



## Enkele bekende websites die WordPress gebruiken:
* BBC America: Amerikaans televisienetwerk
* Sony Music: populaire muzieklabel
* Vogue: beroemde modeblad




## Opstart-instructies:
1. Eerst zorg je ervoor dat Docker en Docker Compose geïnstalleerd zijn op je systeem  
zo niet volg deze handleiding [Docker](https://github.com/joudeh12345/IT-Landscape/wiki/Docker).
2. Open een teksteditor (bijvoorbeeld VS Code) en maak een map genaamd 'WordPress' en in die map maak je een bestand genaamd **docker-compose.yml** 
3. Hier plak je dan de onderstaande code en slaag je het op
```yaml
version: '3.1'

services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```

![image](https://github.com/user-attachments/assets/2cad34aa-de04-4fe6-b7ed-0a93152b5eb0)

4.Open een terminal of command prompt en navigeer naar de map waar je het docker-compose.yml bestand hebt opgeslagen
met behulp van het cd commando.

5.Voer dan de volgende commando uit om de container te starten

```bash
docker-compose up -d
```
![image](https://github.com/user-attachments/assets/fae37eb8-bc27-46a6-ae1a-3fcef03fc005)
6. Open een webbrowser en ga naar [ http://localhost:8080]( http://localhost:8080)  
7. En je zult een installatiepagina van WordPress zien waar je je site kunt configureren.  
## Bronnen voor hulp
* [WordPress Codex](https://codex.wordpress.org/Main_Page)
* [WordPress Support Forums](https://nl.wordpress.org/support/)  
* [Stackoverflow](https://stackoverflow.com/questions/tagged/wordpress)


 ## CV pagina:
1. Log in op het WordPress Dashboard met de gegevens die je zojuist hebt aangemaakt.
2. Ga in het dashboard naar "Pagina's" > "Nieuwe pagina toevoegen".
3. Kies een thema
4. Geef je pagina de titel CV
5. Gebruik de Editor om secties toe te voegen zoals opleiding, vaardigheden, talenkennis enz...


![image](https://github.com/user-attachments/assets/00eb8ef9-c333-41aa-8433-9d1bd8169f4a)
![image](https://github.com/user-attachments/assets/18fad562-b6a3-48f6-a929-89890c0c7d59)

6. Een als je tevreden bent met het resultaat druk je op Publish

