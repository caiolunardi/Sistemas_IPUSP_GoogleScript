# Fluxos e regras — Formulário da 2ª via do BUSP

Tudo aqui foi lido do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Onde o comportamento depende de algo fora do código, está marcado como "a conferir".

## 1. Abrir a página

1. O `doGet` serve a página para qualquer pessoa que chegue ao link. A página vem sem dados.
2. Ao carregar, a página chama `obterDadosIniciais()`, que faz três coisas, nesta ordem:
   - **Login:** o e-mail da sessão (`Session.getActiveUser`), em minúsculas, precisa terminar exatamente em `@usp.br`. Sem isso, a tela "🔒 Login necessário" com a mensagem do servidor.
   - **Período** (seção 2). Fechado: a tela "📅 Formulário fechado no momento" com o motivo.
   - **Autopreenchimento** (seção 3).
3. Qualquer outro erro aparece num `alert`; um retorno vazio mostra "⚠️ Erro ao carregar".

Com o Web App executando como a conta que implanta, o Google só informa o e-mail de quem acessa quando a pessoa é do mesmo domínio dessa conta. Com "usuário que acessa", como manda o comentário do código, o e-mail sempre vem, mas o código roda com as permissões do aluno ([F1](RISCOS_E_ACHADOS.md#f1)).

## 2. Período

Lido da **primeira aba** da planilha `PERIODOS`, na linha cuja coluna A é exatamente `2ª via do BUSP` (o mesmo texto que o [Painel de Solicitações](../../painel-solicitacoes/README.md) usa para mostrar o card como aberto ou fechado).

| Situação na linha | Resultado |
|---|---|
| Linha não encontrada | **fechado**, com a mensagem "Não encontrei a configuração deste formulário ("2ª via do BUSP") na planilha de Períodos. Avise o Serviço de Graduação…" |
| Coluna C = `Contínuo` (ou `continuo`, sem diferença de maiúsculas) | aberto sempre |
| Qualquer outro valor em C | aberto só dentro de uma das janelas: D/E a F/G (1º semestre) ou H/I a J/K (2º semestre) |
| Fora das janelas | fechado: "O formulário de 2ª via do BUSP não está disponível no momento…" |

Datas `dd/mm/aaaa` e horas `hh:mm` podem estar como texto ou como data na célula; são lidas no fuso de São Paulo. Uma hora em branco vale `00:00`: um fechamento sem hora fecha **no começo** daquele dia. O período é conferido de novo no envio.

## 3. Autopreenchimento

O e-mail da sessão é procurado na **primeira aba** do cadastro central de alunos (`PLANILHA_ALUNOS`), nas colunas D (e-mail) e F (e-mail secundário), sem diferença de maiúsculas. Achando, o formulário traz o Nº USP (coluna A) e o nome (coluna B). Não achando, os campos vêm vazios e o aluno digita. Uma falha na leitura não bloqueia o formulário.

Quando não acha, o servidor devolve ao navegador um diagnóstico com o e-mail da **linha 2** do cadastro, isto é, o e-mail de outra pessoa, e a página o escreve no console ([F2](RISCOS_E_ACHADOS.md#f2)).

Nome e Nº USP continuam editáveis: o que vale é o que o aluno enviar ([F4](RISCOS_E_ACHADOS.md#f4)). O e-mail não é editável e o servidor nunca usa o que vem da página: grava sempre o da sessão.

## 4. Enviar o pedido

### Na página

- **Defeito** abre a tela de orientação e não chama o servidor.
- Roubo/Furto e Perda/Extravio abrem o formulário. Antes de chamar o servidor, a página exige nome, Nº USP e CPF, e o B.O. em Roubo/Furto. O botão fica desativado durante o envio; o arquivo vai em base64.

### No servidor (`submeterPedido`), nesta ordem

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere o login `@usp.br` e o período | erro; nada é criado |
| 2 | Tipo: `Defeito` é recusado com "Cartão com defeito não é solicitado por este formulário. Dirija-se ao balcão…"; outro valor fora da lista, "Tipo de pedido inválido." | idem |
| 3 | Nº USP só com dígitos (até 15); nome até 200 caracteres e obrigatório; CPF com 11 dígitos, gravado como `000.000.000-00`; observações até 1000 caracteres; textos começados por `=`, `+`, `-` ou `@` ganham um `'` na frente | mensagem do campo; nada é criado |
| 4 | Roubo/Furto sem anexo: "Anexe o boletim de ocorrência antes de enviar." | idem |
| 5 | Gera o `ID` (UUID) e a data e hora do pedido | — |
| 6 | **Roubo/Furto:** confere a extensão (lista proibida), o conteúdo (não vazio, até 15 MB); acha ou cria a pasta do aluno (seção 5), a subpasta `BUSP` e a pasta do pedido; cria nela `BO - <nome><extensão>` | erro na tela; o que já foi criado no Drive **fica** ([F5](RISCOS_E_ACHADOS.md#f5)) |
| 7 | **Perda/Extravio:** acha ou cria a pasta do aluno, a subpasta `BUSP` e a pasta do pedido; compartilha **só a pasta do pedido**, como leitor e sem o e-mail automático do Google, com cada e-mail de perfil `Financeiro` da aba `Permissoes` | idem; uma falha no compartilhamento vai só para o registro de execuções |
| 8 | Grava a linha nova na aba `Pedidos` (seção 6), **sem trava** ([F3](RISCOS_E_ACHADOS.md#f3)) | linha gravada pela metade, se faltar uma coluna; pasta e arquivo ficam |
| 9 | **Perda/Extravio:** manda o e-mail ao Financeiro (seção 7) | o pedido **continua gravado**; a falha vai só para o registro de execuções ([F6](RISCOS_E_ACHADOS.md#f6)) |
| 10 | Devolve o `ID`; a página mostra a confirmação e o protocolo (8 primeiros caracteres do `ID`) | — |

O formulário não manda e-mail ao aluno nem à equipe. Não há nada que impeça o mesmo aluno de mandar o mesmo pedido de novo ([F9](RISCOS_E_ACHADOS.md#f9)).

## 5. Pastas no Drive

```text
Pasta raiz dos alunos (PASTA_RAIZ_ALUNOS)
└── <Nome> <Nº USP>                  pasta do aluno (a mesma do Gerenciador de Diplomas)
    └── BUSP
        └── <protocolo> - <Tipo> - dd-MM-aaaa     pasta do pedido (ID Pasta Pedido)
            └── BO - <Nome>.<ext>                 só Roubo/Furto
            (Recibo - … e Recolhimento - … são criados depois pelo painel do Financeiro)
```

- A pasta do aluno é achada pelo **Nº USP digitado** no cadastro central (coluna A, primeira aba). Se o Nº USP não estiver lá, o formulário **acrescenta uma linha** ao cadastro com Nº USP, nome e o e-mail da sessão. Se a linha não tiver pasta (coluna E), cria `<Nome> <Nº USP>` na raiz e grava o ID em E. Tudo isso sob a trava do script (até 15 s).
- Uma pasta já registrada só é aceita se estiver **diretamente** dentro da raiz; senão, "Erro de integridade: a pasta não está dentro da raiz gerenciada. Operação cancelada." e o pedido não é gravado.
- A subpasta `BUSP` é reaproveitada se já existir. Cada pedido tem pasta própria.
- Defeito não cria nada.

## 6. Linha gravada na aba `Pedidos`

A linha vai para depois da última linha com conteúdo, coluna por coluna, pelo título:

| Coluna | Valor |
|---|---|
| `ID` | UUID |
| `Timestamp` | data e hora do envio (valor de data, não texto) |
| `NUSP` | Nº USP digitado, só dígitos |
| `ID Pasta Pedido` | ID da pasta do pedido (coluna criada no fim da aba se não existir) |
| `Nome` | nome digitado |
| `E-mail` | e-mail da sessão |
| `CPF` | `000.000.000-00` |
| `Tipo` | `Roubo/Furto` ou `Perda/Extravio` |
| `Anexo do Aluno` | link do B.O. (Roubo/Furto) ou vazio |
| `Status` | `Pendente de Análise` (Roubo/Furto) ou `Aguardando Serviço Técnico de Apoio Financeiro` (Perda/Extravio) |
| `Observações` | texto do aluno ou vazio |

Não grava `Recibo (link)`, `Recolhimento (link)`, `Data Confirmação Financeiro` nem `Data Emissão/Responsável`. Os dez títulos além de `ID Pasta Pedido` são obrigatórios: sem um deles, o envio falha no meio da linha.

## 7. E-mail ao Financeiro (só Perda/Extravio)

| Campo | Valor |
|---|---|
| Serviço | `MailApp.sendEmail`, pela conta que executa o Web App ([F1](RISCOS_E_ACHADOS.md#f1)) |
| Para | o e-mail da célula **F2** da aba `Permissoes` (a "Tabela 2", colunas F e G: E-mail e Setor); vazia, o envio falha e só o registro de execuções sabe |
| Nome do remetente | `Serviço de Graduação — IPUSP` |
| Responder para | o e-mail do aluno |
| Assunto | `Solicitação de 2ª via BUSP — Recolhimento e Recibo` |
| Formato | texto simples, sem anexos |

```text
<Bom dia | Boa tarde | Boa noite>.

Segue solicitação de Bilhete Único USP para geração de recibo e recolhimento:

Nome: <nome>
N.USP: <Nº USP>
CPF: <CPF>
E-mail: <e-mail do aluno>

Pedimos por favor que, assim que o recibo e o recolhimento sejam feitos, acessem o painel de pedidos pendentes para anexar os documentos e confirmar o processamento:
<endereço do painel do Financeiro>

Atenciosamente,
Equipe do Serviço de Graduação.
```

Se a constante do endereço estiver vazia, a última frase sai sem o link. O Financeiro gera o Pix e o manda ao aluno **fora do sistema**; nenhuma peça registra esse envio.

## 8. Textos de confirmação

| Caso | Texto na tela |
|---|---|
| Roubo/Furto | "Seu pedido foi registrado. A equipe do Serviço de Graduação vai analisar o seu B.O. e, estando tudo certo, emitir a 2ª via. Você vai receber um e-mail quando o cartão estiver disponível para retirada." |
| Perda/Extravio | "Seu pedido foi registrado. O Serviço de Apoio Financeiro vai gerar um QR Code/código Pix e enviar para o seu e-mail para pagamento." |

Os dois são seguidos de "Protocolo: <8 caracteres>" e da dica para anotá-lo.
