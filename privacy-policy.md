---
layout: lightvane
title: Lightvane privacy policy
description: What Lightvane keeps on your phone, what it sends to get a forecast, what the server keeps for notifications, and how to delete it.
updated: "2027-01-02T08:53:12+00:00"
permalink: /privacy-policy/
key: privacy
---

# Lightvane privacy policy

**Last updated:** 2 January 2027

Lightvane is an app for iPhone and Android by Marcos Barbero, an independent developer based in the Netherlands. Barbero Software Consulting, the business of Marcos Barbero, is responsible for the data described here; its address is in the [terms of use]({{ site.baseurl }}/terms/). Questions and requests: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## The short version

- There is no account. Lightvane doesn't know your name or email address.
- There is no advertising, no analytics and no tracking, and your data is never sold.
- Your places and their names are kept on your phone.
- To get a forecast, the app sends a place's coordinates to our server.
- Lightvane uses your location in the background, even when the app is closed, only if you turn on **Notice new places**. It is off until you do, and you can turn it off at any time. The check happens on your phone.
- Only if you want notifications does the server keep your places, rounded to about a kilometre and without their names. Switch notifications off and it deletes them.

## What stays on your phone

Your places with their names and exact coordinates, the areas you drew, which conditions matter to you, how long you need to get there, your alarms, your answers to **Did it happen?** and the last forecasts. Also what the App Store or Google Play last said about your subscription: the plan, the price and when it ends.

Widgets show your saved places from this. They never use your location.

Deleting the app deletes this. If you back up your phone, Apple or Google may include it in the backup under your own account. We can't see that backup. What the app remembers for **Notice new places** is never part of a backup.

## Your location

You don't have to share your location. Without it you can search for places, and everything else works. If you do share it, your approximate location is enough.

### While you use the app

- **Use my location** makes the place where you are one of your places.
- The button on the map that shows where you are only shows it there.
- Once you have allowed your location, the app also checks while it is open, at most every 15 minutes, whether you are more than 50 km from all your places. If you are, it offers to watch the sky there.

### Location in the background {#background-location}

**Lightvane uses your location in the background, even when the app is closed or not in use, if you turn on Notice new places.** It does this for one purpose: to notice when you arrive more than 50 km from all your places, and to offer to watch the sky there.

- **It is optional.** It is off until you turn it on. Lightvane first explains it, then your phone asks for your permission.
- **How often.** On Android the app checks about once an hour. On iPhone, iOS tells the app when you have moved by about 500 metres or more.
- **What stays on your phone.** Your location is compared with your places on the phone itself. Near one of your places, nothing is kept. Far from all of them, the phone keeps where you are, rounded to about a kilometre, and since when. It also remembers the last place it asked you about, so that it doesn't ask again. There is no history of where you have been.
- **What Apple or Google receives.** When you are far from all your places, the app sends the rounded coordinates to your phone's own service, Apple's on iPhone and Google's on Android, to get the name of the place. After you have been there for about 45 minutes, a notification with that name asks whether Lightvane should watch the sky there.
- **What reaches our server.** Nothing, unless you tap **Watch here**. Then the rounded place becomes one of your places, and the app sends its coordinates to get a forecast, as for any other place. If you have notifications on, the server also keeps it, as described below. About two days after you leave, the app removes the place, unless you keep it.

### How to turn it off

- In Lightvane: open **Alerts** and switch off **Notice new places**. The checks in the background stop at once, and the phone forgets where you are.
- In your phone's settings: allow Lightvane to use your location only while you use the app, or not at all.

It also stops when your trial or subscription ends, and when you delete the app.

### Names, search and directions

To find the name of a place, and to search for places, the app uses your phone's own service: Apple's on iPhone, Google's on Android. Apple or Google then receives the coordinates or the words you typed. Our server never gets what you type. **Directions** opens Apple's or Google's maps with the coordinates of the place.

We use your location for nothing else. It is never used for advertising or analytics, and never sold.

## What is sent to our server

Our server is shared with Viewpoint, another app by the same developer. It runs on our own machines in the EU. Until you start the free trial, the app only shows example places and sends our server nothing.

| When | What is sent | What is kept |
|---|---|---|
| You look at a place, an area or the weather on the map | The coordinates of the place, or of points spread over the area or the map | We keep the forecast for that spot, rounded to about 100 metres, for a short time so that others can use it too. Nothing says who asked |
| The app connects, about once a day | A proof from Apple or Google that this is a genuine copy of Lightvane, with a random number for this copy | We keep nothing. The proof is checked and dropped |
| You want notifications | Your places and when to tell you | We keep what the next section lists |
{: .stack}

The app also asks for the forecast of your saved places while it is closed: about every three hours if one of its widgets is on your screen, and shortly before an alarm.

Like every server, ours also sees your IP address. It uses it to hold off floods of requests, and it can appear in technical logs together with the time and the kind of request, but not the place. We use these logs only to keep the service running and safe. For the same reason it counts, for one day and without the places, how much each copy of the app asks for.

## Notifications

If you allow notifications, a server has to watch the forecast while your phone sleeps. For that it keeps:

- the address that Apple or Google gives your phone for notifications, and the random number for this copy of the app
- the places you want to hear about, **rounded to about a kilometre**, without names (not the areas you drew), and for each the conditions you switched off, the time you need to get there and the alarms you set
- your time zone, the time you want to hear from us and your quiet hours
- what it has already told you, and what you asked not to hear about again

It is used for nothing else. It is deleted when

- you switch notifications off in Lightvane
- you switch them off in your phone's settings, or your trial or subscription ends, as soon as you next open the app
- Apple or Google tells us that the app is gone from your phone
- the app hasn't been in touch for 90 days.

Backup copies of the database can hold it for about two more weeks.

The message that reaches your phone holds the condition, the time and the random number of the place. Your phone adds the name.

## The map

Whenever the app shows the map, your phone fetches the pieces directly from two services: the map itself from OpenFreeMap, with data from OpenStreetMap, and the hills from Mapzen's Terrain Tiles, which Amazon Web Services hosts. Both then see your IP address and which part of the map is open. That can be the area around your places or around you. They don't get the places themselves or their names. These pieces don't pass through our server.

More in the privacy policies of [OpenFreeMap](https://openfreemap.org/privacy/) and [Amazon Web Services](https://aws.amazon.com/privacy/).

## Trial and subscription

You pay through the App Store or Google Play. They handle the payment under their own privacy policies, and we never see your card. The app asks the store which plan you have, what it costs and when it ends, and keeps the answer on your phone. It doesn't send it to our server.

Apple and Google show us sales figures, and details of single orders such as the number, the date and the country. We don't link any of this to your places.

## Who else receives something

| Who | What | Why |
|---|---|---|
| Open-Meteo | Coordinates rounded to about 100 metres, from our server. Never your IP address | The weather and sea forecast |
| Apple (iPhone) | The proof of a genuine app, place searches, the coordinates of a place to find its name or the way there, payments, notifications | These are services of your phone |
| Google (Android) | The proof of a genuine app, place searches, the coordinates of a place to find its name or the way there, payments, notifications through Firebase Cloud Messaging | These are services of your phone |
| Cloudflare | The connection between the app and our server passes through it, with your IP address | Protection and encryption |
| OpenFreeMap | Your IP address and which part of the map is open | The map |
| Amazon Web Services | Your IP address and which part of the map is open | The hills on the map |
| GitHub | Your IP address when you open this website | It hosts these pages |
{: .stack}

Apple, Google, Cloudflare, GitHub and Amazon may handle this data outside the EU, under their own privacy policies.

If you allow it in your phone's settings, Apple or Google also sends us reports when the app crashes. Lightvane adds nothing to them.

## Email

When you write to us, we use your message only to answer you and to fix the problem, and delete it when it is no longer needed for that.

## Your rights

Under the GDPR we may use this data because it is needed to give you what you asked for: a forecast, or a notification. For the technical logs the reason is our interest in a safe and working service. We use your location only with your consent, in the background too. You allow location and notifications on your phone, and can take that back there at any time.

You can ask for a copy of your data, have it corrected or deleted, or object to its use. The quickest way to delete what the server keeps is to switch notifications off. Since there are no accounts, we usually can't tell which entry is yours, so we may not be able to find it for you.

You can also complain to your data protection authority. In the Netherlands that is the [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Children

Lightvane isn't made for children, and we don't knowingly collect anything about them.

## Changes

If a new version of Lightvane changes anything here, this page changes before that version comes out, and so does the date at the top.
