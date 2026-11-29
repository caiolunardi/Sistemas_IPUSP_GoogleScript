# Modelo de dados — Matrícula dos Intercambistas

Lido do código entregue em 29/11/2026 ([formulário](formulario/INVENTARIO_LEGADO.md), [gerenciador](gerenciador/INVENTARIO_LEGADO.md)) e do código do Painel dos servidores e do Painel de Solicitações no repositório. A planilha real **não foi aberta**: a ordem das colunas abaixo é a que o código supõe. Nenhum valor real aqui.

## 1. Planilha dos pedidos

- Chave lógica: `MATRICULA_INTERCAMBISTAS` do `ID_INDEX` (o Painel dos servidores já a usa; o formulário e o gerenciador têm o ID literal).
- Aba: **a primeira**, sem nome fixo. As três peças a pegam pela posição (`getSheets()[0]`).
- Linha 1: títulos. O formulário escreve A1 a J1 quando A1 está vazia; o gerenciador escreve K1 a N1 nas células vazias.
- **Uma linha por disciplina.** Um envio do formulário com três disciplinas grava três linhas com o mesmo protocolo e as mesmas observações.
- Colunas lidas e gravadas **pela posição**; nenhuma peça confere os títulos ([F7](formulario/RISCOS_E_ACHADOS.md#f7), [G4](gerenciador/RISCOS_E_ACHADOS.md#g4)).

| Col. | Título | Quem grava | Quem lê | Valores |
|---|---|---|---|---|
| A | Situação do Pedido | formulário (`Pendente`); gerenciador (`Concluído`) | formulário (só nas exclusões); gerenciador; Painel dos servidores | seção 2 |
| B | Carimbo de data/hora | formulário | gerenciador (exibir e ordenar) | texto `dd/MM/yyyy HH:mm:ss`, que a planilha pode converter em data |
| C | Protocolo | formulário | **ninguém**: só a tela de confirmação do aluno o mostra | `INT-aaaammddhhmmss-NNN` |
| D | Tipo de Solicitação | formulário | as três peças | seção 2 |
| E | E-mail | formulário, em minúsculas (coluna formatada como texto por `configurarPlanilhaIntercambistas`) | formulário (buscar pedidos anteriores); gerenciador (agrupar e mandar o resultado); Painel dos servidores (exige preenchido) | o **digitado** no formulário ([F1](formulario/RISCOS_E_ACHADOS.md#f1)) |
| F | Nome Completo | formulário | formulário (a última linha do e-mail); gerenciador (o card usa a primeira, a janela a última) | texto livre |
| G | Número USP | formulário | idem | dígitos (conferidos só na página) |
| H | Código da Disciplina | formulário | formulário e gerenciador (linha sem código é ignorada) | código **ou nome**, como digitado; comparado como texto exato |
| I | Turma | formulário | formulário, gerenciador | texto, ou vazio |
| J | Observações | formulário | gerenciador (janela do pendente) | texto livre, repetido em cada linha do envio |
| K | Registro ID | gerenciador, ao abrir a página ([G3](gerenciador/RISCOS_E_ACHADOS.md#g3)) | gerenciador (**Salvar**) | UUID |
| L | Resultado | gerenciador | gerenciador (Concluídos). O formulário **não lê** ([F6](formulario/RISCOS_E_ACHADOS.md#f6)) | `Deferido` ou `Indeferido` |
| M | Motivo | gerenciador | gerenciador (Concluídos) | texto livre, só nos indeferidos |
| N | Data de Conclusão | gerenciador | gerenciador (ordenar os concluídos) | data e hora, gravada como data |

O formulário lê A a J; o gerenciador, A a N; o Painel dos servidores, A a E.

## 2. Valores de situação e tipo

| Coluna | Valor gravado | Formulário compara | Gerenciador compara | Painel dos servidores compara |
|---|---|---|---|---|
| A | `Pendente` | exato (exclusão em análise) | exato | sem acento e sem maiúscula (`pendente`) |
| A | `Concluído` | exato (exclusão concluída tira a disciplina da lista) | exato | — |
| D | `Inclusão` | exato | exato | sem acento e sem maiúscula (`inclusao`) |
| D | `Exclusão` | exato | exato | sem acento e sem maiúscula (`exclusao`) |

Uma linha `pendente` em minúsculas ou `Inclusao` sem acento conta no Painel dos servidores e não aparece no gerenciador ([G7](gerenciador/RISCOS_E_ACHADOS.md#g7)).

### Ciclo de uma linha

```text
formulário ──► A = Pendente, K–N vazios
                 │
   abrir o gerenciador ──► K = UUID
                 │
   Salvar no gerenciador ──► A = Concluído, L = Deferido | Indeferido, M = motivo, N = data
```

Não há estado intermediário nem volta pelo sistema: reabrir um pedido só pela planilha ([manual do gerenciador](gerenciador/MANUAL_OPERACAO.md#um-pedido-foi-decidido-errado)). Nenhuma peça apaga linhas.

## 3. Contagens e agrupamentos

| Onde | Unidade | Critério |
|---|---|---|
| Painel dos servidores, selos "N pedidos pendentes de inclusão / exclusão" | linha (disciplina) | e-mail preenchido, situação e tipo normalizados |
| Gerenciador, contador e cards das abas de pendentes | aluno (e-mail em minúsculas) | código preenchido, situação e tipo exatos, e-mail preenchido |
| Gerenciador, Concluídos | aluno; "N pedido(s)" conta disciplinas | código preenchido, situação `Concluído` exata, e-mail preenchido |
| Formulário, disciplinas "já solicitadas" / "matriculadas" | código da disciplina, por e-mail | toda inclusão, qualquer resultado, menos as com exclusão `Concluído` |

## 4. `PERIODOS`

- Chave lógica: `PERIODOS` (o formulário tem o ID literal; o Painel de Solicitações a acha pelo `ID_INDEX`).
- Primeira aba, duas linhas achadas pelo texto exato da coluna A:
  - `Matrícula dos Intercambistas - Inclusão`;
  - `Matrícula dos Intercambistas - Exclusão`.
- O formulário lê as colunas A, C (`Contínuo` ou `Sazonal`) e D a K (abertura e fechamento, data e hora, dos dois semestres) e **falha aberto** ([F4](formulario/RISCOS_E_ACHADOS.md#f4)).
- O Painel de Solicitações usa as mesmas duas linhas para os selos do card "Intercambistas / Exchange Students".
- A configuração de períodos do Painel dos servidores no repositório cobre só outros formulários (exclusão de disciplinas e colação): pelo código, estas duas linhas são mantidas direto na planilha. O formulário aceita as datas como data ou como texto.
- O gerenciador não lê `PERIODOS`.

## 5. Quem toca a planilha dos pedidos

| Peça | Projeto | Lê | Grava | Trava |
|---|---|---|---|---|
| Formulário dos alunos | não confirmado | A–J | acrescenta linhas A–J; A1–J1 | a do próprio projeto (30 s) |
| Gerenciador da equipe | `GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO` | A–N | K ao abrir; A, L, M, N ao salvar (colunas inteiras); K1–N1 | a do próprio projeto (15 s ao abrir, 20 s ao salvar) |
| Painel dos servidores | `GRADIP · Painel Servidores · PRODUÇÃO` | A–E | nada | — |

As travas não se cruzam (cada uma vale só no próprio projeto). Isso funciona hoje porque o formulário só acrescenta linhas depois da última, fora do trecho que o gerenciador regrava ([G4](gerenciador/RISCOS_E_ACHADOS.md#g4)).

## 6. Dados fictícios

CSVs inventados da planilha dos pedidos e de `PERIODOS`, com o resultado esperado nas três peças: [dados-ficticios/](dados-ficticios/README.md).
