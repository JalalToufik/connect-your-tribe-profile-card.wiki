# DLC 2

## Analyseren

Voor ik aan de slag kon gaan met het herontwerpen en bouwen van mijn visitekaartje heb ik eerst gegevens in de WHOIS API ingevuld.

**Aanpak WHOIS API**
* Ben eerst gaan surfen naar de whois FDND API: https://whois.fdnd.nl/ 
* Hier heb ik mijn id opgezocht in de members lijst: https://whois.fdnd.nl/docs/members.

![image](https://user-images.githubusercontent.com/112856590/216967067-7766ef28-ee0c-4fbf-9573-4160fd0050f0.png)

* Admin formulier ingevuld.

![image](https://user-images.githubusercontent.com/112856590/217493517-668ffb13-1be1-4f10-907b-57e18aec4408.png)

* Op de GET member pagina heb ik gecheckt of mijn gegevens in JSON te bekijken zijn: https://whois.fdnd.nl/docs/member

  Hierbij heb ik ook gebruik gemaakt van de (JSON-viewer) plug-in.

![image](https://user-images.githubusercontent.com/112856590/217496140-ff87da3c-7bcd-4979-bda7-786eedf4dbe3.png)

**Aanpak analyse**

Dit zijn de stappen die ik ga nemen om mijn kaartje te herontwerpen.

To-do

Sleep jouw eerste taak naar de Doing kolom en ga aan de slag.

***

## Ontwerpen

Het doel en resultaat van dit project is het opnieuw ontwerpen en ontwikkelen van jouw visitekaartje. Enerzijds leer je nieuwe technieken inzetten, je maakt jouw visitekaartje met Node/Express/EJS gebaseerd op een REST API met JSON. Anderzijds maak je na een half jaar oefening een kaartje wat beter gepresenteerd wie jij bent als frontender.

Aanpak ontwerpfase
Maak een schets voor jouw visitekaartje nieuwe stijl, denk aan alle lessen uit Semester 1: The Static Web.
Maak een breakdown met goede HTML tags en wat hints over CSS en eventueel JS voor interactie.
Geef met een afwijkende kleur aan welke gegevens uit whois.fdnd.nl komen.

## Bouwen

Hier realiseer ik mijn beslissingen uit de ontwerpfase in Node, HTML en CSS.

**Aanpak bouwfase**

1. Hier mijn nieuwe HTML versie van mijn visitekaartje in de .ejs bestanden die ik heb aangepast in views/partials. 

Hier mijn check naar de server om te kijken of de wijzigingen goed doorgevoerd zijn.

![image](https://user-images.githubusercontent.com/112856590/217502851-65fcb178-a66a-43d7-a3fc-ae611f4868af.png)

2. Maak de nieuwe CSS versie van jouw visitekaartje door de .css bestanden aan te passen en check even of je wijzigingen goed doorgevoerd zijn.

3. Voeg op basis van de uitleg in het college, met behulp van de Fetch API de aanroep naar whois.fdnd.nl toe aan index.js en check of er geen foutmeldingen ontstaan.

4. Voer stapje voor stapje de gegevens uit de REST API door in jouw visitekaartje, check na elke stap of alles nog werkt.



## Integreren

Alles werkt lokaal en in deze fase ben ik verder gaan publiceren van mijn project op het internet. Omdat we met Node werken is dit iets ingewikkelder dan voorheen, er moet namelijk een serveromgeving opgestart worden. Wij gebruiken cyclic.sh als hostingpartij.

**Aanpak integreerfase**

1. Ik heb gecheckt voor de laatste keer of alles lokaal werkt door mijn server op te starten.
2. Ik heb een Commit en Push gedaan op mijn project naar GitHub
3. ik heb mij aangemeld met behulp van GitHub bij [cyclic.sh](https://www.cyclic.sh/)
4. Hier heb ik mijn project gepubliceerd.
5. Ik heb gecheckt of alles nog werkt en heb mijn url in mijn repository op GitHub gezet. 

![image](https://user-images.githubusercontent.com/112856590/217507565-d5535222-eec3-4418-9bdb-f4ab3e0d4550.png)

![image](https://user-images.githubusercontent.com/112856590/217507740-0f5fb313-7a88-447b-9eee-a637a07503a9.png)


## Testen

In de testfase heb ik gecontroleerd of mijn aanpassingen werken zoals bedoeld en mijn visitekaartje voldoet aan standaarden.

**Aanpak testfase**

* Laat jouw visitekaartje testen door een paar klasgenoten.

Dit heb ik gedaan doormiddel van een code/design review gedaan met mijn klasgenoten en heb ik mijn werk gepresenteerd. Daarbij is er naar mijn code gekeken en zijn er een aantal issues geschoten. De volgende stappen heb ik ook ondernomen.

* Test visitekaartje in de [w3c validator](https://validator.w3.org/).

![image](https://user-images.githubusercontent.com/112856590/218075492-a8102471-7abe-4dcf-8477-bbdad434c2ce.png)

* Test lighthouse accessibility test.

![image](https://user-images.githubusercontent.com/112856590/218075923-01ef2c06-f31d-4c75-b3f2-c1359b728a86.png)



