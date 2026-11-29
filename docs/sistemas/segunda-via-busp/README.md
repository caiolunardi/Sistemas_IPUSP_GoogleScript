# 2ª via do BUSP

**Estado em 29/11/2026:** as três peças do processo estão documentadas a partir do código que o responsável entregou nesta data (formulário dos alunos, painel do Financeiro e gerenciador da equipe). **Nenhum código do BUSP foi incorporado ao Git:** os arquivos recebidos têm IDs operacionais e, no formulário, o endereço `/exec` do painel do Financeiro escritos direto no código. Só os hashes dos arquivos estão nos inventários. Nada foi testado no Google, e as planilhas e implantações reais não foram abertas.

**Decisão de 29/11/2026 (responsável):** nenhuma das três peças recebe a identidade visual GRADIP, o tema ou uma Central de Ajuda nova nesta fase, porque os sistemas serão migrados para o novo portal do GRADIP. Esta pasta só documenta o que existe.

## O processo em três peças

O BUSP (Bilhete Único USP) é o cartão de transporte dos alunos. O pedido de 2ª via passa por três projetos Apps Script independentes, que conversam **só pela planilha do BUSP** (chave `SEGUNDA_VIA_BUSP` do `ID_INDEX`) e pela pasta do aluno no Drive. Nenhum chama o outro.

| Ordem | Peça | Quem usa | O que faz | Documentação |
|---|---|---|---|---|
| 1 | Formulário dos alunos | alunos | orienta o caso de defeito (balcão); registra Roubo/Furto com o B.O. e Perda/Extravio; cria a pasta do pedido; avisa o Financeiro por e-mail nos casos de Perda/Extravio | [formulario/](formulario/README.md) |
| 2 | Painel do Financeiro | Serviço Técnico de Apoio Financeiro (a contabilidade) | lista os pedidos de Perda/Extravio, recebe o Recibo e o Recolhimento, guarda os dois na pasta do pedido, manda os dois ao aluno e passa o pedido para `Pendente de Emissão` | [painel-financeiro/](painel-financeiro/README.md) |
| 3 | Gerenciador do BUSP (`GRADIP · Gerenciador BUSP · PRODUÇÃO`) | equipe do Serviço de Graduação | analisa os pedidos de Roubo/Furto, registra a emissão feita no Júpiter, cancela, avisa o aluno da retirada | [gerenciador/](gerenciador/README.md) |

```text
Aluno ── formulário ──► aba Pedidos ◄── painel do Financeiro ◄── contabilidade
            │             │   ▲   ▲            │
            │             │   │   └── gerenciador do BUSP (equipe)
            │             ▼   │                ▼
            │   Painel dos servidores    Pasta do aluno / BUSP / <pedido> (Drive)
            │   (só lê: contagem)        e-mails ao aluno
            └──► e-mail ao Financeiro (célula F2 de Permissoes)
```

| Caso | Caminho |
|---|---|
| Defeito no cartão | sem pedido online: o aluno vai ao balcão, a equipe recolhe o cartão e emite a 2ª via no Júpiter; o aviso de chegada vem do sistema da empresa do cartão |
| Roubo/Furto | formulário (com B.O.) → análise no gerenciador → emitido ou cancelado → aviso de retirada |
| Perda/Extravio | formulário → Pix do Financeiro ao aluno, fora do sistema → painel do Financeiro → emissão no gerenciador → aviso de retirada |

O passo a passo de cada caso, com todos os e-mails e quem muda cada status, está no [fluxo completo](FLUXO_COMPLETO.md).

## Achados mais importantes

Nada foi corrigido. Cada peça tem a lista completa nos seus `RISCOS_E_ACHADOS.md`.

| Achado | Peça | Gravidade |
|---|---|---|
| O gerenciador não confere quem usa: qualquer conta Google com o link lista os pedidos (com CPF) e emite, cancela ou avisa ([G1](gerenciador/RISCOS_E_ACHADOS.md#g1)) | gerenciador | crítica |
| O comentário do código manda o formulário "executar como o usuário que acessa", o que exigiria dar aos alunos edição nas planilhas e nas pastas; a implantação real não foi vista ([F1](formulario/RISCOS_E_ACHADOS.md#f1)) | formulário | crítica, a conferir |
| O formulário manda ao navegador o e-mail de outro aluno quando não acha quem está logado ([F2](formulario/RISCOS_E_ACHADOS.md#f2)) | formulário | alta |
| O e-mail ao aluno sai antes da gravação, e a gravação final usa o número da linha ([R1](painel-financeiro/RISCOS_E_ACHADOS.md#r1), [R3](painel-financeiro/RISCOS_E_ACHADOS.md#r3), [G2](gerenciador/RISCOS_E_ACHADOS.md#g2)) | Financeiro e gerenciador | alta |
| A linha do pedido é gravada sem trava, e o Nº USP digitado decide a pasta e altera o cadastro central ([F3](formulario/RISCOS_E_ACHADOS.md#f3), [F4](formulario/RISCOS_E_ACHADOS.md#f4)) | formulário | alta |

## Documentos desta pasta

| Arquivo | Conteúdo |
|---|---|
| [FLUXO_COMPLETO.md](FLUXO_COMPLETO.md) | o caminho de cada caso pelas três peças, todos os e-mails e quem grava e lê cada status |
| [MODELO_DE_DADOS.md](MODELO_DE_DADOS.md) | planilha do BUSP (abas `Pedidos` e `Permissoes`), cadastro central, períodos, pastas no Drive e quem lê e grava cada coluna |
| [CONTRATOS_ENTRE_AS_PECAS.md](CONTRATOS_ENTRE_AS_PECAS.md) | o que cada peça espera das outras, divergências e o que ainda falta conferir na implantação real |
| [dados-ficticios/](dados-ficticios/README.md) | CSVs inventados (`Pedidos`, `Permissoes`, cadastro central e períodos) para montar uma cópia de homologação das três peças |
| [formulario/README.md](formulario/README.md) | o formulário dos alunos e o índice dos documentos dele |
| [painel-financeiro/README.md](painel-financeiro/README.md) | o painel do Financeiro e o índice dos documentos dele |
| [gerenciador/README.md](gerenciador/README.md) | o gerenciador da equipe e o índice dos documentos dele |

## Versões

| Data | O que entrou |
|---|---|
| 29/11/2026 | Documentação das três peças a partir do código entregue pelo responsável: fluxo completo, modelo de dados, contratos e dados fictícios. O código continua fora do repositório. |
