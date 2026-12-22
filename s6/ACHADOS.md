# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Ingridy Abrantes de Matos

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Cabeçalho / barra superior | Exibe dados técnicos ("store v0.3 \| req: 9 \| env=dev \| build 2026-11") ao lado do título | 8 (design estético e minimalista) | 2 |
| 2 | Título principal | Mostra "SISBANK :: MÓDULO CAD_CLI v0.3" em vez de um nome simples para o usuário | 2 (correspondência com o mundo real) | 2 |
| 3 | Seção de cadastro | Aparece como "REGISTRO" em caixa-alta, sem rótulos visíveis acima dos campos | 6 (reconhecer em vez de lembrar) | 3 |
| 4 | Campos do formulário | Exibem "nm_cliente", "nr_doc" e "ds_email" apenas como placeholder, sem dica de formato (11 dígitos do CPF) | 10 (ajuda e documentação) | 3 |
| 5 | Botão de envio | Está rotulado como "POST" em vermelho, sem indicar que salva/cadastra um cliente | 2 (correspondência com o mundo real) | 3 |
| 6 | Título da listagem | Exibe "REGISTROS (GET /CLIENTES)" com verbo/rota HTTP visível na tela | 2 (correspondência com o mundo real) | 2 |
| 7 | Tabela de clientes | Usa abreviações ("nm", "doc"), expõe "id" e mostra CPF sem máscara ("11122233344", "55566677788") | 4 (consistência e padrões) | 2 |
| 8 | Ações por linha | Mostra "alt" em verde e "✕" em verde (cor associada a sucesso/confirmar, não a excluir) e sem confirmação visível na captura | 4 (consistência e padrões) / 5 (prevenção de erros) | 4 |
| 9 | Contraste e legibilidade | Textos em cinza claro sobre fundo claro/cinza (título, placeholders, tabela e metadados) com baixo contraste | Acessibilidade (WCAG / contraste) | 3 |
| 10 | Feedback de estado e foco | Não há mensagem visível de carregamento, sucesso/erro nem indicador de foco no print | 1 (visibilidade do status) / Teclado | 4 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: **47 / 100** (Lighthouse 13.6.0, 21/12/2026 16:00 BRT — falhas: `alt` em imagens, `<title>`, viewport com bloqueio de zoom, falta de `main`, contraste insuficiente, falta de `lang`, hierarquia de títulos)
- Depois do Passo A6: **93 / 100** (Lighthouse 13.6.0, 21/12/2026 16:11 BRT — falha restante: contraste insuficiente)
- Depois do Passo A7: **100 / 100** (Lighthouse 13.6.0, 22/12/2026 14:29 BRT — sem falhas automáticas; 14 auditorias aprovadas)
- Depois do Passo A8: **96 / 100** (Lighthouse 13.6.0, 22/12/2026 14:42 BRT — 23 auditorias aprovadas; aviso em boas práticas: tamanho/espaçamento das áreas de toque)

## Teste do teclado

- Antes: não — foco invisível e ações não acessíveis via Tab/Enter.
- Depois: sim — foco visível (`:focus-visible`) e acesso completo a todos os campos, botões (salvar, cancelar, editar e remover) e envio/confirmação apenas com Tab e Enter.

- Dá para ver **onde está o foco**? Não
- O Tab chega no botão `POST`? E no `✕` de remover? Não
- **Enter** dentro de um campo envia o formulário? Não