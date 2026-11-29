# Contratos entre as peças da 2ª via do BUSP

O que cada peça precisa que as outras mantenham. Mudar um destes pontos numa peça quebra outra **sem erro visível**, porque elas só conversam pela planilha do BUSP e pela pasta do aluno no Drive. Lido do código das três peças, entregue em 29/11/2026; as planilhas reais não foram abertas.

## 1. Contratos da aba `Pedidos`

| # | Contrato | Quem cumpre hoje | Se quebrar |
|---|---|---|---|
| C1 | A aba se chama exatamente `Pedidos` | as três peças procuram por esse nome | formulário: erro no envio; painel do Financeiro: "Erro ao carregar"; gerenciador: "❌ Erro" |
| C2 | Os títulos da linha 1 são exatamente os da [tabela de colunas](MODELO_DE_DADOS.md#2-aba-pedidos) | os 15 títulos são idênticos nas três peças; o formulário cria `ID Pasta Pedido` e o gerenciador cria `Aviso Retirada Enviado` e `Data Cancelamento/Responsável`, sempre no fim | depende da peça e da coluna ([colunas exigidas](MODELO_DE_DADOS.md#colunas-exigidas-por-peça)); o pior caso é o painel do Financeiro, que manda o e-mail e só depois falha ([R1](painel-financeiro/RISCOS_E_ACHADOS.md#r1)) |
| C3 | Os textos de `Status` têm exatamente a grafia da [tabela de status](MODELO_DE_DADOS.md#valores-da-coluna-status) | as três peças usam constantes idênticas | o pedido some das listas da peça seguinte |
| C4 | `ID` é um UUID único | o formulário gera um UUID novo a cada pedido | o painel do Financeiro e o gerenciador recusam agir ("Identificador de pedido inválido"); com `ID` repetido, os dois agem na **primeira** linha com aquele `ID` |
| C5 | `ID Pasta Pedido` aponta para uma pasta dentro da pasta raiz dos alunos (até 5 níveis abaixo, para o Financeiro) | o formulário cria a pasta do pedido três níveis abaixo da raiz | o Financeiro recusa com "Pedido sem pasta associada" ou "Erro de integridade" antes de gravar |
| C6 | `E-mail` preenchido | o formulário grava sempre o e-mail da sessão | só uma linha lançada à mão fica sem e-mail: o Financeiro cria os dois arquivos e **depois** recusa ([R4](painel-financeiro/RISCOS_E_ACHADOS.md#r4)); o gerenciador avisa que o aluno não tem e-mail |
| C7 | `Timestamp` é uma data de verdade (não texto) | o formulário grava um valor de data | a data aparece em branco e o pedido sai da ordem das listas |
| C8 | Ninguém reordena, apaga ou insere linhas durante uma ação | o formulário só acrescenta no fim; o gerenciador e o Financeiro não mexem em linhas | o Financeiro e o gerenciador gravam o fim da ação **pelo número da linha** lido no começo; uma edição manual no meio (ordenar, inserir, apagar) faz a gravação cair na linha de outro pedido ([R3](painel-financeiro/RISCOS_E_ACHADOS.md#r3), [G2](gerenciador/RISCOS_E_ACHADOS.md#g2)) |
| C9 | Cada peça só muda os status que são dela | o formulário grava o status inicial; o Financeiro só age em `Aguardando…`; o gerenciador só age em `Pendente de Análise`, `Pendente de Emissão` e `Emitido` | duas peças nunca disputam a mesma linha, e é isso que compensa as travas separadas (D9) |

## 2. Contratos que o Painel dos servidores impõe

O card "2ª Via do BUSP" do [Painel dos servidores](../painel-servidores/README.md) conta pedidos lendo a planilha `SEGUNDA_VIA_BUSP` **pela posição**:

| # | Contrato | Se quebrar |
|---|---|---|
| C10 | A aba `Pedidos` é a **primeira** aba da planilha | o painel conta outra aba (ou zero), sem erro na tela |
| C11 | `Nome` fica na coluna D e `Status` na coluna I | idem; as colunas novas que as peças criam vão para o fim e não mexem nisso |
| C12 | Os status são comparados em minúsculas: `pendente de análise` e `pendente de emissão` (vermelho), `aguardando serviço técnico de apoio financeiro` (amarelo) | um texto com outra grafia não é contado |

O painel dos servidores **não conta** `PROCESSANDO…` (um pedido preso nesse estado some das contagens, [R2](painel-financeiro/RISCOS_E_ACHADOS.md#r2)) nem `Emitido` (os avisos de retirada que faltam mandar não aparecem no card).

## 3. Contratos da aba `Permissoes`

| # | Contrato | Quem usa | Se quebrar |
|---|---|---|---|
| C13 | A Tabela 1 ocupa as colunas A a D a partir da linha 2, com o e-mail em C e o perfil em D | formulário e painel do Financeiro | o Financeiro não entra no painel; as pastas dos pedidos não são compartilhadas |
| C14 | O perfil é exatamente `Financeiro` | as duas peças: a mesma lista dá acesso ao painel e define com quem a pasta do pedido é compartilhada | uma pessoa com `financeiro` em minúsculas não entra nem recebe as pastas |
| C15 | A célula F2 tem o e-mail que recebe o aviso de pedido de Perda/Extravio | formulário | o aviso não sai e ninguém fica sabendo ([F6](formulario/RISCOS_E_ACHADOS.md#f6)) |

## 4. Divergências entre as peças

| # | Divergência | Efeito |
|---|---|---|
| D1 | As três peças acham colunas pelo título; o Painel dos servidores, pela posição e pela primeira aba | mover uma coluna ou aba quebra só o Painel dos servidores |
| D2 | As três peças comparam o status exatamente; o Painel dos servidores, em minúsculas | um status com maiúscula diferente é contado no card e não aparece em nenhuma lista ([R8](painel-financeiro/RISCOS_E_ACHADOS.md#r8)) |
| D3 | Autorização: o formulário confere só o login `@usp.br`; o Financeiro confere a aba `Permissoes`, perfil `Financeiro`; o gerenciador **não confere nada** ([G1](gerenciador/RISCOS_E_ACHADOS.md#g1)); o padrão do repositório é uma aba por sistema na planilha `PERMISSOES_DE_ACESSO`, e para o gerenciador a aba prevista é `GERENCIADOR_BUSP` ([nomes dos projetos](../../IMPLANTACAO.md#nome-dos-projetos-no-google)) | o gerenciador, que emite, cancela e manda e-mails aos alunos, é a única peça da equipe aberta a qualquer conta Google com o link |
| D4 | O status e a equipe dizem "Serviço **Técnico** de Apoio Financeiro"; os textos ao aluno (confirmação do formulário, ajuda do aluno, e-mail do Financeiro) e a ajuda do gerenciador dizem "Serviço de Apoio Financeiro" | só texto |
| D5 | O status passa a `Pendente de Emissão`; o e-mail do Financeiro diz ao aluno que o pedido está "Em emissão pelo Serviço de Graduação" | o aluno lê "em emissão" enquanto a equipe ainda não começou |
| D6 | O painel do Financeiro chama `Anexo do Aluno` de "comprovante de pagamento do aluno"; o formulário atual grava ali o B.O. (Roubo/Furto) e nada em Perda/Extravio | nos pedidos novos o link não aparece para o Financeiro; o rótulo só vale para linhas antigas |
| D7 | A ajuda do gerenciador trata Defeito como pedido que chega pelo formulário; o formulário recusa Defeito e manda ao balcão ([A1](gerenciador/AJUDA.md#divergências-entre-a-ajuda-e-o-código)) | só pedidos antigos de Defeito podem aparecer na análise |
| D8 | O Financeiro não olha o `Tipo`; o gerenciador exige a coluna, mas também não a confere ao emitir ([G9](gerenciador/RISCOS_E_ACHADOS.md#g9)) | as regras se sustentam só pelo status que o formulário grava |
| D9 | Cada peça usa a trava do **próprio** projeto (`LockService.getScriptLock`), que não protege contra as outras; o formulário grava a linha do pedido sem trava nenhuma ([F3](formulario/RISCOS_E_ACHADOS.md#f3)) | entre peças, só o contrato C9 evita que duas mudem a mesma linha |
| D10 | Só existe cancelamento para `Pendente de Análise`; o Financeiro só pode confirmar | um pedido de Perda/Extravio não pode ser cancelado por nenhuma tela, em nenhuma etapa |

## 5. O que o código respondeu

As perguntas que a versão anterior deste documento deixava abertas, com a resposta do código de 29/11/2026:

| Pergunta | Resposta |
|---|---|
| Quem grava `Pendente de Análise` e `Aguardando…` | o formulário: Roubo/Furto vai para `Pendente de Análise`, Perda/Extravio para `Aguardando Serviço Técnico de Apoio Financeiro`; Defeito não é gravado |
| O formulário escreve as colunas na ordem do modelo? | escreve pelo título, as 11 colunas que são dele, em qualquer ordem; `Pedidos` é achada pelo nome. Se ela é a primeira aba, só a planilha real diz |
| Como o `ID` é gerado | UUID novo por pedido; o protocolo mostrado ao aluno são os 8 primeiros caracteres |
| Quem cria a pasta do pedido | o formulário, achando a pasta do aluno pelo Nº USP no cadastro central (como o Gerenciador de Diplomas) e criando-a se preciso |
| O que o gerenciador faz depois de `Pendente de Emissão` | grava `Emitido` e o carimbo em `Data Emissão/Responsável`; depois manda o aviso de retirada; acrescenta o motivo do cancelamento em `Observações` |
| O gerenciador mexe em `Aguardando…`, `PROCESSANDO…` ou nas linhas? | não: só lista `Aguardando…`, não vê `PROCESSANDO…` e não apaga, ordena nem insere linhas |
| O gerenciador lê `Permissoes`? | não lê nenhuma lista de acesso |
| Quem avisa o Financeiro do pedido novo | o formulário, por e-mail ao endereço da célula F2 de `Permissoes`; o Pix ao aluno sai **fora do sistema** |
| Alguém além do Financeiro grava `Recibo (link)`, `Recolhimento (link)` ou `Data Confirmação Financeiro`? | não; o gerenciador só mostra os dois links |
| Como o Financeiro abre a pasta do pedido | o formulário compartilha a pasta como leitor com cada e-mail de perfil `Financeiro`, no momento do pedido ([F7](formulario/RISCOS_E_ACHADOS.md#f7)) |

## 6. O que ainda falta conferir

Só a implantação e as planilhas reais respondem. Nada disso exige mudar código; é olhar, sem alterar.

1. A ordem real das colunas da aba `Pedidos`, se ela é a primeira aba e se `Nome` e `Status` estão em D e I.
2. O layout real da aba `Permissoes` (Tabela 1 em A a D, Tabela 2 em F e G, nada abaixo da Tabela 1).
3. A opção "Executar como" de cada um dos três Web Apps, em especial a do formulário ([F1](formulario/RISCOS_E_ACHADOS.md#f1)).
4. O nome no Google dos projetos do formulário e do painel do Financeiro ([lista de projetos](../../IMPLANTACAO.md#nome-dos-projetos-no-google)).
5. Se a planilha tem pedidos antigos de Defeito ou com comprovante em `Anexo do Aluno`.
6. Quem, além da conta que executa as peças, tem acesso à planilha do BUSP, ao cadastro central e às pastas dos pedidos de Roubo/Furto (com o B.O.).
