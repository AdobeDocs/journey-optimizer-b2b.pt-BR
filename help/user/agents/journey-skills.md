---
title: Jornada habilidades para B2B
description: Saiba como preparar resumos de jornadas, revisar gráficos de rascunho validados, configurar rascunhos salvos e inspecionar jornadas de conta e pessoa por meio do bate-papo com colegas de trabalho.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
exl-id: 5d2945ab-4f6c-4d9c-b0a1-1a93dc1849f3
autotag-review: '2026-06-05T16:42:46.785Z'
TQID: 'https://experienceleague.adobe.com/SgjavYf2Tp5yO8s3f0DQexRCUILQRsD5bM6UwmbcgyE'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: bef5003b-cad2-4f40-bdb2-a80426d52ef5
    internal-label: AI Assistant
subfeature_v2:
  - id: ff10f619-348f-47e3-99bf-3ce4c817cf2c
    internal-label: Agentic AI
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 876251dd1b69fc768c790daf0b9b1482015d69af
workflow-type: tm+mt
source-wordcount: '788'
ht-degree: 0%
---
# Habilidades de Jornada para B2B

Use o Chat do [!DNL Adobe CX Enterprise Coworker] para localizar, criar e configurar jornadas no [!DNL Adobe Journey Optimizer B2B Edition]. Crie rascunhos validados de um breve, altere os gráficos de rascunho salvos e as configurações de reentrada e configure nós não configurados. As alterações na jornada se aplicam a rascunhos salvos, não a jornadas ativas.

Para obter os identificadores de habilidades de pesquisa, criação e regras e suas ações com suporte, consulte a [Referência de habilidades da jornada de colegas](./coworker-overview.md#skills). Este artigo fornece orientações resumidas sobre a preparação e exemplos de observabilidade da jornada:

* [orientação sobre a criação de Jornadas](#journey-creation-skills): prepare um resumo e revise um rascunho antes da criação.
* [Orientação de observabilidade do Jornada](#journey-observability-skills): faça perguntas sobre como contas e pessoas se movem pelas jornadas ativas.

Para obter instruções sobre como abrir o aplicativo e iniciar conversas, use o [Guia de Interface do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Habilidades de criação de jornadas {#journey-creation-skills}

A habilidade de criação de jornada transforma um resumo em um gráfico de jornada de conta ou pessoa validado. Ele resolve o público-alvo nomeado para sua ID de público-alvo [!DNL Adobe Experience Platform] e visualiza o gráfico antes de criar um rascunho.

Você deve aprovar explicitamente a visualização antes que [!DNL Coworker] crie o rascunho. A habilidade de criação não descobre públicos-alvo, não configura regras de nó, copia mensagens de autor, publica ou exclui jornadas.

### Preparar um resumo {#basic-usage}

Descreva a jornada de rascunho que você deseja em linguagem natural. Inclua os seguintes detalhes:

* Tipo de jornada: Conta ou pessoa.
* Público-alvo existente: o nome ou a ID do público-alvo que será usado.
* Fluxo de jornada: as ações, esperas e ramificações a serem incluídas.
* Configurações de reentrada: se e quando contas ou pessoas podem entrar novamente.

Inclua detalhes relevantes do resumo da campanha para que [!DNL Coworker] possa interpretar a meta. Refine a solicitação se a visualização não corresponder ao fluxo pretendido.

![Prompt de criação de Jornada no Chat do Colaborador.](./assets/coworker-chat-b2b-journey-prompt.png){width="800" zoomable="yes"}

### Revisar e criar um rascunho {#end-to-end-b2b-journey-creation}

Revise o tipo de jornada, o público-alvo resolvido, os nós e os caminhos na visualização validada. Aprove a criação somente quando o gráfico corresponder ao seu resumo.

Após a aprovação, [!DNL Coworker] cria o rascunho e retorna seu link. Use uma solicitação de acompanhamento para configurar seus nós não configurados por meio da habilidade de regras. Adicione a cópia da mensagem no aplicativo e conclua as [etapas de revisão e publicação da jornada](../journeys/create-publish-journey.md).

Para obter um exemplo completo, consulte [Criar uma jornada de conta](./coworker-overview.md#build-account-journey).

### Jornadas em vários estágios

Para uma jornada com vários estágios, descreva as ações, esperas e ramificações de cada estágio no resumo. Diferencie a estrutura do gráfico das regras e da cópia de mensagem que você configura após a criação do rascunho.

Para revisar um rascunho salvo, solicitar gráficos ou alterações de reentrada por meio da habilidade de criação. Use a habilidade de regras para dividir condições, ações, eventos e o público-alvo da lista dinâmica em nós não configurados.

## Habilidades de observabilidade da jornada {#journey-observability-skills}

As habilidades de observabilidade do jornada permitem que você faça perguntas em linguagem natural sobre como as contas e as pessoas estão se movendo em suas jornadas B2B, sem navegar pelos mapas, logs ou painéis da jornada. Elas abrangem duas áreas principais: progressão da jornada e observabilidade da sincronização de dados.

![Solicitação e resposta de observabilidade do Jornada em [!DNL CX Coworker]](./assets/journey-observability-prompt-response.png){width="800" zoomable="yes"}

### Jornada insight no nível da conta

Rastreie como uma conta específica fluiu por uma jornada fazendo perguntas como:

* &quot;Dê-me informações básicas sobre as contas da Bodea Cloud.&quot;
* &quot;Conte-me como a Northstar Services passou pela Estratégia de Amparo da jornada ABM.&quot;
* &quot;Quando a conta da Contoso LLC iniciou essa jornada?&quot;

### Raciocínio e contagens de caminho dividido

Entenda por que uma ramificação foi criada e quantas pessoas ou contas seguiram cada caminho:

* &quot;Por que a conta QiDemoAccount24 foi para o pequeno caminho técnico da Califórnia nos EUA no nó dividido c764a9?&quot;
* &quot;Dê-me a contagem de pessoas para cada caminho no nó dividido-459c7c.&quot;
* &quot;Mostre-me pessoas no caminho de San Jose para Account8.&quot;

As habilidades de observabilidade da jornada analisam a lógica de divisão, os atributos da conta e as atividades para explicar as decisões de roteamento e retornar contagens por caminho ou listas de pessoas.

### Resultados da jornada no nível de pessoas

Analise os resultados individuais em uma conta ou em uma jornada inteira, especialmente útil para a análise de grupos de compras e o rastreio do responsável pela tomada de decisões em relação ao comportamento do influenciador:

* &quot;Dê-me a contagem de pessoas em cada caminho dividido para a jornada Bodea Next Web Engagement.&quot;
* &quot;Listar pessoas no caminho de salto oculto.&quot;
* &quot;Mostre-me as pessoas no caminho de localização de San Diego para esta conta.&quot;

### Ciclo de vida e tempo da jornada

Recuperar carimbos de data e hora principais para uma jornada ou contas específicas:

* &quot;Quando esta jornada foi publicada?&quot;
* &quot;Quando a primeira conta entrou nessa jornada?&quot;
* &quot;Quando a conta QiDemoAccount50 iniciou essa jornada?&quot;

### Público externo e visibilidade de ativação

No caso de jornadas enviadas para canais externos, como LinkedIn, é possível verificar o status de ativação:

* &quot;O bsmith@acme.com está no público externo?&quot;
* &quot;Lista todas as pessoas ativadas para o LinkedIn por meio de ObservabilityExtAudience01.&quot;

### Sincronização de dados e observabilidade do pipeline

As habilidades de observabilidade da jornada também podem exibir informações de integridade da sincronização de dados para ajudar a solucionar por que uma conta ou um lead não foi incluído em uma jornada:

* Métricas e status do trabalho de exportação de público externo
* Agendamentos de segmentação em lote e horários de conclusão
* Programação de manutenção do grupo de compras
* Estatísticas do gerenciador de trabalhos (concluído/com falha)