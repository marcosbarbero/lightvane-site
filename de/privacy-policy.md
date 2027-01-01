---
layout: lightvane
lang: de
title: "Datenschutzerklärung von Lightvane"
description: "Was Lightvane auf deinem Telefon speichert, was es für eine Vorhersage sendet, was der Server für Mitteilungen aufbewahrt und wie du es löschst."
updated: "2027-01-01T21:55:00+00:00"
permalink: /de/privacy-policy/
key: privacy
---

# Datenschutzerklärung von Lightvane

**Zuletzt geändert:** 1. Januar 2027

Lightvane ist eine App für iPhone und Android, die Marcos Barbero unabhängig in den Niederlanden entwickelt. Für die hier beschriebenen Daten ist Barbero Software Consulting, das Unternehmen von Marcos Barbero, verantwortlich; die Adresse steht in den [Nutzungsbedingungen]({{ site.baseurl }}/de/terms/). Fragen und Anträge: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## Kurz gesagt

- Es gibt kein Konto. Lightvane kennt weder deinen Namen noch deine E-Mail-Adresse.
- Es gibt keine Werbung, keine Analyse und kein Tracking, und deine Daten werden nie verkauft.
- Deine Orte und ihre Namen bleiben auf deinem Telefon.
- Für eine Vorhersage sendet die App die Koordinaten eines Ortes an unseren Server.
- Nur wenn du Mitteilungen möchtest, speichert der Server deine Orte, auf etwa einen Kilometer gerundet und ohne ihre Namen. Schaltest du die Mitteilungen aus, löscht er sie.

## Was auf deinem Telefon bleibt

Deine Orte mit ihren Namen und genauen Koordinaten, welche Bedingungen dir dort wichtig sind, wie lange du dorthin brauchst, deine Wecker und die letzten Vorhersagen.

Wenn du die App löschst, wird das gelöscht. Wenn du dein Telefon sicherst, können Apple oder Google es in die Sicherung unter deinem eigenen Konto aufnehmen. Wir können diese Sicherung nicht sehen.

## Dein Standort

Lightvane fragt nur nach deinem ungefähren Standort, wenn du auf **Meinen Standort verwenden** tippst, und nur, während du die App benutzt. Er wird einer deiner Orte. Lightvane verfolgt dich nicht.

Um den Namen dieses Ortes zu finden und nach anderen zu suchen, nutzt die App den Dienst deines Telefons: den von Apple auf dem iPhone, den von Google unter Android. Apple oder Google erhält dann die Koordinaten oder die Wörter, die du eingegeben hast. Unser Server bekommt nie, was du eingibst.

## Was an unseren Server geht

Unseren Server teilt sich Lightvane mit Viewpoint, einer anderen App desselben Entwicklers. Er läuft auf unseren eigenen Rechnern in der EU.

| Wann | Was gesendet wird | Was gespeichert wird |
|---|---|---|
| Du siehst dir einen Ort an | Seine Koordinaten | Wir speichern die Vorhersage für diese Stelle, auf etwa 100 Meter gerundet, für kurze Zeit, damit auch andere sie nutzen können. Nichts verrät, wer gefragt hat |
| Die App verbindet sich, etwa einmal am Tag | Ein Nachweis von Apple oder Google, dass dies eine echte Kopie von Lightvane ist, mit einer Zufallszahl für diese Kopie | Wir speichern nichts. Der Nachweis wird geprüft und verworfen |
| Du möchtest Mitteilungen | Deine Orte und wann wir uns melden sollen | Wir speichern, was im nächsten Abschnitt steht |
{: .stack}

Wie jeder Server sieht auch unserer deine IP-Adresse. Er nutzt sie, um Fluten von Anfragen abzuwehren, und sie kann zusammen mit der Uhrzeit und der Art der Anfrage in technischen Protokollen stehen, aber ohne den Ort. Wir nutzen diese Protokolle nur, damit der Dienst sicher läuft.

## Mitteilungen

Wenn du Mitteilungen erlaubst, muss ein Server die Vorhersage beobachten, während dein Telefon schläft. Dafür speichert er:

- die Adresse, die Apple oder Google deinem Telefon für Mitteilungen gibt, und die Zufallszahl für diese Kopie der App
- deine Orte, **auf etwa einen Kilometer gerundet**, ohne Namen, und zu jedem die Bedingungen, die du abgeschaltet hast, die Zeit, die du dorthin brauchst, und die Wecker, die du gestellt hast
- deine Zeitzone, die Uhrzeit, zu der du von uns hören möchtest, und deine Ruhezeiten
- was er dir schon gemeldet hat und wovon du nichts mehr hören möchtest

Für etwas anderes wird es nicht verwendet. Es wird gelöscht, wenn

- du die Mitteilungen in Lightvane ausschaltest
- Apple oder Google uns meldet, dass die App nicht mehr auf deinem Telefon ist
- die App sich 90 Tage lang nicht gemeldet hat.

Sicherungskopien der Datenbank können es noch etwa zwei Wochen länger enthalten.

Die Nachricht, die dein Telefon erreicht, enthält die Bedingung, die Uhrzeit und die Zufallszahl des Ortes. Den Namen ergänzt dein Telefon.

## Die Karte, die noch kommt

Lightvane hat noch keine Karte. Sie ist in Arbeit, und das wird sie übertragen, sobald es sie gibt.

Immer wenn die App die Karte zeigt, lädt dein Telefon die Kartenteile direkt von zwei Diensten: die Karte selbst von OpenFreeMap, mit Daten von OpenStreetMap, und die Berge aus den Terrain Tiles von Mapzen, die bei Amazon Web Services liegen. Beide sehen dann deine IP-Adresse und welcher Teil der Karte geöffnet ist. Das kann die Gegend um deine Orte sein. Die Orte selbst und ihre Namen bekommen sie nicht. Die Kartenteile laufen nicht über unseren Server.

Mehr dazu in den Datenschutzerklärungen von [OpenFreeMap](https://openfreemap.org/privacy/) und [Amazon Web Services](https://aws.amazon.com/privacy/).

## Wer sonst noch etwas erhält

| Wer | Was | Warum |
|---|---|---|
| Open-Meteo | Auf etwa 100 Meter gerundete Koordinaten, von unserem Server. Nie deine IP-Adresse | Die Vorhersage für Wetter und Meer |
| Apple (iPhone) | Den Nachweis einer echten App, die Ortssuche, Mitteilungen | Das sind Dienste deines Telefons |
| Google (Android) | Den Nachweis einer echten App, die Ortssuche, Mitteilungen über Firebase Cloud Messaging | Das sind Dienste deines Telefons |
| Cloudflare | Die Verbindung zwischen App und Server läuft hindurch, mit deiner IP-Adresse | Schutz und Verschlüsselung |
| OpenFreeMap (sobald es die Karte gibt) | Deine IP-Adresse und welcher Teil der Karte geöffnet ist | Die Karte |
| Amazon Web Services (sobald es die Karte gibt) | Deine IP-Adresse und welcher Teil der Karte geöffnet ist | Die Berge auf der Karte |
| GitHub | Deine IP-Adresse, wenn du diese Website öffnest | Dort liegen diese Seiten |
{: .stack}

Apple, Google, Cloudflare, GitHub und Amazon können diese Daten außerhalb der EU verarbeiten, nach ihren eigenen Datenschutzerklärungen.

Wenn du es in den Einstellungen deines Telefons erlaubst, senden uns Apple oder Google auch Berichte, wenn die App abstürzt. Lightvane fügt ihnen nichts hinzu.

## E-Mail

Wenn du uns schreibst, nutzen wir deine Nachricht nur, um dir zu antworten und das Problem zu beheben, und löschen sie, wenn sie dafür nicht mehr gebraucht wird.

## Deine Rechte

Nach der DSGVO dürfen wir diese Daten nutzen, weil sie nötig sind, um dir zu geben, worum du gebeten hast: eine Vorhersage oder eine Mitteilung. Bei den technischen Protokollen ist der Grund unser Interesse an einem sicheren und funktionierenden Dienst. Standort und Mitteilungen erlaubst du auf deinem Telefon und kannst das dort jederzeit zurücknehmen.

Du kannst eine Kopie deiner Daten verlangen, sie berichtigen oder löschen lassen oder ihrer Nutzung widersprechen. Am schnellsten löschst du, was der Server speichert, indem du die Mitteilungen ausschaltest. Da es keine Konten gibt, können wir meist nicht erkennen, welcher Eintrag deiner ist, und ihn deshalb vielleicht nicht für dich finden.

Du kannst dich auch bei deiner Datenschutzbehörde beschweren. In den Niederlanden ist das die [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Kinder

Lightvane ist nicht für Kinder gemacht, und wir erheben nicht wissentlich Daten über sie.

## Änderungen

Wenn eine neue Version von Lightvane hier etwas ändert, ändert sich diese Seite, bevor die Version erscheint, und ebenso das Datum oben.
