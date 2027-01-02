---
layout: lightvane
lang: pt-BR
title: "Política de privacidade do Lightvane"
description: "O que o Lightvane guarda no seu celular, o que envia para buscar uma previsão, o que o servidor guarda para as notificações e como apagar tudo."
updated: "2027-01-02T08:53:12+00:00"
permalink: /pt-br/privacy-policy/
key: privacy
---

# Política de privacidade do Lightvane

**Última atualização:** 2 de janeiro de 2027

O Lightvane é um app para iPhone e Android que Marcos Barbero desenvolve de forma independente nos Países Baixos. Barbero Software Consulting, a empresa de Marcos Barbero, é responsável pelos dados descritos aqui; o endereço está nos [termos de uso]({{ site.baseurl }}/pt-br/terms/). Perguntas e pedidos: **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**.

## Em resumo

- Não há conta. O Lightvane não sabe o seu nome nem o seu e-mail.
- Não há publicidade, análise de uso nem rastreamento, e os seus dados nunca são vendidos.
- Os seus lugares e os nomes deles ficam no seu celular.
- Para buscar uma previsão, o app envia as coordenadas de um lugar ao nosso servidor.
- O Lightvane só usa a sua localização em segundo plano, mesmo com o app fechado, se você ativar **Perceber lugares novos**. Fica desativado até você ligar, e dá para desligar a qualquer momento. A verificação acontece no seu celular.
- O servidor só guarda os seus lugares se você quiser notificações, arredondados para cerca de um quilômetro e sem os nomes. Se você desativar as notificações, ele os apaga.

## O que fica no seu celular

Os seus lugares com nomes e coordenadas exatas, as áreas que você desenhou, quais condições importam para você, quanto tempo você leva para chegar lá, os seus alarmes, as suas respostas a **Aconteceu?** e as últimas previsões. Também o que a App Store ou o Google Play disse por último sobre a sua assinatura: o plano, o preço e quando termina.

Os widgets mostram os seus lugares salvos a partir desses dados. Eles nunca usam a sua localização.

Apagar o app apaga tudo isso. Se você faz backup do celular, a Apple ou o Google pode incluir esses dados no backup, na sua própria conta. Nós não conseguimos ver esse backup. O que o app guarda para **Perceber lugares novos** nunca entra em um backup.

## A sua localização

Você não precisa compartilhar a sua localização. Sem ela, dá para buscar lugares, e todo o resto funciona. Se você compartilhar, basta a localização aproximada.

### Enquanto você usa o app

- **Usar minha localização** transforma o ponto onde você está em um dos seus lugares.
- O botão do mapa que mostra onde você está apenas mostra a localização ali.
- Depois que você permite a localização, o app também verifica, enquanto está aberto e no máximo a cada 15 minutos, se você está a mais de 50 km de todos os seus lugares. Se estiver, ele se oferece para observar o céu ali.

### Localização em segundo plano {#background-location}

**O Lightvane usa a sua localização em segundo plano, mesmo quando o app está fechado ou não está em uso, se você ativar “Perceber lugares novos”.** Isso tem uma única finalidade: perceber quando você chega a mais de 50 km de todos os seus lugares e se oferecer para observar o céu ali.

- **É opcional.** Fica desativado até você ligar. Primeiro o Lightvane explica, depois o celular pede a sua permissão.
- **Com que frequência.** No Android, o app verifica cerca de uma vez por hora. No iPhone, o iOS avisa o app quando você se desloca cerca de 500 metros ou mais.
- **O que fica no seu celular.** A sua localização é comparada com os seus lugares no próprio celular. Perto de um dos seus lugares, nada é guardado. Longe de todos, o celular guarda onde você está, arredondado para cerca de um quilômetro, e desde quando. Ele também lembra o último lugar sobre o qual perguntou, para não perguntar de novo. Não existe histórico de onde você esteve.
- **O que a Apple ou o Google recebe.** Quando você está longe de todos os seus lugares, o app envia as coordenadas arredondadas ao serviço do celular, o da Apple no iPhone e o do Google no Android, para saber o nome do lugar. Depois de cerca de 45 minutos ali, uma notificação com esse nome pergunta se o Lightvane deve observar o céu naquele lugar.
- **O que chega ao nosso servidor.** Nada, a menos que você toque em **Observar aqui**. Aí o lugar arredondado vira um dos seus, e o app envia as coordenadas dele para buscar uma previsão, como faz com qualquer outro. Se as notificações estiverem ativadas, o servidor também guarda o lugar, como descrito abaixo. Cerca de dois dias depois que você vai embora, o app remove o lugar, a menos que você o mantenha.

### Como desativar

- No Lightvane: abra **Avisos** e desative **Perceber lugares novos**. As verificações em segundo plano param na hora, e o celular esquece onde você está.
- Nos ajustes do celular: permita que o Lightvane use a sua localização só durante o uso do app, ou nunca.

Também para quando o seu teste ou a sua assinatura termina, e quando você apaga o app.

### Nomes, busca e rotas

Para achar o nome de um lugar e para buscar lugares, o app usa o serviço do próprio celular: o da Apple no iPhone, o do Google no Android. A Apple ou o Google recebe então as coordenadas ou as palavras que você digitou. O nosso servidor nunca recebe o que você digita. **Rotas** abre os mapas da Apple ou do Google com as coordenadas do lugar.

Não usamos a sua localização para mais nada. Ela nunca serve para publicidade nem análise de uso, e nunca é vendida.

## O que é enviado ao nosso servidor

O nosso servidor é compartilhado com o Viewpoint, outro app do mesmo desenvolvedor. Ele funciona em máquinas nossas, na UE. Até você começar o teste grátis, o app só mostra lugares de exemplo e não envia nada ao nosso servidor.

| Quando | O que é enviado | O que é guardado |
|---|---|---|
| Você olha um lugar, uma área ou o tempo no mapa | As coordenadas do lugar, ou de pontos espalhados pela área ou pelo mapa | Guardamos a previsão daquele ponto, arredondado para cerca de 100 metros, por pouco tempo, para que outras pessoas também possam usá-la. Nada diz quem pediu |
| O app se conecta, cerca de uma vez por dia | Uma prova da Apple ou do Google de que esta é uma cópia autêntica do Lightvane, com um número aleatório para esta cópia | Não guardamos nada. A prova é conferida e descartada |
| Você quer notificações | Os seus lugares e quando avisar você | Guardamos o que a próxima seção lista |
{: .stack}

O app também busca a previsão dos seus lugares salvos enquanto está fechado: cerca de três em três horas, se houver um widget dele na sua tela, e pouco antes de um alarme.

Como todo servidor, o nosso também vê o seu endereço IP. Ele o usa para conter enxurradas de pedidos, e o IP pode aparecer em registros técnicos junto com a hora e o tipo de pedido, mas sem o lugar. Usamos esses registros só para manter o serviço funcionando com segurança. Pelo mesmo motivo, ele conta, por um dia e sem os lugares, quanto cada cópia do app pede.

## Notificações

Se você permitir notificações, um servidor precisa acompanhar a previsão enquanto o seu celular dorme. Para isso ele guarda:

- o endereço que a Apple ou o Google dá ao seu celular para notificações, e o número aleatório desta cópia do app
- os lugares de que você quer ter notícias, **arredondados para cerca de um quilômetro**, sem nomes (não as áreas que você desenhou), e para cada um as condições que você desativou, o tempo que você leva para chegar e os alarmes que programou
- o seu fuso horário, a hora em que você quer ter notícias nossas e as suas horas de silêncio
- o que ele já contou a você, e aquilo de que você pediu para não ouvir mais

Nada disso é usado para outra coisa. Tudo é apagado quando

- você desativa as notificações no Lightvane
- você as desativa nos ajustes do celular, ou o seu teste ou a sua assinatura termina, assim que você abrir o app de novo
- a Apple ou o Google nos avisa que o app não está mais no seu celular
- o app fica 90 dias sem se conectar.

Cópias de segurança do banco de dados podem guardar isso por cerca de mais duas semanas.

A mensagem que chega ao seu celular traz a condição, a hora e o número aleatório do lugar. Quem acrescenta o nome é o seu celular.

## O mapa

Sempre que o app mostra o mapa, o seu celular baixa as partes diretamente de dois serviços: o mapa em si, do OpenFreeMap, com dados do OpenStreetMap, e o relevo, dos Terrain Tiles da Mapzen, hospedados pela Amazon Web Services. Os dois passam a ver o seu endereço IP e qual parte do mapa está aberta. Pode ser a região dos seus lugares ou aquela onde você está. Eles não recebem os lugares em si nem os nomes deles. Essas partes não passam pelo nosso servidor.

Saiba mais nas políticas de privacidade do [OpenFreeMap](https://openfreemap.org/privacy/) e da [Amazon Web Services](https://aws.amazon.com/privacy/).

## Teste e assinatura

Você paga pela App Store ou pelo Google Play. Eles cuidam do pagamento de acordo com as próprias políticas de privacidade, e nós nunca vemos o seu cartão. O app pergunta à loja qual é o seu plano, quanto custa e quando termina, e guarda a resposta no seu celular. Ele não a envia ao nosso servidor.

A Apple e o Google nos mostram números de vendas e detalhes de pedidos, como o número, a data e o país. Não relacionamos nada disso com os seus lugares.

## Quem mais recebe alguma coisa

| Quem | O quê | Por quê |
|---|---|---|
| Open-Meteo | Coordenadas arredondadas para cerca de 100 metros, a partir do nosso servidor. Nunca o seu endereço IP | A previsão do tempo e do mar |
| Apple (iPhone) | A prova de app autêntico, as buscas de lugares, as coordenadas de um lugar para achar o nome dele ou o caminho, os pagamentos, as notificações | São serviços do seu celular |
| Google (Android) | A prova de app autêntico, as buscas de lugares, as coordenadas de um lugar para achar o nome dele ou o caminho, os pagamentos, as notificações pelo Firebase Cloud Messaging | São serviços do seu celular |
| Cloudflare | A conexão entre o app e o nosso servidor passa por ela, com o seu endereço IP | Proteção e criptografia |
| OpenFreeMap | O seu endereço IP e qual parte do mapa está aberta | O mapa |
| Amazon Web Services | O seu endereço IP e qual parte do mapa está aberta | O relevo do mapa |
| GitHub | O seu endereço IP quando você abre este site | Hospeda estas páginas |
{: .stack}

Apple, Google, Cloudflare, GitHub e Amazon podem tratar esses dados fora da UE, de acordo com as próprias políticas de privacidade.

Se você permitir nos ajustes do celular, a Apple ou o Google também nos envia relatórios quando o app trava. O Lightvane não acrescenta nada a eles.

## E-mail

Quando você nos escreve, usamos a sua mensagem só para responder e resolver o problema, e a apagamos quando não é mais necessária para isso.

## Os seus direitos

Pelo regulamento europeu de proteção de dados (GDPR), podemos usar esses dados porque são necessários para dar o que você pediu: uma previsão ou uma notificação. No caso dos registros técnicos, o motivo é o nosso interesse em um serviço seguro e que funcione. Só usamos a sua localização com o seu consentimento, também em segundo plano. Você permite a localização e as notificações no celular, e pode voltar atrás ali a qualquer momento.

Você pode pedir uma cópia dos seus dados, pedir que sejam corrigidos ou apagados, ou se opor ao uso deles. O jeito mais rápido de apagar o que o servidor guarda é desativar as notificações. Como não há contas, em geral não sabemos qual registro é o seu, e por isso talvez não consigamos encontrá-lo.

Você também pode reclamar à autoridade de proteção de dados do seu país. Nos Países Baixos, é a [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl).

## Crianças

O Lightvane não é feito para crianças, e não coletamos conscientemente nada sobre elas.

## Mudanças

Se uma nova versão do Lightvane mudar algo do que está aqui, esta página muda antes de essa versão sair, e a data no topo também.
