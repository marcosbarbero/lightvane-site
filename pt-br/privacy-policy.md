---
layout: lightvane
lang: pt-BR
title: "Política de privacidade do Lightvane"
description: "O que o Lightvane guarda no seu celular, o que envia para buscar uma previsão, o que o servidor guarda para as notificações e como apagar tudo."
updated: "2027-01-01T21:55:00+00:00"
permalink: /pt-br/privacy-policy/
key: privacy
---

# Política de privacidade do Lightvane

**Última atualização:** 1º de janeiro de 2027

O Lightvane é um app para iPhone e Android que Marcos Barbero desenvolve de forma independente nos Países Baixos. Barbero Software Consulting, a empresa de Marcos Barbero, é responsável pelos dados descritos aqui; o endereço está nos [termos de uso]({{ site.baseurl }}/pt-br/terms/). Perguntas e pedidos: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## Em resumo

- Não há conta. O Lightvane não sabe o seu nome nem o seu e-mail.
- Não há publicidade, análise de uso nem rastreamento, e os seus dados nunca são vendidos.
- Os seus lugares e os nomes deles ficam no seu celular.
- Para buscar uma previsão, o app envia as coordenadas de um lugar ao nosso servidor.
- O servidor só guarda os seus lugares se você quiser notificações, arredondados para cerca de um quilômetro e sem os nomes. Se você desativar as notificações, ele os apaga.

## O que fica no seu celular

Os seus lugares com nomes e coordenadas exatas, quais condições importam em cada um, quanto tempo você leva para chegar lá, os seus alarmes e as últimas previsões.

Apagar o app apaga tudo isso. Se você faz backup do celular, a Apple ou o Google pode incluir esses dados no backup, na sua própria conta. Nós não conseguimos ver esse backup.

## A sua localização

O Lightvane só pede a sua localização aproximada quando você toca em **Usar minha localização**, e só enquanto você usa o app. Ela vira um dos seus lugares. O Lightvane não segue você.

Para achar o nome desse lugar e para buscar outros, o app usa o serviço do próprio celular: o da Apple no iPhone, o do Google no Android. A Apple ou o Google recebe então as coordenadas ou as palavras que você digitou. O nosso servidor nunca recebe o que você digita.

## O que é enviado ao nosso servidor

O nosso servidor é compartilhado com o Viewpoint, outro app do mesmo desenvolvedor. Ele funciona em máquinas nossas, na UE.

| Quando | O que é enviado | O que é guardado |
|---|---|---|
| Você olha um lugar | As coordenadas dele | Guardamos a previsão daquele ponto, arredondado para cerca de 100 metros, por pouco tempo, para que outras pessoas também possam usá-la. Nada diz quem pediu |
| O app se conecta, cerca de uma vez por dia | Uma prova da Apple ou do Google de que esta é uma cópia autêntica do Lightvane, com um número aleatório para esta cópia | Não guardamos nada. A prova é conferida e descartada |
| Você quer notificações | Os seus lugares e quando avisar você | Guardamos o que a próxima seção lista |
{: .stack}

Como todo servidor, o nosso também vê o seu endereço IP. Ele o usa para conter enxurradas de pedidos, e o IP pode aparecer em registros técnicos junto com a hora e o tipo de pedido, mas sem o lugar. Usamos esses registros só para manter o serviço funcionando com segurança.

## Notificações

Se você permitir notificações, um servidor precisa acompanhar a previsão enquanto o seu celular dorme. Para isso ele guarda:

- o endereço que a Apple ou o Google dá ao seu celular para notificações, e o número aleatório desta cópia do app
- os seus lugares, **arredondados para cerca de um quilômetro**, sem nomes, e para cada um as condições que você desativou, o tempo que você leva para chegar e os alarmes que programou
- o seu fuso horário, a hora em que você quer ter notícias nossas e as suas horas de silêncio
- o que ele já contou a você, e aquilo de que você pediu para não ouvir mais

Nada disso é usado para outra coisa. Tudo é apagado quando

- você desativa as notificações no Lightvane
- a Apple ou o Google nos avisa que o app não está mais no seu celular
- o app fica 90 dias sem se conectar.

Cópias de segurança do banco de dados podem guardar isso por cerca de mais duas semanas.

A mensagem que chega ao seu celular traz a condição, a hora e o número aleatório do lugar. Quem acrescenta o nome é o seu celular.

## O mapa, que ainda vai chegar

O Lightvane ainda não tem mapa. Ele está sendo criado, e isto é o que vai enviar quando estiver disponível.

Sempre que o app mostrar o mapa, o seu celular vai baixar as partes diretamente de dois serviços: o mapa em si, do OpenFreeMap, com dados do OpenStreetMap, e o relevo, dos Terrain Tiles da Mapzen, hospedados pela Amazon Web Services. Os dois passam a ver o seu endereço IP e qual parte do mapa está aberta. Pode ser a região dos seus lugares. Eles não recebem os lugares em si nem os nomes deles. Essas partes não passam pelo nosso servidor.

Saiba mais nas políticas de privacidade do [OpenFreeMap](https://openfreemap.org/privacy/) e da [Amazon Web Services](https://aws.amazon.com/privacy/).

## Quem mais recebe alguma coisa

| Quem | O quê | Por quê |
|---|---|---|
| Open-Meteo | Coordenadas arredondadas para cerca de 100 metros, a partir do nosso servidor. Nunca o seu endereço IP | A previsão do tempo e do mar |
| Apple (iPhone) | A prova de app autêntico, as buscas de lugares, as notificações | São serviços do seu celular |
| Google (Android) | A prova de app autêntico, as buscas de lugares, as notificações pelo Firebase Cloud Messaging | São serviços do seu celular |
| Cloudflare | A conexão entre o app e o nosso servidor passa por ela, com o seu endereço IP | Proteção e criptografia |
| OpenFreeMap (quando houver mapa) | O seu endereço IP e qual parte do mapa está aberta | O mapa |
| Amazon Web Services (quando houver mapa) | O seu endereço IP e qual parte do mapa está aberta | O relevo do mapa |
| GitHub | O seu endereço IP quando você abre este site | Hospeda estas páginas |
{: .stack}

Apple, Google, Cloudflare, GitHub e Amazon podem tratar esses dados fora da UE, de acordo com as próprias políticas de privacidade.

Se você permitir nos ajustes do celular, a Apple ou o Google também nos envia relatórios quando o app trava. O Lightvane não acrescenta nada a eles.

## E-mail

Quando você nos escreve, usamos a sua mensagem só para responder e resolver o problema, e a apagamos quando não é mais necessária para isso.

## Os seus direitos

Pelo regulamento europeu de proteção de dados (GDPR), podemos usar esses dados porque são necessários para dar o que você pediu: uma previsão ou uma notificação. No caso dos registros técnicos, o motivo é o nosso interesse em um serviço seguro e que funcione. Você permite a localização e as notificações no celular, e pode voltar atrás ali a qualquer momento.

Você pode pedir uma cópia dos seus dados, pedir que sejam corrigidos ou apagados, ou se opor ao uso deles. O jeito mais rápido de apagar o que o servidor guarda é desativar as notificações. Como não há contas, em geral não sabemos qual registro é o seu, e por isso talvez não consigamos encontrá-lo.

Você também pode reclamar à autoridade de proteção de dados do seu país. Nos Países Baixos, é a [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Crianças

O Lightvane não é feito para crianças, e não coletamos conscientemente nada sobre elas.

## Mudanças

Se uma nova versão do Lightvane mudar algo do que está aqui, esta página muda antes de essa versão sair, e a data no topo também.
