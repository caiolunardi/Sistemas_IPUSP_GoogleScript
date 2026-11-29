# Fluxos e regras — Painel do Financeiro do BUSP

Tudo aqui foi lido do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Onde o comportamento depende de algo fora do código, está marcado como "a conferir".

## 1. Abrir a página

1. O `doGet` serve a página para qualquer pessoa que chegue ao link (o acesso do Web App pretendido é "Qualquer pessoa com uma conta do Google"). A página vem vazia.
2. Ao carregar, a página chama `obterPedidosPendentes()`. Até a resposta, aparece "Processando...".
3. Se o servidor recusar, aparece a tela de bloqueio (seção 2). Se aceitar, aparecem o resumo, as abas e a lista de pendentes.

## 2. Quem entra

Conferido no servidor em **toda** chamada (`obterPedidosPendentes`, `obterPedidosProcessados`, `confirmarPedido`), por `exigirFinanceiroAutorizado_`:

| Situação | Mensagem na tela | Título |
|---|---|---|
| O Google não informa o e-mail do login, ou o domínio não é exatamente `usp.br` | "Não consegui identificar um login válido do domínio @usp.br. Verifique se você está logado no navegador com seu e-mail USP e recarregue a página." | 🔒 Login necessário |
| O e-mail não está na aba `Permissoes` com o perfil exatamente `Financeiro` | "O e-mail … não está cadastrado com acesso ao painel do Financeiro. Peça ao Serviço de Graduação pra adicionar seu e-mail na aba "Permissoes" da planilha BUSP." | ⛔ Acesso não autorizado |
| Qualquer outro erro (aba ou coluna ausente, planilha inacessível) | o texto do erro | ⚠️ Erro ao carregar |

Regras: o e-mail é comparado em minúsculas e sem espaços nas pontas; o perfil é comparado exatamente (sem mudar maiúsculas). Com o Web App executando como a conta institucional, o Google só informa o e-mail de quem acessa quando a pessoa é do mesmo domínio da conta que publicou (comportamento documentado do `Session.getActiveUser`); por isso contas de fora da USP caem em "Login necessário". A lista é lida de novo a cada chamada: tirar alguém da aba vale na próxima ação da pessoa.

## 3. Listas

### Pendentes

- Entram as linhas com `Status` exatamente igual a `Aguardando Serviço Técnico de Apoio Financeiro` (após tirar espaços das pontas). O `Tipo` não é olhado.
- Cada pedido leva ao navegador: `ID`, data do pedido (`Timestamp` formatada `dd/MM/yyyy HH:mm` no fuso de São Paulo, ou vazio se a célula não for data), `NUSP`, `Nome`, `CPF`, `Anexo do Aluno` e `Observações`.
- Ordem: crescente pelo **texto** da data. Como o texto começa pelo dia, a ordem fica errada entre meses diferentes ([R6](RISCOS_E_ACHADOS.md#r6)).
- O contador do cartão de resumo é o número de pendentes.

### Já processados

- Entram as linhas com `Status` exatamente igual a `Pendente de Emissão`. Quando a equipe marca o pedido como emitido no gerenciador (status `Emitido`), ele **sai** desta aba: ela mostra o que espera emissão, não o histórico completo ([R14](RISCOS_E_ACHADOS.md#r14)).
- Leva ao navegador: `ID`, `Nome`, `NUSP`, data da confirmação, link do Recibo e link do Recolhimento. Os dois links **não são mostrados** na tela.
- Ordem: decrescente pelo texto da data da confirmação (mesmo problema de ordem).
- É carregada na primeira vez que a aba é aberta e de novo depois de cada confirmação.

## 4. Confirmar um pedido

Na janela do pedido, a pessoa anexa um Recibo e um Recolhimento (um arquivo cada, por clique ou arrastando). O botão "Confirmar recolhimento" só se habilita com os dois. Ao clicar, a página lê os dois arquivos em base64 e chama `confirmarPedido` com o `ID` e os dois arquivos.

No servidor, nesta ordem:

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere o acesso (seção 2) | erro; nada muda |
| 2 | Confere que o `ID` é um UUID e que vieram os dois arquivos | erro; nada muda |
| 3 | Pega a trava do script (espera até 20 s) | erro de trava; nada muda |
| 4 | Acha a **primeira** linha com aquele `ID` e confere que o `Status` ainda é `Aguardando…` | "Pedido não encontrado…" ou "Esse pedido já não está mais aguardando confirmação (status atual: …)"; nada muda |
| 5 | **Reserva:** grava `PROCESSANDO…` no `Status` e solta a trava | — |
| 6 | Lê `ID Pasta Pedido` e confere que a pasta existe e está dentro da pasta raiz | erro; status volta a `Aguardando…` |
| 7 | Lê `Nome` e `E-mail` | idem |
| 8 | Decodifica os dois arquivos: extensão fora da lista proibida, conteúdo não vazio, até 15 MB cada; nome final `Recibo - <Nome><ext>` e `Recolhimento - <Nome><ext>` | idem |
| 9 | **Cria os dois arquivos** na pasta do pedido | o que já foi criado **fica** no Drive; status volta ([R4](RISCOS_E_ACHADOS.md#r4)) |
| 10 | Confere que há e-mail do aluno | os dois arquivos já criados **ficam**; status volta |
| 11 | **Manda o e-mail** ao aluno com os dois arquivos | arquivos ficam; status volta ([R5](RISCOS_E_ACHADOS.md#r5)) |
| 12 | Pega a trava de novo (até 15 s) e grava, **na linha guardada no passo 4**: link do Recibo, link do Recolhimento, data e hora atuais, `Pendente de Emissão` | o aluno **já recebeu o e-mail**, os arquivos ficam, o status volta a `Aguardando…` e o pedido reaparece como pendente ([R1](RISCOS_E_ACHADOS.md#r1)) |
| 13 | Devolve sucesso; a página fecha a janela e tira o pedido da lista | — |

**Reversão.** Qualquer erro dos passos 6 a 12 cai no mesmo tratamento: pega a trava (até 15 s), grava de novo `Aguardando Serviço Técnico de Apoio Financeiro` e repassa o erro original para a tela. Se essa reversão falhar, ou se a execução for interrompida antes dela, o pedido fica em `PROCESSANDO…` ([R2](RISCOS_E_ACHADOS.md#r2)). A reversão não apaga arquivos criados nem desfaz o e-mail.

**Concorrência.** A trava do passo 3 é do próprio projeto: impede que duas pessoas do Financeiro confirmem o mesmo pedido ao mesmo tempo, mas não alcança o formulário nem o gerenciador, que são outros projetos. A proteção contra eles é o próprio status: nenhum dos dois age em pedidos `Aguardando…` ou `PROCESSANDO…` ([contrato C9](../CONTRATOS_ENTRE_AS_PECAS.md#1-contratos-da-aba-pedidos)). Entre os passos 5 e 12 nenhuma trava está ativa, e a gravação final usa o número da linha, não o `ID` ([R3](RISCOS_E_ACHADOS.md#r3)).

## 5. E-mail ao aluno

| Campo | Valor |
|---|---|
| Serviço | `MailApp.sendEmail`, pela conta que executa o Web App |
| Para | coluna `E-mail` do pedido |
| Nome do remetente | `Serviço de Graduação — IPUSP` |
| Responder para | `gradip@usp.br` |
| Assunto | `2ª via BUSP — Recolhimento confirmado` |
| Anexos | o Recibo e o Recolhimento, com os nomes da seção 4 |
| Formato | texto simples |

Corpo (o `<…>` é preenchido):

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

Informamos que o Serviço de Apoio Financeiro já fez o recolhimento da sua taxa do BUSP. O andamento do seu pedido agora é:

- Em emissão pelo Serviço de Graduação

Segue em anexo o recibo e o recolhimento referentes ao pagamento.

Atenciosamente,
Equipe do Serviço de Graduação.
```

- A saudação usa a hora do relógio do **projeto** (0–11 h "Bom dia", 12–17 h "Boa tarde", 18–23 h "Boa noite"), não a constante `TIMEZONE` ([R7](RISCOS_E_ACHADOS.md#r7)).
- O primeiro nome é o trecho do `Nome` antes do primeiro espaço.
- O painel não manda e-mail ao Financeiro nem à equipe. O aviso de pedido novo ao Financeiro sai do formulário, por e-mail ao endereço da célula F2 da aba `Permissoes` ([formulário](../formulario/FLUXOS_E_REGRAS.md#7-e-mail-ao-financeiro-só-perdaextravio)). O Pix da taxa vai do Financeiro ao aluno fora do sistema.

## 6. Regras de arquivo

| Regra | Onde | Detalhe |
|---|---|---|
| Tipos aceitos na escolha por clique | página (`accept`) | `.pdf`, `.jpg`, `.jpeg`, `.png` |
| Tipos recusados | servidor | 16 extensões da lista proibida; **qualquer outra é aceita**, inclusive arquivo sem extensão ([R12](RISCOS_E_ACHADOS.md#r12)) |
| Tamanho | servidor | até 15 MB por arquivo, depois de decodificado; arquivo vazio é recusado |
| Tipo do conteúdo (MIME) | servidor | o informado pelo navegador; se faltar, `application/octet-stream` |
| Nome | servidor | `Recibo - <Nome>` / `Recolhimento - <Nome>` + a extensão do arquivo original |
| Pasta | servidor | só a pasta indicada em `ID Pasta Pedido`, e só se estiver até 5 níveis abaixo da pasta raiz |

## 7. Situações do pedido vistas pelo painel

```text
                 formulário (Perda/Extravio)
                            │
                            ▼
  Aguardando Serviço Técnico de Apoio Financeiro ◄──────┐
                            │ confirmar (passo 5)        │ erro nos passos 6–12
                            ▼                            │ (reversão)
                      PROCESSANDO… ──────────────────────┘
                            │ passo 12 concluído
                            ▼
                   Pendente de Emissão ──► Emitido (gerenciador)
```

Se a reversão falhar, o pedido para em `PROCESSANDO…`, um estado que nenhuma tela mostra.
