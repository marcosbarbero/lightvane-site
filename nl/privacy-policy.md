---
layout: lightvane
lang: nl
title: "Privacybeleid van Lightvane"
description: "Wat Lightvane op je telefoon bewaart, wat het verstuurt voor een verwachting, wat de server voor meldingen bewaart en hoe je dat verwijdert."
updated: "2027-01-01T21:55:00+00:00"
permalink: /nl/privacy-policy/
key: privacy
---

# Privacybeleid van Lightvane

**Laatst gewijzigd:** 1 januari 2027

Lightvane is een app voor iPhone en Android van Marcos Barbero, een onafhankelijke ontwikkelaar in Nederland. Barbero Software Consulting, het bedrijf van Marcos Barbero, is verantwoordelijk voor de gegevens die hier beschreven staan; het adres staat in de [gebruiksvoorwaarden]({{ site.baseurl }}/nl/terms/). Vragen en verzoeken: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## In het kort

- Er is geen account. Lightvane kent je naam en je e-mailadres niet.
- Er is geen reclame, geen gebruiksanalyse en geen tracking, en je gegevens worden nooit verkocht.
- Je plekken en hun namen staan op je telefoon.
- Voor een verwachting stuurt de app de coördinaten van een plek naar onze server.
- Alleen als je meldingen wilt, bewaart de server je plekken, afgerond op ongeveer een kilometer en zonder hun namen. Zet je de meldingen uit, dan verwijdert hij ze.

## Wat op je telefoon blijft

Je plekken met hun namen en exacte coördinaten, welke omstandigheden je daar belangrijk vindt, hoelang je erover doet, je wekkers en de laatste verwachtingen.

Verwijder je de app, dan is dit ook weg. Maak je een reservekopie van je telefoon, dan kan Apple of Google het daarin opnemen, onder je eigen account. Wij kunnen die reservekopie niet zien.

## Je locatie

Lightvane vraagt je globale locatie alleen als je op **Mijn locatie gebruiken** tikt, en alleen terwijl je de app gebruikt. Het wordt een van je plekken. Lightvane volgt je niet.

Om de naam van die plek te vinden en andere te zoeken, gebruikt de app de dienst van je telefoon: die van Apple op de iPhone, die van Google op Android. Apple of Google krijgt dan de coördinaten of de woorden die je typt. Onze server krijgt nooit wat je typt.

## Wat er naar onze server gaat

Onze server wordt gedeeld met Viewpoint, een andere app van dezelfde ontwikkelaar. Hij draait op onze eigen machines in de EU.

| Wanneer | Wat er wordt verstuurd | Wat er wordt bewaard |
|---|---|---|
| Je bekijkt een plek | De coördinaten ervan | We bewaren de verwachting voor dat punt, afgerond op ongeveer 100 meter, korte tijd, zodat anderen die ook kunnen gebruiken. Nergens staat wie erom vroeg |
| De app maakt verbinding, ongeveer één keer per dag | Een bewijs van Apple of Google dat dit een echt exemplaar van Lightvane is, met een willekeurig nummer voor dit exemplaar | We bewaren niets. Het bewijs wordt gecontroleerd en weggegooid |
| Je wilt meldingen | Je plekken en wanneer we je iets laten weten | We bewaren wat in het volgende deel staat |
{: .stack}

Net als elke server ziet de onze ook je IP-adres. Hij gebruikt het om een stortvloed aan verzoeken tegen te houden, en het kan in technische logboeken staan met het tijdstip en het soort verzoek, maar niet de plek. We gebruiken die logboeken alleen om de dienst draaiend en veilig te houden.

## Meldingen

Als je meldingen toestaat, moet een server de verwachting in de gaten houden terwijl je telefoon slaapt. Daarvoor bewaart hij:

- het adres dat Apple of Google je telefoon voor meldingen geeft, en het willekeurige nummer van dit exemplaar van de app
- je plekken, **afgerond op ongeveer een kilometer**, zonder namen, en bij elke plek de omstandigheden die je hebt uitgezet, de tijd die je nodig hebt om er te komen en de wekkers die je hebt gezet
- je tijdzone, het tijdstip waarop je van ons wilt horen en je stille uren
- wat hij je al heeft verteld, en waarover je niets meer wilt horen

Het wordt nergens anders voor gebruikt. Het wordt verwijderd als

- je de meldingen in Lightvane uitzet
- Apple of Google ons laat weten dat de app niet meer op je telefoon staat
- de app 90 dagen niets van zich heeft laten horen.

In reservekopieën van de database kan het nog ongeveer twee weken langer staan.

Het bericht dat op je telefoon aankomt, bevat de omstandigheid, het tijdstip en het willekeurige nummer van de plek. Je telefoon voegt de naam toe.

## De kaart, die nog komt

Lightvane heeft nog geen kaart. We werken eraan, en dit gaat die versturen zodra hij er is.

Telkens als de app de kaart laat zien, haalt je telefoon de stukken rechtstreeks op bij twee diensten: de kaart zelf bij OpenFreeMap, met gegevens van OpenStreetMap, en de bergen uit de Terrain Tiles van Mapzen, die bij Amazon Web Services staan. Beide zien dan je IP-adres en welk deel van de kaart open is. Dat kan de omgeving van je plekken zijn. De plekken zelf en hun namen krijgen ze niet. Deze stukken lopen niet via onze server.

Meer hierover staat in het privacybeleid van [OpenFreeMap](https://openfreemap.org/privacy/) en [Amazon Web Services](https://aws.amazon.com/privacy/).

## Wie er nog meer iets krijgt

| Wie | Wat | Waarom |
|---|---|---|
| Open-Meteo | Coördinaten afgerond op ongeveer 100 meter, van onze server. Nooit je IP-adres | De verwachting voor weer en zee |
| Apple (iPhone) | Het bewijs van een echte app, zoekopdrachten naar plekken, meldingen | Dit zijn diensten van je telefoon |
| Google (Android) | Het bewijs van een echte app, zoekopdrachten naar plekken, meldingen via Firebase Cloud Messaging | Dit zijn diensten van je telefoon |
| Cloudflare | De verbinding tussen de app en onze server loopt erdoorheen, met je IP-adres | Bescherming en versleuteling |
| OpenFreeMap (zodra de kaart er is) | Je IP-adres en welk deel van de kaart open is | De kaart |
| Amazon Web Services (zodra de kaart er is) | Je IP-adres en welk deel van de kaart open is | De bergen op de kaart |
| GitHub | Je IP-adres als je deze website opent | Daar staan deze pagina’s |
{: .stack}

Apple, Google, Cloudflare, GitHub en Amazon kunnen deze gegevens buiten de EU verwerken, volgens hun eigen privacybeleid.

Als je dat in de instellingen van je telefoon toestaat, stuurt Apple of Google ons ook een rapport als de app crasht. Lightvane voegt daar niets aan toe.

## E-mail

Als je ons mailt, gebruiken we je bericht alleen om je te antwoorden en het probleem op te lossen, en verwijderen we het als het daarvoor niet meer nodig is.

## Je rechten

Volgens de AVG mogen we deze gegevens gebruiken omdat ze nodig zijn om je te geven waar je om vroeg: een verwachting of een melding. Bij de technische logboeken is de reden ons belang bij een veilige en werkende dienst. Locatie en meldingen sta je toe op je telefoon, en daar kun je dat altijd weer intrekken.

Je kunt een kopie van je gegevens vragen, ze laten verbeteren of verwijderen, of bezwaar maken tegen het gebruik. Wat de server bewaart, verwijder je het snelst door de meldingen uit te zetten. Omdat er geen accounts zijn, kunnen we meestal niet zien welke gegevens van jou zijn, en ze dus misschien niet voor je terugvinden.

Je kunt ook een klacht indienen bij je toezichthouder voor gegevensbescherming. In Nederland is dat de [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Kinderen

Lightvane is niet voor kinderen gemaakt, en we verzamelen niet bewust iets over hen.

## Wijzigingen

Als een nieuwe versie van Lightvane hier iets aan verandert, verandert deze pagina voordat die versie uitkomt, en de datum bovenaan ook.
