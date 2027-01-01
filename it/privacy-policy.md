---
layout: lightvane
lang: it
title: "Informativa sulla privacy di Lightvane"
description: "Che cosa conserva Lightvane sul telefono, che cosa invia per una previsione, che cosa tiene il server per le notifiche e come eliminarlo."
updated: "2027-01-01T21:55:00+00:00"
permalink: /it/privacy-policy/
key: privacy
---

# Informativa sulla privacy di Lightvane

**Ultimo aggiornamento:** 1 gennaio 2027

Lightvane è un’app per iPhone e Android che Marcos Barbero sviluppa in modo indipendente nei Paesi Bassi. Barbero Software Consulting, l’impresa di Marcos Barbero, è responsabile dei dati descritti qui; l’indirizzo è nelle [condizioni d’uso]({{ site.baseurl }}/it/terms/). Domande e richieste: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## In breve

- Non c’è nessun account. Lightvane non conosce il tuo nome né il tuo indirizzo e-mail.
- Non ci sono pubblicità, statistiche d’uso né tracciamento, e i tuoi dati non vengono mai venduti.
- I tuoi luoghi e i loro nomi restano sul telefono.
- Per ottenere una previsione, l’app invia le coordinate di un luogo al nostro server.
- Il server conserva i tuoi luoghi solo se vuoi le notifiche, arrotondati a circa un chilometro e senza i nomi. Se disattivi le notifiche, li elimina.

## Che cosa resta sul telefono

I tuoi luoghi con i nomi e le coordinate esatte, le condizioni che ti interessano in ciascuno, quanto ti serve per arrivarci, le sveglie e le ultime previsioni.

Eliminando l’app elimini tutto questo. Se fai il backup del telefono, Apple o Google potrebbero includerlo nel backup, nel tuo account. Noi non possiamo vedere quel backup.

## La tua posizione

Lightvane chiede la posizione approssimativa solo quando tocchi **Usa la mia posizione**, e solo mentre usi l’app. Diventa uno dei tuoi luoghi. Lightvane non ti segue.

Per trovare il nome di quel luogo e per cercarne altri, l’app usa il servizio del telefono: quello di Apple su iPhone, quello di Google su Android. Apple o Google ricevono quindi le coordinate o le parole che hai scritto. Il nostro server non riceve mai quello che scrivi.

## Che cosa viene inviato al nostro server

Il nostro server è condiviso con Viewpoint, un’altra app dello stesso sviluppatore. Funziona su macchine nostre, nell’UE.

| Quando | Che cosa viene inviato | Che cosa viene conservato |
|---|---|---|
| Guardi un luogo | Le sue coordinate | Conserviamo la previsione di quel punto, arrotondato a circa 100 metri, per poco tempo, così possono usarla anche altri. Niente indica chi l’ha chiesta |
| L’app si collega, circa una volta al giorno | Una prova di Apple o Google che questa è una copia autentica di Lightvane, con un numero casuale per questa copia | Non conserviamo nulla. La prova viene verificata e scartata |
| Vuoi le notifiche | I tuoi luoghi e quando avvisarti | Conserviamo quello che elenca la sezione seguente |
{: .stack}

Come ogni server, anche il nostro vede il tuo indirizzo IP. Lo usa per respingere ondate di richieste, e può comparire nei registri tecnici insieme all’ora e al tipo di richiesta, ma senza il luogo. Usiamo questi registri solo per mantenere il servizio attivo e sicuro.

## Notifiche

Se consenti le notifiche, un server deve controllare la previsione mentre il telefono dorme. Per farlo conserva:

- l’indirizzo che Apple o Google assegnano al telefono per le notifiche, e il numero casuale di questa copia dell’app
- i tuoi luoghi, **arrotondati a circa un chilometro**, senza nomi, e per ciascuno le condizioni che hai disattivato, il tempo che ti serve per arrivarci e le sveglie che hai impostato
- il tuo fuso orario, l’ora in cui vuoi ricevere notizie da noi e le ore di silenzio
- quello che ti ha già segnalato e quello di cui hai chiesto di non sapere più nulla

Non viene usato per nient’altro. Viene eliminato quando

- disattivi le notifiche in Lightvane
- Apple o Google ci dicono che l’app non è più sul telefono
- l’app non si collega da 90 giorni.

Le copie di backup del database possono contenerlo per altre due settimane circa.

Il messaggio che arriva sul telefono contiene la condizione, l’ora e il numero casuale del luogo. Il nome lo aggiunge il telefono.

## La mappa, ancora in arrivo

Lightvane non ha ancora una mappa. È in preparazione, e questo è ciò che invierà quando ci sarà.

Ogni volta che l’app mostrerà la mappa, il tuo telefono ne scaricherà le parti direttamente da due servizi: la mappa vera e propria da OpenFreeMap, con dati di OpenStreetMap, e i rilievi dai Terrain Tiles di Mapzen, ospitati da Amazon Web Services. Entrambi vedono allora il tuo indirizzo IP e quale parte della mappa è aperta. Può essere la zona dei tuoi luoghi. Non ricevono i luoghi stessi né i loro nomi. Queste parti non passano dal nostro server.

Maggiori dettagli nelle informative sulla privacy di [OpenFreeMap](https://openfreemap.org/privacy/) e [Amazon Web Services](https://aws.amazon.com/privacy/).

## Chi altro riceve qualcosa

| Chi | Che cosa | Perché |
|---|---|---|
| Open-Meteo | Coordinate arrotondate a circa 100 metri, dal nostro server. Mai il tuo indirizzo IP | Le previsioni del tempo e del mare |
| Apple (iPhone) | La prova che l’app è autentica, le ricerche di luoghi, le notifiche | Sono servizi del telefono |
| Google (Android) | La prova che l’app è autentica, le ricerche di luoghi, le notifiche tramite Firebase Cloud Messaging | Sono servizi del telefono |
| Cloudflare | La connessione tra l’app e il nostro server passa da qui, con il tuo indirizzo IP | Protezione e cifratura |
| OpenFreeMap (quando ci sarà la mappa) | Il tuo indirizzo IP e quale parte della mappa è aperta | La mappa |
| Amazon Web Services (quando ci sarà la mappa) | Il tuo indirizzo IP e quale parte della mappa è aperta | I rilievi sulla mappa |
| GitHub | Il tuo indirizzo IP quando apri questo sito | Ospita queste pagine |
{: .stack}

Apple, Google, Cloudflare, GitHub e Amazon possono trattare questi dati fuori dall’UE, secondo le proprie informative sulla privacy.

Se lo consenti nelle impostazioni del telefono, Apple o Google ci inviano anche i rapporti quando l’app si blocca. Lightvane non vi aggiunge nulla.

## E-mail

Quando ci scrivi usiamo il tuo messaggio solo per risponderti e risolvere il problema, e lo eliminiamo quando non serve più a questo scopo.

## I tuoi diritti

In base al GDPR possiamo usare questi dati perché servono a darti quello che hai chiesto: una previsione o una notifica. Per i registri tecnici il motivo è il nostro interesse a un servizio sicuro e funzionante. Posizione e notifiche le consenti sul telefono, e lì puoi revocarle in qualsiasi momento.

Puoi chiedere una copia dei tuoi dati, farli correggere o eliminare, oppure opporti al loro uso. Il modo più rapido per eliminare ciò che conserva il server è disattivare le notifiche. Non essendoci account, di solito non possiamo sapere quale voce sia la tua, quindi potremmo non riuscire a trovarla.

Puoi anche presentare reclamo alla tua autorità per la protezione dei dati. Nei Paesi Bassi è l’[Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Minori

Lightvane non è pensata per i bambini, e non raccogliamo consapevolmente alcun dato su di loro.

## Modifiche

Se una nuova versione di Lightvane cambia qualcosa di quanto scritto qui, questa pagina cambia prima che esca quella versione, e così la data in alto.
