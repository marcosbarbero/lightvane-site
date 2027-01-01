---
layout: lightvane
lang: fr
title: "Politique de confidentialité de Lightvane"
description: "Ce que Lightvane garde sur votre téléphone, ce qu’elle envoie pour une prévision, ce que le serveur garde pour les notifications, et comment l’effacer."
permalink: /fr/privacy-policy/
key: privacy
---

# Politique de confidentialité de Lightvane

**Dernière mise à jour :** 1er janvier 2027

Lightvane est une app pour iPhone et Android que Marcos Barbero développe de façon indépendante aux Pays-Bas. Barbero Software Consulting, l’entreprise de Marcos Barbero, est responsable des données décrites ici ; son adresse figure dans les [conditions d’utilisation]({{ site.baseurl }}/fr/terms/). Questions et demandes : **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## En bref

- Il n’y a pas de compte. Lightvane ne connaît ni votre nom ni votre adresse e-mail.
- Il n’y a ni publicité, ni mesure d’audience, ni pistage, et vos données ne sont jamais vendues.
- Vos lieux et leurs noms restent sur votre téléphone.
- Pour obtenir une prévision, l’app envoie les coordonnées d’un lieu à notre serveur.
- Le serveur ne garde vos lieux que si vous voulez des notifications, arrondis à un kilomètre environ et sans leurs noms. Désactivez les notifications, et il les efface.

## Ce qui reste sur votre téléphone

Vos lieux avec leurs noms et leurs coordonnées exactes, les conditions qui vous y intéressent, votre temps de trajet, vos alarmes et les dernières prévisions.

Supprimer l’app efface tout cela. Si vous sauvegardez votre téléphone, Apple ou Google peut l’inclure dans la sauvegarde, sur votre propre compte. Nous ne pouvons pas voir cette sauvegarde.

## Votre position

Lightvane ne demande votre position approximative que lorsque vous touchez **Utiliser ma position**, et seulement pendant que vous utilisez l’app. Elle devient l’un de vos lieux. Lightvane ne vous suit pas.

Pour trouver le nom de ce lieu et pour en chercher d’autres, l’app utilise le service de votre téléphone : celui d’Apple sur iPhone, celui de Google sur Android. Apple ou Google reçoit alors les coordonnées ou les mots que vous avez saisis. Notre serveur ne reçoit jamais ce que vous saisissez.

## Ce qui est envoyé à notre serveur

Notre serveur est partagé avec Viewpoint, une autre app du même développeur. Il fonctionne sur nos propres machines, dans l’UE.

| Quand | Ce qui est envoyé | Ce qui est gardé |
|---|---|---|
| Vous consultez un lieu | Ses coordonnées | Nous gardons la prévision pour ce point, arrondi à 100 mètres environ, peu de temps, afin que d’autres puissent aussi s’en servir. Rien n’indique qui l’a demandée |
| L’app se connecte, environ une fois par jour | Une preuve d’Apple ou de Google qu’il s’agit d’une copie authentique de Lightvane, avec un numéro aléatoire pour cette copie | Nous ne gardons rien. La preuve est vérifiée puis supprimée |
| Vous voulez des notifications | Vos lieux et le moment où vous prévenir | Nous gardons ce qu’énumère la section suivante |
{: .stack}

Comme tout serveur, le nôtre voit aussi votre adresse IP. Il s’en sert pour contenir les afflux de requêtes, et elle peut figurer dans des journaux techniques avec l’heure et le type de requête, mais sans le lieu. Ces journaux ne servent qu’à assurer le fonctionnement et la sécurité du service.

## Notifications

Si vous autorisez les notifications, un serveur doit surveiller la prévision pendant que votre téléphone dort. Pour cela, il garde :

- l’adresse qu’Apple ou Google attribue à votre téléphone pour les notifications, et le numéro aléatoire de cette copie de l’app
- vos lieux, **arrondis à un kilomètre environ**, sans noms, et pour chacun les conditions que vous avez désactivées, votre temps de trajet et les alarmes que vous avez programmées
- votre fuseau horaire, l’heure à laquelle vous voulez avoir de nos nouvelles et vos heures de silence
- ce qu’il vous a déjà signalé, et ce dont vous ne voulez plus entendre parler

Ces données ne servent à rien d’autre. Elles sont effacées quand

- vous désactivez les notifications dans Lightvane
- Apple ou Google nous signale que l’app n’est plus sur votre téléphone
- l’app ne s’est pas connectée depuis 90 jours.

Les copies de sauvegarde de la base de données peuvent les contenir environ deux semaines de plus.

Le message qui arrive sur votre téléphone contient la condition, l’heure et le numéro aléatoire du lieu. C’est votre téléphone qui ajoute le nom.

## Qui d’autre reçoit quelque chose

| Qui | Quoi | Pourquoi |
|---|---|---|
| Open-Meteo | Des coordonnées arrondies à 100 mètres environ, depuis notre serveur. Jamais votre adresse IP | La prévision de la météo et de la mer |
| Apple (iPhone) | La preuve d’une app authentique, les recherches de lieux, les notifications | Ce sont des services de votre téléphone |
| Google (Android) | La preuve d’une app authentique, les recherches de lieux, les notifications via Firebase Cloud Messaging | Ce sont des services de votre téléphone |
| Cloudflare | La connexion entre l’app et notre serveur y passe, avec votre adresse IP | Protection et chiffrement |
| GitHub | Votre adresse IP quand vous ouvrez ce site | Il héberge ces pages |
{: .stack}

Apple, Google, Cloudflare et GitHub peuvent traiter ces données hors de l’UE, selon leurs propres politiques de confidentialité.

Si vous l’autorisez dans les réglages de votre téléphone, Apple ou Google nous envoie aussi des rapports quand l’app plante. Lightvane n’y ajoute rien.

## E-mail

Quand vous nous écrivez, nous utilisons votre message uniquement pour vous répondre et corriger le problème, et nous le supprimons quand il n’est plus nécessaire pour cela.

## Vos droits

Selon le RGPD, nous pouvons utiliser ces données parce qu’elles sont nécessaires pour vous fournir ce que vous avez demandé : une prévision ou une notification. Pour les journaux techniques, la raison est notre intérêt à offrir un service sûr et qui fonctionne. Vous autorisez la position et les notifications sur votre téléphone, et pouvez y revenir à tout moment.

Vous pouvez demander une copie de vos données, leur correction ou leur effacement, ou vous opposer à leur utilisation. Le plus rapide pour effacer ce que garde le serveur est de désactiver les notifications. Comme il n’y a pas de comptes, nous ne pouvons généralement pas savoir quelle entrée est la vôtre, et ne pourrons donc peut-être pas la retrouver.

Vous pouvez aussi adresser une réclamation à votre autorité de protection des données. Aux Pays-Bas, c’est l’[Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Enfants

Lightvane n’est pas destinée aux enfants, et nous ne recueillons sciemment aucune donnée à leur sujet.

## Modifications

Si une nouvelle version de Lightvane change quoi que ce soit ici, cette page change avant la sortie de cette version, tout comme la date en haut.
