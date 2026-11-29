# Dados fictícios — Matrícula dos Intercambistas

Casos **inventados** para montar as planilhas de homologação do [formulário](../formulario/HOMOLOGACAO.md) e do [gerenciador](../gerenciador/HOMOLOGACAO.md), no padrão de [dados fictícios para a homologação](../../AMBIENTE_DE_HOMOLOGACAO.md#dados-fictícios-para-a-homologação). Nenhuma linha veio da planilha real. Não há teste automático que leia estes arquivos: o código das duas peças não está no repositório.

## Arquivos

| Arquivo | Aba da cópia |
|---|---|
| [`intercambistas.csv`](intercambistas.csv) | primeira aba da cópia da planilha dos pedidos, colunas A a N ([modelo de dados](../MODELO_DE_DADOS.md#1-planilha-dos-pedidos)) |
| [`periodos.csv`](periodos.csv) | primeira aba da cópia de `PERIODOS`, só as duas linhas dos intercambistas |

As colunas K (Registro ID) estão vazias de propósito, exceto no Teste 07: o gerenciador as preenche ao abrir.

## Casos de `intercambistas.csv`

| Linhas | Pessoa | O que testa |
|---|---|---|
| 2–4 | Intercambista Teste 01 | inclusão de `PSA0001`, `PSC0002` e `PSE0003` num envio, deferida |
| 5 | Intercambista Teste 01 | exclusão de `PSC0002` deferida: some da lista de matriculadas |
| 6 | Intercambista Teste 01 | exclusão de `PSE0003` pendente: caixa desativada no formulário |
| 7 | Intercambista Teste 01 | inclusão de `PST0004` pendente, sem turma, com observação |
| 8–9 | Intercambista Teste 02 | duas inclusões pendentes de envios diferentes, num card só |
| 10 | Intercambista Teste 03 | inclusão indeferida com motivo: aparece como matriculada no formulário ([F6](../formulario/RISCOS_E_ACHADOS.md#f6)) |
| 11–12 | Intercambista Teste 04 | mesmo e-mail com outro nome e Nº USP ([G6](../gerenciador/RISCOS_E_ACHADOS.md#g6)) |
| 13 | Intercambista Teste 05 | `pendente` e `Inclusao` fora do padrão: o Painel conta, o gerenciador não mostra ([G7](../gerenciador/RISCOS_E_ACHADOS.md#g7)) |
| 14 | Intercambista Teste 06 | exclusão sem código de disciplina: idem, e não ganha Registro ID |
| 15–16 | Intercambista Teste 07 | duas disciplinas com o mesmo Registro ID ([G3](../gerenciador/RISCOS_E_ACHADOS.md#g3)) |

## Resultado esperado com o código atual

| Onde | Inclusão | Exclusão |
|---|---|---|
| Painel dos servidores ("pedidos pendentes") | 8 | 2 |
| Gerenciador, contador das abas de pendentes (alunos) | 4 (Testes 01, 02, 04 e 07) | 1 (Teste 01) |
| Gerenciador, Concluídos | 2 cards: Teste 01 ("4 pedido(s)", 13/08/2026) e Teste 03 ("1 pedido(s)", 06/08/2026) | — |

No formulário, pelo e-mail do Teste 01: "já solicitadas" `PSA0001`, `PSE0003` e `PST0004`; na exclusão, as mesmas três caixas, com `PSE0003` desativada. Pelo do Teste 03: `PSA0005` como matriculada.

## `periodos.csv`

As duas linhas como `Contínuo`, que deixam inclusão e exclusão abertas. Para os casos FI6 e FI7 do formulário, mude **na cópia** a coluna C e as datas. Os títulos seguem o [CSV de períodos da colação](../../pedido-colacao-grau/dados-ficticios/PERIODOS.csv); o formulário lê só as colunas A e C a K.

## Como importar

1. Na cópia de homologação, abra a primeira aba (vazia) e selecione A1.
2. **Arquivo → Importar → Fazer upload**, escolha o CSV, marque "Substituir dados a partir da célula selecionada" e separador "Vírgula".
3. Confira que o e-mail ficou na coluna E e o código da disciplina na H.
4. Para receber os e-mails de confirmação e de resultado, troque **na cópia** o e-mail da linha usada pelo da sua caixa de teste. Os demais continuam em `@exemplo.invalid` e não recebem nada.
