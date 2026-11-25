---
title: Colaborador no Adobe Journey Optimizer B2B Edition
description: Saiba como usar o CX Enterprise Coworker para localizar, criar e configurar jornadas de conta e pessoa, revisar visualizações de rascunho e aprovar a criação de jornadas.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
level: Beginner
autotag-review: '2026-11-24T23:47:29.469Z'
TQID: 'https://experienceleague.adobe.com/gkizS-MB6qEMoG1pMqD3tSCBtcEuv-m-GMD5H6Z4JsY'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 9b63d357-750f-5558-9208-62fc8a356785
    internal-label: Approval
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: beb5f4be-cec3-471a-9db6-831a77dd3ac9
    internal-label: Audiences
  - id: c2f21a5c-bae4-56c6-97e3-2fc9a0e6c120
    internal-label: Use Cases
subfeature_v2:
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '780'
ht-degree: 2%
---

# [!DNL CX Enterprise Coworker] em [!DNL Adobe Journey Optimizer B2B Edition] {#coworker-overview}

Use o Chat [!DNL Adobe CX Enterprise Coworker] para concluir as tarefas em [!DNL Adobe Journey Optimizer B2B Edition]. Descreva uma meta em linguagem simples. [!DNL Coworker] planeja, executa, valida os resultados e apresenta o trabalho para aprovação.

Localizar jornadas de conta e pessoa existentes, criar novas jornadas preliminares ou atualizar rascunhos salvos. O [!DNL Coworker] transforma seu resumo em um gráfico de jornada validado e o visualiza antes de criar o rascunho. Você deve aprovar explicitamente a visualização antes que [!DNL Coworker] crie a jornada.

O [!DNL Coworker] respeita as [permissões de produto](../admin/user-management.md#b2b-product-permissions) existentes da sua organização. Você só pode realizar ações que já têm permissão. Os administradores controlam quando você tem acesso de gravação. Para conhecer os requisitos de acesso, consulte [Habilitar acesso à IA](../ai-coworker/enable-ai-access.md).

[!DNL Coworker] funciona no ecossistema do Adobe, não apenas em [!DNL Journey Optimizer B2B Edition]. Para conhecer seus recursos mais amplos, consulte a [visão geral do Adobe CX Enterprise Coworker Chat](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/overview){target="_blank"}. Para obter instruções sobre como abrir o aplicativo e iniciar conversas, use o [Guia de Interface do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Habilidades de jornada {#skills}

Use essas três habilidades para inspecionar jornadas, criar gráficos de jornada e configurar nós. Os identificadores de habilidade são nomes técnicos exatos.

| Habilidade | O que ajuda você a fazer | Fora do escopo da habilidade |
| --- | --- | --- |
| `journey-lookup-ajob2b` | Listar, contar, localizar e explicar jornadas de conta e pessoa. Inspecione nós, configurações de reentrada e as atividades, atributos ou público-alvo de evento que uma jornada usa. Essa habilidade não altera as jornadas. | Crie ou altere jornadas, configure regras, crie cópia de mensagem, gerencie modelos de grupo de compra, publique ou exclua. |
| `journey-creation-ajob2b` | Transforme um resumo em uma jornada. Selecione o tipo de jornada, resolva o público-alvo para a ID de público-alvo [!DNL Adobe Experience Platform], valide o gráfico e visualize-o. Crie o rascunho após aprovação explícita. Edite o gráfico de um rascunho salvo e as configurações de reentrada. | Pesquise jornadas existentes, configure regras, crie cópia de mensagem, gerencie modelos de grupo de compra, descubra públicos, publique ou exclua. |
| `journey-rules-ajob2b` | Configure condições de divisão, ações, eventos e o público-alvo da lista dinâmica em nós não configurados de uma jornada salva. | Altere o gráfico, pesquise jornadas, crie emails ou cópias SMS, descubra públicos ou publique. |

Para obter orientação de prompt adicional, consulte [Jornada habilidades para B2B](./journey-skills.md). Para trabalhar com públicos de conta e pessoa, consulte [Habilidades de público-alvo para contas B2B e pessoas](./audience-skills-b2b.md).

## Casos de uso de exemplo {#use-cases}

Use solicitações separadas para criar um rascunho, configurar seus nós e inspecionar jornadas existentes.

### Criar uma jornada de conta {#build-account-journey}

Crie uma jornada de criação de conta a partir de um resumo e configure seus nós.

Exemplo de prompt: _Crie uma jornada de conta para o público das Contas do Enterprise Target que envia um email de boas-vindas, aguarda três dias e envia um email de estudo de caso._

1. Descreva a audiência e o fluxo de jornadas no Chat [!DNL Coworker].
1. Revise o gráfico de jornadas validado e visualize-o. [!DNL Coworker] resolve o público nomeado para sua ID de público-alvo [!DNL Experience Platform].
1. Aprovar a visualização explicitamente. [!DNL Coworker] cria o rascunho e retorna seu link.
1. Peça a [!DNL Coworker] para configurar os nós não configurados do rascunho.
1. Abra o rascunho no [!DNL Journey Optimizer B2B Edition] para adicionar uma cópia da mensagem e revisar a jornada.

O resultado é uma jornada de rascunho, não uma jornada publicada. Conclua as [etapas de revisão e publicação do jornada](../journeys/create-publish-journey.md) no aplicativo.

### Inspecionar e atualizar jornadas {#inspect-update-journeys}

Revise o inventário de jornadas e refine as condições de divisão e as configurações de reentrada de um rascunho salvo.

Exemplo de prompt de pesquisa: _Quantas jornadas de conta estão ativas? Mostre-me onde o jornada 14251 tem contas em espera._

1. Peça a [!DNL Coworker] contagens de jornadas por estado ou encontre uma jornada por nome ou ID.
1. Revise os detalhes da jornada e as contagens de contas em cada nó.
1. Identifique o rascunho salvo que deseja atualizar.
1. Peça a [!DNL Coworker] para configurar sua condição de divisão. Por exemplo: _Para a jornada de rascunho 14252, torne a ramificação de alta intenção uma visita de página de preços._
1. Solicite a alteração de reentrada. Por exemplo: _Para a jornada de rascunho 14252, evite que as contas sejam reinseridas por 30 dias._

As alterações se aplicam ao rascunho salvo. A publicação é uma etapa separada. Para obter detalhes sobre a configuração, consulte [caminhos de divisão e mesclagem](../journeys/split-merge-paths-nodes.md) e [reentrada do Jornada](../journeys/journey-re-entry.md).

## Ferramentas MCP {#mcp-tools}

[!DNL Coworker] usa as seguintes ferramentas do Protocolo de Contexto de Modelo (MCP) para tarefas do jornada. As ferramentas de leitura inspecionam as informações existentes, a ferramenta de verificação valida um gráfico e as ferramentas de gravação alteram as configurações de jornada ou rascunhos.

| Ferramenta | Ação suportada | Tipo |
| --- | --- | --- |
| `list_account_journeys` | Retorne uma lista paginada de jornadas de conta. | Ler |
| `list_person_journeys` | Retorne uma lista paginada de jornadas de pessoas. | Ler |
| `count_account_journeys` | Contar jornadas de conta por estado. | Ler |
| `count_person_journeys` | Contar jornadas de pessoa por estado. | Ler |
| `get_journey` | Leia nós de jornada e configurações de reentrada. | Ler |
| `get_journey_rules` | Leia os destinos de configuração dos nós não configurados de uma jornada. | Ler |
| `get_journey_node_catalog` | Retorne `ruleset_types`, que são entradas válidas para dados de regra. | Ler |
| `validate_journey_graph` | Validar um gráfico de rascunho criado. | Marcar |
| `create_journey` | Visualizar a jornada com `confirm=false`. Após a aprovação explícita, crie o rascunho e retorne seu link. | Gravar |
| `update_journey` | Alterar o gráfico de uma jornada de rascunho salva. | Gravar |
| `set_journey_reentry` | Altere as configurações de reentrada. | Gravar |
| `set_journey_split_conditions` | Definir condições de divisão de ramificação. | Gravar |
| `apply_journey_rules` | Aplique `rule_data` para condições, ações, eventos e o público-alvo da lista dinâmica a uma jornada. | Gravar |
