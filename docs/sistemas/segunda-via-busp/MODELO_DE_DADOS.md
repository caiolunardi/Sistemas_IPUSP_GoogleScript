# Modelo de dados da 2ª via do BUSP

Lido do código das três peças, entregue em 29/11/2026 ([formulário](formulario/INVENTARIO_LEGADO.md), [painel do Financeiro](painel-financeiro/INVENTARIO_LEGADO.md) e [gerenciador](gerenciador/INVENTARIO_LEGADO.md)), e do [Painel dos servidores](../painel-servidores/README.md). As planilhas reais não foram abertas: a ordem das colunas e o layout das abas **não foram conferidos**. Nenhum ID ou valor real aparece aqui.

## 1. Recursos

| Nome lógico | Tipo | Chave no padrão do repositório | Formulário | Painel do Financeiro | Gerenciador | Painel dos servidores |
|---|---|---|---|---|---|---|
| Planilha do BUSP | Sheets | `SEGUNDA_VIA_BUSP` (já existe no `ID_INDEX`) | acrescenta linhas em `Pedidos`; lê `Permissoes` | lê e grava `Pedidos`; lê `Permissoes` | lê e grava `Pedidos` | lê a primeira aba |
| Cadastro central de alunos | Sheets | `PLANILHA_ALUNOS` | lê e grava a primeira aba (colunas A, B, D, E e F) | declara a constante e não usa | — | — |
| Pasta raiz dos alunos | Drive | `PASTA_RAIZ_ALUNOS` (a mesma do [Gerenciador de Diplomas](../emissao-diplomas/DADOS_E_SEGURANCA.md)) | cria a pasta do aluno, a subpasta `BUSP`, a pasta do pedido e o B.O.; compartilha a pasta do pedido | confere que a pasta do pedido está dentro dela; cria o Recibo e o Recolhimento | — | — |
| Planilha de períodos | Sheets | `PERIODOS` | lê a linha `2ª via do BUSP` da primeira aba | — | — | — |

Hoje as três peças acham esses recursos por **IDs escritos no código** (o formulário também guarda o endereço `/exec` do painel do Financeiro). Só o Painel dos servidores já usa o `ID_INDEX`. O [Painel de Solicitações](../painel-solicitacoes/README.md) lê a mesma linha de `PERIODOS` para mostrar o card aberto ou fechado.

## 2. Aba `Pedidos`

As três peças acham cada coluna **pelo título exato da linha 1** (com os espaços das pontas removidos), e os 15 primeiros títulos são idênticos nas três. O Painel dos servidores faz o contrário: lê a **primeira aba** da planilha e as colunas **pela posição** (D = nome, I = situação). A ordem abaixo é a das constantes do código; ela bate com as posições D e I, mas a ordem real **não foi conferida**. As colunas que uma peça cria vão sempre para o **fim** da aba, o que não muda D nem I.

| Col. (provável) | Título exato | Formulário | Painel do Financeiro | Gerenciador | Painel dos servidores |
|---|---|---|---|---|---|
| A | `ID` | grava um UUID novo | lê; precisa ser UUID para confirmar | lê; precisa ser UUID para agir | — |
| B | `Timestamp` | grava a data e a hora do envio (valor de data) | lê, mostra e ordena | lê, mostra e ordena pelo texto ([G4](gerenciador/RISCOS_E_ACHADOS.md#g4)) | — |
| C | `NUSP` | grava o Nº USP digitado | lê e mostra | lê e mostra | — |
| D | `Nome` | grava o nome digitado (ou trazido do cadastro) | lê; vai no nome dos arquivos e no e-mail | lê; o primeiro nome vai nos e-mails | lê (linha sem nome não conta) |
| E | `E-mail` | grava o e-mail da sessão | lê; destinatário do e-mail | lê no servidor; destinatário dos e-mails (não vai ao navegador) | — |
| F | `CPF` | grava `000.000.000-00` | lê e mostra | lê e mostra | — |
| G | `Tipo` | grava `Roubo/Furto` ou `Perda/Extravio` (pedidos antigos podem ter `Defeito`) | não usa | lê e mostra | — |
| H | `Anexo do Aluno` | grava o link do B.O. (Roubo/Furto) ou vazio (Perda/Extravio) | lê; vira o link "Ver comprovante de pagamento do aluno", quando há | lê; vira o link do B.O. | — |
| I | `Status` | grava o status inicial | lê e grava | lê e grava | lê (contagem) |
| J | `Recibo (link)` | — | grava | lê e mostra | — |
| K | `Recolhimento (link)` | — | grava | lê e mostra | — |
| L | `Data Confirmação Financeiro` | — | grava; lê em "Já processados" | — | — |
| M | `Data Emissão/Responsável` | — | só declara | grava `Emitido em dd/MM/yyyy HH:mm por <e-mail>` | — |
| N | `Observações` | grava o texto do aluno | lê e mostra | lê e mostra; acrescenta `Motivo do cancelamento: …` | — |
| O | `ID Pasta Pedido` | grava o ID da pasta do pedido; **cria a coluna** se faltar | lê; sem ela o pedido não é confirmado | — | — |
| P | `Aviso Retirada Enviado` | — | — | grava `ENVIANDO…` e depois `Enviado em dd/MM/yyyy HH:mm`; **cria a coluna** se faltar | — |
| Q | `Data Cancelamento/Responsável` | — | — | grava `Cancelado em dd/MM/yyyy HH:mm por <e-mail>`; **cria a coluna** se faltar | — |

### Colunas exigidas por peça

Sem uma coluna exigida, a peça para com `Não encontrei a coluna "…" na aba "Pedidos"`.

| Peça | Exige | Momento |
|---|---|---|
| Formulário | os dez títulos de `ID` a `Observações` que ele grava (cria `ID Pasta Pedido`) | no meio da gravação da linha: a linha fica pela metade ([F3](formulario/RISCOS_E_ACHADOS.md#f3)) |
| Painel do Financeiro | `ID`, `Timestamp`, `NUSP`, `Nome`, `CPF` e `Status` nos pendentes; `ID`, `Nome`, `NUSP` e `Status` em "Já processados"; `Nome` e `E-mail` ao confirmar; `Recibo (link)`, `Recolhimento (link)` e `Data Confirmação Financeiro` só **depois** de o e-mail sair ([R1](painel-financeiro/RISCOS_E_ACHADOS.md#r1)). Sem `ID Pasta Pedido`, a confirmação para com "Pedido sem pasta associada" | ao abrir e ao confirmar |
| Gerenciador | `ID`, `Timestamp`, `NUSP`, `Nome`, `CPF`, `Tipo`, `Status` em todas as listas; `E-mail` ao mandar e-mail; `Data Emissão/Responsável` ao marcar como emitido, depois de gravar o status ([G7](gerenciador/RISCOS_E_ACHADOS.md#g7)) | ao abrir e em cada ação |

### Valores da coluna `Status`

A comparação é **exata** nas três peças, depois de tirar os espaços das pontas: maiúsculas, acentos e espaços internos contam. O Painel dos servidores compara em minúsculas ([R8](painel-financeiro/RISCOS_E_ACHADOS.md#r8)).

| Texto | Grava | Lê | Selo no Painel dos servidores |
|---|---|---|---|
| `Pendente de Análise` | formulário (Roubo/Furto) | gerenciador (análise) | vermelho |
| `Aguardando Serviço Técnico de Apoio Financeiro` | formulário (Perda/Extravio); painel do Financeiro (volta depois de um erro) | painel do Financeiro (pendentes); gerenciador (consulta) | amarelo |
| `PROCESSANDO…` (reticências de um caractere só) | painel do Financeiro, durante a confirmação | ninguém mostra | não conta |
| `Pendente de Emissão` | painel do Financeiro | painel do Financeiro ("Já processados"); gerenciador (emissão) | vermelho |
| `Emitido` | gerenciador | gerenciador (as duas listas de aviso) | não conta |
| `Cancelado` | gerenciador | gerenciador (consulta) | não conta |

O caminho de um status a outro está no [fluxo completo](FLUXO_COMPLETO.md#5-status-e-quem-muda-cada-um). Nenhuma peça apaga, ordena ou insere linhas; o formulário acrescenta a linha nova depois da última linha com conteúdo.

## 3. Aba `Permissoes`

Fica dentro da própria planilha do BUSP. **Não é** a planilha comum `PERMISSOES_DE_ACESSO` do `ID_INDEX`. Tem duas tabelas lado a lado, pelos comentários do código:

| Col. | Título | Formulário | Painel do Financeiro | Gerenciador |
|---|---|---|---|---|
| A | `N USP` (Tabela 1) | — | — | — |
| B | `NOME` (Tabela 1) | — | — | — |
| C | `E-mail` (Tabela 1) | compartilha a pasta de cada pedido de Perda/Extravio com este e-mail, se o perfil for `Financeiro` | compara, em minúsculas, com o e-mail do login | — |
| D | `Perfil` (Tabela 1) | precisa ser exatamente `Financeiro` | precisa ser exatamente `Financeiro` | — |
| F | `E-mail` (Tabela 2), linha 2 | **destinatário do aviso** de pedido de Perda/Extravio | — | — |
| G | `Setor` (Tabela 2) | — (só rótulo) | — | — |

As duas peças leem A a D da linha 2 até a última linha com conteúdo da aba. A Tabela 2 fica **ao lado** (F e G), não abaixo, e por isso não entra nessa leitura. O gerenciador não lê a aba `Permissoes` nem nenhuma outra lista de acesso ([G1](gerenciador/RISCOS_E_ACHADOS.md#g1)).

## 4. Cadastro central de alunos

Primeira aba da planilha `PLANILHA_ALUNOS`, a mesma do Gerenciador de Diplomas, que a descreve como o "índice único de pasta por NUSP, compartilhado entre Diplomas, BUSP e futuros sistemas" ([`DiplomasBackend.gs`](../../../sistemas/emissao-diplomas/src/DiplomasBackend.gs)). Só o formulário do BUSP a usa.

| Col. | Conteúdo | Uso pelo formulário |
|---|---|---|
| A | Nº USP | lê (acha a pasta pelo Nº USP digitado); grava na linha nova |
| B | Nome | lê (autopreenchimento); grava na linha nova |
| D | E-mail | lê (autopreenchimento); grava o e-mail da sessão na linha nova |
| E | ID da pasta do aluno | lê; grava quando cria a pasta |
| F | E-mail secundário | lê (autopreenchimento) |

A coluna C não é usada. O formulário acrescenta uma linha quando o Nº USP digitado não está no cadastro ([F4](formulario/RISCOS_E_ACHADOS.md#f4)).

## 5. Planilha de períodos

Primeira aba de `PERIODOS`, linha cuja coluna A é exatamente `2ª via do BUSP`.

| Col. | Conteúdo |
|---|---|
| A | nome do formulário |
| C | `Contínuo` (sempre aberto) ou outro valor (por janelas) |
| D, E / F, G | abertura e fechamento do 1º semestre (data e hora) |
| H, I / J, K | abertura e fechamento do 2º semestre (data e hora) |

O formulário lê as colunas A a K; a coluna B não é usada por ele. As regras estão nos [fluxos do formulário](formulario/FLUXOS_E_REGRAS.md#2-período).

## 6. Pastas e arquivos no Drive

```text
Pasta raiz dos alunos (PASTA_RAIZ_ALUNOS)
└── <Nome> <Nº USP>                         pasta do aluno, coluna E do cadastro central
    └── BUSP
        └── <protocolo> - <Tipo> - dd-MM-aaaa    pasta do pedido, coluna ID Pasta Pedido
            ├── BO - <Nome>.<ext>                  Roubo/Furto, pelo formulário
            ├── Recibo - <Nome>.<ext>              Perda/Extravio, pelo painel do Financeiro
            └── Recolhimento - <Nome>.<ext>        Perda/Extravio, pelo painel do Financeiro
```

| Arquivo ou pasta | Quem cria | Observação |
|---|---|---|
| Pasta do aluno | formulário, se a coluna E do cadastro estiver vazia | precisa ficar **diretamente** dentro da raiz; senão o formulário recusa o pedido |
| Subpasta `BUSP` | formulário | reaproveitada se já existir |
| Pasta do pedido | formulário | uma por pedido; o protocolo são os 8 primeiros caracteres do `ID`. Em Perda/Extravio, compartilhada como leitor com o perfil `Financeiro` |
| B.O. | formulário | até 15 MB |
| Recibo e Recolhimento | painel do Financeiro | uma nova tentativa cria **outro** arquivo com o mesmo nome ([R4](painel-financeiro/RISCOS_E_ACHADOS.md#r4)) |
| Comprovante de pagamento | ninguém, hoje | o formulário atual não pede comprovante em Perda/Extravio (o pagamento é por Pix, depois do pedido). O painel do Financeiro ainda chama de "comprovante" o link de `Anexo do Aluno`, que só existe em linhas antigas ou preenchidas à mão |

Os arquivos são criados pela conta que executa cada Web App. O gerenciador não cria nem lê arquivos: só mostra os links.

## 7. Dados fictícios

Para montar uma cópia, use os CSVs de [dados-ficticios/](dados-ficticios/README.md): `Pedidos`, `Permissoes`, cadastro central e períodos.
