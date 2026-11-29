# Contratos entre as peças da 2ª via do BUSP

O que cada peça precisa que as outras mantenham. Mudar um destes pontos numa peça quebra outra **sem erro visível**, porque elas só conversam pela planilha.

**Limite desta versão (29/11/2026):** o código do formulário dos alunos e do gerenciador do BUSP **não foi recebido**. As linhas "a conferir" ficam abertas até a leitura desses dois códigos.

## 1. Contratos que o painel do Financeiro impõe

| # | Contrato | Quem precisa cumprir | Se quebrar |
|---|---|---|---|
| C1 | A aba se chama exatamente `Pedidos` | todas as peças | o painel do Financeiro mostra "Erro ao carregar" |
| C2 | Os títulos da linha 1 são exatamente os da [tabela de colunas](MODELO_DE_DADOS.md#2-aba-pedidos) | todas as peças e quem edita a planilha | coluna exigida ausente: erro; `Recibo (link)`, `Recolhimento (link)` ou `Data Confirmação Financeiro` ausentes: o e-mail sai e a gravação falha ([R1](painel-financeiro/RISCOS_E_ACHADOS.md#r1)) |
| C3 | O pedido que deve ir ao Financeiro tem `Status` = `Aguardando Serviço Técnico de Apoio Financeiro`, com esta grafia | quem grava esse status (formulário ou gerenciador, a conferir) | o pedido não aparece para o Financeiro |
| C4 | `ID` é um UUID (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) e único | quem cria a linha (a conferir) | "Identificador de pedido inválido" ao confirmar; com ID repetido, o painel confirma a **primeira** linha com aquele ID |
| C5 | `ID Pasta Pedido` aponta para uma pasta que está até 5 níveis abaixo da pasta raiz dos alunos | quem cria a pasta (a conferir) | "Pedido sem pasta associada" ou "Erro de integridade", antes de qualquer gravação |
| C6 | `E-mail` preenchido | quem cria a linha | o painel cria os dois arquivos e **depois** recusa ([R4](painel-financeiro/RISCOS_E_ACHADOS.md#r4)) |
| C7 | `Timestamp` é uma data de verdade (não texto) | quem cria a linha | a data aparece em branco e o pedido vai para o topo da lista |
| C8 | Ninguém reordena, apaga ou insere linhas na aba `Pedidos` durante uma confirmação | gerenciador e quem edita a planilha | a gravação final pode cair na linha de outro pedido ([R3](painel-financeiro/RISCOS_E_ACHADOS.md#r3)) |

## 2. Contratos que o Painel dos servidores impõe

O card "2ª Via do BUSP" do [Painel dos servidores](../painel-servidores/README.md) conta pedidos lendo a planilha `SEGUNDA_VIA_BUSP` **pela posição**:

| # | Contrato | Se quebrar |
|---|---|---|
| C9 | A aba `Pedidos` é a **primeira** aba da planilha | o painel conta outra aba (ou zero), sem erro na tela |
| C10 | `Nome` fica na coluna D e `Status` na coluna I | idem |
| C11 | Os status são comparados em minúsculas: `pendente de análise` e `pendente de emissão` (vermelho), `aguardando serviço técnico de apoio financeiro` (amarelo) | um texto com outra grafia não é contado |

O painel dos servidores **não conta** `PROCESSANDO…`: um pedido preso nesse estado some das contagens ([R2](painel-financeiro/RISCOS_E_ACHADOS.md#r2)).

## 3. Divergências já vistas entre as peças conhecidas

| # | Divergência | Efeito |
|---|---|---|
| D1 | O Financeiro acha colunas pelo título; o Painel dos servidores, pela posição e pela primeira aba | mover uma coluna ou aba quebra só o Painel dos servidores |
| D2 | O Financeiro compara o status exatamente; o Painel dos servidores, em minúsculas | um status com maiúscula diferente aparece no selo amarelo do Painel dos servidores e **não** aparece na lista do Financeiro ([R8](painel-financeiro/RISCOS_E_ACHADOS.md#r8)) |
| D3 | O Financeiro autoriza pela aba `Permissoes` da própria planilha do BUSP, perfil `Financeiro`; o padrão do repositório é uma aba por sistema na planilha `PERMISSOES_DE_ACESSO`, perfis `LEITOR`/`ADMINISTRADOR`, e para o gerenciador a aba prevista é `GERENCIADOR_BUSP` ([nomes dos projetos](../../IMPLANTACAO.md#nome-dos-projetos-no-google)) | duas listas de acesso para o mesmo processo; saber quem entra exige olhar as duas |
| D4 | O status diz "Serviço **Técnico** de Apoio Financeiro"; o e-mail ao aluno diz "Serviço de Apoio Financeiro" | só texto |
| D5 | O status passa a `Pendente de Emissão`; o e-mail diz ao aluno que o pedido está "Em emissão pelo Serviço de Graduação" | o aluno lê "em emissão" enquanto a equipe ainda não começou |

## 4. O que falta conferir no formulário e no gerenciador

Quando o código das duas peças chegar, responder:

1. Quem grava `Pendente de Análise` e quem grava `Aguardando Serviço Técnico de Apoio Financeiro`, com que grafia exata, e para quais valores de `Tipo` (o comentário do Financeiro fala em "Perda/Extravio").
2. Se o formulário escreve as 15 colunas na ordem da [tabela](MODELO_DE_DADOS.md#2-aba-pedidos) e se `Pedidos` é a primeira aba.
3. Como o `ID` é gerado (UUID?) e se é único.
4. Quem cria `Pasta do aluno / BUSP / <pedido>`, se consulta o cadastro central de alunos para achar a pasta do aluno (como o Gerenciador de Diplomas) e o que grava em `ID Pasta Pedido`.
5. O que o gerenciador lê depois de `Pendente de Emissão`, qual status grava depois da emissão e o que grava em `Data Emissão/Responsável` e `Observações`.
6. Se o gerenciador pode mudar o status de um pedido que está em `Aguardando…` ou `PROCESSANDO…`, e se ele apaga, reordena ou insere linhas na aba `Pedidos` (contrato C8).
7. Se o gerenciador lê a aba `Permissoes` (outros perfis da "Tabela 1"?) ou a aba `GERENCIADOR_BUSP` da planilha comum.
8. Quem avisa o Financeiro de que há pedido novo (o painel do Financeiro não manda aviso) e quais e-mails o formulário e o gerenciador mandam ao aluno.
9. Se algum deles também lê ou grava `Recibo (link)`, `Recolhimento (link)` ou `Data Confirmação Financeiro`.
10. Como a pessoa do Financeiro recebe permissão para abrir o comprovante do aluno no Drive (o link abre com a conta dela, não com a do script).
