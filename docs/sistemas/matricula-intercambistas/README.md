# Matrícula dos Intercambistas

**Estado em 29/11/2026:** as duas peças do processo estão documentadas a partir do código que o responsável entregou nesta data (formulário dos alunos e gerenciador da equipe). **Nenhum código foi incorporado ao Git:** os arquivos recebidos têm os IDs das planilhas escritos direto no código. Só os hashes dos arquivos estão nos inventários. Nada foi testado no Google, e a planilha e as implantações reais não foram abertas.

**Decisão de 29/11/2026 (responsável):** nenhuma das duas peças recebe a identidade visual GRADIP, o tema ou uma Central de Ajuda nova nesta fase, porque os sistemas serão migrados para o novo portal do GRADIP. Esta pasta só documenta o que existe.

## O processo em duas peças

Estudantes intercambistas pedem a inclusão ou a exclusão de disciplinas no semestre. As duas peças são projetos Apps Script independentes, que conversam **só pela planilha dos pedidos** (chave `MATRICULA_INTERCAMBISTAS` do `ID_INDEX`). Nenhuma chama a outra.

| Ordem | Peça | Quem usa | O que faz | Documentação |
|---|---|---|---|---|
| 1 | Formulário dos alunos | intercambistas, pelo card "Intercambistas / Exchange Students" do Painel de Solicitações | confere o prazo de cada tipo em `PERIODOS`, grava uma linha `Pendente` por disciplina e manda a confirmação bilíngue | [formulario/](formulario/README.md) |
| 2 | Gerenciador (`GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO`) | equipe do Serviço de Graduação, pelo Painel de Sistemas | lista os pendentes por aluno, grava a decisão de cada disciplina e manda o resultado bilíngue | [gerenciador/](gerenciador/README.md) |

```text
Aluno ── Painel de Solicitações ── formulário ──► planilha dos pedidos ◄── gerenciador ◄── equipe
              │ (selos)               │ (prazo)        │                       │
              └──────── PERIODOS ◄────┘                ▼                       ▼
                                              Painel dos servidores    e-mail de resultado
                                              (só lê: contagem)        ao aluno
```

1. O aluno abre o formulário e escolhe **Matrícula em disciplinas** ou **Exclusão de disciplinas**. Cada um tem o próprio prazo.
2. O formulário grava uma linha por disciplina, todas com o mesmo protocolo, e manda ao e-mail digitado a confirmação em português e inglês.
3. O Painel dos servidores mostra quantas disciplinas estão pendentes de inclusão e de exclusão.
4. No gerenciador, a equipe abre o card do aluno e decide cada disciplina; o motivo é obrigatório quando não inclui ou não exclui.
5. Cada **Salvar** grava a decisão e manda ao aluno um e-mail em português e inglês com as disciplinas decididas naquela vez.

## Achados mais importantes

Nada foi corrigido. Cada peça tem a lista completa nos seus `RISCOS_E_ACHADOS.md`.

| Achado | Peça | Gravidade |
|---|---|---|
| O e-mail do pedido é o digitado, sem conferência de login: dá para pedir em nome de outro e mandar a confirmação a qualquer endereço ([F1](formulario/RISCOS_E_ACHADOS.md#f1)) | formulário | crítica |
| Qualquer pessoa com o link vê nome, Nº USP e disciplinas de quem tem pedidos, digitando o e-mail ([F2](formulario/RISCOS_E_ACHADOS.md#f2)) | formulário | crítica |
| O gerenciador não confere quem usa; a proteção depende da implantação, não vista ([G1](gerenciador/RISCOS_E_ACHADOS.md#g1)) | gerenciador | crítica, a conferir |
| O comentário do formulário diz que ele roda como o aluno, o que exigiria dar aos alunos edição na planilha de todos ([F3](formulario/RISCOS_E_ACHADOS.md#f3)) | formulário | crítica, a conferir |
| O prazo falha aberto ([F4](formulario/RISCOS_E_ACHADOS.md#f4)) | formulário | alta |
| O gerenciador grava pelo Registro ID sem conferir a situação: uma segunda gravação sobrescreve e manda outro e-mail ([G2](gerenciador/RISCOS_E_ACHADOS.md#g2)) | gerenciador | alta |

## Documentos desta pasta

| Arquivo | Conteúdo |
|---|---|
| [MODELO_DE_DADOS.md](MODELO_DE_DADOS.md) | planilha dos pedidos (colunas A a N, quem lê e grava cada uma), valores, contagens e `PERIODOS` |
| [dados-ficticios/](dados-ficticios/README.md) | CSVs inventados da planilha dos pedidos e de `PERIODOS`, com o resultado esperado |
| [formulario/README.md](formulario/README.md) | o formulário dos alunos e o índice dos documentos dele |
| [gerenciador/README.md](gerenciador/README.md) | o gerenciador da equipe e o índice dos documentos dele |

## Versões

| Data | O que entrou |
|---|---|
| 29/11/2026 | Documentação das duas peças a partir do código entregue pelo responsável: modelo de dados e dados fictícios. O código continua fora do repositório. |
