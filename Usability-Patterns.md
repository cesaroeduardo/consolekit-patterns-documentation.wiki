# Padrão de Criação com Sucesso

> Exibe uma notificação (toast) indicando o sucesso da criação de uma nova entidade no sistema. Disponibiliza um link para visualizar os detalhes da entidade criada e, opcionalmente, um botão para ação adicional relevante (ex: começar configuração).

## Sumário

- [Descrição](#descrição)
- [Contexto & Problema](#contexto--problema)
- [Quando Usar](#quando-usar)
- [Exemplo Visual](#exemplo-visual)
- [Comportamento Esperado](#comportamento-esperado)
- [Pseudocódigo](#pseudocódigo)
- [Boas Práticas](#boas-práticas)
- [Anti-padrões](#anti-padrões)
- [Acessibilidade](#acessibilidade)
- [Referências](#referências)

## Descrição

Este padrão define o comportamento e a apresentação visual para feedback positivo após a criação bem-sucedida de uma entidade pelo usuário. O sistema deve informar a conclusão da ação, reduzir incertezas e permitir ao usuário acessar facilmente o que foi criado.

## Contexto & Problema

Ao criar um item (p.ex: workload, network list, digital certificate), usuários podem não ter certeza sobre o sucesso da operação. Notificações genéricas ou ausência de feedback aumentam a insegurança e dificultam encontrar rapidamente a nova entidade.

## Quando Usar

- Após a conclusão bem-sucedida de ações de criação (CRUD - Create).

## Exemplo Visual

<img width="2878" height="1562" alt="image" src="https://github.com/user-attachments/assets/92bf7da3-2ccf-4e1e-b213-873154b58e25" />

## Comportamento Esperado

1. **Exibição de toast de sucesso:** O sistema mostra um toast (notificação temporária) afirmando que a criação foi realizada.
2. **Mensagem clara:** “Entidade criada com sucesso!” ou equivalente, contendo o nome da entidade.
3. **Link para visualizar:** O toast apresenta um link direto para os detalhes da nova entidade.
4. **Botão de ação opcional:** Quando aplicável, mostra um botão com ação relevante (ex: "Iniciar configuração").
5. **Desaparecimento automático:** O toast se fecha sozinho após alguns segundos ou pode ser fechado manualmente.
6. **Acessibilidade:** Fornece feedback visual e sonoro (quando ativado via configurações).

## Pseudocódigo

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

## Boas Práticas

- Utilize linguagem clara, positiva e direta na mensagem.
- Inclua sempre o nome ou identificador da entidade criada.
- Garanta que o link leva diretamente ao objeto recém-criado.
- Mostre ações extra apenas quando houver contexto claro.
- Permita fechar o toast manualmente.
- Certifique-se de que usuários de leitores de tela também recebem o feedback.

## Anti-padrões

- Não deixe o usuário sem feedback após criar algo.
- Evite mensagens genéricas (“Sucesso!”) sem contexto ou mensagens muito longas.
- Não force múltiplas notificações, agrupe quando possível.
- Nunca apresente links ou botões “quebrados”.

## Acessibilidade

- Utilize `<aria-live="polite">` em componentes de toast para leitores de tela.
- Verifique contraste entre cores de fundo, ícone e texto.
- Garanta navegação por teclado até os botões de ação.

## Referências

- [Atlassian - Success messages](https://atlassian.design/foundations/content/designing-messages/success-messages)