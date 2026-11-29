# Modelo de dados da 2ª via do BUSP

Descrito a partir do código do Painel do Financeiro (entregue em 29/11/2026) e do [Painel dos servidores](../painel-servidores/README.md). As colunas que só o formulário e o gerenciador usam **não foram conferidas**, porque o código deles não está no repositório. Nenhum ID ou valor real aparece aqui.

## 1. Recursos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o painel do Financeiro acha hoje | Uso pelo painel do Financeiro |
|---|---|---|---|---|
| Planilha do BUSP | Sheets | `SEGUNDA_VIA_BUSP` (já existe no `ID_INDEX`, usada pelo Painel dos servidores) | ID literal na constante `ID_PLANILHA_BUSP` | lê e grava a aba `Pedidos`; lê a aba `Permissoes` |
| Pasta raiz dos alunos | Drive | `PASTA_RAIZ_ALUNOS` (a mesma do [Gerenciador de Diplomas](../emissao-diplomas/DADOS_E_SEGURANCA.md)) | URL literal na constante `PASTA_RAIZ_ID_BRUTO`, da qual o código extrai o ID | só confere se a pasta do pedido está dentro dela |
| Cadastro central de alunos | Sheets | `PLANILHA_ALUNOS` | ID literal na constante `ID_PLANILHA_ALUNOS_CENTRAL` | **nenhum**: a constante é declarada e nunca usada |

O comentário do código diz que a pasta de cada pedido fica em `Pasta do aluno / BUSP / <pedido>`, dentro da pasta raiz. A pasta do aluno é a mesma que o Gerenciador de Diplomas usa: o código dele diz que o cadastro central de alunos é o "índice único de pasta por NUSP, compartilhado entre Diplomas, BUSP e futuros sistemas" ([`DiplomasBackend.gs`](../../../sistemas/emissao-diplomas/src/DiplomasBackend.gs)). Quem cria a subpasta `BUSP` e a pasta do pedido **não está no código recebido** (provavelmente o formulário; a confirmar).

## 2. Aba `Pedidos`

O painel do Financeiro acha cada coluna **pelo título exato da linha 1** (com espaços das pontas removidos), não pela posição. O Painel dos servidores faz o contrário: lê a **primeira aba** da planilha e as colunas **pela posição** (D = nome, I = situação). A ordem abaixo é a ordem em que os títulos aparecem no código do Financeiro; ela bate com as posições D e I do Painel dos servidores, mas a ordem real da planilha **não foi conferida**.

| Col. (provável) | Título exato | Exigida pelo Financeiro? | Financeiro | Painel dos servidores | Formulário / gerenciador |
|---|---|---|---|---|---|
| A | `ID` | sim | lê; precisa ser um UUID para confirmar | — | a confirmar (provavelmente o formulário gera) |
| B | `Timestamp` | sim | lê (data do pedido, mostrada e usada para ordenar) | — | a confirmar |
| C | `NUSP` | sim | lê e mostra | — | a confirmar |
| D | `Nome` | sim | lê e mostra; vai no nome dos arquivos e no e-mail | lê (linha sem nome não conta) | a confirmar |
| E | `E-mail` | sim, na confirmação | lê; destinatário do e-mail | — | a confirmar |
| F | `CPF` | sim | lê e mostra no detalhe do pedido | — | a confirmar |
| G | `Tipo` | não usada | — | — | a confirmar (o comentário do código fala em "Perda/Extravio") |
| H | `Anexo do Aluno` | não | lê; vira o link "Ver comprovante de pagamento do aluno" | — | a confirmar |
| I | `Status` | sim | lê e grava (`PROCESSANDO…`, `Pendente de Emissão` e, no erro, de volta a `Aguardando…`) | lê (contagem) | a confirmar |
| J | `Recibo (link)` | sim, **só na gravação final** | grava o link do arquivo no Drive | — | a confirmar |
| K | `Recolhimento (link)` | sim, **só na gravação final** | grava o link do arquivo no Drive | — | a confirmar |
| L | `Data Confirmação Financeiro` | sim, **só na gravação final** | grava a data e hora; lê na aba "Já processados" | — | a confirmar |
| M | `Data Emissão/Responsável` | não usada (só declarada) | — | — | provavelmente o gerenciador; a confirmar |
| N | `Observações` | não | lê e mostra no detalhe do pedido | — | a confirmar quem escreve |
| O | `ID Pasta Pedido` | não para abrir; **sim para confirmar** (sem ela o pedido não é confirmado) | lê; é a pasta onde os dois arquivos são criados | — | a confirmar (provavelmente o formulário) |

"Exigida" quer dizer que o código para com a mensagem `Não encontrei a coluna "…" na aba "Pedidos"` se o título não existir. As três colunas marcadas "só na gravação final" são procuradas **depois** de o e-mail sair ([risco R1](painel-financeiro/RISCOS_E_ACHADOS.md#r1)).

### Valores que o Financeiro reconhece na coluna `Status`

A comparação é **exata**, depois de tirar os espaços das pontas: maiúsculas, acentos e espaços internos contam. O Painel dos servidores compara em minúsculas ([risco R8](painel-financeiro/RISCOS_E_ACHADOS.md#r8)).

| Constante | Texto |
|---|---|
| `STATUS_AGUARDANDO` | `Aguardando Serviço Técnico de Apoio Financeiro` |
| (reserva, sem constante) | `PROCESSANDO…` |
| `STATUS_CONFIRMADO` | `Pendente de Emissão` |

## 3. Aba `Permissoes`

Lista de quem abre o painel do Financeiro. **Não é** a planilha comum `PERMISSOES_DE_ACESSO` do `ID_INDEX`: fica dentro da própria planilha do BUSP.

| Col. | Título (comentário do código) | Uso |
|---|---|---|
| A | `N USP` | não lido |
| B | `NOME` | não lido |
| C | `E-mail` | comparado, em minúsculas, com o e-mail do login |
| D | `Perfil` | precisa ser exatamente `Financeiro` |

O código lê as colunas A a D da linha 2 até a última linha com conteúdo da aba. O comentário chama esse bloco de "Tabela 1", o que sugere outras tabelas na mesma aba (talvez os perfis do gerenciador). Se houver outra tabela **abaixo** dela nas mesmas colunas, as linhas dela também são lidas ([risco R11](painel-financeiro/RISCOS_E_ACHADOS.md#r11)). O layout real da aba **não foi conferido**.

## 4. Arquivos no Drive

| Arquivo | Onde | Nome | Quem cria |
|---|---|---|---|
| Comprovante do aluno | a confirmar (o link fica em `Anexo do Aluno`) | a confirmar | formulário (a confirmar) |
| Recibo | pasta do pedido (`ID Pasta Pedido`) | `Recibo - <Nome><extensão do arquivo enviado>` | Painel do Financeiro |
| Recolhimento | pasta do pedido | `Recolhimento - <Nome><extensão>` | Painel do Financeiro |

Os arquivos são criados pela conta que executa o painel (a conta institucional). Uma nova tentativa depois de um erro cria **outro** arquivo com o mesmo nome ([risco R4](painel-financeiro/RISCOS_E_ACHADOS.md#r4)).

## 5. Dados fictícios

Para montar uma cópia, use os CSVs de [dados-ficticios/](dados-ficticios/README.md).
