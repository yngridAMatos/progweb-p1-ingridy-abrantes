# Avaliação heurística — Gestão de locação de sítios e imóveis de lazer

Avaliadora: Ingridy Abrantes de Matos

## Problema 1
- Onde: cadastro de cliente, telefone vazio (campo marcado como opcional)
- O que observei: ao cadastrar sem telefone, a lista some e aparece "Cannot read properties of null (reading 'replace')", em inglês; recarregar não resolve e o botão fica em "Salvando…"
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 4
- Correção proposta: tratar telefone nulo ao formatar (corrigido)
- Evidência: ![O erro na tela](docs/s6/p1.png)

## Problema 2
- Onde: edição de proprietário
- O que observei: ao salvar uma edição, aparece "clientes is not defined" e a alteração não é concluída
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 4
- Correção proposta: no backend, em proprietarioModel.atualizar, trocar clientes[i] por proprietarios[i]
- Evidência: ![Erro ao salvar a edição](docs/s6/p2.png)

## Problema 3
- Onde: remoção de itens (acessibilidade e SPA)
- O que observei: a confirmação mostra só o número ("Remover o cliente #1?") e, depois de remover, o foco se perde (volta ao início da página)
- Heurística violada: 5 (prevenção de erros)
- Gravidade: 3
- Correção proposta: mostrar o nome na confirmação e levar o foco ao título da lista (corrigido)
- Evidência: ![Lista depois de remover (o foco foi conferido no navegador)](docs/s6/p3.png)

## Problema 4
- Onde: formulário de imóveis
- O que observei: ao salvar vazio, a mensagem aparece no topo da página, fora da área visível; nenhum campo é marcado
- Heurística violada: 1 (visibilidade do estado do sistema)
- Gravidade: 3
- Correção proposta: mostrar o erro junto do formulário, marcar o campo com aria-invalid e levar o foco a ele
- Evidência: ![Tela após clicar em Cadastrar imóvel](docs/s6/p4.png)

## Problema 5
- Onde: botões das listas (acessibilidade)
- O que observei: todas as linhas têm botões chamados apenas "Editar" e "Remover"; no leitor de tela não dá para saber de qual item são
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 2
- Correção proposta: aria-label com o nome do item, por exemplo "Remover Bruno Souza"
- Evidência: ![Botões repetidos](docs/s6/p5.png)

## Problema 6
- Onde: listas com o backend desligado
- O que observei: a mensagem "Não consegui falar com a API. Ela está rodando?" usa linguagem de desenvolvedor e se repete nas três seções
- Heurística violada: 2 (correspondência com o mundo real)
- Gravidade: 2
- Correção proposta: "Não foi possível carregar os dados. Verifique a conexão e tente de novo."
- Evidência: ![API desligada](docs/s6/p6.png)

## Lighthouse (Acessibilidade, Desktop)
- Antes: 100 ![Antes](docs/s6/lighthouse-antes.png)
- Depois: 100 ![Depois](docs/s6/lighthouse-depois.png)

A nota não mudou: os problemas acima não foram detectados pela ferramenta automática.

## Correções feitas
- Problema 1: commit `4a27565`
- Problema 3: commit `bf12171`

## Resumo: 3 problemas para o Projeto 2
1. Problema 2: a edição de proprietário falha.
2. Problema 4: erro fora da vista e sem indicação do campo.
3. Problema 5: botões indistinguíveis no leitor de tela.
