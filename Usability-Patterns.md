# Visão geral

Os padrões de UI/UX são diretrizes reutilizáveis que garantem consistência, usabilidade e eficiência em interfaces digitais. Eles ajudam a criar experiências intuitivas, promovem a padronização visual e funcional, e aceleram o trabalho de design e desenvolvimento, sempre focando na melhor experiência para o usuário. 

**Lista de padrões documentados:**

- [#1 Padrão de Criação com Sucesso](#1-padrão-de-criação-com-sucesso)
- [#2 Padrão de Ordenação de Colunas da Tabela](#2-padrão-de-ordenação-de-colunas-da-tabela)
- [#3 Padrão de Uso do TabMenu](#3-padrão-de-uso-do-tabmenu)

---

# #1 Padrão de Criação com Sucesso

> Exibe uma notificação (toast) indicando o sucesso da criação de uma nova entidade no sistema. Disponibiliza um link para visualizar os detalhes da entidade criada e, opcionalmente, um botão para ação adicional relevante (ex: começar configuração).

## Sobre

Este padrão define o comportamento e a apresentação visual para feedback positivo após a criação bem-sucedida de uma entidade pelo usuário. O sistema deve informar a conclusão da ação, reduzir incertezas e permitir ao usuário acessar facilmente o que foi criado.

**Contexto & Problema**

Ao criar um item (p.ex: workload, network list, digital certificate), usuários podem não ter certeza sobre o sucesso da operação. Notificações genéricas ou ausência de feedback aumentam a insegurança e dificultam encontrar rapidamente a nova entidade.

**Quando Usar**

- Após a conclusão bem-sucedida de ações de criação (CRUD - Create).

**Componentes Utilizados**

- Toast (Block Console Kit)


**Exemplo Visual**

<img width="899" height="488" alt="image" src="https://github.com/user-attachments/assets/92bf7da3-2ccf-4e1e-b213-873154b58e25" />

_Workloads > Create Workload_

## Comportamento Esperado

1. **Exibição de toast de sucesso:** O sistema mostra um toast (notificação temporária) afirmando que a criação foi realizada.
2. **Mensagem clara:** “Entidade criada com sucesso!” ou equivalente, contendo o nome da entidade.
3. **Link para visualizar:** O toast apresenta um link direto para os detalhes da nova entidade.
4. **Botão de ação opcional:** Quando aplicável, mostra um botão com ação relevante (ex: "Iniciar configuração").
5. **Desaparecimento automático:** O toast se fecha sozinho após alguns segundos ou pode ser fechado manualmente.

**Código**

```javascript
const handleToast = (response) => {
   const toast = {
        feedback: response.feedback,
        actions: {
            link: {
                label: 'View Workload',
                callback: () => response.redirectToUrl(response.urlToEditView)
            },
            secondary: {
                label: 'Copy Workload URL',
                icon: 'pi pi-copy',
                animation: {
                    time: 3000,
                    icon: 'pi pi-check',
                    label: 'Copied'
                },
                callback: () => props.clipboardWrite(response.domainName)
            }
        }
    }
    response.showToastWithActions(toast)
}
```


## Boas Práticas

- Utilize linguagem clara, positiva e direta na mensagem.
- Inclua sempre o nome ou identificador da entidade criada.
- Garanta que o link leva diretamente ao objeto recém-criado.
- Mostre ações extra apenas quando houver contexto claro.
- Permita fechar o toast manualmente.
- Certifique-se de que usuários de leitores de tela também recebem o feedback.


**Anti-padrões**

- Não deixe o usuário sem feedback após criar algo.
- Evite mensagens genéricas (“Sucesso!”) sem contexto ou mensagens muito longas.
- Não force múltiplas notificações, agrupe quando possível.
- Nunca apresente links ou botões “quebrados”.


**Acessibilidade**

- Utilize `<aria-live="polite">` em componentes de toast para leitores de tela.
- Verifique contraste entre cores de fundo, ícone e texto.
- Garanta navegação por teclado até os botões de ação.


**Referências**

- [Atlassian - Success messages](https://atlassian.design/foundations/content/designing-messages/success-messages)

---

# #2 Padrão de Ordenação de Colunas da Tabela
> Define a ordem e a presença de colunas em tabelas de entidades, adotando um layout consistente para facilitar a busca, comparação e a navegação dos usuários.

## Sobre
Este padrão estabelece a sequência recomendada de colunas para tabelas de entidades no sistema. Uma organização padronizada das colunas reduz o tempo de busca, diminui erros, aumenta a previsibilidade e melhora a experiência de navegação dos usuários em listas e tabelas.

**Contexto & Problema**

Usuários enfrentam inconsistências e confusão quando a disposição das colunas varia entre listas semelhantes. Manter uma ordem fixa e intuitiva das colunas acelera a localização de informações, facilita o entendimento dos dados exibidos e ajuda na execução de ações relacionadas.


**Quando Usar**

- Em qualquer tabela ou grade de entidades apresentando informações detalhadas para busca, filtragem ou gestão de dados.
- Especialmente valioso em listagens administrativas, dashboards e visões de gerenciamento.

**Componentes Utilizados**

- DataTable (Console Kit Blocks)

**Exemplo Visual**

<img width="899" height="488" alt="Tabela - Ordenação Padrão de Colunas" src="https://github.com/user-attachments/assets/5c4f8f41-71f6-4bd3-a84a-e5440dafdab9" />

_Edge Applications_


## Comportamento Esperado

1. **Ordem padrão das colunas:**
   - ID
   - Name
   - Description
   - [Other Columns] _(quando aplicável, para entidades que possuem outros dados)_
   - Last Editor
   - Last Modified
   - Status
   - Actions
2. **Colunas fixas à esquerda:** ID, Name e Description são sempre as primeiras, não devem ser rearranjadas pelo usuário.
3. **Colunas de ação à direita:** Actions deve ser a última coluna da tabela, facilitando identificação e acesso rápido às operações permitidas.
4. **Consistência entre componentes:** Listas com entidades semelhantes devem seguir este padrão.
5. **Personalização restrita:** Caso a personalização de colunas seja permitida, a ordem padrão deve ser sempre o estado inicial e possível de ser restaurada.
6. **Colunas opcionais:** [Variables] pode ser omitida se não aplicável à entidade.


**Pseudocódigo**

```javascript
const getColumns = computed(() => {
  return [
    {
      field: 'id',
      header: 'ID',
      filterPath: 'id',
      sortField: 'id'
    },
    {
      field: 'name',
      header: 'Name',
      filterPath: 'name.text',
      type: 'component',
      component: (columnData) => {
        return columnBuilder({
          data: columnData,
          columnAppearance: 'text-with-tag'
        })
      }
    },
    {
      field: 'domains',
      header: 'Domains',
      filterPath: 'domains',
      disableSort: true,
      type: 'component',
      component: (columnData) => {
        return columnBuilder({
          data: columnData,
          columnAppearance: 'expand-column'
        })
      }
    },
    {
      field: 'workloadHostname',
      header: domainNameColumn.value, // "Workload Domain"
      filterPath: 'workloadHostname',
      disableSort: true,
      type: 'component',
      component: (columnData) => {
        return columnBuilder({
          data: columnData,
          columnAppearance: 'text-with-clipboard',
          dependencies: {
            copyContentService: Helpers.clipboardWrite
          }
        })
      }
    },
    {
      field: 'infrastructure',
      header: 'Infrastructure',
      filterPath: 'infrastructure',
      sortField: 'infrastructure'
    },
    {
      field: 'active',
      sortField: 'active',
      header: 'Status',
      filterPath: 'active',
      type: 'component',
      component: (columnData) =>
        columnBuilder({
          data: columnData,
          columnAppearance: 'tag'
        })
    },
    {
      field: 'lastModified',
      header: 'Last Modified',
      filterPath: 'lastModified',
      sortField: 'lastModified'
    },
    {
      field: 'lastEditor',
      header: 'Last Editor',
      filterPath: 'lastEditor',
      sortField: 'lastEditor'
    }
  ]
})
```


## Boas Práticas

- Utilize sempre a ordem padrão para todas as tabelas de entidades.
- Fixe colunas essenciais (ID, Name, Description) para fácil visualização.
- Actions deve ser facilmente acessível, posicionada na extremidade direita.
- Utilize nomes curtos e intuitivos para os rótulos das colunas.
- Nos casos de tabelas extensas, permita rolagem horizontal, mantendo as colunas fixas visíveis.
- Documente exceções ao padrão sempre que houver.


**Anti-padrões**

- Alterar a ordem das colunas sem justificativa funcional clara.
- Permitir remoção ou ocultação de campos obrigatórios (ID, Name, Description, Actions).
- Usar nomenclaturas diferentes para colunas equivalentes em tabelas distintas.
- Adicionar colunas redundantes ou com informações de baixa relevância.


**Acessibilidade**

- Assegure que a ordem de leitura assistida siga a mesma ordem visual das colunas.
- Utilize `<th scope="col">` em cabeçalhos de tabela para leitores de tela.
- Garanta contraste adequado nos textos das colunas, principalmente para informações críticas.


**Referências**

- [Data Tables: Four Major User Tasks](https://www.nngroup.com/articles/data-tables/)
- [Carboon – Data Table Usage](https://carbondesignsystem.com/components/data-table/usage/)
- [Gov.uk – Table guidance](https://design-system.service.gov.uk/components/table/)


# #3 Padrão de Uso do TabMenu

> TabMenus devem ser usados quando um produto possui diversos tipos de configurações ou entidades subjacentes. Eles servem para segmentar e acessar diferentes subpáginas de forma organizada e intuitiva.

## Sobre
Este padrão define o uso do componente TabMenu para organizar conteúdos e funcionalidades em diferentes abas, permitindo que o usuário navegue facilmente entre seções relacionadas. Ele é ideal para cenários onde há múltiplas configurações ou entidades que precisam ser acessadas de forma rápida e estruturada.

**Contexto & Problema**  
Quando um produto apresenta muitas configurações ou entidades relacionadas, exibir todas as informações em uma única página pode sobrecarregar o usuário e dificultar a navegação. O TabMenu resolve esse problema ao segmentar o conteúdo em abas claras e acessíveis.

**Quando Usar**
- Em produtos com múltiplas configurações ou entidades relacionadas, como Edge Applications ou Edge Firewall.
- Quando for necessário organizar subpáginas de forma hierárquica e acessível.

**Componentes Utilizados**
- TabMenu (Console Kit Blocks)

**Exemplo Visual**
<img width="899" height="488" alt="TabMenu - Exemplo de Uso" src="https://github.com/user-attachments/assets/62cb07d8-22d4-45cd-b2ae-d9bee91f2e37" />

_Edge Applications > Edit Edge Application_

## Comportamento Esperado
1. **Estrutura de navegação clara:** Cada aba deve representar uma subpágina ou funcionalidade distinta.
2. **Destaque na aba ativa:** A aba atualmente selecionada deve ser visualmente destacada.
3. **Navegação sem recarregamento:** A troca entre abas deve ser rápida, sem recarregar a página inteira.
4. **URLs únicas por aba:** Cada aba deve ter uma URL única para permitir compartilhamento e navegação direta.
5. **Responsividade:** O TabMenu deve se ajustar adequadamente em dispositivos móveis, permitindo rolagem horizontal se necessário.

**Código**
```javascript
const tabMenuItems = [
    { label: 'Main Settings', command: () => navigateTo('/edge-application/main-settings') },
    { label: 'Origins', command: () => navigateTo('/edge-application/origins') },
    { label: 'Device Groups', command: () => navigateTo('/edge-application/device-groups') },
    { label: 'Error Responses', command: () => navigateTo('/edge-application/error-responses') },
    { label: 'Cache Settings', command: () => navigateTo('/edge-application/cache-settings') },
    { label: 'Functions Instances', command: () => navigateTo('/edge-application/functions-instances') },
    { label: 'Rules Engine', command: () => navigateTo('/edge-application/rules-engine') }
];

// Renderiza o TabMenu
<TabMenu model={tabMenuItems} activeItem={currentTab} />
```

## **Boas Práticas**
- Utilize rótulos curtos e descritivos para as abas.
- Garanta que a aba ativa seja visualmente destacada.
- Certifique-se de que cada aba leva a uma funcionalidade ou configuração distinta.
- Forneça URLs únicas para cada aba, facilitando o compartilhamento e a navegação direta.
- Teste o comportamento do TabMenu em diferentes tamanhos de tela para garantir responsividade.

## **Anti-padrões**
- Evite usar TabMenus para páginas com poucas configurações ou informações.
- Não sobrecarregue o TabMenu com muitas abas; agrupe conteúdos relacionados, se necessário.
- Não deixe abas inativas ou sem conteúdo claro.
- Evite mudanças de contexto bruscas ao alternar entre abas.

## **Acessibilidade**
- Certifique-se de que o TabMenu seja navegável via teclado.
- Utilize atributos ARIA, como `aria-selected`, para indicar a aba ativa.
- Garanta contraste adequado entre o texto e o fundo das abas.

## **Referências**
- [Material Design – Tabs](https://m3.material.io/components/tabs/overview)
- [Nielsen Norman Group – Tabbed Navigation](https://www.nngroup.com/articles/tabbed-navigation/)
- [W3C – Tabs Design Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)