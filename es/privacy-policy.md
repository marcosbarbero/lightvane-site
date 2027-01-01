---
layout: lightvane
lang: es
title: "Política de privacidad de Lightvane"
description: "Qué guarda Lightvane en tu teléfono, qué envía para obtener un pronóstico, qué conserva el servidor para las notificaciones y cómo borrarlo."
updated: "2027-01-01T21:55:00+00:00"
permalink: /es/privacy-policy/
key: privacy
---

# Política de privacidad de Lightvane

**Última actualización:** 1 de enero de 2027

Lightvane es una aplicación para iPhone y Android que Marcos Barbero desarrolla de forma independiente en los Países Bajos. Barbero Software Consulting, la empresa de Marcos Barbero, es responsable de los datos que se describen aquí; su dirección está en las [condiciones de uso]({{ site.baseurl }}/es/terms/). Preguntas y solicitudes: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## En pocas palabras

- No hay cuenta. Lightvane no conoce tu nombre ni tu correo electrónico.
- No hay publicidad, ni analíticas, ni seguimiento, y tus datos nunca se venden.
- Tus lugares y sus nombres se guardan en tu teléfono.
- Para obtener un pronóstico, la aplicación envía las coordenadas de un lugar a nuestro servidor.
- El servidor solo guarda tus lugares si quieres notificaciones, redondeados a un kilómetro aproximadamente y sin sus nombres. Si desactivas las notificaciones, los borra.

## Qué se queda en tu teléfono

Tus lugares con sus nombres y coordenadas exactas, qué condiciones te importan en cada uno, cuánto tardas en llegar, tus alarmas y los últimos pronósticos.

Al eliminar la aplicación se borra todo esto. Si haces copias de seguridad del teléfono, Apple o Google pueden incluirlo en la copia, en tu propia cuenta. Nosotros no podemos ver esa copia.

## Tu ubicación

Lightvane pide tu ubicación aproximada solo cuando tocas **Usar mi ubicación**, y solo mientras usas la aplicación. Se convierte en uno de tus lugares. Lightvane no te sigue.

Para encontrar el nombre de ese lugar y para buscar otros, la aplicación usa el servicio de tu propio teléfono: el de Apple en el iPhone y el de Google en Android. Apple o Google reciben entonces las coordenadas o las palabras que has escrito. Nuestro servidor nunca recibe lo que escribes.

## Qué se envía a nuestro servidor

Nuestro servidor se comparte con Viewpoint, otra aplicación del mismo desarrollador. Funciona en nuestras propias máquinas, en la UE.

| Cuándo | Qué se envía | Qué se guarda |
|---|---|---|
| Consultas un lugar | Sus coordenadas | Guardamos el pronóstico de ese punto, redondeado a unos 100 metros, durante poco tiempo para que otros también puedan usarlo. Nada indica quién lo pidió |
| La aplicación se conecta, más o menos una vez al día | Una prueba de Apple o Google de que es una copia auténtica de Lightvane, con un número aleatorio para esta copia | No guardamos nada. La prueba se comprueba y se descarta |
| Quieres notificaciones | Tus lugares y cuándo avisarte | Guardamos lo que se detalla en el apartado siguiente |
{: .stack}

Como cualquier servidor, el nuestro también ve tu dirección IP. La usa para frenar avalanchas de peticiones, y puede aparecer en registros técnicos junto con la hora y el tipo de petición, pero no el lugar. Usamos esos registros solo para que el servicio funcione y sea seguro.

## Notificaciones

Si permites las notificaciones, un servidor tiene que vigilar el pronóstico mientras tu teléfono duerme. Para eso guarda:

- la dirección que Apple o Google asignan a tu teléfono para las notificaciones, y el número aleatorio de esta copia de la aplicación
- tus lugares, **redondeados a un kilómetro aproximadamente**, sin nombres, y para cada uno las condiciones que has desactivado, el tiempo que tardas en llegar y las alarmas que has puesto
- tu zona horaria, la hora a la que quieres que te avisemos y tus horas de silencio
- lo que ya te ha contado y aquello de lo que no quieres volver a saber

No se usa para nada más. Se borra cuando

- desactivas las notificaciones en Lightvane
- Apple o Google nos dicen que la aplicación ya no está en tu teléfono
- la aplicación lleva 90 días sin conectarse.

Las copias de seguridad de la base de datos pueden conservarlo unas dos semanas más.

El mensaje que llega a tu teléfono contiene la condición, la hora y el número aleatorio del lugar. El nombre lo añade tu teléfono.

## El mapa, que aún está por llegar

Lightvane todavía no tiene mapa. Lo estamos creando, y esto es lo que enviará cuando esté disponible.

Cada vez que la aplicación muestre el mapa, tu teléfono descargará sus partes directamente de dos servicios: el mapa en sí, de OpenFreeMap, con datos de OpenStreetMap, y el relieve, de los Terrain Tiles de Mapzen, alojados en Amazon Web Services. Ambos verán entonces tu dirección IP y qué parte del mapa está abierta. Puede ser la zona de tus lugares. No reciben los lugares en sí ni sus nombres. Estas partes no pasan por nuestro servidor.

Más información en las políticas de privacidad de [OpenFreeMap](https://openfreemap.org/privacy/) y [Amazon Web Services](https://aws.amazon.com/privacy/).

## Quién más recibe algo

| Quién | Qué | Por qué |
|---|---|---|
| Open-Meteo | Coordenadas redondeadas a unos 100 metros, desde nuestro servidor. Nunca tu dirección IP | El pronóstico del tiempo y del mar |
| Apple (iPhone) | La prueba de aplicación auténtica, las búsquedas de lugares, las notificaciones | Son servicios de tu teléfono |
| Google (Android) | La prueba de aplicación auténtica, las búsquedas de lugares, las notificaciones a través de Firebase Cloud Messaging | Son servicios de tu teléfono |
| Cloudflare | La conexión entre la aplicación y nuestro servidor pasa por él, con tu dirección IP | Protección y cifrado |
| OpenFreeMap (cuando haya mapa) | Tu dirección IP y qué parte del mapa está abierta | El mapa |
| Amazon Web Services (cuando haya mapa) | Tu dirección IP y qué parte del mapa está abierta | El relieve del mapa |
| GitHub | Tu dirección IP cuando abres esta web | Aloja estas páginas |
{: .stack}

Apple, Google, Cloudflare, GitHub y Amazon pueden tratar estos datos fuera de la UE, según sus propias políticas de privacidad.

Si lo permites en los ajustes de tu teléfono, Apple o Google también nos envían informes cuando la aplicación falla. Lightvane no les añade nada.

## Correo electrónico

Cuando nos escribes, usamos tu mensaje solo para responderte y resolver el problema, y lo borramos cuando ya no hace falta para eso.

## Tus derechos

Según el RGPD podemos usar estos datos porque son necesarios para darte lo que has pedido: un pronóstico o una notificación. En el caso de los registros técnicos, el motivo es nuestro interés en que el servicio sea seguro y funcione. La ubicación y las notificaciones las permites en tu teléfono, y allí puedes retirar el permiso en cualquier momento.

Puedes pedir una copia de tus datos, que se corrijan o se borren, u oponerte a su uso. La forma más rápida de borrar lo que guarda el servidor es desactivar las notificaciones. Como no hay cuentas, normalmente no podemos saber qué entrada es la tuya, así que quizá no podamos encontrártela.

También puedes presentar una reclamación ante tu autoridad de protección de datos. En los Países Bajos es la [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Menores

Lightvane no está hecha para niños, y no recogemos a sabiendas ningún dato sobre ellos.

## Cambios

Si una nueva versión de Lightvane cambia algo de lo que se dice aquí, esta página cambia antes de que salga esa versión, igual que la fecha de arriba.
