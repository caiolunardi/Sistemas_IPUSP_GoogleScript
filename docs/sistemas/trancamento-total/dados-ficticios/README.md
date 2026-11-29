# Dados fictícios — Trancamento Total de Matrícula

Casos **inventados** para montar a cópia de homologação da planilha de respostas, no padrão de [dados fictícios para a homologação](../../AMBIENTE_DE_HOMOLOGACAO.md#dados-fictícios-para-a-homologação). Nenhuma linha veio da planilha real. Servem ao roteiro do [gerenciador](../gerenciador/HOMOLOGACAO.md) e também ao do formulário.

## Arquivo

| Arquivo | Aba da cópia |
|---|---|
| [`respostas.csv`](respostas.csv) | primeira aba da cópia da planilha de respostas (`TRANCAMENTO_TOTAL_MATRICULA`) |

Títulos exatos da linha 1, como o formulário e o gerenciador procuram ([inventário](../gerenciador/INVENTARIO_LEGADO.md#colunas-achadas-pelo-título-da-linha-1)). As colunas `Registro ID`, `Versão`, `Data de Conclusão` e `E-mail Enviado` já vêm no fim, como o gerenciador as cria. Os Registro ID são marcadores no formato UUID (`00000000-0000-4000-8000-0000000000NN`).

## Casos

| Linha | Pessoa | O que testa |
|---|---|---|
| 2 | Aluno Teste 21 | pendente comum, sem Registro ID: ganha ID ao abrir a página |
| 3 | Aluno Teste 22 | pendente sem justificativa e com e-mail de contato (o aviso não vai para ele) |
| 4 | Aluno Teste 23 | concluído e avisado; serve para reabrir |
| 5 | Aluno Teste 24 | reserva `ENVIANDO…` antiga, sem data ([G5](../gerenciador/RISCOS_E_ACHADOS.md#g5)) |
| 6 | Aluno Teste 25 | justificativa começando com `- ` (digitar depois de importar) ([G2](../gerenciador/RISCOS_E_ACHADOS.md#g2)) |
| 7 | Aluno Teste 26 | justificativa `=1+1` (digitar depois de importar) ([G2](../gerenciador/RISCOS_E_ACHADOS.md#g2)) |
| 8 | Aluno Teste 27 | situação `Concluido`, sem acento ([G11](../gerenciador/RISCOS_E_ACHADOS.md#g11)) |
| 9 | Aluno Teste 28 | e-mail sem formato válido ([G9](../gerenciador/RISCOS_E_ACHADOS.md#g9)) |
| 10–11 | Alunos Teste 29 e 30 | o mesmo Registro ID nas duas linhas: o da segunda é trocado ao abrir |
| 12 | (sem nome) | linha sem `Nome Completo`: ignorada pelo gerenciador e pelo Painel |

## Resultado esperado com a v1.1 do repositório

Conferido rodando o `Codigo.gs` v1.1 sobre este CSV com o Apps Script simulado dos testes do repositório (29/11/2026). No Google, falta conferir, pelo [roteiro de homologação](../gerenciador/HOMOLOGACAO.md#roteiro-para-uma-cópia-de-homologação-da-v11).

| Onde | Resultado |
|---|---|
| Ao abrir a página | Testes 21, 22, 25 e 26 ganham Registro ID e versão 1; o Teste 30 ganha um ID novo; a linha 12 fica como está |
| Pendentes | 8, em ordem de nome: Testes 21, 22, 24, 25, 26, 28, 29 e 30 (o 27 não aparece) |
| Concluídos | 2: Teste 23 (concluído em 03/09/2026 15:00, avisado) e Teste 27 (22/08/2026), se o `E-mail Enviado` do Teste 23 continuar texto depois de importar. Se a importação o converter em data, a aba pode vir vazia ([G13](../gerenciador/RISCOS_E_ACHADOS.md#g13); caso [TG4](../gerenciador/HOMOLOGACAO.md#casos)) |
| Relatórios | total 10; ingresso 2025: 1, 2024: 1, 2023: 4, 2022: 2, 2021: 1, 2020: 1; ano 2026: 10; meses 2026-11: 8, 2026-09: 1, 2026-08: 1 |
| Avisar o Teste 24 | pede confirmação de reenvio ("Um envio anterior para esse aluno foi interrompido…"). Na v1.0: "Já existe um envio em andamento…", sempre |
| Avisar o Teste 28 | "O e-mail desse pedido não parece válido…". Na v1.0: tenta enviar |
| Busca por `teste` | 10 resultados |
| Painel dos servidores | 9 pendentes (conta o Teste 27) |

## Como importar

1. Na cópia de homologação da planilha de respostas, apague as linhas de dados (deixe a linha 1) e selecione A1.
2. **Arquivo → Importar → Fazer upload**, escolha o CSV, marque "Substituir dados a partir da célula selecionada", separador "Vírgula" e "Converter texto em números, datas e fórmulas" (para as datas virarem datas).
3. Digite à mão, na coluna `Justificativa`, como o formulário grava (com o apóstrofo na frente): na linha do Teste 25, `'- Motivo 1: mudança de cidade`; na do Teste 26, `'=1+1`. As duas células devem mostrar o texto, não um resultado.
4. Para os testes de aviso, troque **na cópia** o e-mail (`Endereço de e-mail`) dos Testes 21, 23 e 24 pelo da sua caixa de teste. Não use **Avisar aluno** nas outras linhas: o e-mail iria para um domínio que não existe.
