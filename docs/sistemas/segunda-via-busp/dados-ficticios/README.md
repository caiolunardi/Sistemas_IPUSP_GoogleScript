# Dados fictícios — 2ª via do BUSP

Casos **inventados** para montar uma cópia de homologação da planilha do BUSP, no padrão de [dados fictícios para a homologação](../../AMBIENTE_DE_HOMOLOGACAO.md#dados-fictícios-para-a-homologação). Nenhuma linha veio da planilha real. Os CPFs têm todos os dígitos iguais, o que os torna inválidos de propósito. Não há teste automatizado que leia estes arquivos: o painel do Financeiro não tem testes.

## Arquivos

| Arquivo | Aba da cópia |
|---|---|
| [`pedidos.csv`](pedidos.csv) | `Pedidos` (deve ser a **primeira** aba, por causa do Painel dos servidores) |
| [`permissoes.csv`](permissoes.csv) | `Permissoes` |

## Colunas

`pedidos.csv` traz os 15 títulos na ordem em que aparecem no código do painel do Financeiro ([modelo de dados](../MODELO_DE_DADOS.md#2-aba-pedidos)); a ordem da planilha real **não foi conferida**. `permissoes.csv` usa os títulos do comentário do código (`N USP | NOME | E-mail | Perfil`), também não conferidos; o painel só lê as colunas C e D.

Os marcadores `PASTA_TESTE_0N`, `LINK_COMPROVANTE_TESTE_0N`, `LINK_RECIBO_TESTE_06` e `LINK_RECOLHIMENTO_TESTE_06` **não são IDs**: na cópia, troque-os pelo ID de uma pasta de teste (dentro da pasta raiz de teste) e pelo link de um arquivo de teste. `PASTA_FORA_DA_RAIZ` deve virar o ID de uma pasta de teste **fora** da raiz.

## Casos de `pedidos.csv`

| Linha | Pessoa | O que testa |
|---|---|---|
| 2 | Aluno Teste 01 | pendente comum, pedido de 15/11 |
| 3 | Aluno Teste 02 | pendente de 02/12, para a ordenação entre meses ([R6](../painel-financeiro/RISCOS_E_ACHADOS.md#r6)) |
| 4 | Aluno Teste 03 | pendente **sem e-mail** ([R4](../painel-financeiro/RISCOS_E_ACHADOS.md#r4)) |
| 5 | Aluno Teste 04 | `Timestamp` em texto e sem comprovante |
| 6 | Aluno Teste 05 | status em minúsculas ([R8](../painel-financeiro/RISCOS_E_ACHADOS.md#r8)) |
| 7 | Aluno Teste 06 | já confirmado (`Pendente de Emissão`) |
| 8 | Aluno Teste 07 | `Pendente de Análise` (só o Painel dos servidores vê) |
| 9 | Aluno Teste 08 | preso em `PROCESSANDO…` ([R2](../painel-financeiro/RISCOS_E_ACHADOS.md#r2)) |
| 10 | Álvaro Fictício Teste | nome com acento, observação com vírgula, pasta fora da raiz |
| 11 | Aluno Teste 10 | `ID` fora do formato UUID |
| 12 | Aluno Teste 11 | sem `ID Pasta Pedido` |

## Casos de `permissoes.csv`

| Linha | Pessoa | O que testa |
|---|---|---|
| 2 | Financeiro Teste 01 | perfil `Financeiro`: entra (troque o e-mail pelo seu `@usp.br` na cópia; o painel só aceita esse domínio) |
| 3 | Financeiro Teste 02 | perfil `financeiro` em minúsculas: recusado |
| 4 | Equipe Teste 03 | outro perfil: recusado |

## Resultado esperado com o código atual

| Tela ou contagem | Esperado |
|---|---|
| Contador e aba **Pendentes** do Financeiro | **7** pedidos (linhas 2, 3, 4, 5, 10, 11, 12); a linha 6 não entra |
| Ordem dos pendentes (código atual) | Aluno Teste 04 (data em branco), 02 (02/12), 01 (15/11), Álvaro (19/11), 03 (20/11), 10 (23/11), 11 (24/11) |
| Ordem correta, depois de corrigir R6 | 01, Álvaro, 03, 10, 11, 02; a 04, sem data, à parte |
| Aba **Já processados** | **1** pedido (Aluno Teste 06) |
| Aluno Teste 08 (`PROCESSANDO…`) | não aparece em nenhuma aba |
| Painel dos servidores, selo vermelho | **2** (linhas 7 e 8) |
| Painel dos servidores, selo amarelo | **8** (as 7 pendentes e a linha 6, contada por causa da comparação em minúsculas) |
| Confirmar Aluno Teste 01 | sucesso (com a pasta de teste e o e-mail trocado pela caixa de teste) |
| Confirmar Aluno Teste 03 | erro "não tem e-mail"; dois arquivos ficam na pasta; status volta |
| Confirmar Álvaro | "Erro de integridade: a pasta desse pedido não está dentro da raiz gerenciada"; nada criado |
| Confirmar Aluno Teste 10 | "Identificador de pedido inválido."; nada muda |
| Confirmar Aluno Teste 11 | "Pedido sem pasta associada."; status volta |

## Como importar

1. Na cópia, aba `Pedidos` só com a linha de títulos, selecione A1.
2. **Arquivo → Importar → Fazer upload**, "Substituir dados a partir da célula selecionada", separador "Vírgula" e "Converter texto em números, datas e fórmulas". A planilha precisa estar com a localidade Brasil para as datas `dd/mm/aaaa` virarem data.
3. Confira que a linha 5 ficou com o texto "data em texto" na coluna `Timestamp`, e que o Nº USP não perdeu dígitos.
4. Repita para `Permissoes`.
5. Troque os marcadores e os e-mails só na cópia; os CSVs versionados continuam fictícios.
