# Fluxos e regras — Gerenciador de Trancamento Total (v1.0 em uso)

Lido do `Codigo.gs` v1.0 e do `TrancamentoApp.html` entregues em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Onde a v1.1 do repositório faz diferente, está marcado **v1.1:**. Nada foi executado no Google.

## 1. Abrir a página

1. O `doGet` roda `migrarParaRegistroId_` e depois serve a página. Uma falha na migração vai para o registro de execuções, e a página abre assim mesmo.
2. A migração só trabalha se alguma linha com nome não tem Registro ID, tem um ID repetido ou tem versão vazia ou não numérica. Como o formulário não grava Registro ID, **todo pedido novo** faz a próxima abertura da página trabalhar.
3. Quando trabalha, pega a trava do script (até 15 s), cria `Registro ID` e `Versão` no fim da linha 1 se faltarem, dá um UUID às linhas sem ID, troca o ID repetido da segunda linha por um novo e põe versão 1 onde falta.
4. Para gravar, **regrava de uma vez todas as linhas, da coluna A até a última entre `Nome Completo`, `Registro ID` e `Versão`**, com os valores que acabou de ler ([G2](RISCOS_E_ACHADOS.md#g2)).
5. A página carrega os pendentes.

Não há conferência de quem abriu: a única barreira é a opção "Somente eu" da implantação ([G1](RISCOS_E_ACHADOS.md#g1)).

## 2. Pendentes

Entra na lista a linha que tem, ao mesmo tempo:

- `Nome Completo` preenchido;
- `Situação` que **não contém** `conclu` (sem diferença de maiúsculas): `pendente`, `Pendente`, vazio ou qualquer outro texto;
- Registro ID. Uma linha sem ele fica de fora até a página ser aberta de novo (o registro de execuções anota o número da linha).

Ordem: pelo nome. O card mostra nome, Nº USP, ano de ingresso, a data da solicitação e os primeiros 90 caracteres da justificativa. O contador é a quantidade de pedidos. A busca da aba filtra a lista já carregada por nome ou Nº USP.

## 3. Concluídos e busca

- **Concluídos:** linhas com nome, situação que contém `conclu` e Registro ID; as **10** com a `Data de Conclusão` mais recente (sem ela, a data da solicitação). O card mostra "concluído em …" e, quando houver, "Aluno avisado — <data>".
- **Busca no histórico:** ao menos 2 caracteres; procura o texto no nome, no Nº USP, no e-mail do formulário e no e-mail de contato de **todas** as linhas com nome, pendentes ou concluídas, sem limite de resultados. Os resultados vêm do mais recente para o mais antigo e abrem a mesma janela de ação. **v1.1:** o termo é cortado em 100 caracteres.

## 4. Janela do pedido

`obterDetalhe(registroId)` localiza a linha pelo Registro ID (recusa ID fora do formato UUID e ID repetido) e devolve todos os campos, a versão, a data de conclusão e a data do aviso. Uma reserva `ENVIANDO…` aparece como "não avisado".

Caixas ao abrir:

| Pedido | Avisar aluno | Concluir solicitação |
|---|---|---|
| pendente | **marcada** | **desmarcada** |
| concluído | desmarcada | marcada |

O comentário do código diz que o pendente "vem com as duas caixas marcadas"; o código marca só **Avisar aluno** ([G6](RISCOS_E_ACHADOS.md#g6)).

## 5. Salvar

Com **Avisar aluno** marcada, a página pergunta "Enviar e-mail de aviso para <e-mail>?" antes de chamar `salvarPedido(registroId, versao, {avisarAluno, concluirSolicitacao, reenviar})`.

| # | Passo (v1.0) | Regra |
|---|---|---|
| 1 | Trava do script (até 15 s) | trava ocupada dá o erro genérico do Google. **v1.1:** "Outra gravação está em andamento…" |
| 2 | Acha a linha pelo Registro ID e confere a versão | versão diferente da aberta: "Este pedido foi alterado por outra sessão…" |
| 3 | Se **Avisar aluno**: confere a coluna `E-mail Enviado` | `ENVIANDO…`: "Já existe um envio em andamento…"; já avisado e sem `reenviar`: pergunta se reenvia; sem e-mail: "Esse pedido não tem e-mail cadastrado…". **v1.1:** também recusa e-mail com formato inválido |
| 4 | Se **Avisar aluno**: grava `ENVIANDO…` em `E-mail Enviado` (reserva) | **v1.1:** a reserva leva data e hora (`ENVIANDO… aaaa-mm-dd hh:mm:ss`) |
| 5 | Situação | **Concluir** marcada: `Concluído` e a data e hora atuais em `Data de Conclusão`. Desmarcada: `Pendente` (a data de conclusão antiga fica). **v1.1:** desmarcada também apaga a `Data de Conclusão` |
| 6 | Solta a trava | **v1.1:** a versão sobe aqui, antes do e-mail (com aviso, sobe de novo no passo 9) |
| 7 | Sem aviso: nova trava (até 10 s) e versão + 1 | fim |
| 8 | Com aviso: manda o e-mail (seção 6) **fora da trava** | falha: devolve `E-mail Enviado` ao valor anterior, pela linha guardada no passo 2, e mostra o erro. A situação gravada no passo 5 **fica**: o pedido pode estar concluído sem aviso |
| 9 | Nova trava (até 10 s): grava a data e hora do envio em `E-mail Enviado` e versão + 1, **pelo número de linha guardado no passo 2** ([G4](RISCOS_E_ACHADOS.md#g4)) | **v1.1:** procura a linha de novo pelo Registro ID |
| 10 | A janela fecha e a lista recarrega | sem mensagem de sucesso |

O aviso e a conclusão são independentes: dá para avisar sem concluir, concluir sem avisar (pedidos antigos, por exemplo) ou reabrir um concluído desmarcando **Concluir**.

Uma reserva `ENVIANDO…` que sobra de uma execução interrompida (tempo esgotado, cota de e-mail) bloqueia o aviso daquele pedido até alguém apagar a célula ([G5](RISCOS_E_ACHADOS.md#g5)). **v1.1:** uma reserva com mais de 10 minutos, ou sem data (a da v1.0), conta como interrompida e o sistema pede confirmação de reenvio.

## 6. E-mail ao aluno

| Campo | Valor |
|---|---|
| Serviço | `MailApp.sendEmail`, pela conta que executa o Web App (a institucional, segundo o responsável) |
| Para | o `Endereço de e-mail` da linha (o e-mail do login no formulário); o e-mail de contato **não** recebe |
| Nome do remetente | `Serviço de Graduação — IPUSP` |
| Responder para | `gradip@usp.br` |
| Assunto | `Trancamento Total de Matrícula` |

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

Informo que sua matrícula foi trancada conforme solicitado.

Atenciosamente,
Equipe do Serviço de Graduação
```

O texto é o mesmo com ou sem **Concluir solicitação** marcada ([G6](RISCOS_E_ACHADOS.md#g6)). A saudação usa a hora de São Paulo.

## 7. Relatórios

Sobre **todas** as linhas com nome, de qualquer situação: total de pedidos e contagens por ano de ingresso, por ano e por mês da solicitação (da coluna `Carimbo de data/hora`, como data ou como texto `dd/mm/aaaa`), do mais recente para o mais antigo.

## 8. O que o gerenciador grava

| Coluna | Quando | Valor |
|---|---|---|
| `Registro ID`, `Versão` | ao abrir a página, nas linhas com nome que precisam | UUID; `1` |
| colunas A até a última entre `Nome Completo`, `Registro ID` e `Versão`, de todas as linhas | idem, regravadas com o valor lido ([G2](RISCOS_E_ACHADOS.md#g2)) | o mesmo valor (ver o achado) |
| `Situação` | no **Salvar** | `Concluído` ou `Pendente` |
| `Data de Conclusão` | no **Salvar** com **Concluir** | data e hora, gravada como data |
| `E-mail Enviado` | no **Salvar** com **Avisar** | `ENVIANDO…` e depois `dd/MM/yyyy HH:mm`, como texto |
| `Versão` | a cada **Salvar** | + 1 |
| linha 1 | quando falta uma coluna do gerenciador | o título, no fim |

Não apaga linhas nem muda nome, Nº USP, e-mails ou justificativa pela tela.
