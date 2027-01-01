---
layout: lightvane
title: Lightvane privacy policy
description: What Lightvane keeps on your phone, what it sends to get a forecast, what the server keeps for notifications, and how to delete it.
updated: "2027-01-01T21:55:00+00:00"
permalink: /privacy-policy/
key: privacy
---

# Lightvane privacy policy

**Last updated:** 1 January 2027

Lightvane is an app for iPhone and Android by Marcos Barbero, an independent developer based in the Netherlands. Barbero Software Consulting, the business of Marcos Barbero, is responsible for the data described here; its address is in the [terms of use]({{ site.baseurl }}/terms/). Questions and requests: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## The short version

- There is no account. Lightvane doesn't know your name or email address.
- There is no advertising, no analytics and no tracking, and your data is never sold.
- Your places and their names are kept on your phone.
- To get a forecast, the app sends a place's coordinates to our server.
- Only if you want notifications does the server keep your places, rounded to about a kilometre and without their names. Switch notifications off and it deletes them.

## What stays on your phone

Your places with their names and exact coordinates, which conditions matter to you there, how long you need to get there, your alarms, and the last forecasts.

Deleting the app deletes this. If you back up your phone, Apple or Google may include it in the backup under your own account. We can't see that backup.

## Your location

Lightvane asks for your approximate location only when you tap **Use my location**, and only while you use the app. It becomes one of your places. Lightvane doesn't follow you.

To find the name of that place, and to search for others, the app uses your phone's own service: Apple's on iPhone, Google's on Android. Apple or Google then receives the coordinates or the words you typed. Our server never gets what you type.

## What is sent to our server

Our server is shared with Viewpoint, another app by the same developer. It runs on our own machines in the EU.

| When | What is sent | What is kept |
|---|---|---|
| You look at a place | Its coordinates | We keep the forecast for that spot, rounded to about 100 metres, for a short time so that others can use it too. Nothing says who asked |
| The app connects, about once a day | A proof from Apple or Google that this is a genuine copy of Lightvane, with a random number for this copy | We keep nothing. The proof is checked and dropped |
| You want notifications | Your places and when to tell you | We keep what the next section lists |
{: .stack}

Like every server, ours also sees your IP address. It uses it to hold off floods of requests, and it can appear in technical logs together with the time and the kind of request, but not the place. We use these logs only to keep the service running and safe.

## Notifications

If you allow notifications, a server has to watch the forecast while your phone sleeps. For that it keeps:

- the address that Apple or Google gives your phone for notifications, and the random number for this copy of the app
- your places, **rounded to about a kilometre**, without names, and for each the conditions you switched off, the time you need to get there and the alarms you set
- your time zone, the time you want to hear from us and your quiet hours
- what it has already told you, and what you asked not to hear about again

It is used for nothing else. It is deleted when

- you switch notifications off in Lightvane
- Apple or Google tells us that the app is gone from your phone
- the app hasn't been in touch for 90 days.

Backup copies of the database can hold it for about two more weeks.

The message that reaches your phone holds the condition, the time and the random number of the place. Your phone adds the name.

## The map, still to come

Lightvane doesn't have a map yet. We are building one, and this is what it will send once it is there.

Whenever the app shows the map, your phone fetches the pieces directly from two services: the map itself from OpenFreeMap, with data from OpenStreetMap, and the hills from Mapzen's Terrain Tiles, which Amazon Web Services hosts. Both then see your IP address and which part of the map is open. That can be the area around your places. They don't get the places themselves or their names. These pieces don't pass through our server.

More in the privacy policies of [OpenFreeMap](https://openfreemap.org/privacy/) and [Amazon Web Services](https://aws.amazon.com/privacy/).

## Who else receives something

| Who | What | Why |
|---|---|---|
| Open-Meteo | Coordinates rounded to about 100 metres, from our server. Never your IP address | The weather and sea forecast |
| Apple (iPhone) | The proof of a genuine app, place searches, notifications | These are services of your phone |
| Google (Android) | The proof of a genuine app, place searches, notifications through Firebase Cloud Messaging | These are services of your phone |
| Cloudflare | The connection between the app and our server passes through it, with your IP address | Protection and encryption |
| OpenFreeMap (once the map is there) | Your IP address and which part of the map is open | The map |
| Amazon Web Services (once the map is there) | Your IP address and which part of the map is open | The hills on the map |
| GitHub | Your IP address when you open this website | It hosts these pages |
{: .stack}

Apple, Google, Cloudflare, GitHub and Amazon may handle this data outside the EU, under their own privacy policies.

If you allow it in your phone's settings, Apple or Google also sends us reports when the app crashes. Lightvane adds nothing to them.

## Email

When you write to us, we use your message only to answer you and to fix the problem, and delete it when it is no longer needed for that.

## Your rights

Under the GDPR we may use this data because it is needed to give you what you asked for: a forecast, or a notification. For the technical logs the reason is our interest in a safe and working service. You allow location and notifications on your phone, and can take that back there at any time.

You can ask for a copy of your data, have it corrected or deleted, or object to its use. The quickest way to delete what the server keeps is to switch notifications off. Since there are no accounts, we usually can't tell which entry is yours, so we may not be able to find it for you.

You can also complain to your data protection authority. In the Netherlands that is the [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Children

Lightvane isn't made for children, and we don't knowingly collect anything about them.

## Changes

If a new version of Lightvane changes anything here, this page changes before that version comes out, and so does the date at the top.
