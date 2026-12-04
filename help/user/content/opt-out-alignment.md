---
title: Alinhar opções de não participação de email a [!DNL Marketo Engage]
description: Saiba como manter cancelamentos de assinatura de email alinhados entre [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] e uma instância de produção [!DNL Marketo Engage].
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# Alinhar opções de não participação de email a [!DNL Marketo Engage] {#align-opt-outs}

Se você também usa uma instância de produção [!DNL Marketo Engage], é possível manter os recusas de email (cancelamentos de assinatura) alinhados entre [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] e [!DNL Marketo Engage]. Uma pessoa que cancela a assinatura em um sistema é então suprimida em todos eles. Uma instância de produção [!DNL Marketo Engage] é opcional, portanto, esta página se aplica somente se você usar uma. Para obter informações sobre como [!DNL Journey Optimizer B2B Edition] avalia o consentimento ao enviar, consulte [Preferências de consentimento](./channels-consent-preferences.md).

## Sistemas envolvidos {#align-systems}

| Sistema | Função no alinhamento de recusa |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | O repositório de perfis e a fonte da verdade para [!DNL Journey Optimizer B2B Edition]. Ele contém o atributo de consentimento que todas as fontes atualizam. |
| [!DNL Journey Optimizer B2B Edition] | Envia email e captura cancelamentos de assinatura por meio de um evento de cancelamento de assinatura de email. |
| Instância [!DNL Marketo Engage] provisionada para [!DNL Journey Optimizer B2B Edition] | Uma instância em segundo plano que habilita a entrega de emails e fluxos de trabalho para [!DNL Journey Optimizer B2B Edition]. Não é voltado para o cliente e você não o usa diretamente. |
| Instância de produção [!DNL Marketo Engage] | Sua instância [!DNL Marketo Engage] principal. Ele pode executar ações disparadas de [!DNL Journey Optimizer B2B Edition], mas não compartilha dados com [!DNL Journey Optimizer B2B Edition]. Seus dados atingem [!DNL Experience Platform] somente quando você os configura como uma conexão de origem. |

O diagrama a seguir mostra como as opções de não participação se movem entre esses sistemas para cada opção de alinhamento descrita posteriormente nesta página.

![Três opções alinham o consentimento de email entre os emails do jornada, [!DNL Marketo Engage] e [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## Como o consentimento é armazenado {#align-consent-storage}

Todas as fontes atualizam um único atributo de consentimento (aceitação ou recusa) no perfil [!DNL Experience Platform]. [!DNL Journey Optimizer B2B Edition] e [!DNL Marketo Engage] gravam no mesmo atributo. Separadamente, um evento de cancelamento de inscrição é gerado quando uma pessoa recusa por meio de um email, tanto no [!DNL Journey Optimizer B2B Edition] quanto no [!DNL Marketo Engage].

| Sistema | Campo | Valores |
| --- | --- | --- |
| [!DNL Experience Platform] (fonte da verdade para [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (optou por não participar) ou nenhum valor |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

A conexão de origem [!DNL Marketo Engage] mapeia `unsubscribed` a `consents.marketing.email.val`. `TRUE` torna-se `n`. `FALSE` resulta em nenhum valor, que [!DNL Journey Optimizer B2B Edition] considera como aceito.

>[!CAUTION]
>
>Os campos usam diferentes formatos de valor e significados. Por exemplo, em [!DNL Marketo Engage] `unsubscribed = TRUE` significa que a pessoa recusou, enquanto em [!DNL Experience Platform] `val = n` significa que a pessoa recusou. Mapeie os valores com cuidado.
>
>Como [!DNL Journey Optimizer B2B Edition] e [!DNL Marketo Engage] gravam no mesmo atributo de consentimento, a sincronização somente no atributo pode fazer com que a última atualização substitua as anteriores e crie loops de comentários. As opções a seguir evitam isso sincronizando a partir do evento de cancelamento de inscrição ou de uma única origem.

## Agendamento de sincronização {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] e [!DNL Experience Platform] sincronizam o consentimento em segundo plano em um agendamento assimétrico:

* [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform]: aproximadamente a cada 4 horas
* [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition]: aproximadamente a cada 24 horas

Os dados do [!DNL Marketo Engage] que entram em [!DNL Experience Platform] por meio de uma conexão de origem fluem em aproximadamente 15 minutos.

>[!NOTE]
>
>As latências nesta página são valores aproximados observados durante o teste. Eles não são compromissos de nível de serviço.

## Opções de alinhamento {#align-options}

As opções a seguir abrangem ambas as direções da sincronização. As opções 1 e 2 enviam cancelamentos de [!DNL Journey Optimizer B2B Edition] para [!DNL Marketo Engage]. A opção 3 envia opções de não participação de [!DNL Marketo Engage] para [!DNL Journey Optimizer B2B Edition] e também oferece suporte a opções de não participação.

| | Opção 1: Jornada ação | Opção 2: Ativação de público-alvo | Opção 3: [!DNL Marketo Engage] cancelar inscrição de página |
| --- | --- | --- | --- |
| Direção | [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | [!DNL Marketo Engage] a [!DNL Journey Optimizer B2B Edition] |
| Onde o cancelamento de inscrição é capturado | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Latência aproximada | Cerca de 30 minutos | Cerca de 24 a 48 horas | Cerca de 24 horas |

### Opção 1: Jornada ação {#align-option-journey}

Uma jornada de [!DNL Journey Optimizer B2B Edition] pessoa escuta o evento de cancelamento de inscrição e chama uma campanha [!DNL Marketo Engage] diretamente. Essa opção é a mais rápida e fornece supressão quase em tempo real. A alteração retorna para [!DNL Experience Platform] por meio da conexão de origem [!DNL Marketo Engage] existente.

![Uma jornada de pessoa solicita uma campanha [!DNL Marketo Engage] para registrar um cancelamento de inscrição de email e sincronizar o consentimento.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Fluxo de dados:**

1. Uma pessoa cancela a assinatura por meio de um email [!DNL Journey Optimizer B2B Edition]. Isso gera o evento `directMarketing.emailUnsubscribed`, com escopo de `mailingKey.sourceType`.
1. Uma jornada de pessoa escuta o evento e executa a ação **Solicitar Campanha**.
1. Uma campanha de gatilho na instância de produção [!DNL Marketo Engage] executa uma etapa de fluxo **Alterar Valor de Dados** que define `unsubscribed` como `TRUE`.
1. A atualização retorna para [!DNL Experience Platform] por meio da conexão de origem [!DNL Marketo Engage].

O cancelamento de inscrição também atinge [!DNL Experience Platform] diretamente por meio da sincronização em segundo plano de [!DNL Journey Optimizer B2B Edition] (cerca de 4 horas).

**Latência:** Cerca de 30 minutos. Isso inclui [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] (quase em tempo real), a campanha inteligente [!DNL Marketo Engage] e [!DNL Marketo Engage] a [!DNL Experience Platform] (cerca de 15 minutos).

**O que você configurou:**

* Em [!DNL Journey Optimizer B2B Edition]: a integração com a instância [!DNL Marketo Engage] de produção, a configuração do evento XDM para `emailUnsubscribed` (incluindo `mailingKey.sourceType`) e uma jornada de pessoa com a ação **Solicitar Campanha**.
* Em [!DNL Marketo Engage]: um programa operacional com uma campanha de acionador em **Solicitar Campanha** que executa **Alterar Valor de Dados**.

**Vantagens:**

* A mais rápida das três opções.
* Com escopo de `sourceType`, portanto, somente cancelamentos de assinatura originados em [!DNL Journey Optimizer B2B Edition] se propagam.

**Considerações:** você deve compilar e manter uma ação de jornada e uma campanha inteligente de recebimento.

### Opção 2: Ativação de público-alvo {#align-option-audience}

[!DNL Experience Platform] cria uma audiência a partir do evento de cancelamento de inscrição e a ativa para [!DNL Marketo Engage]. A lógica vive em [!DNL Experience Platform]. É necessário um critério baseado no tempo para oferecer suporte à aceitação.

![[!DNL Experience Platform] ativa o cancelamento de inscrição de uma audiência para [!DNL Marketo Engage], onde uma campanha registra opções de não participação.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Fluxo de dados:**

1. Uma pessoa cancela a assinatura por meio de um email [!DNL Journey Optimizer B2B Edition], e o evento de cancelamento de assinatura é enviado para [!DNL Experience Platform].
1. Em [!DNL Experience Platform], um público-alvo é criado a partir do evento de cancelamento de inscrição, usando um critério baseado em tempo para aceitação.
1. O público é ativado para [!DNL Marketo Engage] por meio do destino [!DNL Marketo Engage].
1. Uma campanha inteligente [!DNL Marketo Engage] lê a associação de público e define `unsubscribed` como `TRUE`.

**Latência:** Cerca de 24 a 48 horas. Isso inclui [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform] (cerca de 4 horas), [!DNL Experience Platform] segmentação em lote (a cada 24 horas), ativação (cerca de 2 horas), a campanha inteligente do [!DNL Marketo Engage] e [!DNL Marketo Engage] a [!DNL Experience Platform] (cerca de 15 minutos).

**O que você configurou:**

* Em [!DNL Experience Platform]: um público-alvo com base no evento de cancelamento de inscrição (não no atributo de consentimento compartilhado), um critério baseado em tempo para aceitação, e um destino [!DNL Marketo Engage] com ativação.
* Em [!DNL Marketo Engage]: uma campanha inteligente que lê a associação de público e executa o **Alterar Valor de Dados**.

**Vantagens:**

* Criado no evento em vez do atributo compartilhado, que evita loops de comentários.
* O critério baseado em tempo remove as pessoas do público-alvo de cancelamento de inscrição quando elas aceitam novamente.

**Considerações:**

* Mais lento do que as outras opções, pois depende do agendamento de segmentação em lote.
* Mais sistemas para alinhar ([!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform], [!DNL Experience Platform] a [!DNL Marketo Engage] e [!DNL Marketo Engage] a [!DNL Experience Platform]).

### Opção 3: [!DNL Marketo Engage] cancelar inscrição de página {#align-option-marketo-page}

Em vez de usar uma página de cancelamento de inscrição [!DNL Journey Optimizer B2B Edition], use a página de cancelamento de inscrição [!DNL Marketo Engage] na instância de produção. Quando uma pessoa cancela a assinatura, [!DNL Marketo Engage] define o campo `unsubscribed` da pessoa como `TRUE`. A conexão de origem [!DNL Marketo Engage] sincroniza o registro de pessoa para [!DNL Experience Platform] e mapeia o campo para o atributo de consentimento. A sincronização em segundo plano passa a alteração para [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] cancela a assinatura e atualiza [!DNL Experience Platform] perfis para suprimir emails do jornada.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Fluxo de dados:**

1. Uma pessoa cancela a assinatura por meio da página de cancelamento de assinatura [!DNL Marketo Engage] (ou por meio de um formulário web ou atualização de CRM). [!DNL Marketo Engage] define `unsubscribed` como `TRUE` no registro de pessoa.
1. A conexão de origem [!DNL Marketo Engage] sincroniza o registro de pessoa para [!DNL Experience Platform] e mapeia `unsubscribed` para `consents.marketing.email.val` (definido como `n`).
1. A sincronização em segundo plano passa o atributo de consentimento atualizado de [!DNL Experience Platform] para [!DNL Journey Optimizer B2B Edition].
1. A pessoa está suprimida em [!DNL Journey Optimizer B2B Edition].

**Latência:** Cerca de 24 horas. Isso inclui [!DNL Marketo Engage] a [!DNL Experience Platform] (cerca de 15 minutos) e [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition] (cerca de 24 horas).

**O que você configurou:** as [!DNL Marketo Engage] opções de cancelamento de assinatura existentes (email, formulário da Web ou CRM) e a conexão de origem [!DNL Marketo Engage] existente em [!DNL Experience Platform].

**Vantagens:**

* Reutiliza a conexão de origem existente, portanto, pouca configuração nova é necessária.
* Fornece um caminho para cancelamentos de inscrição e aceitação.

**Considerações:**

* Os cancelamentos de assinatura que ocorrem na página de cancelamento de assinatura do [!DNL Marketo Engage] não são incluídos nos relatórios de email do [!DNL Journey Optimizer B2B Edition].
* A imposição em [!DNL Journey Optimizer B2B Edition] leva cerca de 24 horas, devido à sincronização em segundo plano de [!DNL Experience Platform].

## Recomendação de Opt-in {#align-opt-in}

Manter aceitação na rota [!DNL Marketo Engage]. O consentimento novamente se origina em [!DNL Marketo Engage] e flui pelo mesmo caminho de conexão de origem que a Opção 3, em vez de por meio de uma central de preferências separada incorporada em [!DNL Journey Optimizer B2B Edition].

As ![[!DNL Marketo Engage] opções de participação atualizam os perfis de [!DNL Experience Platform] para restaurar a qualificação para emails de jornada.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. Uma pessoa dá entrada novamente por meio de um formulário da Web [!DNL Marketo Engage], ou um representante de vendas atualiza o registro no CRM.
1. A conexão de origem [!DNL Marketo Engage] sincroniza o registro de pessoa com [!DNL Experience Platform]. Com `unsubscribed` definido como `FALSE`, o atributo de consentimento é limpo e a pessoa é tratada como aceita.
1. A pessoa está qualificada para receber email de [!DNL Journey Optimizer B2B Edition] novamente.

Essa rota reutiliza a configuração existente, mantém uma única origem para reconsentimento e evita gravar o atributo de consentimento compartilhado de vários sistemas, que é onde ocorrem os riscos de substituição e loop de feedback. Se você usar a Opção 2, também use o critério de público-alvo baseado em tempo para que as pessoas que optarem por voltar abandonem o público-alvo de cancelamento de inscrição.
