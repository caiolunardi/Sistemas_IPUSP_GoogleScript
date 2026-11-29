# Guia de uso — Gerenciador de Trancamento Total

Para a equipe do Serviço de Graduação. O gerenciador **não tem ajuda na tela** (decisão de 29/11/2026: os sistemas vão para o novo portal do GRADIP); este guia descreve a tela atual e pode servir de base para a ajuda do portal. Se a tela mudar, este texto precisa mudar junto.

## As três abas

- **Pendentes**: pedidos esperando tratamento, em ordem de nome. A caixa de busca filtra por nome ou Nº USP.
- **Concluídos**: os 10 pedidos concluídos mais recentes e a busca em todo o histórico.
- **Relatórios**: total de pedidos e contagens por ano de ingresso, por ano e por mês da solicitação. Contam todos os pedidos da planilha, pendentes e concluídos.

O número no alto à direita é a quantidade de pedidos mostrados na aba.

## Tratar um pedido

1. Na aba **Pendentes**, clique no card do aluno.
2. Na janela, confira o Nº USP, o e-mail, o ano de ingresso, a confirmação e a justificativa.
3. Em **Ações**, marque o que vai fazer:
   - **Concluir solicitação**: o pedido passa a `Concluído`, com a data e a hora.
   - **Avisar aluno**: manda ao aluno o e-mail de que a matrícula foi trancada.
4. Clique em **Salvar**. Com **Avisar aluno** marcada, a tela pergunta "Enviar e-mail de aviso para …?". A janela fecha e a lista se atualiza, sem mensagem de sucesso.

**Atenção:** num pedido pendente, a janela abre com **Avisar aluno** marcada e **Concluir solicitação** desmarcada. Para concluir e avisar juntos, **marque Concluir solicitação** antes de salvar. Se salvar como a janela vem, o aluno recebe "sua matrícula foi trancada" e o pedido continua pendente.

As duas caixas são independentes: dá para concluir sem avisar (um pedido antigo, por exemplo) ou avisar sem concluir.

## O e-mail ao aluno

Vai para o e-mail com que o aluno entrou no formulário; o e-mail de contato não recebe. Sai em nome do "Serviço de Graduação — IPUSP", com o assunto "Trancamento Total de Matrícula" e resposta para `gradip@usp.br`:

> Bom dia, <primeiro nome>.
>
> Informo que sua matrícula foi trancada conforme solicitado.
>
> Atenciosamente,
> Equipe do Serviço de Graduação

A saudação muda com a hora (bom dia, boa tarde, boa noite). O texto é o mesmo com ou sem a conclusão.

Depois do envio, a janela do pedido mostra "Aluno avisado em <data>". Se tentar avisar de novo, a tela pergunta se quer reenviar.

## Concluídos e busca

Os cards mostram a data da conclusão e, quando houve aviso, "Aluno avisado — <data>". Para achar um pedido fora dos 10 mais recentes, digite ao menos 2 letras do nome, do Nº USP ou do e-mail e tecle Enter ou clique em **Buscar no histórico**. A busca procura em todos os pedidos, pendentes ou concluídos.

## Reabrir um pedido concluído

Abra o pedido em Concluídos ou pela busca. A janela vem com **Concluir solicitação** marcada e **Avisar aluno** desmarcada. Desmarque **Concluir solicitação** e salve: o pedido volta para Pendentes.

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| Um pedido que o aluno diz ter feito não aparece | Recarregue a página (F5). Pedidos que chegam com a página aberta só aparecem depois de recarregar. Se ainda não aparecer, procure pelo Nº USP na busca de Concluídos. |
| "Este pedido foi alterado por outra sessão…" | Alguém (ou outra aba sua) salvou o pedido depois que você o abriu. Recarregue a página e confira antes de salvar de novo. |
| "Já existe um envio em andamento para esse aluno…", sempre | Um envio anterior foi interrompido. Peça a quem mantém o sistema para conferir se o e-mail saiu ([manual](MANUAL_OPERACAO.md#problemas-comuns)). |
| "Esse pedido não tem e-mail cadastrado…" | Desmarque **Avisar aluno** para salvar, e avise o aluno por outro meio. |
| Um erro em inglês ao salvar | Outra gravação estava em andamento. Espere alguns segundos e salve de novo. |
| O aluno recebeu o aviso, mas o pedido continua pendente | Abra o pedido, desmarque **Avisar aluno**, marque **Concluir solicitação** e salve. |
| A aba Concluídos diz "Nenhum pedido concluído ainda." e há pedidos concluídos | Avise quem mantém o sistema ([manual](MANUAL_OPERACAO.md#problemas-comuns)). |
