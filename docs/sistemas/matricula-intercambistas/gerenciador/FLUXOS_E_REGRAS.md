# Fluxos e regras — Gerenciador de Matrícula dos Intercambistas

Descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Nada foi executado no Google. As colunas são as da [planilha dos pedidos](../MODELO_DE_DADOS.md).

## 1. Abrir a página

| # | O que o servidor faz | Se falhar |
|---|---|---|
| 1 | Abre a planilha dos pedidos e pega a **primeira aba** | a falha vai para o registro de execuções e a página abre assim mesmo |
| 2 | Nas células K1 a N1 vazias, escreve `Registro ID`, `Resultado`, `Motivo` e `Data de Conclusão`, em negrito; **não confere** os títulos que já existem | idem |
| 3 | Pega a trava do script (espera até 15 s) e dá um UUID a toda linha com disciplina (H) e sem Registro ID (K), regravando a coluna K inteira | idem; as linhas novas ficam sem Registro ID |
| 4 | Serve a página, que carrega as matrículas pendentes | — |

Não há conferência de quem abriu: qualquer conta que a implantação deixe entrar vê e decide os pedidos de todos ([G1](RISCOS_E_ACHADOS.md#g1)). Cada abertura da página **escreve** na planilha quando há linha sem Registro ID ([G3](RISCOS_E_ACHADOS.md#g3)).

## 2. Listas de pendentes

Uma linha entra em **Matrículas Pendentes** ou **Exclusões Pendentes** quando tem, ao mesmo tempo:

- código da disciplina (H) preenchido;
- situação (A) exatamente `Pendente`;
- tipo (D) exatamente `Inclusão` ou `Exclusão`, com acento;
- e-mail (E) preenchido.

As linhas são agrupadas pelo **e-mail em minúsculas**: um card por aluno, ordenado pelo nome. O card mostra o nome e o Nº USP da primeira linha encontrada daquele e-mail, a quantidade de disciplinas, as disciplinas (`código — turma`) e o carimbo mais recente. Um aluno com dois envios pendentes do mesmo tipo tem um card só; o protocolo não aparece ([G6](RISCOS_E_ACHADOS.md#g6)). O contador do resumo é a **quantidade de alunos**, não de disciplinas ([G7](RISCOS_E_ACHADOS.md#g7)).

A busca da aba filtra a lista já carregada pelo nome ou pelo Nº USP, sem nova consulta ao servidor.

## 3. Decidir um pedido

| # | Passo | Regra |
|---|---|---|
| 1 | Clicar no card | `obterDetalhePendente(email, tipo)` relê a planilha e devolve as disciplinas daquele e-mail ainda `Pendente` naquele tipo, cada uma com Registro ID, código, turma, carimbo e observações. Sem nenhuma, a página avisa que a lista pode estar desatualizada e recarrega |
| 2 | Marcar cada disciplina | **Incluir** / **Excluir** = `Deferido`; **Não incluir** / **Não excluir** = `Indeferido`, com motivo obrigatório. Uma disciplina sem marca fica `Pendente` |
| 3 | **Salvar** | a página confere o motivo e se há ao menos uma marca, desativa o botão e chama `salvarProcessamento(email, tipo, decisoes)` |
| 4 | Conferência no servidor | ao menos uma decisão; resultado só `Deferido` ou `Indeferido`; motivo nos indeferidos |
| 5 | Gravação, sob a trava (até 20 s) | relê A a N de todas as linhas; para cada linha cujo Registro ID está nas decisões, põe `Concluído` em A, o resultado em L, o motivo em M (vazio nos deferidos) e a data e hora atuais em N; **regrava as colunas A, L, M e N inteiras** ([G4](RISCOS_E_ACHADOS.md#g4)) |
| 6 | Nenhuma linha achada | erro "Não encontrei essas disciplinas na planilha — a lista pode ter mudado. Recarregue e tente de novo." |
| 7 | E-mail de resultado (seção 5), fora da trava | uma falha não desfaz a gravação; vai só para o registro de execuções, com o e-mail do aluno ([G5](RISCOS_E_ACHADOS.md#g5)) |
| 8 | Fim | a janela fecha e a lista recarrega, sem mensagem de sucesso |

O servidor acha as linhas **só pelo Registro ID**. Não confere se a linha ainda está `Pendente`, nem se é do e-mail e do tipo informados, e manda o e-mail para o endereço que a página informou ([G2](RISCOS_E_ACHADOS.md#g2)). Uma disciplina sem Registro ID (pedido chegado depois que a página foi aberta) é ignorada em silêncio ([G3](RISCOS_E_ACHADOS.md#g3)).

Decidir parte das disciplinas é permitido: as outras continuam no card, e cada **Salvar** manda um e-mail separado.

## 4. Concluídos

- Uma linha conta quando tem código (H), situação exatamente `Concluído` e e-mail. Linhas agrupadas por e-mail.
- A aba mostra os **10 alunos** com a data de conclusão (N) mais recente. O card traz o nome, o Nº USP, "N pedido(s)" (na verdade, a quantidade de **disciplinas** concluídas) e a data mais recente.
- A busca vai ao servidor: ao menos 2 caracteres, procura o texto no nome, no Nº USP ou no e-mail, sem limite de resultados.
- A janela mostra todas as disciplinas concluídas do aluno, inclusão e exclusão juntas, da mais recente para a mais antiga, com o resultado e o motivo dos indeferimentos. Não dá para mudar nada por ela.

## 5. E-mail de resultado

| Campo | Valor |
|---|---|
| Serviço | `MailApp.sendEmail`, pela conta que executa o Web App (não conferida) |
| Para | o e-mail que a página mandou (o do card, em minúsculas) |
| Nome do remetente | `Serviço de Graduação — IPUSP` |
| Responder para | `gradip@usp.br` |
| Assunto | `Atualização sobre sua Matrícula / Update on Your Enrollment` (inclusão) ou `Atualização sobre sua Exclusão de Disciplinas / Update on Your Course Removal` (qualquer outro tipo) |
| Formato | texto simples, português e depois inglês, separados por uma linha |

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

A seguinte disciplina foi incluída na | excluída da sua matrícula:
<código> — turma <turma>

A seguinte disciplina não foi incluída na | excluída da sua matrícula:
<código> — turma <turma> Motivo: <motivo>

Atenciosamente,
Equipe do Serviço de Graduação

------------------------------

<Good morning | Good afternoon | Good evening>, <primeiro nome>.

The following course has been added to | removed from your enrollment:
...

The following course has not been added to | removed from your enrollment:
<código> — turma <turma> Reason: <motivo>

Best regards,
Undergraduate Studies Office Team
```

Só aparecem as disciplinas daquele **Salvar**, e só os blocos que têm disciplina. O primeiro nome é a primeira palavra do nome da linha, ou `Aluno(a)` sem nome, nas duas línguas. O motivo vai como a equipe escreveu, em português também no texto em inglês. O e-mail não traz o protocolo.

## 6. O que o gerenciador grava

| Col. | Quando | Valor |
|---|---|---|
| K Registro ID | ao abrir a página, nas linhas com disciplina e sem ID | UUID |
| A Situação | no **Salvar** | `Concluído` |
| L Resultado | idem | `Deferido` ou `Indeferido` |
| M Motivo | idem | o motivo, só nos indeferidos; vazio nos deferidos |
| N Data de Conclusão | idem | data e hora do servidor, gravada como data |
| K1 a N1 | ao abrir, se a célula estiver vazia | os quatro títulos |

O gerenciador não grava quem decidiu nem se o e-mail saiu ([G5](RISCOS_E_ACHADOS.md#g5)). Não muda as colunas B a J, não apaga linhas e não tem como reabrir um pedido concluído: para isso, só mexendo na planilha ([manual](MANUAL_OPERACAO.md#um-pedido-foi-decidido-errado)).
