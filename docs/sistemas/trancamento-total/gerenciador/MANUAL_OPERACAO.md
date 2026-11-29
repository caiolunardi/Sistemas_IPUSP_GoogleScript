# Manual de operação — Gerenciador de Trancamento Total (v1.0 em uso)

Para quem mantém o gerenciador e a planilha de respostas. O uso da tela está na [ajuda](AJUDA.md). Onde a v1.1 do repositório muda o procedimento, está marcado **v1.1:**.

## Implantação

Segundo o responsável em 20/10/2026 (não conferido na implantação):

| Opção | Valor |
|---|---|
| Executar como | **Eu**, a conta institucional |
| Quem pode acessar | **Somente eu** |

**Não abra "Quem pode acessar" para outras contas ou para o domínio.** O servidor não confere quem chama as funções: a opção "Somente eu" é a única barreira que protege as justificativas e o envio de e-mail ([G1](RISCOS_E_ACHADOS.md#g1)).

## Configuração

- **v1.0:** nenhuma. O ID da planilha de respostas está no código; trocar a planilha exige editar o código.
- **v1.1:** a Script Property `ID_INDEX_SPREADSHEET_ID` e a chave `TRANCAMENTO_TOTAL_MATRICULA` do `ID_INDEX`, a mesma do formulário ([README do código](../../../../sistemas/trancamento-total/gerenciador/README.md#configuração)). O ID fica em cache por 10 minutos.

A conta que executa precisa de **edição** na planilha de respostas.

## Cuidados com a planilha

- O gerenciador usa sempre a **primeira aba** e acha as colunas pelo título exato da linha 1 ([lista](INVENTARIO_LEGADO.md#colunas-achadas-pelo-título-da-linha-1)). Não renomeie colunas nem mude a ordem das abas.
- `Registro ID`, `Versão`, `Data de Conclusão` e `E-mail Enviado` são do gerenciador. Ele as cria no fim da linha 1 se faltarem. Não apague nem edite o Registro ID.
- Para mudar a situação de um pedido, use a tela. Se for preciso digitar na planilha, use exatamente `Concluído` ou `Pendente`. `Concluido`, sem acento, some da lista de pendentes do gerenciador e continua contando como pendente no Painel dos servidores ([G11](RISCOS_E_ACHADOS.md#g11)).
- Ao digitar uma data em `E-mail Enviado`, ponha `'` na frente (`'03/09/2026 15:00`), para a célula ficar como texto ([G13](RISCOS_E_ACHADOS.md#g13)).
- Evite ordenar a planilha, inserir ou apagar linhas enquanto alguém salva no gerenciador. Na v1.0, a gravação depois do e-mail usa o número da linha guardado antes ([G4](RISCOS_E_ACHADOS.md#g4)). **v1.1:** procura a linha de novo.

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| "Não encontrei a coluna …" | título da linha 1 alterado (acento, espaço) | restaurar o título exato |
| Um pedido novo não aparece em Pendentes | a página estava aberta quando o pedido chegou; o Registro ID só nasce ao abrir a página | recarregar a página (F5) |
| "Já existe um envio em andamento para esse aluno…" sempre que tenta avisar | reserva `ENVIANDO…` que sobrou de uma execução interrompida ([G5](RISCOS_E_ACHADOS.md#g5)) | ver na caixa **Enviados** da conta institucional se saiu um e-mail com o assunto `Trancamento Total de Matrícula` para o aluno. Se não saiu, apagar a célula `E-mail Enviado` do pedido e salvar de novo na tela. Se saiu, digitar na célula a data e a hora do envio, com `'` na frente. **v1.1:** depois de 10 minutos, a tela pergunta se quer reenviar |
| Erro do Google, em inglês, sobre a trava (lock) ao salvar | outra gravação em andamento | esperar alguns segundos e salvar de novo. **v1.1:** "Outra gravação está em andamento…" |
| "Este pedido foi alterado por outra sessão…" | o pedido foi salvo em outra aba ou por outra pessoa depois de aberto | recarregar a página e conferir o pedido antes de salvar |
| O aluno recebeu "matrícula trancada", mas o pedido continua pendente | **Avisar aluno** vem marcada e **Concluir** desmarcada na janela de um pendente ([G6](RISCOS_E_ACHADOS.md#g6)) | abrir o pedido, **desmarcar Avisar aluno**, marcar **Concluir solicitação** e salvar. Sem desmarcar, a tela pergunta se quer reenviar; recusar cancela também a conclusão |
| A aba Concluídos diz "Nenhum pedido concluído ainda." com pedidos concluídos, ou a janela de um pedido avisado não abre | provável célula de `E-mail Enviado` convertida em data ([G13](RISCOS_E_ACHADOS.md#g13), a confirmar) | rodar `diagnosticarPlanilha` (abaixo); conferir se as células de `E-mail Enviado` estão como data e, se estiverem, formatá-las como texto simples e digitar de novo |
| A justificativa de um pedido aparece como erro ou número | regravação das linhas ao abrir a página ([G2](RISCOS_E_ACHADOS.md#g2), a confirmar) | recuperar o texto em **Arquivo → Histórico de versões** da planilha e digitá-lo de novo com `'` na frente |
| Relatório diferente do esperado | o relatório conta todas as linhas com nome, de qualquer situação, pelo `Carimbo de data/hora` | conferir datas digitadas como texto fora do formato `dd/mm/aaaa` |

## Diagnóstico

No editor do projeto, escolha `diagnosticarPlanilha` e clique em **Executar**. O registro de execuções mostra a aba usada, os títulos achados, quantas linhas têm nome, os valores distintos de `Situação` e quantas linhas concluídas têm Registro ID. Não grava nada.

Na v1.0, o diagnóstico escreve o **nome** do aluno de cada linha concluída sem Registro ID ([G10](RISCOS_E_ACHADOS.md#g10)). Não copie esse registro para fora do Google. **v1.1:** só o número da linha.

## Atualizar para a v1.1

Passo a passo, pré-requisitos e volta à v1.0: [produção × repositório](../PRODUCAO_X_REPOSITORIO.md#gerenciador-v10--v11). Antes, rode o [roteiro de homologação](HOMOLOGACAO.md#roteiro-para-uma-cópia-de-homologação-da-v11) numa cópia.
