---
title: Otimização do tempo de envio de email
description: A Otimização de hora de envio (STO) no Adobe Journey Optimizer personaliza a entrega de email para jornadas de pessoas. Saiba como habilitar o STO e melhorar o engajamento.
feature: Person Journeys, Channels
role: User
exl-id: a0423bdc-f2ad-450b-9dc6-b9f2f7a1ef8c
autotag-review: '2026-04-29T23:21:59.633Z'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
  - id: af7eab5e-3580-4254-9f56-3c20b4f6ef42
    internal-label: Journey Actions
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 876251dd1b69fc768c790daf0b9b1482015d69af
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 0%
---
# Otimização do tempo de envio de email

Use o recurso de Otimização de hora de envio (STO) para personalizar o tempo de entrega de email para [jornadas de pessoas](../journeys/journeys-overview.md), prevendo quando cada perfil tem maior probabilidade de participar. Em vez de um tempo de envio fixo, o STO usa sinais históricos de engajamento de email para agendar a entrega no horário ideal para cada recipient, melhorando o engajamento geral.

O STO analisa o engajamento histórico de cada perfil usando um grande modelo de linguagem. Ele prevê e classifica os possíveis tempos de envio e, em seguida, agenda o delivery no momento com a classificação mais alta na janela de otimização.

## Disponibilidade e escopo atuais

No momento, a otimização de tempo de envio é compatível com:

* **Tipo de Jornada**: Jornadas de pessoas
* **Canal**: Email
* **Configuração**: nó da ação _Enviar email_
* **Relatórios**: [!DNL Coworker] converse através das habilidades de observabilidade da jornada

  Os insights de desempenho, como uso, aumento de engajamento e comparações STO vs. não STO, estão disponíveis por meio de consultas de linguagem natural no chat do [!DNL Coworker].

>[!BEGINSHADEBOX]

Há muitos **_aprimoramentos futuros_** planejados para o STO:

* Suporte para _Jornadas de conta_
* Configuração STO global na área _[!UICONTROL Administração]_
* Ativação de STO no nível da jornada
* Divisões de teste/controle configuráveis
* Um painel de relatórios STO dedicado

>[!ENDSHADEBOX]

## Configuração

Você pode configurar a otimização de hora de envio ao [adicionar um nó _[!UICONTROL Executar uma ação]_](../journeys/action-nodes.md) a uma jornada de pessoa.

1. Para _[!UICONTROL Selecionar ação]_, escolha **[!UICONTROL Enviar email]**.

1. Use a opção **[!UICONTROL Otimização de Tempo de Envio]** para habilitar o recurso.

1. Para especificar a janela e a distribuição de teste, defina as opções STO:

   * **[!UICONTROL Enviar no próximo]** - Esse valor determina a janela de otimização (em dias), que é o intervalo de tempo no qual os emails podem ser entregues. Por exemplo, para um webinário que ocorre em cinco dias, você pode definir uma janela de quatro ou cinco dias. O STO seleciona o melhor tempo de envio previsto para cada perfil nessa janela.

   * **STO / Distribuição fixa** - STO cria automaticamente uma _divisão de teste e controle_ para dividir perfis qualificados entre tempos de envio otimizados e fixos. A divisão permite a comparação direta de desempenho. (Aprimoramentos futuros estão planejados para permitir porcentagens divididas personalizadas.)

   >[!NOTE]
   >
   >Perfis com um histórico de engajamento forte são divididos uniformemente em grupos de controle e teste para medir o impacto do STO. Para garantir resultados estatisticamente confiáveis, a divisão STO versus não STO é restrita entre 30% e 70%. Isso ajuda a evitar que coortes menores distorçam os resultados e garante comparações significativas.

   ![Nó de jornada de envio de email - Opções de Otimização de Tempo de Envio](./assets/email-node-send-time-optimization.png){width="700" zoomable="no"}

1. Diretamente após o nó _[!UICONTROL Enviar email]_, [adicionar um nó _Aguardar_](../journeys/wait-nodes.md).

   Um nó de espera deve seguir imediatamente uma ação de email habilitada para STO. A adição desse nó garante que os perfis permaneçam na jornada até que a janela de otimização completa seja limpa e todos os envios de STO sejam concluídos. Se você omitir esse nó, o sistema sinalizará a configuração como inválida.

1. Após concluir o restante da jornada de pessoas, prossiga para [publicar](../journeys/create-publish-journey.md#publish-a-journey).

## Insights de STO

Os insights de STO são entregues por meio do _[!DNL Coworker]chat_ usando as [_habilidades de observabilidade da jornada_](../agents/journey-skills.md#journey-observability-skills). Você pode consultar uso, métricas de engajamento, resultados de teste/controle, desempenho do nó e impacto geral na jornada.
