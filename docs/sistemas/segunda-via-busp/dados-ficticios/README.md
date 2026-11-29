# Dados fictícios — 2ª via do BUSP

Casos **inventados** para montar uma cópia de homologação das três peças, no padrão de [dados fictícios para a homologação](../../AMBIENTE_DE_HOMOLOGACAO.md#dados-fictícios-para-a-homologação). Nenhuma linha veio de planilha real. Os CPFs têm todos os dígitos iguais, o que os torna inválidos de propósito. Não há teste automatizado que leia estes arquivos: nenhuma das três peças tem testes.

## Arquivos

| Arquivo | Onde entra na cópia | Peças que usam |
|---|---|---|
| [`pedidos.csv`](pedidos.csv) | planilha do BUSP, aba `Pedidos` (deve ser a **primeira** aba, por causa do Painel dos servidores) | as três e o Painel dos servidores |
| [`permissoes.csv`](permissoes.csv) | planilha do BUSP, aba `Permissoes` | formulário e painel do Financeiro |
| [`cadastro-central.csv`](cadastro-central.csv) | primeira aba da cópia do cadastro central de alunos | formulário |
| [`periodos.csv`](periodos.csv) | primeira aba da cópia de `PERIODOS` | formulário (e o Painel de Solicitações de homologação, se apontar para ela) |

## Colunas

- `pedidos.csv` traz os 17 títulos na ordem das constantes do código ([modelo de dados](../MODELO_DE_DADOS.md#2-aba-pedidos)); a ordem da planilha real **não foi conferida**.
- `permissoes.csv` tem a Tabela 1 em A a D (`N USP | NOME | E-mail | Perfil`), a coluna E vazia e a Tabela 2 em F e G (`E-mail | Setor`), como dizem os comentários do código. A célula F2 é o destino do aviso de pedido novo.
- `cadastro-central.csv` e `periodos.csv` usam os mesmos títulos dos CSVs fictícios do [Formulário de Pedido de Colação de Grau](../../pedido-colacao-grau/dados-ficticios/README.md), que usa as mesmas planilhas. O formulário do BUSP lê as colunas pela posição (A, B, D, E e F no cadastro; A e C a K nos períodos).

**Marcadores.** `PASTA_TESTE_NN`, `PASTA_ALUNO_TESTE_01`, `LINK_COMPROVANTE_TESTE_01`, `LINK_BO_TESTE_NN`, `LINK_RECIBO_TESTE_NN` e `LINK_RECOLHIMENTO_TESTE_NN` **não são IDs**: na cópia, troque-os pelo ID de uma pasta de teste e pelo link de um arquivo de teste. As pastas `PASTA_TESTE_NN` ficam dentro da pasta raiz de teste; `PASTA_ALUNO_TESTE_01` fica **diretamente** dentro dela; `PASTA_FORA_DA_RAIZ` é uma pasta de teste **fora** da raiz.

## Casos de `pedidos.csv`

| Linha | Pessoa | Tipo | Status | O que testa |
|---|---|---|---|---|
| 2 | Aluno Teste 01 | Perda/Extravio | `Aguardando…` | pendente comum; pedido antigo, com comprovante em `Anexo do Aluno` |
| 3 | Aluno Teste 02 | Perda/Extravio | `Aguardando…` | pedido de 02/12, para a ordenação entre meses ([R6](../painel-financeiro/RISCOS_E_ACHADOS.md#r6)) |
| 4 | Aluno Teste 03 | Perda/Extravio | `Aguardando…` | pendente **sem e-mail** ([R4](../painel-financeiro/RISCOS_E_ACHADOS.md#r4)) |
| 5 | Aluno Teste 04 | Perda/Extravio | `Aguardando…` | `Timestamp` em texto |
| 6 | Aluno Teste 05 | Perda/Extravio | `Aguardando…` em minúsculas | grafia diferente ([R8](../painel-financeiro/RISCOS_E_ACHADOS.md#r8)) |
| 7 | Aluno Teste 06 | Perda/Extravio | `Pendente de Emissão` | já confirmado pelo Financeiro |
| 8 | Aluno Teste 07 | Roubo/Furto | `Pendente de Análise` | análise com B.O. |
| 9 | Aluno Teste 08 | Perda/Extravio | `PROCESSANDO…` | preso na confirmação ([R2](../painel-financeiro/RISCOS_E_ACHADOS.md#r2)) |
| 10 | Álvaro Fictício Teste | Perda/Extravio | `Aguardando…` | nome com acento, observação com vírgula, pasta fora da raiz |
| 11 | Aluno Teste 10 | Perda/Extravio | `Aguardando…` | `ID` fora do formato UUID |
| 12 | Aluno Teste 11 | Perda/Extravio | `Aguardando…` | sem `ID Pasta Pedido` |
| 13 | Aluno Teste 12 | Defeito | `Pendente de Análise` | pedido **antigo** de Defeito, de 01/12, para a ordenação ([G4](../gerenciador/RISCOS_E_ACHADOS.md#g4)) |
| 14 | Aluno Teste 13 | Roubo/Furto | `Emitido` | emitido, aguardando o aviso de retirada |
| 15 | Aluno Teste 14 | Perda/Extravio | `Emitido` | caminho completo: Financeiro, emissão e aviso já enviado (reenvio) |
| 16 | Aluno Teste 15 | Roubo/Furto | `Emitido` | aviso preso em `ENVIANDO…` ([G2](../gerenciador/RISCOS_E_ACHADOS.md#g2)) |
| 17 | Aluno Teste 16 | Roubo/Furto | `Cancelado` | cancelado, com motivo e carimbo |
| 18 | Aluno Teste 17 | Roubo/Furto | `Emitido` | sem e-mail e emitido `por desconhecido` ([G1](../gerenciador/RISCOS_E_ACHADOS.md#g1)) |

## Casos de `permissoes.csv`

| Linha | Pessoa | O que testa |
|---|---|---|
| 2 | Financeiro Teste 01 | perfil `Financeiro`: entra no painel e recebe a pasta de cada pedido de Perda/Extravio. A célula F2 desta linha é o destino do aviso de pedido novo |
| 3 | Financeiro Teste 02 | perfil `financeiro` em minúsculas: recusado e sem pastas |
| 4 | Equipe Teste 03 | outro perfil: recusado e sem pastas |

Na cópia, troque o e-mail da linha 2 (coluna C) pelo `@usp.br` de quem vai testar e a célula F2 por uma caixa de teste.

## Casos de `cadastro-central.csv`

| Linha | Pessoa | O que testa |
|---|---|---|
| 2 | Aluno Teste 01 | autopreenchimento pelo e-mail (coluna D) e pasta já registrada dentro da raiz |
| 3 | Aluno Teste 07 | aluno sem pasta: o formulário cria `<Nome> 9900007` na raiz e grava o ID na coluna E |
| 4 | Aluno Teste 20 | autopreenchimento pelo e-mail secundário (coluna F) |
| 5 | Aluno Teste 21 | pasta registrada fora da raiz: "Erro de integridade" |

Na cópia, troque o e-mail do aluno que vai testar (coluna D da linha 2, ou F da linha 4) pela conta `@usp.br` de teste. Os casos do formulário estão na [homologação dele](../formulario/HOMOLOGACAO.md).

## Resultado esperado com o código atual

| Tela ou contagem | Esperado |
|---|---|
| Financeiro, contador e aba **Pendentes** | **7** pedidos (linhas 2, 3, 4, 5, 10, 11 e 12); a linha 6 não entra |
| Financeiro, ordem dos pendentes | Aluno Teste 04 (data em branco), 02 (02/12), 01 (15/11), Álvaro (19/11), 03 (20/11), 10 (23/11), 11 (24/11); a ordem certa, depois de corrigir R6, é 01, Álvaro, 03, 10, 11, 02, com a 04 à parte |
| Financeiro, aba **Já processados** | **1** pedido (Aluno Teste 06) |
| Gerenciador, "Pendente de análise" | **2**: Aluno Teste 12 (01/12) **antes** de Aluno Teste 07 (22/11), por causa de G4 |
| Gerenciador, "Aguardando financeiro" | **7**, os mesmos dos pendentes do Financeiro |
| Gerenciador, "Pendente de emissão" | **1** (Aluno Teste 06) |
| Gerenciador, "Aguardando aviso" | **3**, nesta ordem: Aluno Teste 17, 15 e 13 |
| Gerenciador, "Avisados" | **1** (Aluno Teste 14) |
| Gerenciador, "Cancelados" | **1** (Aluno Teste 16) |
| Aluno Teste 08 (`PROCESSANDO…`) | não aparece em nenhuma lista das duas peças |
| Painel dos servidores, selo vermelho | **3** (linhas 7, 8 e 13) |
| Painel dos servidores, selo amarelo | **8** (os 7 pendentes e a linha 6, contada por causa da comparação em minúsculas) |
| Financeiro, confirmar Aluno Teste 01 | sucesso (com a pasta de teste e o e-mail trocado pela caixa de teste) |
| Financeiro, confirmar Aluno Teste 03 | erro "não tem e-mail"; dois arquivos ficam na pasta; o status volta |
| Financeiro, confirmar Álvaro | "Erro de integridade: a pasta desse pedido não está dentro da raiz gerenciada"; nada criado |
| Financeiro, confirmar Aluno Teste 10 | "Identificador de pedido inválido."; nada muda |
| Financeiro, confirmar Aluno Teste 11 | "Pedido sem pasta associada."; o status volta |

Os casos de cada ação do gerenciador estão na [homologação dele](../gerenciador/HOMOLOGACAO.md), e os do painel do Financeiro na [homologação do painel](../painel-financeiro/HOMOLOGACAO.md).

## Como importar

1. Na cópia, com a aba só com a linha de títulos, selecione A1.
2. **Arquivo → Importar → Fazer upload**, "Substituir dados a partir da célula selecionada", separador "Vírgula" e "Converter texto em números, datas e fórmulas". A planilha precisa estar com a localidade Brasil para as datas `dd/mm/aaaa` virarem data.
3. Em `Pedidos`, confira que a linha 5 ficou com o texto "data em texto" na coluna `Timestamp`, que os carimbos `Emitido em …`, `Enviado em …` e `Cancelado em …` ficaram como texto e que o Nº USP não perdeu dígitos.
4. Repita para `Permissoes`, o cadastro central e os períodos.
5. Troque os marcadores e os e-mails só na cópia; os CSVs versionados continuam fictícios.
