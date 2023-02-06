# DLC 2

## Analyseren

Voor ik aan de slag kon gaan met het herontwerpen en bouwen van mijn visitekaartje heb ik eerst gegevens in de WHOIS API ingevuld.

**Aanpak WHOIS API**
* Ben eerst gaan surfen naar de whois FDND API: https://whois.fdnd.nl/ 
* Hier heb ik mijn id opgezocht in de members lijst: https://whois.fdnd.nl/docs/members.

![image](https://user-images.githubusercontent.com/112856590/216967067-7766ef28-ee0c-4fbf-9573-4160fd0050f0.png)

* Admin formulier ingevuld.

![image](https://user-images.githubusercontent.com/112856590/216968330-f4f54761-98ab-4f25-af57-eadf48f2a23a.png)

* Op de GET member pagina heb ik gecheckt of mijn gegevens in JSON te bekijken zijn: https://whois.fdnd.nl/docs/member
***

**Aanpak analyse**

Lees de rest van deze uitleg door en stel vast welke stappen je gaat nemen om jouw kaartje te herontwerpen.
(Optioneel, als je daar headspace voor hebt) Richt een project board in op GitHub:

Zet projects aan op deze repository in GitHub.
Schiet de zojuist bepaalde stappen als issue in op de repository voor jouw visitekaartje.
Maak een project board aan en neem alle issues op als Todo.
Sleep jouw eerste taak naar de Doing kolom en ga aan de slag.

## Ontwerpen

Het doel en resultaat van dit project is het opnieuw ontwerpen en ontwikkelen van jouw visitekaartje. Enerzijds leer je nieuwe technieken inzetten, je maakt jouw visitekaartje met Node/Express/EJS gebaseerd op een REST API met JSON. Anderzijds maak je na een half jaar oefening een kaartje wat beter gepresenteerd wie jij bent als frontender.

Aanpak ontwerpfase
Maak een schets voor jouw visitekaartje nieuwe stijl, denk aan alle lessen uit Semester 1: The Static Web.
Maak een breakdown met goede HTML tags en wat hints over CSS en eventueel JS voor interactie.
Geef met een afwijkende kleur aan welke gegevens uit whois.fdnd.nl komen.

## Bouwen

Je realiseert jouw beslissingen uit de ontwerpfase in Node, HTML en CSS.

Aanpak bouwfase
Maak de nieuwe HTML versie van jouw visitekaartje door de .ejs bestanden in /views/ en misschien/views/partials aan te passen. Zet de verwijzing naar CSS even uit en check door je server te starten met npm start even of je wijzigingen goed doorgevoerd zijn.
Maak de nieuwe CSS versie van jouw visitekaartje door de .css bestanden aan te passen en check even of je wijzigingen goed doorgevoerd zijn.
Voeg op basis van de uitleg in het college, met behulp van de Fetch API de aanroep naar whois.fdnd.nl toe aan index.js en check of er geen foutmeldingen ontstaan.
Voer stapje voor stapje de gegevens uit de REST API door in jouw visitekaartje, check na elke stap of alles nog werkt.
Blijf stapje voor stapje werken, stel vragen aan klasgenoten, op discord of aan een docent als je er niet uit komt.
Materiaal bouwfase
[Using the Fetch API @ MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
[Documentatie voor res.render() @ expressjs.com](https://expressjs.com/en/4x/api.html#res.render)
[Embedded JavaScript templating @ ejs.co](https://ejs.co/)

## Integreren

Als je helemaal klaar bent en alles lokaal werkt ga je verder met het publiceren van jouw project op internet. Omdat we met Node werken is dit iets ingewikkelder dan voorheen, er moet namelijk een serveromgeving opgestart worden. Wij gebruiken cyclic.sh als hostingpartij maar je mag natuurlijk je eigen voorkeur volgen als die anders is.

Aanpak integreerfase
Check nog een laatste keer of alles lokaal werkt door je server op te starten.
Commit en Push jouw project naar GitHub
Meld je met behulp van GitHub aan bij [cyclic.sh](https://www.cyclic.sh/)
Klik op [Deploy](https://app.cyclic.sh/#/deploy) en selecteer het tabblad Link Your Own om jouw project te publiceren.
Zoek de juiste repository, connect-your-tribe-profile-card als je niets hernoemd hebt. Cyclic importeert jouw code en voert npm start uit.
Er wordt een unieke naam voor jouw project gegenereerd, de naam van het voorbeeld is https://wandering-hare-overshirt.cyclic.app/.
Open je visitekaartje in je browser, check of alles werkt en voer daarna deze url in bij jouw repository op GitHub. Op deze manier kan je snel naar jouw visitekaartje navigeren.
(Optioneel) De naam die cyclic genereert is best awkward. Je kunt een eigen domeinnaam koppelen maar dit kost je € 7,50 per jaar (€ 0,99 eerste jaar). Als je uitleg wilt volg je het Nerd klasje aankomende weken waarin we dat gaan doen.
Materiaal integratiefase
[Cyclic Hosting](https://www.cyclic.sh/)
[Registratie domeinnaam @ Transip](https://www.transip.nl/)

## Testen

In de testfase controleer je of jouw aanpassingen werken zoals bedoeld en jouw visitekaartje voldoet aan standaarden.

Aanpak testfase
Laat jouw visitekaartje testen door een paar klasgenoten.
Maak aantekeningen van de test, wat valt ze op?
Schiet issues in voor je testbevindingen.
Ben je tevreden met het resultaat? Zo niet herhaal dan bovenstaande stappen.