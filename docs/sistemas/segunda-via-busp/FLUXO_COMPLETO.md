# Fluxo completo da 2ª via do BUSP

O caminho de cada caso pelas três peças, lido do código das três entregue em 29/11/2026. O detalhe de cada passo está nos `FLUXOS_E_REGRAS.md` do [formulário](formulario/FLUXOS_E_REGRAS.md), do [painel do Financeiro](painel-financeiro/FLUXOS_E_REGRAS.md) e do [gerenciador](gerenciador/FLUXOS_E_REGRAS.md).

## 1. Defeito no cartão

Sem pedido online. Regras confirmadas pelo responsável em 29/11/2026: o aluno vai ao balcão do Serviço de Graduação **porque a equipe recolhe o cartão com defeito**, e o aviso de chegada vem do sistema da empresa do cartão. Um aviso próprio do Serviço de Graduação nesse caso é melhoria prevista para depois.

| # | Quem | O quê | Sistema |
|---|---|---|---|
| 1 | aluno | escolhe "Defeito no cartão" no formulário e lê a orientação (local, horário, regra dos 5 minutos) | formulário, sem gravar nada |
| 2 | aluno e equipe | no balcão, a equipe analisa e recolhe o cartão; aprovado, emite a 2ª via no Júpiter, sem custo | fora do sistema |
| 3 | empresa do cartão | ao despachar o cartão novo para a USP, manda ao aluno um e-mail automático avisando que ele chegou | sistema da empresa, fora das três peças ([F10](formulario/RISCOS_E_ACHADOS.md#f10)) |
| 4 | aluno | retira no balcão | sem registro |

A planilha pode ter pedidos de Defeito **antigos**, de quando o formulário aceitava esse caso; eles aparecem na análise do gerenciador como os de Roubo/Furto.

## 2. Roubo / Furto

| # | Quem | O quê | Status depois | E-mail |
|---|---|---|---|---|
| 1 | aluno | envia nome, Nº USP, CPF, observações e o B.O.; recebe o protocolo na tela | `Pendente de Análise` | nenhum |
| 2 | equipe | vê o pedido no contador vermelho do Painel dos servidores e na lista "Pendente de análise" do gerenciador; abre o B.O. | — | — |
| 3a | equipe | **não aceita** (B.O. sem o BUSP, suspeita de mau uso): "Excluir" | `Cancelado` | nenhum ao aluno |
| 3b | equipe | aceita: emite no Júpiter e marca como emitido | `Emitido` | "2ª via BUSP — Emissão concluída" (opcional, caixa marcada por padrão) |
| 4 | equipe | o cartão chega ao Instituto: "Avisar aluno" | `Emitido` + `Enviado em …` | "2ª via BUSP — Disponível para retirada" |
| 5 | aluno | retira no balcão | sem registro | — |

## 3. Perda / Extravio

| # | Quem | O quê | Status depois | E-mail |
|---|---|---|---|---|
| 1 | aluno | envia nome, Nº USP, CPF e observações, sem anexo; a tela mostra a taxa | `Aguardando Serviço Técnico de Apoio Financeiro` | ao Financeiro (célula F2 de `Permissoes`): "Solicitação de 2ª via BUSP — Recolhimento e Recibo", com nome, Nº USP, CPF, e-mail e o link do painel |
| 2 | formulário | cria a pasta do pedido e a compartilha com as pessoas de perfil `Financeiro` | — | nenhum (o aviso do Google é desligado) |
| 3 | Financeiro | gera o QR Code/código Pix e manda ao aluno | — | **fora do sistema** (não registrado) |
| 4 | aluno | paga o Pix | — | — |
| 5 | Financeiro | no painel, anexa Recibo e Recolhimento e confirma | `PROCESSANDO…` e depois `Pendente de Emissão` | "2ª via BUSP — Recolhimento confirmado", com os dois arquivos anexados |
| 6 | equipe | vê o pedido no contador vermelho e na lista "Pendente de emissão"; emite no Júpiter e marca como emitido | `Emitido` | "2ª via BUSP — Emissão concluída" (opcional) |
| 7 | equipe | o cartão chega: "Avisar aluno" | `Emitido` + `Enviado em …` | "2ª via BUSP — Disponível para retirada" |
| 8 | aluno | retira no balcão | sem registro | — |

Perda/Extravio **não pode ser cancelado** pela tela em nenhuma etapa; o cancelamento só existe na análise.

## 4. Todos os e-mails

| Assunto | Quem manda | Para | Quando | Anexos | Responder para |
|---|---|---|---|---|---|
| Solicitação de 2ª via BUSP — Recolhimento e Recibo | formulário | e-mail da célula F2 de `Permissoes` | envio de Perda/Extravio | — | o aluno |
| (Pix da taxa) | pessoa do Financeiro, pela própria caixa | aluno | depois do aviso acima | QR Code/código Pix | — |
| 2ª via BUSP — Recolhimento confirmado | painel do Financeiro | aluno | confirmação do Financeiro | Recibo e Recolhimento | `gradip@usp.br` |
| 2ª via BUSP — Emissão concluída | gerenciador | aluno | marcar como emitido, se a caixa estiver marcada | — | `gradip@usp.br` |
| 2ª via BUSP — Disponível para retirada | gerenciador | aluno | "Avisar aluno" ou "Reenviar" | — | `gradip@usp.br` |
| (aviso de chegada, caso de defeito) | sistema da empresa do cartão | aluno | ao despachar o cartão para a USP | — | — |

Os quatro e-mails automáticos usam o nome de remetente "Serviço de Graduação — IPUSP" e saem pela conta que executa cada Web App (a conta institucional, se a implantação for "Executar como: Eu"; ver [F1](formulario/RISCOS_E_ACHADOS.md#f1)). Ninguém manda e-mail ao aluno quando o pedido é registrado ([F8](formulario/RISCOS_E_ACHADOS.md#f8)) nem quando é cancelado.

## 5. Status e quem muda cada um

```text
                  formulário
          ┌────────────┴─────────────┐
   Roubo/Furto                 Perda/Extravio
          ▼                          ▼
 Pendente de Análise     Aguardando Serviço Técnico de Apoio Financeiro
   │            │                    │ painel do Financeiro
   │ gerenciador│                    ▼
   │ (Excluir)  │               PROCESSANDO… ── erro ──► volta a Aguardando…
   │            ▼                    │
   │       Cancelado                 ▼
   │                         Pendente de Emissão
   │ gerenciador                     │ gerenciador
   └──────────► Emitido ◄────────────┘
                   │
                   ├─ Aviso Retirada Enviado vazio ──► "Aguardando aviso"
                   └─ "Enviado em …" (gerenciador) ──► "Avisados"
```

| Status | Grava | Lê |
|---|---|---|
| `Pendente de Análise` | formulário (Roubo/Furto) | gerenciador (análise); Painel dos servidores (vermelho) |
| `Aguardando Serviço Técnico de Apoio Financeiro` | formulário (Perda/Extravio); painel do Financeiro (reversão) | painel do Financeiro (pendentes); gerenciador (consulta); Painel dos servidores (amarelo) |
| `PROCESSANDO…` | painel do Financeiro (reserva) | ninguém mostra |
| `Pendente de Emissão` | painel do Financeiro | painel do Financeiro ("Já processados"); gerenciador (emissão); Painel dos servidores (vermelho) |
| `Emitido` | gerenciador | gerenciador (duas listas de aviso) |
| `Cancelado` | gerenciador | gerenciador (consulta) |

Nenhuma peça apaga linhas. Os pedidos emitidos e cancelados ficam na planilha para sempre (retenção: `A VALIDAR INSTITUCIONALMENTE`).

## 6. Onde o processo depende de pessoas, sem registro

- O Pix do Financeiro ao aluno (passo 3 de Perda/Extravio).
- A emissão no Júpiter (o gerenciador só registra que foi feita).
- A chegada do cartão e a retirada no balcão.
- O caso de defeito inteiro (o único aviso ao aluno vem do sistema da empresa do cartão).
