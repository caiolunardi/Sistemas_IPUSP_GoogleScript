# 2ª via do BUSP

**Estado em 29/11/2026:** documentação do **Painel do Financeiro**, a peça do meio do processo, feita a partir dos dois arquivos de código que o responsável entregou nesta data. O formulário dos alunos e o gerenciador da equipe **ainda não têm código nem documentação no repositório**; o que se sabe deles vem do código do painel do Financeiro e do Painel dos servidores. **Nenhum código do BUSP foi incorporado ao Git:** os arquivos recebidos têm IDs operacionais escritos direto no código.

**Decisão de 29/11/2026 (responsável):** o painel do Financeiro **não** recebe a identidade visual GRADIP, o tema nem a Central de Ajuda nesta fase, porque os sistemas serão migrados para o novo portal do GRADIP. Esta pasta só documenta o que existe.

## O processo em três peças

O BUSP (Bilhete Único USP) é o cartão de transporte dos alunos. O pedido de 2ª via passa por três projetos Apps Script independentes, que conversam **só pela planilha do BUSP** (chave `SEGUNDA_VIA_BUSP` do `ID_INDEX`) e pela pasta do aluno no Drive. Nenhum chama o outro.

| Ordem | Peça | Quem usa | O que faz | Documentação |
|---|---|---|---|---|
| 1 | Formulário dos alunos | alunos | recebe o pedido e o comprovante de pagamento e grava a linha na aba `Pedidos` | **fora do repositório**; nada conferido |
| 2 | **Painel do Financeiro** | Serviço Técnico de Apoio Financeiro (a contabilidade) | lista os pedidos aguardando o Financeiro, recebe o Recibo e o Recolhimento, guarda os dois na pasta do pedido, manda os dois ao aluno por e-mail e passa o pedido para `Pendente de Emissão` | [painel-financeiro/](painel-financeiro/README.md) |
| 3 | Gerenciador do BUSP (`GRADIP · Gerenciador BUSP · PRODUÇÃO`) | equipe do Serviço de Graduação | analisa os pedidos e emite o novo cartão | **fora do repositório**; nada conferido |

O cabeçalho do código do painel se apresenta como "segunda das 3 peças do sisteminha de BUSP". A ordem acima vem daí.

```text
Aluno ── formulário ──► aba Pedidos ◄── Painel do Financeiro ◄── contabilidade
                          │   ▲                │
                          │   └── Gerenciador do BUSP (equipe)
                          ▼                    ▼
              Painel dos servidores    Pasta do aluno / BUSP / <pedido> (Drive)
              (só lê: contagem)        e-mail ao aluno com Recibo e Recolhimento
```

## Situações do pedido conhecidas

| Situação (texto na coluna `Status`) | Quem grava | Quem lê | Fonte |
|---|---|---|---|
| `Pendente de Análise` (o painel dos servidores compara em minúsculas) | **a confirmar** (formulário ou gerenciador) | Painel dos servidores (selo vermelho) | [`Code.gs` do Painel dos servidores](../../../sistemas/painel-servidores/src/Code.gs) |
| `Aguardando Serviço Técnico de Apoio Financeiro` | **a confirmar** (formulário ou gerenciador) | Painel do Financeiro (lista "Pendentes"); Painel dos servidores (selo amarelo) | painel do Financeiro; Painel dos servidores |
| `PROCESSANDO…` (com reticências de um caractere só) | Painel do Financeiro, durante a confirmação | ninguém mostra | painel do Financeiro |
| `Pendente de Emissão` | Painel do Financeiro, ao confirmar | Painel do Financeiro (aba "Já processados"); Painel dos servidores (selo vermelho); gerenciador (**a confirmar**) | painel do Financeiro; Painel dos servidores |
| situação depois da emissão | gerenciador (**a confirmar**) | **a confirmar** | sem código |

O detalhe das transições e o que acontece em cada erro estão em [FLUXOS_E_REGRAS.md](painel-financeiro/FLUXOS_E_REGRAS.md). Os contratos entre as três peças, e o que ainda falta conferir, estão em [CONTRATOS_ENTRE_AS_PECAS.md](CONTRATOS_ENTRE_AS_PECAS.md).

## Documentos desta pasta

| Arquivo | Conteúdo |
|---|---|
| [MODELO_DE_DADOS.md](MODELO_DE_DADOS.md) | planilha do BUSP (abas `Pedidos` e `Permissoes`), pastas no Drive e quem lê e grava cada coluna |
| [CONTRATOS_ENTRE_AS_PECAS.md](CONTRATOS_ENTRE_AS_PECAS.md) | o que cada peça espera das outras, divergências já vistas e o que falta conferir no formulário e no gerenciador |
| [dados-ficticios/](dados-ficticios/README.md) | CSVs inventados das abas `Pedidos` e `Permissoes` para montar uma cópia de homologação |
| [painel-financeiro/README.md](painel-financeiro/README.md) | o Painel do Financeiro: finalidade, estado e índice dos documentos dele |

## Versões

| Data | O que entrou |
|---|---|
| 29/11/2026 | Documentação do Painel do Financeiro a partir do código entregue pelo responsável; modelo de dados, contratos conhecidos e dados fictícios. Formulário e gerenciador continuam fora do repositório. |
