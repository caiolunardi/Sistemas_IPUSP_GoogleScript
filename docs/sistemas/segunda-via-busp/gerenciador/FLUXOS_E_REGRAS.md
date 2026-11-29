# Fluxos e regras — Gerenciador do BUSP

Tudo aqui foi lido do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Onde o comportamento depende de algo fora do código, está marcado como "a conferir".

## 1. Abrir a página

1. O `doGet` serve a página para qualquer pessoa que chegue ao link (acesso pretendido: "Qualquer pessoa com uma conta do Google"). **Não há conferência de quem entra**, nem no `doGet` nem nas funções que a página chama ([G1](RISCOS_E_ACHADOS.md#g1)).
2. Ao carregar, a página pede a lista "Pendente de análise". Até a resposta, aparece "Processando...".
3. Um erro (planilha inacessível, aba ou coluna ausente) aparece num `alert` "❌ Erro: …"; a página fica sem lista.

## 2. As seis listas

Todas passam por `lerPedidosPorStatus_`:

- Lê a aba `Pedidos` inteira e precisa dos títulos `ID`, `Timestamp`, `NUSP`, `Nome`, `CPF`, `Tipo` e `Status`. Sem um deles, a lista falha com `Não encontrei a coluna "…"`. Os demais (`Anexo do Aluno`, `Recibo (link)`, `Recolhimento (link)`, `Observações`, `Data Emissão/Responsável`, `Aviso Retirada Enviado`, `Data Cancelamento/Responsável`) são opcionais e viram texto vazio se faltarem.
- Entra a linha cujo `Status`, sem espaços nas pontas, é **exatamente** um dos status pedidos (maiúsculas e acentos contam).
- Cada pedido leva ao navegador: `ID`, data do pedido (`Timestamp` formatada `dd/MM/yyyy HH:mm` no fuso de São Paulo, ou vazio se a célula não for data), Nº USP, nome, CPF, tipo, status, os três links, observações e os carimbos de emissão, de aviso e de cancelamento. O e-mail do aluno não vai ao navegador.
- O valor `ENVIANDO…` da coluna de aviso (reserva durante um envio) é tratado como "ainda não enviado".
- Ordem: crescente pelo **texto** da data. Como o texto começa pelo dia, a ordem fica errada entre meses diferentes ([G4](RISCOS_E_ACHADOS.md#g4)).

| Lista | Filtro | Ordem |
|---|---|---|
| Pendente de análise | `Pendente de Análise` | crescente pelo texto da data |
| Aguardando financeiro | `Aguardando Serviço Técnico de Apoio Financeiro` | idem |
| Pendente de emissão | `Pendente de Emissão` | idem |
| Aguardando aviso | `Emitido` e `Aviso Retirada Enviado` vazio (ou `ENVIANDO…`) | a mesma, invertida ("mais recentes primeiro") |
| Avisados | `Emitido` e `Aviso Retirada Enviado` preenchido | invertida |
| Cancelados | `Cancelado` | invertida |

Não aparecem em nenhuma lista: `PROCESSANDO…` (reserva do painel do Financeiro), status com outra grafia e linhas com status vazio.

**No navegador.** Cada lista é buscada na primeira vez que a aba é aberta e guardada; voltar a uma aba mostra a cópia guardada, **sem** consultar a planilha de novo. Só recarregar a página traz pedidos novos ([G5](RISCOS_E_ACHADOS.md#g5)). Depois de uma ação, a página tira o pedido da lista de origem e esquece a cópia da lista de destino. O contador do alto é o tamanho da lista aberta.

## 3. Marcar como emitido

Disponível nas listas "Pendente de análise" e "Pendente de emissão", pelo botão da janela do pedido. A página pergunta "Confirma que já emitiu a 2ª via no Jupiter para esse aluno?" e manda o `ID` e a caixa "Avisar aluno por e-mail" (marcada por padrão).

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere que o `ID` é um UUID | "Identificador de pedido inválido."; nada muda |
| 2 | Lê o e-mail de quem está usando (`Session.getActiveUser`); vazio vira `desconhecido` | — |
| 3 | Pega a trava do script (espera até 15 s) | erro de trava; nada muda |
| 4 | Acha a **primeira** linha com aquele `ID` | "Pedido não encontrado…"; nada muda |
| 5 | Confere que o `Status` é `Pendente de Análise` ou `Pendente de Emissão` | "Esse pedido não está mais numa etapa acionável (status atual: …)"; nada muda |
| 6 | Grava `Emitido` no `Status` e `Emitido em dd/MM/yyyy HH:mm por <e-mail>` em `Data Emissão/Responsável`; solta a trava | se a coluna `Data Emissão/Responsável` não existir, o status **já ficou** `Emitido` sem carimbo |
| 7 | Se a caixa estava marcada: lê `Nome` e `E-mail` **na linha guardada no passo 4**, fora da trava, e manda "2ª via BUSP — Emissão concluída" | a emissão continua gravada; a página mostra "Pedido marcado como emitido… Porém o e-mail avisando o aluno NÃO foi enviado: <motivo>"; o registro de execuções recebe o `ID` do pedido |

O pedido passa para "Aguardando aviso". O status de origem não importa: um pedido em análise vai direto para `Emitido`, e o tipo do pedido não é conferido. Nada na planilha registra se o e-mail de emissão saiu ([G8](RISCOS_E_ACHADOS.md#g8)).

## 4. Cancelar ("Excluir")

Disponível só na lista "Pendente de análise", no botão "🗑️ Excluir" do cartão ou "🗑️ Excluir solicitação" da janela. A página abre uma caixa "Cancelar a solicitação de <nome>?… Motivo do cancelamento (opcional)". Fechar a caixa desiste; confirmar em branco cancela sem motivo.

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere o UUID; lê o e-mail de quem usa (ou `desconhecido`) | erro; nada muda |
| 2 | Pega a trava (até 15 s) e acha a primeira linha com o `ID` | erro; nada muda |
| 3 | Confere que o `Status` é exatamente `Pendente de Análise` | "Esse pedido não está mais em "Pendente de Análise" (status atual: …)"; nada muda |
| 4 | Grava `Cancelado` no `Status` | — |
| 5 | Grava `Cancelado em dd/MM/yyyy HH:mm por <e-mail>` em `Data Cancelamento/Responsável`, **criando a coluna no fim da aba** se ela não existir | — |
| 6 | Se houver motivo e a coluna `Observações` existir: acrescenta `Motivo do cancelamento: <motivo>` numa linha nova, sem apagar o que havia | sem a coluna `Observações`, o motivo é **descartado** sem aviso |
| 7 | Solta a trava; a página tira o pedido da lista | — |

Nada é apagado: a linha, a pasta e o B.O. continuam. Não há e-mail ao aluno no cancelamento. Não há como desfazer pela tela; voltar o `Status` para `Pendente de Análise` à mão traz o pedido de volta à análise (o carimbo de cancelamento fica).

## 5. Avisar a retirada e reenviar

Disponível nas listas "Aguardando aviso" ("📧 Avisar aluno") e "Avisados" ("🔁 Reenviar"), no cartão ou na janela. Em "Avisados", a página pergunta antes "Esse aluno já foi avisado antes. Confirma reenviar…?".

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere o UUID; pega a trava (até 15 s); acha a primeira linha com o `ID` | erro; nada muda |
| 2 | Confere que o `Status` é `Emitido` | "Esse pedido ainda não foi emitido…"; nada muda |
| 3 | Acha a coluna `Aviso Retirada Enviado` (cria no fim da aba se não existir) e lê o valor | — |
| 4 | Se o valor é `ENVIANDO…`: recusa | "Já existe um envio em andamento para esse aluno…" |
| 5 | Se já há um valor e não é reenvio: recusa com `REENVIO_NECESSARIO:` | a página pede a confirmação de reenvio e chama de novo, como reenvio |
| 6 | **Reserva:** grava `ENVIANDO…` e solta a trava | — |
| 7 | Lê `Nome` e `E-mail` na linha guardada, fora da trava | sem e-mail: volta o valor anterior e mostra "Esse aluno não tem e-mail cadastrado…" |
| 8 | Manda "2ª via BUSP — Disponível para retirada" | volta o valor anterior (com trava de até 10 s) e mostra o erro |
| 9 | Pega a trava (até 10 s) e grava `Enviado em dd/MM/yyyy HH:mm`, **na linha guardada** | o aluno **já recebeu o e-mail** e a célula fica em `ENVIANDO…` ([G2](RISCOS_E_ACHADOS.md#g2)) |
| 10 | A página recarrega as duas listas de aviso | — |

O reenvio **substitui** o carimbo anterior: só a última data fica. O carimbo não diz quem mandou ([G6](RISCOS_E_ACHADOS.md#g6)).

## 6. E-mails ao aluno

Os dois saem por `MailApp.sendEmail`, pela conta que executa o Web App, para a coluna `E-mail` do pedido, com nome do remetente `Serviço de Graduação — IPUSP`, responder-para `gradip@usp.br`, em texto simples e sem anexos. A saudação usa a hora do relógio do **projeto** (0–11 h "Bom dia", 12–17 h "Boa tarde", 18–23 h "Boa noite") e o primeiro nome é o trecho do `Nome` antes do primeiro espaço.

**"2ª via BUSP — Emissão concluída"** (opcional, ao marcar como emitido):

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

Informamos que seu Bilhete único USP - BUSP foi emitido com sucesso e você receberá um aviso assim que ele estiver disponível na Unidade para ser retirado.

Atenciosamente,
Equipe do Serviço de Graduação.
```

**"2ª via BUSP — Disponível para retirada"** (aviso e reenvio):

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

Informo que seu BUSP já se encontra disponível na Unidade para retirada.

Atenciosamente,
Equipe do Serviço de Graduação.
```

Nenhum dos dois diz onde nem quando retirar; essa informação está só na ajuda do formulário.

## 7. Situações do pedido vistas pelo gerenciador

```text
 formulário (Roubo/Furto)            formulário (Perda/Extravio)
          │                                     │
          ▼                                     ▼
  Pendente de Análise          Aguardando Serviço Técnico de Apoio Financeiro
     │          │                               │  (painel do Financeiro;
     │ cancelar │                               │   PROCESSANDO… no meio)
     │          ▼                               ▼
     │      Cancelado                   Pendente de Emissão
     │                                          │
     └──── marcar como emitido ─────────────────┘
                     │
                     ▼
                  Emitido ── Aviso Retirada Enviado vazio ─► lista "Aguardando aviso"
                     │
                     └────── Aviso Retirada Enviado = "Enviado em …" ─► lista "Avisados"
```

O gerenciador não altera pedidos em `Aguardando…` nem em `PROCESSANDO…`, não apaga, não ordena e não insere linhas. Ele só pode **acrescentar colunas no fim** da aba (`Aviso Retirada Enviado` e `Data Cancelamento/Responsável`), o que não muda as posições D e I usadas pelo Painel dos servidores.
