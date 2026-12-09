---
title: Painel de Envolvimento da Web
description: Analise o comportamento do visitante da Web com análises de exibição de página, insights regionais e segmentação do setor para informar sua estratégia de conteúdo.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 13%
---
# Painel de engajamento na Web

Use o painel de envolvimento com a Web em [!DNL Adobe Journey Optimizer B2B Edition] para entender como os visitantes interagem com suas páginas da Web. Revise as exibições de página, o compartilhamento de exibições de visitantes conhecidos e desconhecidos e a atividade por região da conta e setor.

Para acessar o _painel de Envolvimento da Web_, selecione o item **[!UICONTROL Painel]** na navegação à esquerda. Em seguida, selecione a guia **[!UICONTROL Envolvimento da Web]** na parte superior da página.

![Painel de participação na Web](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## População do painel {#dashboard-population}

O painel conta as exibições de página, incluindo as exibições repetidas pelo mesmo visitante. Os totais de exibição de página são contagens de atividades, não contagens de visitantes únicos. As porcentagens de visitante conhecidas e desconhecidas representam o compartilhamento de exibições de página de cada grupo.

A região da conta e os gráficos do setor exigem uma associação de conta ativa. Eles podem não incluir todas as exibições mostradas em [Principais exibições de página](#top-page-views).

Ao contrário do [painel Visão geral do engajamento](./engagement-dashboard.md), que conta contas distintas, grupos de compras e pessoas com atividades correspondentes, este painel mede o volume de atividades da Web. Os dois painéis medem diferentes aspectos do engajamento, de modo que seus totais não são diretamente comparáveis.

## Filtrar os dados {#filter-data}

Clique no ícone _Filtro_ ( ![Ícone Filtro](../assets/do-not-localize/icon-filter.svg) ) na parte superior esquerda para filtrar os dados exibidos usando qualquer um dos seguintes atributos:

* **[!UICONTROL Região da conta]** - Filtra os dados por uma ou mais regiões geográficas selecionadas associadas a contas.
* **[!UICONTROL Setor de Contas]** - Filtra os dados por uma ou mais classificações de setor selecionadas associadas a contas.
* **[!UICONTROL Intervalo de datas]** - Filtra os dados pelo intervalo de datas selecionado. O intervalo padrão é a data atual.

![Filtrar os dados exibidos por atributos](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select tantos valores para cada atributo quanto desejar usar para filtrar os dados e clique em **[!UICONTROL Aplicar]**.

## [!UICONTROL Principais visualizações de página] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="Principais visualizações da página"
>abstract="As páginas visualizadas com mais frequência no site, o que permite identificar qual conteúdo direciona mais tráfego."

Esta tabela exibe as 10 páginas da Web mais visualizadas, ajudando você a identificar qual conteúdo é mais popular entre os visitantes. Os dados incluem:

| Coluna | Descrição |
| ------ | ----------- |
| Nome da página | O nome ou título da página da Web. |
| Total de visualizações | O número total de vezes que a página foi visualizada, incluindo visualizações repetidas pelo mesmo visitante. |
| Visitantes conhecidos (%) | A porcentagem de exibições de página atribuídas aos visitantes conhecidos (identificados). |
| Visitantes desconhecidos (%) | A porcentagem de exibições de página atribuídas a visitantes desconhecidos (anônimos). |

![Tabela de principais exibições de página](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL Visualizações de página por região da conta] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="Visualizações da página por região da conta"
>abstract="Contagens de visualizações de página por região geográfica das contas ativamente associadas."

Essa visualização exibe as contagens de exibição de página por região de conta para exibições com uma associação de conta ativa. Use-a para comparar a atividade da Web entre regiões. Passe o mouse sobre uma barra no gráfico para exibir os seguintes detalhes:

* Região do nome da conta
* Contagem de exibições de página

![Visualizações de página por região da conta](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL Visualizações de página por setor da conta] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="Visualizações da página por setor da conta"
>abstract="Contagens de visualizações de página por classificação do setor das contas ativamente associadas."

Essa visualização exibe as contagens de exibições de página por setor de conta para exibições com uma associação de conta ativa. Use-a para comparar a atividade da Web entre os setores. Passe o mouse sobre uma barra no gráfico para exibir os seguintes detalhes:

* Nome do setor da conta
* Contagem de exibições de página

![Visualizações de página por setor da conta](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## Interagir com os dados {#engage-with-data}

Para se envolver com os dados, use _Mais_ (**...**) no canto superior direito de cada gráfico e escolha **[!UICONTROL Exibir mais]** para exibir dados e insights estendidos.

O pop-up exibido inclui um gráfico e uma tabela que mostram o detalhamento dos dados.

Para baixar os dados, clique em **[!UICONTROL Baixar CSV]** na parte superior direita da tabela de dados.

![Tabela de principais exibições da página Exibir mais pop-up - Clique em Baixar CSV](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
