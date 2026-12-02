---
title: Painel de visão geral do contrato
description: Entenda como a atividade e os filtros determinam as contagens de contas engajadas e não engajadas, grupos de compra e pessoas no painel Visão geral do engajamento.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# Painel de visão geral do engajamento

Use o painel Visão Geral do Engajamento no [!DNL Adobe Journey Optimizer B2B Edition] para monitorar o engajamento entre contas, grupos de compras e pessoas. Os gráficos de rosca resumem o status do engajamento e os gráficos de linha mostram as alterações ao longo do tempo.

Para acessar o _Painel de envolvimentos_, selecione o item **[!UICONTROL Painel]** na navegação à esquerda. Em seguida, selecione a guia **[!UICONTROL Envolvimento]** na parte superior da página.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Painel de engajamento](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Regras de população do painel {#dashboard-population}

O painel conta contas distintas, grupos de compras e pessoas com atividade correspondente ao intervalo de datas selecionado e filtros de atributo. As contagens excluem registros excluídos e exigem as relações ativas relevantes.

Os registros correspondentes são classificados da seguinte maneira:

* **[!UICONTROL Envolvido]**: registra com pelo menos uma atividade de envolvimento de entrada qualificada durante o período de relatório selecionado.
* **[!UICONTROL Não engajado]**: registra com atividade correspondente, mas nenhuma atividade de engajamento de entrada qualificada durante esse período.

A contagem [!UICONTROL Não engajado] não inclui todos os registros inativos no banco de dados. Um registro deve ter uma atividade correspondente ao intervalo de datas e filtros selecionados para aparecer em qualquer uma das categorias.

Essas classificações são separadas de [pontuações de engajamento](../buying-groups/engagement-scores.md), que usam atividades e funções ponderadas para calcular pontuações numéricas. O painel usa a atividade de qualificação durante o período do relatório, não um limite de pontuação numérico.

Ao contrário do [painel de envolvimento da Web](./web-engagement-dashboard.md), que conta exibições de página, este painel conta registros distintos com a atividade correspondente. Os dois painéis medem diferentes aspectos do engajamento, de modo que seus totais não são diretamente comparáveis.

## Envolvimento por contas / grupo de compras / pessoas {#engagement-accounts-buying-groups-people}

Os gráficos de círculo dividem contas correspondentes, grupos de compras ou pessoas em [!UICONTROL Envolvido] e [!UICONTROL Não envolvido] categorias. A figura central exibe a contagem total de registros correspondentes para esse gráfico.

![Participação por contas e pessoas](assets/engagement-accounts.png){width="500"}

## Contas/grupos de compras/pessoas envolvidas ao longo do tempo {#engagement-over-time}

Esses gráficos de linha exibem contagens de contas correspondentes, grupos de compra ou pessoas ao longo do tempo. Linhas separadas mostram registros de [!UICONTROL Envolvido] e [!UICONTROL Não envolvido]. Passe o mouse sobre uma linha para exibir a contagem de uma determinada data.

![Participação por contas e pessoas ao longo do tempo](assets/engagement-accounts-over-time.png){width="500"}

## Filtrar os dados {#filter-data}

Você pode filtrar os dados exibidos por intervalo de datas e atributos.

### Filtro de intervalo de datas {#date-range-filter}

Use o _[!UICONTROL Filtro de intervalo de datas]_ na parte superior direita para filtrar os dados de acordo com o intervalo de datas.

![Filtrar os dados exibidos por intervalo de datas](./assets/engagement-date-filter.png){width="380"}

Para o intervalo **[!UICONTROL Personalizado]**, clique no ícone _Calendário_ ( ![Calendário](../assets/do-not-localize/icon-calendar.svg) ) para especificar uma data de início e término. A data final é padronizada para o dia atual.

![Filtrar os dados exibidos por atributos](./assets/engagement-date-filter-custom.png){width="380"}

### Filtro de atributo {#attribute-filter}

Clique no ícone _Filtro_ ( ![Ícone Filtro](../assets/do-not-localize/icon-filter.svg) ) na parte superior esquerda para filtrar os dados exibidos usando qualquer um destes atributos:

* Interesse na solução
* Tipo de engajamento
* Região
* Setor
* Função do membro do grupo de compra

![Filtrar os dados exibidos por atributos](./assets/engagement-dashboard-filters.png){width="500"}

Select tantos valores para cada atributo quanto desejar usar para filtrar os dados e clique em **[!UICONTROL Aplicar]**.

## Interagir com os dados {#engage-with-data}

Para se envolver com os dados, use o menu _Mais_ ( **...** ) na parte superior direita de cada gráfico.

![Dados do painel de engajamento - menu de ação](assets/engagement-action-menu.png){width="300"}

### Drill-through {#drill-through}

Para um gráfico circular, escolha **[!UICONTROL Drill-through]** para uma análise detalhada de dados de engajamento de grupos individuais.

Os filtros globais (intervalo de datas e atributos) aplicados ao painel são transferidos. Clique no ícone _Filtro_ ( ![Ícone Filtro](../assets/do-not-localize/icon-filter.svg) ) na parte superior esquerda para [alterar os filtros de atributo](#filter-data) para a exibição de drill-through. Use o seletor de intervalo de datas na parte superior direita para [alterar o intervalo de datas](#date-range-filter) para a exibição de drill-through.

![Faça drill-through para acessar os dados do gráfico](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Engajamento por contas | Engajamento por grupos de compra | Engajamento por pessoas |
| ---------------------- | --------------------------- | -------------------- |
| <li>Nome da conta <li>Status <li>Pessoas envolvidas (número)<li>Atividades de engajamento (número) <li>Último engajamento (data) | <li>Grupo de compra <li>Conta <li>Interesse na solução <li>Status <li>Atividades de engajamento (número) | <li>Nome <li>Status <li>Email (endereço) <li>Atividades de engajamento (número) <li>Último engajamento (data) |

Você pode clicar no ícone de menu _Mais_ ( **...** ) no canto superior direito e escolher **[!UICONTROL Exibir mais]** para [exibir dados e insights estendidos](#view-more).

### Visualizar mais {#view-more}

Escolha **[!UICONTROL Exibir mais]** para dados e insights estendidos.

![Participação por contas e pessoas](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

Dependendo do gráfico, há dados estendidos para o seguinte:

| Envolvimento por contas / grupos de compra / pessoas | Contas/grupos de compras/pessoas envolvidas ao longo do tempo |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Envolvido <li>Não Envolvido | <li>Data <li>Contas / Grupos de compras / Pessoas (número) <li>Envolvido/Não engajado |

Para copiar os dados estendidos, clique em **[!UICONTROL Baixar CSV]** na parte superior direita.
