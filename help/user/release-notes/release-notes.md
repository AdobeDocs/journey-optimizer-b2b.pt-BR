---
title: Notas de versão do Journey Optimizer B2B Edition
description: Descubra os recursos, aprimoramentos e correções de erros mais recentes do Adobe Journey Optimizer B2B Edition. Mantenha-se atualizado com novos recursos e melhorias de produtos.
role: User, Admin
exl-id: 7d3f1c26-d8a6-4065-a70f-5b30cb975dc8
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f467931a-9b22-4ca8-869f-adfbd64061ce
    internal-label: Onboarding
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-30T22:58:45.043Z
TQID: https://experienceleague.adobe.com/l-vflrFipj9LP8xYNOQP8C1ZPJUu1XoQpUT5uV0uDEM
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '5901'
ht-degree: 58%
---
# Notas de versão do Journey Optimizer B2B Edition

O Adobe Journey Optimizer B2B Edition está sempre fornecendo novos recursos, melhorias para recursos existentes e correções de erros.

O Journey Optimizer B2B Edition é integrado nativamente na [!DNL Adobe Experience Platform] e herda suas mais recentes inovações e melhorias. Saiba mais sobre essas alterações nas [Notas de versão da Adobe Experience Platform](https://experienceleague.adobe.com/pt-br/docs/experience-platform/release-notes/latest?lang=pt-BR){target="_blank"}.

Consulte a [descrição do produto](https://helpx.adobe.com/br/legal/product-descriptions/adobe-journey-optimizer-b2b.html){target="_blank"} para obter informações sobre direitos, proteções de desempenho e limitações.

## Notas de versão 2026.10 {#rel-2026-10}

**Data de implantação**: 6 de novembro de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Listas de pessoas | Use listas de pessoas estáticas e dinâmicas para direcionar perfis de acordo com seus critérios definidos, como atributos demográficos e histórico de eventos de experiência. [Saiba mais](../audiences/people-lists.md) |
| Recurso | Jornada rótulos de nó | Adicione rótulos aos nós do jornada para identificá-los na tela de jornada. [Saiba mais](../journeys/create-publish-journey.md#label-a-node). |
| Aprimoramento | Filtros da Lista de membros da pessoa | Use os filtros _[!UICONTROL Membro da Lista de Pessoas]_ para incluir ou excluir perfis com base em sua associação estática ou dinâmica à lista de pessoas. [Saiba mais](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Aprimoramento | Ações de jornada da lista de pessoas | Adicione ou remova pessoas de listas estáticas de pessoas por meio de jornadas de conta e pessoa. [Saiba mais](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>Essas alterações de versão começam em 6 de novembro de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.9 {#rel-2026-9}

**Data de implantação**: 25 de setembro de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Aprimoramento | Integridade da ação externa | Agora, os administradores podem monitorar o desempenho das ações externas em um painel que mostra contagens de solicitações, contagens de erros e taxas de erros. [Saiba mais](../admin/configure-external-actions.md#monitor-health) |
| Aprimoramento | Membro do filtro de Público-alvo do perfil | Esse filtro agora está disponível para condições de caminho dividido de jornada de pessoa, condições de caminho dividido de pessoa de jornada de conta e filtros de nó _Ouvir um evento_ para incluir ou excluir perfis com base em sua associação de público-alvo. [Saiba mais](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Aprimoramento | Filtro de Grupo de Compra Membro - É Removido padrão | Nas condições _dividir caminho por pessoas_ e _Ouvir um evento_ filtros de nó, a restrição _[!UICONTROL É Removido]_ agora é selecionada por padrão e definida como `false` quando você adiciona o filtro _[!UICONTROL Membro do Grupo de Compras]_. O filtro retorna somente os membros atuais do grupo de compra, a menos que você altere ou remova a restrição. [Saiba mais](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Aprimoramento | Jornada reentrada - jornadas de pessoa | O suporte para reentrada de jornada agora está disponível para jornadas de pessoas. |

>[!NOTE]
>
>Essas alterações de versão começam em 25 de setembro de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.8 {#rel-2026-8}

**Data de implantação**: 14 de agosto de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Jornadas de pessoas | (Anteriormente Beta, implantação antecipada para disponibilidade geral) Agora é possível criar jornadas para orquestrar marketing baseado em leads usando públicos e dados da Experience Platform. [Saiba mais](../journeys/journeys-overview.md) |
| Recurso | _Caminhos divididos variantes_ nós de jornada | (Anteriormente Beta para jornadas de conta) Os profissionais de marketing agora podem testar variações em uma jornada de conta ou pessoa atribuindo contas ou pessoas a diferentes caminhos de jornada com base em porcentagens definidas. [Saiba mais](../journeys/variant-split-paths-nodes.md) |
| Recurso | Metadados do C2PA | Imagens geradas ou editadas com ferramentas de IA gerativas agora são assinadas automaticamente com metadados C2PA, ajudando você a atender aos requisitos de transparência de conteúdo e divulgação de IA. [Saiba mais](../content/c2pa-metadata.md) |
| Aprimoramento | Analise acionadores e filtros de eventos - jornadas da conta | Para jornadas de conta, o suporte para vários acionadores e filtros em um nó _Escutar um evento_ com o tipo de evento _Pessoas_ agora está disponível. [Saiba mais](../journeys/listen-for-event-nodes.md) |
| Aprimoramento | Nós de caminho dividido externos - jornadas de pessoa | O suporte para nós _Caminhos divididos externos_ agora está disponível para jornadas de pessoas. [Saiba mais](../journeys/external-nodes.md#external-action) |
| Aprimoramento | Nós de ação externa - jornadas de pessoa | O suporte para nós de _Ação externa_ agora está disponível para jornadas de pessoas. [Saiba mais](../journeys/external-nodes.md#external-split-paths) |
| Aprimoramento | Conjuntos de dados relacionais do AEP | Novos conjuntos de dados relacionais agora aparecem na sandbox da AEP, junto com conjuntos de dados existentes. |
| Aprimoramento | Permissões do produto - Canal do WhatsApp | Os administradores de produto agora podem definir as permissões `Manage B2B WhatsApp Settings` e `Manage B2B WhatsApp Presets` para _[!UICONTROL Configurações de Canal B2B]_. |

>[!NOTE]
>
>A implantação dessas alterações de versão começa em 14 de agosto de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.6 {#rel-2026-6}

**Data de implantação**: 10 de julho de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | _Caminhos de divisão de variantes_ nós de jornada - jornadas de conta | (Beta) Agora, os profissionais de marketing podem testar variações em uma jornada atribuindo contas ou pessoas a diferentes caminhos de jornada com base em porcentagens definidas. [Saiba mais](../journeys/variant-split-paths-nodes.md) |
| Aprimoramento | _Ouvir um evento_ nós de jornada | Nas jornadas presenciais, os nós do ouvinte de eventos agora podem ser configurados com vários eventos para serem acionados. O primeiro evento de qualificação avança o registro na jornada. (Suporte planejado em jornadas de conta para uma versão futura.) [Saiba mais](../journeys/listen-for-event-nodes.md#person-journeys) |
| Aprimoramento | _Ouvir um evento_ nós de jornada | A guia _[!UICONTROL Filtros]_ para eventos de pessoas/pessoas foi alterada de um único seletor de ações para uma interface de construtor de regras. Isso oferece suporte a várias configurações de atividade usando Eventos de experiência configurados. [Saiba mais](../journeys/listen-for-event-nodes.md#filters-people-event) |
| Aprimoramento | _Executar uma ação_ para jornada nós | Ações adicionais agora estão disponíveis para o contexto de pessoas da jornada de conta e de uma jornada de pessoa: _Adicionar à jornada de pessoa_ e _Remover da jornada de pessoa_. [Saiba mais](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>
>Essas alterações de versão começam em 10 de julho de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.5 {#rel-2026-5}

**Data de implantação**: 22 de maio de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Páginas de destino | As páginas de aterrissagem estão disponíveis no Journey Optimizer B2B Edition para oferecer suporte a jornadas e programas _(anteriormente um recurso do programa Beta)_. <ul><li>Os administradores podem configurar subdomínios e predefinições de página de aterrissagem para permitir a publicação dessa página. [Saiba mais](../admin/configure-channels-landing-pages.md)</li><li>Os profissionais de marketing podem criar, projetar e publicar páginas de aterrissagem para oferecer suporte às suas jornadas com conteúdo personalizado da Web. [Saiba mais](../content/landing-pages.md)</li></ul> |
| Recurso | Formulários | O Journey Optimizer B2B Edition agora oferece suporte a componentes de formulário reutilizáveis para habilitar o envio de dados de páginas de aterrissagem _(anteriormente um recurso do programa Beta)_. <ul><li>Os administradores podem configurar várias predefinições de formulário usando diferentes combinações de conjuntos de dados e conexões de transmissão. [Saiba mais](../admin/configure-channels-forms.md)</li><li>Agora, os profissionais de marketing podem definir componentes de formulário reutilizáveis para capturar informações de visitantes de páginas da Web. [Saiba mais](../content/forms.md)</li></ul> |
| Recurso | Filtro Membro da lista de contas | Use a associação à lista de contas como um ponto de orquestração nas jornadas de conta. Os profissionais de marketing podem criar jornadas de conta, listas de prioridade ou qualquer outro tipo de subconjunto de público-alvo e fornecer experiências exclusivas de contas em contas com base em seus membros. [Saiba mais](../accounts/account-lists-journeys.md#split-paths-member-of-account-list) |
| Recurso | Filtragem do histórico de eventos de experiência | Esse recurso permite que a orquestração de jornadas B2B use o engajamento histórico para impulsionar decisões baseadas em comportamento para os membros do público-alvo. [Saiba mais](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering) |
| Recurso | Próximos nós de jornada de melhor caminho | Você pode otimizar a decisão de caminho dividido para jornadas de pessoas, refinando como os públicos-alvo são roteados entre caminhos antes da ativação da jornada ou no tempo de execução. [Saiba mais](../journeys/next-best-path-node.md) |
| Recurso | Painel de desempenho do email | O painel Desempenho do email fornece aos profissionais de marketing uma visualização unificada da atividade de email em todas as jornadas do Adobe Journey Optimizer B2B Edition. [Saiba mais](../dashboards/email-performance-dashboard.md) |
| Aprimoramento | Habilidades B2B do Audience Agent | As habilidades B2B do Audience Agent são atualizadas, incluindo a criação de modelos de compra alimentados por IA. Use o mapeamento de personalidade e intenção própria para gerar modelos de grupo de compra, revisar mapeamentos de função para pessoa recomendados pela IA e refinar modelos com linguagem natural antes de publicá-los. [Saiba mais](../agents/audience-skills-b2b.md) |
| Aprimoramento | Painel de visão geral do Jornada - jornadas de pessoa | As jornadas de pessoa (Beta) agora incluem uma guia _[!UICONTROL Visão geral]_ com as mesmas análises que as jornadas de conta, incluindo a distribuição da taxa de conclusão da jornada, jornadas por tipo de compromisso e ações de drill-through e exportação. [Saiba mais](../dashboards/journeys-dashboard.md) |
| Aprimoramento | Suporte para conjuntos de dados relacionais do AEP | Novos conjuntos de dados relacionais agora aparecem na sandbox da AEP, junto com conjuntos de dados existentes. |

>[!NOTE]
>
>Essas alterações de versão começam em 22 de maio de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.3 {#rel-2026-3}

**Data de implantação**: 27 de março de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Canal do WhatsApp | Os profissionais de marketing agora podem enviar mensagens do WhatsApp diretamente das jornadas da conta através do [!DNL Meta Cloud API]. Este recurso permite a integração perfeita de mensagens de WhatsApp para suportar canais de conteúdo de jornada. [Saiba mais](../admin/configure-channels-whatsapp.md) |
| Recurso | Suporte para [!DNL Firefly] e modelos personalizados de IA de geração | As equipes de marketing agora podem habilitar a integração de modelos [!DNL Firefly] padrão e personalizados, juntamente com modelos de imagem de terceiros aprovados (como [!DNL NanoBanana]). Os designers de email podem selecionar o melhor modelo para cada caso de uso: padrão [!DNL Firefly] para necessidades gerais, personalizado [!DNL Firefly] para geração na marca ou modelos aprovados de terceiros para cenários especializados ou experimentais. [Saiba mais](../content/generative-ai-models.md) |
| Recurso | Ações externas personalizadas para jornadas | Os desenvolvedores agora podem usar APIs para criar integrações com seus sistemas primários. Com essas integrações personalizadas, os profissionais de marketing podem adicionar nós de _Ação externa_ e _Caminho dividido externo_ para fazer solicitações de saída para serviços externos durante a execução da jornada de conta. [Saiba mais](../admin/configure-external-actions.md) |
| Recurso | Marcas | (Beta) As equipes de marketing podem manter a consistência da marca em seus ativos de conteúdo de email armazenando e gerenciando perfis de marca. Ao adicionar ativos, como cores, fontes, logotipos, temas, conteúdo visual e diretrizes de conformidade, é possível usar o perfil da marca para a criação de conteúdo de IA gerativa. Eles também podem medir o alinhamento da marca para garantir a conformidade. [Saiba mais](../content/brands-overview.md) |
| Aprimoramento | Enviar email - Otimização de hora de envio | Para os nós de ação _Enviar email_ nas jornadas de pessoas, você pode usar as opções _Otimização de hora de envio_ para personalizar o tempo de entrega de email, prevendo quando cada perfil tem maior probabilidade de participar. [Saiba mais](../content/email-send-time-optimization.md) |
| Aprimoramento | Ferramentas de design de modelo de email - Modo avançado do HTML | Com o _modo HTML avançado_ no espaço de design do modelo de email, os usuários podem fazer pequenas edições de HTML/CSS e adicionar tags de script a um modelo de email para resolver problemas de renderização. [Saiba mais](../content/email-template-advanced-html.md) |
| Aprimoramento | Objetos personalizados de pessoa - modelos de funções de grupo de compra | Quando os administradores configuram objetos personalizados relacionados a um perfil empresarial, os profissionais de marketing agora podem definir funções de grupos de compra usando esses objetos personalizados. [Saiba mais](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Aprimoramento | Pontuação de conteúdo de email - avaliação da qualidade do conteúdo | Além do alinhamento da marca, você pode avaliar a qualidade geral do conteúdo para descobrir problemas em potencial com legibilidade, coesão e eficácia (independentemente das diretrizes da sua marca). Essas verificações automatizadas ajudam a identificar mensagens não claras, tom inconsistente ou falhas estruturais. [Saiba mais](../content/content-evaluation.md) |

>[!NOTE]
>
>Essas alterações de versão começam em 27 de março de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.


## Notas de versão 2026.2 {#rel-2026-2}

**Data de implantação**: 20 de fevereiro de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Campos XDM/esquemas relacionais - suporte para objetos personalizados de pessoa | (Beta) Agora, os administradores podem selecionar objetos personalizados relacionados a uma pessoa usando uma relação individualizada e de nível único com uma conta. Esse recurso permite que sua organização de marketing represente uma visualização mais avançada dos dados comerciais do mundo real para direcionar, personalizar e relatar entidades além do nível da pessoa ou da conta. [Saiba mais](../admin/xdm-field-management.md#relational-schemas) |
| Recurso | Jornada reentrada | Agora você pode enviar contas/pessoas por meio de um fluxo de trabalho do jornada várias vezes. A reentrada aborda vários cenários, como a reavaliação de critérios de qualificação e fluxos de trabalho de criação reutilizáveis. [Saiba mais](../journeys/journey-re-entry.md) |
| Aprimoramento | Jornadas de conta e pessoa - suporte para objetos personalizados de pessoa | (Beta) Aproveite os dados relacionais vinculados às contas para filtrar pessoas em uma jornada de conta ou pessoa. [Saiba mais](../journeys/split-merge-paths-nodes.md#custom-data-filtering) |
| Aprimoramento | (Beta) Personalização de conteúdo — suporte para objetos personalizados de pessoas | Quando os profissionais de marketing definem a personalização de conteúdo usando os objetos personalizados, eles podem acessar variáveis para a classe baseada em modelo dos objetos personalizados (esquemas relacionais). [Saiba mais](../content/personalization.md#custom-datasets) |

>[!NOTE]
>
>Essas alterações de versão começam em 20 de fevereiro de 2026, com uma implantação em fases de cada recurso e aprimoramento. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas de versão 2026.1 {#rel-2026-1}

**Data de implantação**: 3 de fevereiro de 2026

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Kits de marca | (Beta) Defina uma marca no Journey Optimizer B2B Edition para fornecer a fonte da verdade para sua equipe criativa usar ao criar qualquer conteúdo visual ou escrito. Quando essas diretrizes forem compiladas e os ativos da marca forem compartilhados, qualquer membro da equipe ou colaborador poderá criar conteúdo sobre a marca para seu produto. [Saiba mais](../content/brands-overview.md) |
| Recurso | Marcas para geração de conteúdo de email | Você pode definir as diretrizes da marca e usar essas informações para gerar conteúdo de email. Com esse recurso, o conteúdo de email está alinhado às diretrizes de redação, estilos e tom específicos da sua marca. [Saiba mais](../content/generate-content-emails.md) |
| Aprimoramento | Jornada nó _Wait_ - configurações avançadas | Para um nó _Wait_ em uma jornada, os profissionais de marketing agora podem especificar dias e horas de saída e selecionar fusos horários. Esse aprimoramento permite um melhor controle da orquestração de jornadas e do tempo de campanha. [Saiba mais](../journeys/wait-nodes.md#advanced-wait-settings) |
| Aprimoramento | Membro do Filtro de Grupo de Compras - É Removido | Para um nó _dividido por pessoas_, o filtro _[!UICONTROL Membro do Grupo de Compras]_ agora inclui a restrição _É Removido_. Ao selecioná-lo, o filtro pode incluir o membro do grupo de compras removido ou excluí-lo. Também é compatível com as listas inteligentes do Marketo Engage, onde você pode usar essa nova restrição no filtro _[!UICONTROL Membro do grupo de compra]_. |
| Aprimoramento | Design de email - marcadores de vários níveis | As ferramentas do espaço de design de conteúdo de email agora aceitam submarcadores (níveis de marcadores). |

>[!NOTE]
>
>Essas alterações de versão começam em 3 de fevereiro de 2026, com uma implantação em fases de cada recurso. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Recursos de IA agêntica {#rel-agents}

Os seguintes recursos de IA de agente estão disponíveis para o Journey Optimizer B2B Edition na interface de chat:

| Agente | Atualização | Descrição |
| ----- | ------ | ----------- |
| Agente de construção de jornada | Novo e atualizado | O agente de construção da jornada analisa, idealiza e co-cria jornadas em tempo real, permitindo que os profissionais de marketing lancem mais rapidamente, melhorem o engajamento e impulsionem taxas de conversão mais altas. [Saiba mais](../agents/journey-skills.md) |
| Audience Agent | Novo | O Audience Agent identifica e cria automaticamente grupos de compra utilizando dados estruturados e não estruturados. Ele ajuda os profissionais de marketing a atingir as pessoas certas com mais rapidez e precisão. [Saiba mais](../agents/audience-skills-b2b.md) |
| [!DNL Marketo Qualifier] | Novo | [!DNL Adobe Marketo Qualifier] é um aplicativo orientado por IA que se integra ao [!DNL Journey Optimizer B2B Edition]. Ele implementa o Account Qualification Agent e foi projetado para simplificar os fluxos de trabalho dos BDRs (Business Development Representatives, representantes de desenvolvimento de negócios). Ele automatiza os fluxos de trabalho de qualificação de prospecto, alcance externo e envolvimento do comprador em todos os canais. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/marketo-qualifier/using/home){target="_blank"} |

## Notas da versão 2025.10 {#rel-2025-10}

**Data de implantação**: 31 de outubro de 2025

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Ativar para destino da jornada | Use a nova ação de conta de empresa _Ativar para destino_ para ativar diretamente para empresas, em vez de pessoas físicas. (Limitado a empresas do LinkedIn para esta versão.) [Saiba mais](../journeys/action-nodes.md#activate-deactivate-destination) |
| Recurso | Temas da marca | Com os temas de marca, usuários sem conhecimentos técnicos agora têm a capacidade de criar conteúdo reutilizável que se adapta a uma marca e linguagem de design específicas, adicionando estilos personalizados aos modelos padrão. [Saiba mais](../content/brand-themes.md) |
| Recurso | Modelos de email: converter imagem em HTML | Agora, você pode usar os seus arquivos de design armazenados como arquivos de imagem JPG ou PNG para gerar modelos de email automaticamente. [Saiba mais](../content/email-template-image-convert.md) |
| Recurso | Mapeamento de personas | Vincule membros da conta a personas estabelecidas com mapeamento de atributos. [Saiba mais](../admin/persona-mapping.md) |
| Recurso | Insights de vendas para o Salesforce e o Dynamics | Os membros da equipe de vendas agora podem visualizar grupos de compra em amadurecimento e insights relacionados dentro de uma integração do Salesforce ou Dynamics para identificar novas oportunidades. As informações sobre o grupo de compra, como estágio, pontuação e membros relacionados, estão incluídas. [Saiba mais](../buying-groups/incrm-insights.md) |
| Recurso | Ativar público para [!DNL Adobe Target] | Agora você pode ativar um público-alvo de uma jornada de conta para um público-alvo de cliente externo e enviá-lo para [!DNL Adobe Target]. Com essa integração, você pode fornecer um público qualificado por meio de uma sequência de jornadas para uma experiência da Web projetada em [!DNL Target]. [Saiba mais](../audiences/target-external-audience.md) |
| Recurso | Painel de engajamento na Web | Um novo painel que fornece insights sobre como os visitantes da Web interagem com o conteúdo principal. Ele segmenta dados em todos os setores e regiões da conta para ajudar você a entender as tendências de engajamento. [Saiba mais](../dashboards/web-engagement-dashboard.md) |
| Recurso | Painel de insights da função | O novo painel _[!UICONTROL Insights de função]_ fornece insights sobre como suas campanhas e jornadas estão influenciando a aquisição e o envolvimento de funções de grupos de compras. [Saiba mais](../buying-groups/buying-group-role-insights.md) |
| Aprimoramento | Pontuação aprimorada da completude do grupo de compras | Agora você pode garantir que os grupos de compra reflitam a tomada de decisão real com limites personalizáveis para membros de funções para pontuação de completude.  [Saiba mais](../buying-groups/completeness-scores.md) |
| Aprimoramento | Trabalhos de manutenção de grupos de compras | A frequência do processo de manutenção do grupo de compras é atualizada de semanal para diária. |
| Aprimoramento | Progressão da jornada da conta | Para uma jornada publicada que esteja no status _Ativa_, _Fechada para novas entradas_, _Abortada_ ou _Concluída_, você pode abrir o mapa da jornada para revisar uma lista de contas para cada nó da jornada. |

>[!NOTE]
>
>Essas alterações de versão começam em 31 de outubro de 2025, com uma implantação em fases de cada recurso. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

### Arquitetura atualizada

Com a arquitetura atualizada, o Journey Optimizer B2B Edition e o Marketo Engage não estão mais no mesmo sistema e armazenamento de dados. O Journey Optimizer B2B Edition recebe dados do Adobe Experience Platform. No entanto, ele continua dependendo dos direitos do Marketo Engage e alguns recursos de configuração para provisionar e configurar o sistema.

>[!NOTE]
>
>As notas de versão anteriores se referiam a esta implantação como a *arquitetura simplificada*. Esse modelo agora é a implementação padrão do Journey Optimizer B2B Edition.

Essa implementação oferece vários benefícios:

* **Unifique e dimensione os seus dados facilmente**: a plataforma atualizada permite o uso de modelos de dados complexos, incluindo objetos personalizados, grupos de compra e eventos de conta.
* **Conecte várias instâncias do Adobe Marketo Engage**: gerencie e unifique dados de vários ambientes do Adobe Marketo Engage no mesmo lugar.
* **Proteja seus dados**: recursos avançados de privacidade e segurança ajudam a proteger as informações de seus clientes.
* **Projetado para escalabilidade de longo prazo**: essa atualização prepara sua organização para melhorias e inovações contínuas.

>[!NOTE]
>
>Revise a [lista de verificação de instalação](../setup-ultimate.md) para obter orientação sobre a configuração.

Os novos recursos e aprimoramentos a seguir estão disponíveis na versão 2025.10 com a arquitetura atualizada:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Modelo de dados relacional | Aproveite os dados relacionais vinculados às contas B2B para filtrar contas em uma jornada de conta ou personalizar o conteúdo de email. Esses dados relacionais podem representar entidades comerciais reais, como registros de compra, registros de evento, licenças de software, assinaturas de serviço ou reservas. [Saiba mais](../admin/xdm-field-management.md#relational-schemas) |
| Recurso | Várias ativações do Marketo Engage | Configure conexões com instâncias remotas do Marketo Engage e use essas conexões para definir ações do Marketo Engage para jornada. Essas ações, como adicionar/remover pessoas de listas ou adicionar pessoas a uma campanha de solicitação, se aplicam à instância designada do Marketo Engage. [Saiba mais](../admin/marketo-actions-connect.md) |
| Recurso | Desduplicação de fadiga de email | Agora você pode habilitar a desduplicação de emails para garantir que o mesmo email não seja enviado várias vezes para o mesmo endereço em uma jornada. Endereços duplicados são bloqueados até que o primeiro registro com esse endereço de email conclua a jornada.  [Saiba mais](../content/email-deduplication.md) |
| Aprimoramento | Ponderação de pontuação de engajamento - Eventos do AEP | A ponderação da pontuação do engajamento agora pode incluir qualquer um dos eventos padrão ou personalizados do Experience Platform e ponderada de acordo com suas necessidades. [Saiba mais](../admin/engagement-score-weighting.md) |
| Aprimoramento | Limites de comunicação | O sistema agora respeita os limites de comunicação combinados do Marketo Engage e do Journey Optimizer B2B Edition. [Saiba mais](../admin/configure-channels-emails.md#communication-limits) |

## Notas da versão 2025.9 {#rel-2025-9}

**Data de implantação**: 30 de setembro de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Colaboração de conteúdo de email | As equipes de marketing agora podem comentar e colaborar com outros usuários do Journey Optimizer B2B Edition no contexto de um ativo de email. Eles podem marcar os membros da equipe para receber uma notificação por email com os detalhes do comentário. A notificação também está disponível como uma notificação por pulso. [Saiba mais](../content/email-collaboration-tools.md) |
| Recurso | Modo escuro para design de email | O espaço de design de email agora inclui a capacidade de alternar para o _modo escuro_. No modo escuro, você pode visualizar o conteúdo do email e definir configurações personalizadas a serem exibidas especificamente para destinatários que visualizam seus emails no modo escuro. [Saiba mais](../content/email-dark-mode.md) |
| Aprimoramento | Jornadas: dividir caminho pelo número de pessoas na função | Use um caminho dividido pelo nó da conta para direcionar uma conta com o número de pessoas em uma ou mais funções de grupo de compra. No caminho, você pode avaliar a prontidão do grupo de compras com respeito a alertas de vendas e outras interações com base na profundidade da função. [Saiba mais](../journeys/split-merge-paths-nodes.md#buying-group-filtering-accounts) |
| Aprimoramento | Jornadas: filtros de pessoa para eventos | Use filtros de pessoas para acompanhar eventos de pessoas. Esses filtros incluem a capacidade de direcionar uma função específica para um grupo de compra correspondente. [Saiba mais](../journeys/listen-for-event-nodes.md#filters-people-event) |

>[!NOTE]
>
>Essas alterações de versão começam em 30 de setembro de 2025, com uma implantação em fases de cada recurso. As datas de lançamento de recursos e melhorias estão sujeitas a alterações.

## Notas da versão 2025.8 {#rel-2025-8}

**Data de implantação**: 26 de agosto de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Filtros de pontuação de engajamento da pessoa para modelos de funções e jornadas | Agora é possível usar a _Pontuação de engajamento da pessoa_ como filtro nos modelos de funções utilizados para criar grupos de compra e nos nós de jornada de caminho dividido. [Saiba mais](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Recurso | Configuração de funções personalizadas para grupos de compra | Agora você tem a flexibilidade de configurar funções personalizadas para grupos de compra, o que permite definir as funções específicas para os casos de uso. [Saiba mais](../buying-groups/default-custom-roles.md) |
| Recurso | Configuração do peso da pontuação de engajamento | Agora é possível atribuir pesos às atividades que influenciam a pontuação de engajamento do grupo de compra. Esse recurso inclui definir seus próprios modelos de pontuação personalizados e alterar o modelo ativo que influencia os cálculos da pontuação de engajamento. [Saiba mais](../admin/engagement-score-weighting.md) |
| Aprimoramento | Conteúdo condicional para fragmentos | Agora é possível usar as ferramentas de conteúdo condicional para o design de fragmentos visuais. [Saiba mais](../content/conditional-content.md) |
| Aprimoramento | Atualizações da pontuação de engajamento | A lógica da pontuação de engajamento do grupo de compra é atualizada para normalizar as pontuações. Além disso, é possível trabalhar com pontuações de engajamento no nível dos membros, bem como pontuações de engajamento coletivo para todo o grupo de compra. [Saiba mais](../buying-groups/engagement-scores.md) |
| Aprimoramento | Observabilidade da jornada ativa: contas em cada nó | Para uma jornada de conta ativa, é possível acessar uma lista das contas que atingiram cada nó de conta na jornada. |

## Notas da versão 2025.6 {#rel-2025-6}

**Data de implantação**: 15 de julho de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Integração com o GenStudio for Performance Marketing | (Disponibilidade limitada) Agora é possível integrar as experiências de email do GenStudio for Performance Marketing com o Journey Optimizer B2B Edition para melhorar a eficiência do marketing e manter a consistência da marca. Com essa integração, é possível combinar a criação de conteúdo viabilizada por IA do GenStudio com os recursos avançados de orquestração do Journey Optimizer B2B Edition. [Saiba mais](../content/genstudio-email-workflow.md) |
| Recurso | Relatórios de detecção de spam | Para evitar filtros de spam e garantir que as mensagens sejam entregues nas caixas de entrada do público-alvo, você pode gerar um _relatório de spam_ diretamente no espaço de design do email. [Saiba mais](../content/email-spam-report.md) |
| Recurso | Página de detalhes da pessoa | Agora os usuários podem clicar no nome de uma pessoa quando ele for exibido (como um hiperlink) no Painel inteligente, na página de detalhes do grupo de compra e na página de detalhes da conta. Essa ação abre a página de detalhes da pessoa associada, com informações para o contato, sua atividade e grupos de compras mais engajados. [Saiba mais](../accounts/person-details.md) |
| Recurso | Ações de conta e grupo de compra | Realize ações diretamente nas páginas de detalhes da conta e detalhes do grupo de compra para um engajamento oportuno e intencional. <li>Use a ação _Enviar email_ para enviar um email do Marketo Engage aprovado para contatos de conta ou membros do grupo de compra selecionados. [Saiba mais](../accounts/account-details.md#send-email) <li>Nos detalhes do grupo de compra, as ações também incluem as opções _Atribuir um novo membro_, _Remover um membro_ e _Editar uma função_. [Saiba mais](../buying-groups/buying-group-details.md#members-tab) |
| Recurso | Acesso no CRM às páginas de detalhes | Agora é possível configurar links diretos para as páginas de detalhes do Journey Optimizer B2B Edition para contas, contatos e leads em sua ferramenta de Gerenciamento de Relacionamento com o Cliente (CRM), como Salesforce ou Microsoft Dynamics. [Saiba mais](../accounts/crm-linking.md) |
| Recurso | Suporte a CSS personalizado para design de conteúdo | Agora é possível adicionar seu próprio CSS personalizado ao criar conteúdo de emails e de páginas de destino no espaço de design. [Saiba mais](../content/design-custom-css.md) |
| Recurso | Configuração de mapeamento de palavra-chave de intenção | Para ativar e gerenciar o modelo de Detecção de intenção, os administradores agora podem fazer upload de uma planilha para definir uma categoria de mapeamento de dados de intenção. [Saiba mais](../admin/intent-data.md) |
| Aprimoramento | Simular conteúdo do resumo de email | Agora você pode acessar as ferramentas _Simular conteúdo_ do resumo de email (detalhes e propriedades) ao abrir um email na lista Emails. Esse acesso é uma adição ao espaço de design de email. [Saiba mais](../content/email-simulate-content.md#display-preview) |
| Aprimoramento | Exibição da contagem total da lista de modelos de funções | A página da lista _[!UICONTROL Modelos de funções]_ é aprimorada com a exibição da contagem total ao lado da barra de pesquisa. |

## Notas da versão 2025.5 {#rel-2025-5}

**Data de implantação**: 3 de junho de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Testes de email com o Litmus | Com uma [conta Litmus Enterprise](https://www.litmus.com/email-testing){target="_blank"}, agora você pode visualizar o e-mail rendering em clientes de email populares do Journey Optimizer B2B Edition. Essa integração ajuda a garantir que o conteúdo do seu email tenha uma ótima aparência e funcione conforme planejado em todas as caixas de entrada de email. [Saiba mais](../content/email-test-rendering.md) |
| Aprimoramento | Duplicar email | Ao adicionar um email relacionado a um nó da jornada, agora é possível duplicar um email existente. Modifique a configuração ou o conteúdo do email duplicado, ou deixe-o intacto.  [Saiba mais](../content/add-email.md#add-an-email-to-your-journey) |
| Aprimoramento | Formato de token handlebar para email | Os tokens de personalização para conteúdo de email agora usam um formato atualizado que é totalmente compatível com os scripts handlebar. Este formato usa _camel case_ ou sublinhados, eliminando espaços. [Saiba mais](../content/email-authoring.md#personalize-content) |
| Aprimoramento | Exibição da contagem total de listas | As páginas de lista _[!UICONTROL Interesses da solução]_ e _[!UICONTROL Jornadas da conta]_ foram aprimoradas com a exibição da contagem total ao lado da barra de pesquisa. |

## Notas da versão 2025.4 {#rel-2025-4}

**Data de implantação**: 29 de abril de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Listas de contas | Agora você pode criar uma lista de contas estáticas ou dinâmicas para segmentar contas nomeadas de acordo com seus critérios definidos, como setor, localização ou tamanho da empresa. <a href="../accounts/account-lists.md">Saiba mais</a> |
| Recurso | Orquestração de jornada da lista de contas | Use os nós de ação de jornada para adicionar e remover contas de listas de contas estáticas. <a href="../accounts/account-lists-journeys.md#take-an-action-node---add-to-account">Saiba mais</a> |
| Aprimoramento | Filtrar associação de jornada no Marketo Engage | Use as listas de contas do Adobe Journey Optimizer B2B Edition para o público-alvo da jornada e, em seguida, use o filtro _Membro de uma lista de contas_ nas listas inteligentes do Marketo Engage. |
| Recurso | Filtros de inatividade | Orquestre jornadas com base na inatividade em campanhas e programas do Marketo Engage, incluindo inatividade de email, momentos interessantes, alterações no valor de dados e páginas da Web visitadas. |
| Aprimoramento | Filtro de página da Web visitada | Orquestre jornadas com base na atividade de páginas da web visitadas associadas a campanhas e programas do Marketo Engage. |
| Aprimoramento | Lista de emails | Exiba uma lista global de emails ativos e de rascunho para pesquisá-los, analisá-los e atualizá-los nas jornadas de conta associadas. <a href="../content/emails-list.md">Saiba mais</a> |

## Notas da versão 2025.3 {#rel-2025-3}

**Data de implantação**: 1º de abril de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Duplicar jornadas de conta | Uma ação duplicada agora está disponível para jornadas de conta. Você pode duplicar os detalhes da jornada da conta ou apenas um esqueleto simples do fluxo e da estrutura do caminho. <a href="../journeys/journeys-overview.md#duplicate-journey">Saiba mais</a> |
| Recurso | Meus tokens para jornadas de conta | Agora você pode definir um conjunto de tokens personalizados com valores específicos para a jornada da conta. Este conjunto de tokens personalizados é chamado de _Meus tokens_, e qualquer um desses tokens personalizados serve para personalização ao criar emails de jornada. <a href="../content/personalization-my-tokens.md">Saiba mais</a> |
| Recurso | Excluir estágios do grupo de compra | Você pode excluir o modelo de estágios do grupo de compra quando ele estiver em estado de rascunho ou publicado. Se for publicado (ao vivo), você poderá excluí-lo somente quando não estiver associado a um interesse de solução. <a href="../buying-groups/buying-group-stages.md#delete-the-buying-group-stages-model">Saiba mais</a> |
| Aprimoramento | Contagens de nós de jornada | Visibilidade aprimorada nas contagens de membros de jornadas publicadas no nível do nó. No _Mapa de jornada_, os nós exibem o _[!UICONTROL Total de contas inseridas]_. Quando um profissional de marketing seleciona um nó de ação, os detalhes à direita também incluem _[!UICONTROL Contas ainda não ativadas]_. Os detalhes de nós _Monitorar um evento_ incluem _[!UICONTROL Contas nesta etapa]_. Essas informações são úteis para validar a progressão da conta em jornadas ativas, concluídas e abortadas. |

## Notas da versão 2025.2 {#rel-2025-2}

**Data de implantação**: 11 de março de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Campos personalizáveis: fragmentos de conteúdo | Durante o design do fragmento visual, é possível designar parâmetros de um componente no fragmento como editáveis. Esse recurso permite que o autor do email ou modelo especifique um valor de campo personalizado específico para suas necessidades. Esse sinalizador de personalização é limitado aos componentes visuais de imagem, texto e botão. <a href="../content/fragment-authoring.md#enable-fragment-customization">Saiba mais</a> |
| Recurso | Tipos de duplicação de jornada | Ao duplicar uma jornada de conta, você pode incluir detalhes do nó, excluindo emails e mensagens SMS criados no Journey Optimizer B2B Edition. Como alternativa, você pode criar uma cópia da estrutura e dos fluxos de caminho, sem detalhes e configurações do nó. <a href="../journeys/journeys-overview.md#duplicate-journey">Saiba mais</a> |
| Aprimoramento | Quatro modelos de email de exemplo adicionais | A biblioteca de modelos de email de exemplo agora inclui quatro modelos do _SecurFinancial_ como exemplos de reengajamento, informação, nutrição e exemplos de conteúdo de feedback. |

<!-- | Feature | B2B built-in roles and product permissions | Experience Platform now includes a set of built-in (default) roles that you can use to manage access to the B2B product capabilities. <a href="../admin/user-management.md#b2b-built-in-roles">Learn more</a> <br/>Administrators can now define custom roles in Adobe Experience Platform to include Journey Optimizer B2B Edition product permissions.  <a href="../admin/user-management.md#b2b-product-permissions">Learn more</a> | -->

## Notas da versão 2025.1 {#Jan-2025}

**Data de implantação**: 6 de fevereiro de 2025

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Encaminhamento de eventos de experiência | Admins podem configurar definições de evento baseadas na Adobe Experience Platform (AEP). Essas configurações permitem que profissionais de marketing criem jornadas de conta que reagem aos eventos de experiência da AEP.  <a href="../admin/configure-aep-events.md">Saiba mais</a> |
| Recurso | Destinos de mídia paga | Qualifique pessoas conhecidas para campanhas de mídia paga de uma jornada de conta para que você possa engajá-las em plataformas de publicidade, como o LinkedIn. Use um nó de divisão de caminho para segmentar públicos-alvos da conta com base em comportamentos específicos e identificar contas que exigem engajamento adicional. Em seguida, adicione pessoas dessas contas a um público-alvo de clientes externo por meio da Real-time CDP para um destino de mídia paga compatível. <a href="../journeys/action-nodes.md#journey-optimizer-b2b-actions">Saiba mais</a> |
| Recurso | Painel inteligente | Visualize a progressão dos grupos de compra por meio das jornadas de conta, incluindo insights gerados por IA, a fim de obter análises mais inteligentes e uma priorização precisa da conta. <a href="../dashboards/intelligent-dashboard.md">Saiba mais</a> |
| Recurso | Detalhes do grupo de compra e da conta | Visualize insights no grupo de compra e no nível da conta para ter mais dados históricos e de contexto ao iniciar o engajamento de um cliente.<p>Os detalhes do grupo de compra incluem qualquer intenção própria detectada. <a href="../buying-groups/buying-group-details.md">Saiba mais</a><p>A página de detalhes da conta destaca o aumento da intenção de engajamento detectada, para que os profissionais de marketing possam alertar as vendas sobre contas que estão prontas para engajamento focado em vendas personalizado.  <a href="../accounts/account-details.md">Saiba mais</a> |
| Recurso | Painel de visão geral do Jornada | Para jornadas de conta, a guia **[!UICONTROL Visão geral]** fornece um instantâneo abrangente de suas jornadas ativas, com gráficos de círculo e de barra que categorizam e quantificam conclusões e atividades de envolvimento. <a href="../dashboards/journeys-dashboard.md">Saiba mais</a> |
| Recurso | Edição de imagens do Adobe Express | As ações rápidas do Adobe Express permitem fazer edições simples (como cortar e redimensionar) em imagens para obter uma aparência mais refinada para o conteúdo. <a href="../content/image-edit-adobe-express.md#quick-actions-in-adobe-express">Saiba mais</a>  <p>Para obter um conjunto mais abrangente de ferramentas de design, essa integração habilita uma licença completa do Adobe Express no Journey Optimizer B2B Edition. Com essa configuração, a interface completa do Adobe Express fica acessível no espaço de trabalho de ativos local. <a href="../content/image-edit-adobe-express.md#adobe-express-enterprise-license">Saiba mais</a> |
| Recurso | Filtros de intenção para funções de grupo de compra | Quando você envia as palavras-chave de intenção, o modelo de Detecção de intenção prevê uma solução/produto de interesse de alta confiança com base na atividade de um lead. <a href="../admin/intent-data.md">Saiba mais</a> <p>Estes dados de intenção estão disponíveis para definir as condições de função do grupo de compra <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">Saiba mais</a> |
| Aprimoramento | Suporte a eventos do Marketo Engage nas jornadas | O nó de jornada _Ouvir Evento_ agora dá suporte a dois eventos Marketo Engage no nível de pessoas: _Página da Web de visitas_ e _Preenche o formulário_. <a href="../journeys/listen-for-event-nodes.md#listen-for-marketo-engage-event">Saiba mais</a> |
| Aprimoramento | Filtros de grupo de compra para listas inteligentes do Marketo Engage | Visualize e crie listas inteligentes com filtros de grupo de compra no Marketo Engage. Esses filtros adicionados permitem retirar e incluir membros do grupo de compra em campanhas e programas do Marketo Engage de jornadas de conta no Journey Optimizer B2B Edition. _Recurso obsoleto_ |
| Aprimoramento | Filtro de associação à lista do Marketo Engage para jornadas e funções | No Journey Optimizer B2B, verifique sobre a condição de associação à lista do Marketo Engage para um nó _de divisão de caminho por pessoas_ para ajudar a eliminar a duplicação em atividades de jornada. <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">Saiba mais</a> <p> Para modelos de funções de grupo de compra, use a associação à lista como uma condição de função. <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">Saiba mais</a> |
| Aprimoramento | Painel de visão geral do engajamento | Esse painel foi atualizado para fornecer uma visão abrangente do engajamento. Ele mostra métricas de conta e interações individuais em tempo real por meio de instantâneos de gráficos de círculo e gráficos de linha que revelam tendências ao longo do tempo. <a href="../dashboards/engagement-dashboard.md">Saiba mais</a> |

## Versões de 2024 {#2024-releases}

Expanda as listas a seguir para obter os recursos e aprimoramentos do Journey Optimizer B2B Edition lançados em 2024.

+++Notas de versão de outubro de 2024

**Data de implantação**: 29 de outubro de 2024

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Conteúdo condicional em emails | Personalize seu conteúdo de email com base no comportamento do recipient e nas características do perfil, tanto no nível da conta quanto no nível de lead. <p>Ao criar um email para a jornada de conta no espaço de design visual de email, use regras condicionais para definir múltiplas variantes para qualquer componente de conteúdo. <a href="../content/conditional-content.md">Saiba mais</a> |
| Recurso | Ações de pessoa _Adicionar à lista_ e _Remover da lista_ nas jornadas | Use ações do jornada para adicionar ou remover pessoas de uma lista estática em uma instância conectada do Marketo Engage, coordenada com a orquestração de jornadas da sua conta. <a href="../journeys/action-nodes.md">Saiba mais</a> |
| Recurso | Governança de conteúdo e bloqueio de componentes | Para garantir a adesão aos designs de conteúdo aprovados, use os recursos de governança de conteúdo para bloquear componentes de conteúdo do modelo de email. Com a governança de conteúdo ativada no modelo de email, profissionais de marketing podem alterar apenas os elementos permitidos para mantê-lo alinhado à estratégia de conteúdo. <a href="../content/template-content-governance.md">Saiba mais</a> |
| Recurso | Estágios do grupo de compra | Ao definir e publicar um modelo de preparo de grupos de compra personalizado, é possível acompanhar a progressão do grupo de compra nos estágios do seu ciclo de vida. Use esses estágios para identificar as melhores ações para membros do grupo de compra. É possível configurar as regras de transição e os nós de jornada que determinam a progressão do estágio e acionam as ações com base em alterações. <a href="../buying-groups/buying-group-stages.md">Saiba mais</a> |
| Aprimoramento | Novos modelos de email prontos para uso | A biblioteca de modelos de exemplo agora inclui modelos de email adicionais criados para profissionais de marketing B2B. Use esses modelos de exemplo como ponto de partida e adicione sua própria identidade visual e mensagens. <a href="../content/email-templates.md#select-a-design-template">Saiba mais</a> |
| Aprimoramento | Campos personalizados como atributos de pessoa | Se você tiver campos de pessoa personalizados definidos no esquema de público-alvo da conta na Experience Platform, esses campos também estarão disponíveis para uso como atributos de pessoa nas condições. Use esses atributos personalizados em: <li>Modelos de funções <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">Saiba mais</a></li><li>Divisão de caminhos por nós de jornada de pessoas <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">Saiba mais</a></li> |
| Aprimoramento | Configurações do canal de email | As configurações de email agora estão visíveis na interface do Journey Optimizer B2B Edition. É possível revisar rapidamente as configurações atuais, e admins podem clicar em _[!UICONTROL Editar configurações]_ para acessar diretamente as configurações do Marketo Engage e atualizá-las de acordo com os requisitos da organização. <a href="../admin/configure-channels-emails.md">Saiba mais</a> |

+++

+++Notas de versão de setembro de 2024

**Data de implantação**: 7 de outubro de 2024

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Aprimoramento | Biblioteca central de ativos | A _biblioteca central de ativos_ aprimorada permite usar todos os ativos de imagem da instância do Marketo Engage nos espaços de trabalho do Design Studio. Algumas medidas de proteção integradas impedem a edição dos ativos do Marketo Engage no Journey Optimizer B2B Edition, bem como as operações de exclusão e movimentação. Essas proteções garantem que os ativos de origem (Marketo Engage Design Studio) sejam mantidos enquanto permitem a leitura e reutilização contínuas no Journey Optimizer B2B Edition.<p>Para ativos de uso exclusivo no Journey Optimizer B2B Edition, há um espaço de trabalho específico que fornece funções completas de gerenciamento de ativos. <a href="../content/internal-image-assets.md">Saiba mais</a> |
| Recurso | Ativos acessados recentemente | A página inicial no aplicativo Journey Optimizer B2B Edition agora inclui a seção _[!UICONTROL Acessados recentemente]_, que fornece uma lista dos ativos acessados mais recentemente para profissionais de marketing ou admins. Você pode usar essa lista e acessar diretamente o ativo no qual trabalhou recentemente sem ter que navegar por uma série de páginas de ativos e realizar pesquisas. <p>A lista fornece informações adicionais sobre a modificação para que você possa tomar a decisão sobre quais dos ativos precisam de modificações adicionais desde a última sessão. Para ativos de email, ela exibe a jornada da conta onde o ativo de email é usado. <a href="../home-page.md">Saiba mais</a> |
| Aprimoramento | Nó de divisão de jornada: reordenar caminhos | Em nós de divisão de caminho, a filtragem de caminho é avaliada de cima para baixo. Cada pessoa ou conta continua pelo primeiro caminho que corresponder. É possível reordenar os caminhos definidos clicando nas setas para cima e para baixo na parte superior direita de cada cartão de caminho, para movê-lo para cima ou para baixo na lista. <a href="../journeys/split-merge-paths-nodes.md#split-paths">Saiba mais</a> |
| Aprimoramento | Nó de divisão de jornada: atributos adicionais de condição do histórico de atividades | Ao usar condições para definir a filtragem de caminho de um nó de divisão por pessoas, há dois atributos adicionais: _Email aberto_ e _Email entregue_. Essas adições fornecem maior flexibilidade para filtrar pessoas na jornada com base na atividade de email. <a href="../journeys/split-merge-paths-nodes.md#split-paths-by-accounts">Saiba mais</a> |

+++

+++Notas de versão de agosto de 2024

**Data de implantação**: 29 de agosto de 2024

Esta versão inclui os seguintes novos recursos e melhorias:

| Tipo | Item | Descrição |
| ---- | ---- | ----------- |
| Recurso | Públicos-alvo correspondentes da conta do LinkedIn | Gere públicos-alvo de anúncios do LinkedIn por meio de públicos-alvo de conta correspondentes para ajudar a preencher funções vazias em seus grupos de compra. Ao definir um conjunto de filtros de grupo de compra, você pode manter um público-alvo correspondente do LinkedIn para direcionar clientes potenciais que correspondem aos parâmetros do grupo de compra. <p>Esse recurso utiliza os destinos da Experience Platform para gerenciar alguns aspectos da integração. <a href="../data/linkedin-account-matched-audiences.md">Saiba mais</a> |
| Aprimoramento | Ciclo de vida do status para fragmentos de conteúdo visual | Os fragmentos visuais agora são gerenciados usando um ciclo de vida de status. O status do fragmento determina sua disponibilidade para uso em um email ou modelo de email e as alterações que você pode fazer nele. <p>Esse fluxo de trabalho aprimorado facilita o gerenciamento de conteúdo reutilizado de acordo com o calendário promocional e de comunicações. <a href="../content/fragments.md#fragment-status-and-lifecycle">Saiba mais</a> |

+++
