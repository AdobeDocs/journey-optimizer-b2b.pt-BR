---
title: Gerenciamento de campo XDM
description: Use o gerenciamento de campo XDM para controlar os dados disponíveis para o Journey Optimizer B2B edition.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# Gerenciamento de campo XDM

Os campos do Experience Data Model (XDM) são elementos de esquema que fornecem dados para o aplicativo [!DNL Journey Optimizer B2B Edition]. Use campos XDM como filtros e restrições em nós de jornada, grupos de compra e para recursos de conteúdo, como personalização de email e conteúdo condicional.

Os esquemas definem campos com base em perfis XDM padrão. As configurações XDM padrão incluem Perfil individual, Conta comercial e Evento de experiência. Os esquemas relacionais também definem campos que permitem modelar dados estruturados de forma semelhante aos bancos de dados relacionais tradicionais.

Os esquemas do Adobe Experience Platform (AEP) normalmente contêm muitos campos em hierarquias complexas. Percorrer árvores de esquema XDM leva tempo. O gerenciamento de campo XDM simplifica a seleção de campos exibindo apenas os campos relevantes para suas jornadas, grupos de compra e personalização.  Os administradores ativam esses campos para uso no Journey Optimizer B2B edition, incluindo os que são somente leitura ou editáveis.

Os administradores que entendem o XDM e colaboram com engenheiros de dados ou partes interessadas da modelagem de dados da Plataforma de dados de clientes (CDP) B2B usam as seguintes etapas para configurar campos XDM para [!DNL Journey Optimizer B2B Edition].

## Acessar configurações XDM

1. Na navegação à esquerda, escolha **[!UICONTROL Administração]** > **[!UICONTROL Configuração]**.

1. Clique em **[!UICONTROL Configurações XDM]** no painel intermediário.

   * Use as guias **[!UICONTROL Padrão]** e **[!UICONTROL Relacional]** para adicionar novos campos e disponibilizá-los no Journey Optimizer B2B edition.

   * Use a guia **[!UICONTROL Eventos]** para [selecionar Eventos de Experiência do AEP específicos e seus campos associados](./configure-aep-events.md) a serem usados para nós de eventos de jornada.

## Tipos e limites de campo compatíveis {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] mapeia cada campo XDM selecionado para um tipo de campo compatível. O tipo de destino pode ter um limite mais apertado que o esquema XDM. Por exemplo, um campo de sequência XDM não tem limite de comprimento padrão, mas [!DNL Journey Optimizer B2B Edition] limita os valores da sequência de caracteres a 255 ou 2.000 caracteres.

A tabela a seguir lista os tipos XDM compatíveis e os limites que se aplicam a seus valores:

| Tipo XDM | Tipo de Journey Optimizer B2B Edition | Limite |
| --- | --- | --- |
| String | String | 255 caracteres para [campos XDM padrão](./field-mapping.md). 2.000 caracteres para outros campos gerenciados. |
| Número (duplo) | Flutuante | Os valores decimais podem ser arredondados. |
| Inteiro, longo, curto, byte | Inteiro | -2.147.483.648 a 2.147.483.647 |
| Booleano | Booleano | `true` ou `false` |
| Data | Data | Ano 1000 a 9999 |
| DateTime | DateTime | Ano 1000 a 9999 |

Os tipos de objeto, mapa e matriz não são compatíveis. Campos enum usam o limite de seu tipo subjacente. Por exemplo, um campo de enumeração de string usa o limite de string.

Para atributos de sequência de caracteres personalizados de pessoa, valores acima de 2.000 caracteres são cortados. A sincronização de conta e oportunidade rejeita valores acima do limite com o erro 610.

## Seleções de campo

>[!IMPORTANT]
>
>Você pode atualizar a seleção de campo a qualquer momento selecionando novos campos ou desmarcando campos que não são mais necessários. Ao publicar uma jornada usando esse esquema, você bloqueia a estrutura do esquema. Excluir ou renomear o esquema, adicionar novos campos ou alterar tipos de campo não é compatível e pode causar falhas de jornada.

Use a diretriz a seguir para fazer seleções de campo:

* O Select somente campos com [tipos de campo compatíveis](#field-types-limits) e certifique-se de que seus valores permaneçam dentro dos limites de cada tipo.
* Você pode adicionar novos campos somente depois que um esquema estiver sendo usado em uma jornada.
* Excluir, renomear ou alterar tipos de campo pode causar problemas de funcionalidade de jornada. Tenha cuidado ao manipular esquemas.
* Não renomeie ou exclua esquemas nem modifique chaves em esquemas relacionais.

### Esquemas padrão

Na guia _[!UICONTROL Padrão]_, você pode editar _Campos gerenciados_ e _Campos atualizáveis_ para as classes padrão:

* Os campos gerenciados são exibidos em jornadas, grupos de compra e recursos de personalização.
* Os campos atualizáveis servem como restrições para os nós de jornada _Atualizar Perfil de Conta_ e _Atualizar Perfil de Pessoa_.

![Guia Classes padrão mostrando a configuração XDM](./assets/xdm-standard.png){width="600" zoomable="yes"}

A lista inclui duas classes:

* **[!UICONTROL Perfil individual XDM]**
* **[!UICONTROL Conta de negócios XDM]**

As informações de classe exibidas incluem:

* Número de campos gerenciados
* Número de campos atualizáveis
* Hora da última atualização

Para selecionar campos do esquema de união, clique no nome da classe para abrir a caixa de diálogo de seleção Campos gerenciados. Ou clique no _menu Mais_ (**...**) e escolha entre os campos Gerenciado e Atualizável.

![Clique no ícone do menu Mais para escolher entre campos gerenciados e campos atualizáveis](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>Um campo deve primeiro ser _Gerenciado_ antes de poder ser _Atualizável_. Os _Campos atualizáveis_ selecionados devem existir no esquema fornecido pelo usuário. Seu esquema pode não incluir campos obrigatórios, exceto para campos definidos pelo sistema.

#### Campos gerenciados

Quando você escolhe **[!UICONTROL Campos gerenciados]**, a caixa de diálogo _Selecionar campos_ lista todos os campos configuráveis.

1. Select de até 100 campos para cada esquema XDM.

   Use o campo _[!UICONTROL Pesquisa]_ para filtrar a lista exibida por nome. Use o controle deslizante **[!UICONTROL Mostrar apenas campos selecionados]** para revisar as seleções atuais.

   ![Caixa de diálogo de seleção de campos gerenciados para esquemas XDM padrão exibindo opções de campos configuráveis](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Clique em **[!UICONTROL Salvar]** para confirmar as seleções.

#### Campos atualizáveis

Para escolher quais campos são modificados por meio das ações de jornada **[!UICONTROL Atualizar perfil da conta]** ou **[!UICONTROL Atualizar perfil da pessoa]**, defina os campos atualizáveis.

Antes de configurar campos atualizáveis, eles devem residir em um conjunto de dados personalizado. Para obter uma apresentação do fluxo de trabalho do conjunto de dados personalizado, consulte [Criar conjuntos de dados e assimilar dados](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"} e use a opção **[!UICONTROL Criar conjunto de dados do esquema]**. Esse conjunto de dados é usado para isolar campos atualizáveis. Todos os campos atualizáveis devem estar nesse conjunto de dados.

>[!IMPORTANT]
>
>Proteções para campos atualizáveis:
>
>* Esquemas - o esquema deve usar a identidade principal Pessoa B2B (`b2b.personKey.sourceKey`). Na classe Perfil Individual XDM, todos os campos obrigatórios no esquema devem ser definidos pelo sistema, como `identityMap` ou `personID`.
>* Conjuntos de dados - Não use um conjunto de dados que já esteja em uso para outra finalidade. Como prática recomendada, crie conjuntos de dados dedicados especificamente para armazenar campos atualizáveis. Use um conjunto de dados separado para cada esquema XDM.

Crie um conjunto de dados para um Perfil individual e outro para uma Conta comercial. Selecione cada novo conjunto de dados durante o processo de configuração:

1. Para **[!UICONTROL Conjuntos de Dados]**, selecione a nova fonte de dados que você criou.

1. Escolha os campos do conjunto de dados selecionado.

   ![Caixa de diálogo para selecionar campos atualizáveis dos conjuntos de dados na configuração do esquema XDM](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Clique em **[!UICONTROL Salvar]** para aplicar as alterações.

### Esquemas relacionais

Esquemas relacionais permitem criar classes de dados personalizadas. Com acesso a vários conjuntos de dados, você pode criar classes especificamente personalizadas para suas necessidades de dados. Use [esquemas relacionais](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/schema/relational#) para entidades comerciais, como compras, licenças e registros de eventos, em decisões de jornada e personalização de email. Você pode selecionar até 20 esquemas e até 50 campos por esquema.

Há vários recursos que oferecem suporte ao uso dos esquemas e campos relacionais configurados:

* [Personalização de conteúdo](../content/personalization.md#custom-datasets)
* [Decisão do Jornada (caminhos divididos)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Funções de grupo de compra](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (somente Pessoa B2B)

>[!NOTE]
>
>Atualmente, esse recurso oferece suporte a casos de uso de objetos personalizados relacionados a contas e pessoas, com planos para oferecer suporte a mais casos de uso de objetos padrão no futuro.

Você pode criar esquemas relacionais usando o editor de esquemas (vá para **[!UICONTROL Gerenciamento de dados]** > **[!UICONTROL Esquemas]** na navegação à esquerda).

>[!BEGINSHADEBOX]

**Requisitos do esquema**

Ao [criar um esquema para uso com [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/pt-br/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), os seguintes valores de configuração são obrigatórios:

* Comportamento: Registro
* Segmentação: ativada
* Tipo de relacionamento: muitos para um
* Esquema de referência: Conta B2B ou pessoa B2B
* Campos obrigatórios: chave primária, chave estrangeira e descritor de versão
* Conjunto de dados associado: definido e mapeado para o esquema

>[!ENDSHADEBOX]

Para selecionar campos de esquema relacional a serem usados em [!DNL Journey Optimizer B2B Edition]:

1. Selecione a guia **[!UICONTROL Relacional]** para exibir seus esquemas.

   ![Guia Esquemas relacionais no Editor de esquemas mostrando campos de entidade comercial para o Adobe Journey Optimizer B2B edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Clique em **[!UICONTROL Selecionar esquema XDM relacional]**.

   >[!NOTE]
   >
   >Nesta versão de recurso beta, somente _Objetos personalizados muitos para um de Conta e Pessoas_ são suportados.

1. Selecione um esquema relacional e clique em **[!UICONTROL Próximo]**.

   ![Selecione um esquema relacional na caixa de diálogo](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. Insira um namespace ou use o namespace padrão. Clique em **[!UICONTROL Next]**.

   Você só pode definir o namespace uma vez e não pode reverter esta ação.

   ![O namespace padrão na caixa de diálogo Criar namespace](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. Revise os campos de esquema relacional.

   Clique no ícone _Informações_ ![Informações](../assets/do-not-localize/icon-info-light.svg) para exibir os metadados do campo.

1. Selecione os campos a serem habilitados para jornadas e personalização.

   A plataforma seleciona automaticamente os seguintes campos obrigatórios:

   * Chave externa
   * Chave primário
   * Descritor de versão

   Use o campo _[!UICONTROL Pesquisa]_ para filtrar a lista exibida por nome. Use o controle deslizante **[!UICONTROL Mostrar apenas campos selecionados]** para revisar as seleções atuais.

   ![Selecionar campos para o esquema relacional na caixa de diálogo](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. Clique em **[!UICONTROL Salvar]**.
