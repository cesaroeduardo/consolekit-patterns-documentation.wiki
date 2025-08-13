# Padrão de Criação com Sucesso

> Exibe uma notificação (toast) indicando o sucesso da criação de uma nova entidade no sistema. Disponibiliza um link para visualizar os detalhes da entidade criada e, opcionalmente, um botão para ação adicional relevante (ex: começar configuração).

---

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

---

## Descrição

Este padrão define o comportamento e a apresentação visual para feedback positivo após a criação bem-sucedida de uma entidade pelo usuário. O sistema deve informar a conclusão da ação, reduzir incertezas e permitir ao usuário acessar facilmente o que foi criado.

---

## Contexto & Problema

Ao criar um item (p.ex: workload, projeto, registro), usuários podem não ter certeza sobre o sucesso da operação. Notificações genéricas ou ausência de feedback aumentam a insegurança e dificultam encontrar rapidamente a nova entidade.

---

## Quando Usar

- Após a conclusão bem-sucedida de ações de criação (CRUD - Create).
- Em objetos principais do sistema, onde o usuário possa desejar ver detalhes ou realizar configurações adicionais logo após a criação.

---

## Exemplo Visual

![Toast de sucesso com link para a entidade e botão de ação opcional](link_para_imagem.png)
<!-- Substituir pelo caminho da imagem presente no repositório -->

---

## Comportamento Esperado

1. **Exibição de toast de sucesso:** O sistema mostra um toast (notificação temporária) afirmando que a criação foi realizada.
2. **Mensagem clara:** “Entidade criada com sucesso!” ou equivalente, contendo o nome da entidade.
3. **Link para visualizar:** O toast apresenta um link direto para os detalhes da nova entidade.
4. **Botão de ação opcional:** Quando aplicável, mostra um botão com ação relevante (ex: "Iniciar configuração").
5. **Desaparecimento automático:** O toast se fecha sozinho após alguns segundos ou pode ser fechado manualmente.
6. **Acessibilidade:** Fornece feedback visual e sonoro (quando ativado via configurações).

---

## Pseudocódigo

```pseudo
ao_criar_entidade_sucesso(entidade):
    mostrar_toast(
        mensagem = "Entidade 'entidade.nome' criada com sucesso!",
        acoes = [
            {tipo: "link", texto: "Ver detalhes", destino: "/entidades/{entidade.id}"},
            {tipo: "botao", texto: "Ação extra", onClick: acaoRelevante} //opcional
        ]
    )

## Boas Práticas

- Utilize linguagem clara e positiva na mensagem.
- Inclua sempre o nome ou identificador da entidade criada.
- Garanta que o link leva diretamente ao objeto recém-criado.
- Mostre ações extra apenas quando houver contexto claro.
- Permita fechar o toast manualmente.
- Certifique-se de que usuários de leitores de tela também recebem o feedback.

---

## Anti-padrões

- Não deixe o usuário sem feedback após criar algo.
- Evite mensagens genéricas (“Sucesso!”) sem contexto.
- Não force múltiplas notificações, agrupe quando possível.
- Nunca apresente links ou botões “quebrados”.

---

## Acessibilidade

- Utilize `<aria-live="polite">` em componentes de toast para leitores de tela.
- Verifique contraste entre cores de fundo, ícone e texto.
- Permita navegação por teclado até os botões de ação.

---

## Referências

- [Material Design - Snackbars](https://m3.material.io/components/snackbar/specs)
- [Nielsen Norman Group - Notificações e Feedback](https://www.nngroup.com/articles/notification-design/)