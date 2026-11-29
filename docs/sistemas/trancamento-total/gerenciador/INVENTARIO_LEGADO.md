# Inventário técnico e proveniência — Gerenciador de Trancamento Total (v1.0 em uso)

## Fontes recebidas

O responsável entregou o código do gerenciador em uso duas vezes: em 15/10/2026 (base da v1.1 do repositório) e em 29/11/2026, numa pasta "gerenciador", junto com o formulário. O projeto de produção registrado é o `GRADIP · Gerenciador de Trancamento Total de Matricula · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)). O `scriptId`, a versão servida no `/exec` e o manifesto **não foram confrontados**.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue em 29/11/2026 | Igual a |
|---|---:|---|---|
| `Codigo.gs` | 921 | `8f0b24aee21a130b840072dd7ed8944a9c1cc2e50ebb7babdb97dd26c830618a` | ao `Codigo.gs` v1.0 recebido em 15/10/2026 (mesmo hash no [README do código](../../../../sistemas/trancamento-total/gerenciador/README.md)) |
| `TrancamentoApp.html` | 1149 | `dff45d417c6bd150f283f73a966ecafe061834435d5f0f6ff819029437f4675d` | ao `TrancamentoApp.html` do repositório, byte a byte |

**Conclusão:** em 29/11/2026, o gerenciador em uso ainda é a **v1.0**. A interface é a mesma da v1.1; só o `Codigo.gs` difere. O `Codigo.gs` v1.0 tem o **ID da planilha de respostas** escrito no código (`ID_PLANILHA`): por isso não entra no repositório, e o valor não é reproduzido aqui.

O manifesto (`appsscript.json`) não veio. Segundo o responsável em 20/10/2026, a implantação é "Executar como: eu" (a conta institucional) e "Quem pode acessar: Somente eu" ([dados e segurança](../DADOS_E_SEGURANCA_GERENCIADOR.md#4-web-app)).

## Configuração no código (por nome lógico)

| Constante | O que guarda | Na v1.1 do repositório |
|---|---|---|
| `ID_PLANILHA` | planilha de respostas do formulário | chave `TRANCAMENTO_TOTAL_MATRICULA` do `ID_INDEX`, achado pela Script Property `ID_INDEX_SPREADSHEET_ID` |
| `EMAIL_REMETENTE` | `gradip@usp.br` (responder-para) | igual |
| `TIMEZONE` | `America/Sao_Paulo` | igual |
| `CABECALHOS` | os títulos da linha 1 que o gerenciador procura (seção abaixo) | igual |

### Colunas, achadas pelo título da linha 1

| Chave | Título exato | Quem grava |
|---|---|---|
| `situacao` | `Situação` | formulário (`pendente`); gerenciador (`Concluído` ou `Pendente`) |
| `carimbo` | `Carimbo de data/hora` | formulário (e o Google Forms, nas linhas antigas) |
| `emailFormulario` | `Endereço de e-mail` | formulário (e-mail do login) |
| `nome` | `Nome Completo` | formulário |
| `nUsp` | `Número USP` | formulário |
| `anoIngresso` | `Ano de Ingresso` | formulário |
| `emailContato` | `E-mail para contato` | formulário |
| `justificativa` | `Justificativa` | formulário |
| `confirmacao` | `Está ciente de todas as informações pertinentes e confirma o trancamento total de matrícula a partir do semestre vigente?` | formulário |
| `dataConclusao` | `Data de Conclusão` | gerenciador (criada no fim da linha 1 quando falta) |
| `registroId` | `Registro ID` | gerenciador (idem) |
| `versao` | `Versão` | gerenciador (idem) |
| `emailEnviado` | `E-mail Enviado` | gerenciador (idem) |

Um título diferente (acento, espaço a mais) faz a função parar com "Não encontrei a coluna …". A aba é sempre a **primeira** da planilha.

## Servidor (`Codigo.gs` v1.0) — 31 funções

**Chamáveis pela página** (sem `_` no fim), 8: `doGet`, `obterPendentes`, `obterConcluidosRecentes`, `obterDetalhe`, `salvarPedido`, `buscarHistorico`, `obterRelatorio` e `diagnosticarPlanilha`. A página usa as seis primeiras depois do `doGet` e `obterRelatorio`; `diagnosticarPlanilha` é para rodar no editor. **Nenhuma confere quem está chamando** ([G1](RISCOS_E_ACHADOS.md#g1)).

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet`, `include_` | roda a migração do Registro ID e serve `TrancamentoApp` |
| Planilha | `obterPlanilha_`, `obterAba_`, `mapearCabecalhos_`, `obterColuna_`, `obterColunaOpcional_`, `obterOuCriarColuna_` | abrem a planilha pelo ID literal, pegam a primeira aba e acham as colunas pelo título; criam no fim da linha 1 as colunas do gerenciador que faltarem |
| Registro ID e Versão | `garantirColunasBase_`, `precisaMigrar_`, `migrarParaRegistroId_`, `validarFormatoRegistroId_`, `localizarLinhaPorId_`, `resolverRegistroPorId_`, `lerVersao_`, `exigirVersaoAtual_`, `incrementarVersao_` | dão um UUID e a versão 1 às linhas com nome que não têm, corrigem IDs repetidos e localizam a linha pelo ID, recusando ID repetido ([G2](RISCOS_E_ACHADOS.md#g2)) |
| Apoio | `estaConcluido_`, `saudacaoAtual_`, `carimboAgora_`, `formatarDataParaExibicao_`, `extrairAnoMes_` | "concluído" = a situação **contém** `conclu`; saudação e datas no fuso de São Paulo |
| Listas e detalhe | `obterPendentes`, `obterConcluidosRecentes`, `obterDetalhe`, `buscarHistorico` | pendentes por nome, os 10 concluídos mais recentes, um pedido inteiro e a busca em todo o histórico |
| Decisão | `salvarPedido`, `montarCorpoEmailTrancamento_`, `enviarEmailInstitucional_` | conclui, reabre e/ou avisa o aluno, com conferência de versão e reserva `ENVIANDO…` |
| Relatórios | `obterRelatorio` | total e contagens por ano de ingresso, por ano e por mês da solicitação |
| Diagnóstico | `diagnosticarPlanilha` | escreve no registro de execuções os títulos achados e quantas linhas passam em cada filtro; não grava nada |

## Página (`TrancamentoApp.html`)

HTML, CSS e JavaScript no mesmo arquivo, sem bibliotecas externas. As marcas IP e USP vêm do servidor `datagrad` do IP. Sem tema GRADIP, sem seletor de aparência e sem Central de Ajuda. Os textos vindos do servidor entram por `textContent`.

- Resumo com título e contador, e três abas: **Pendentes**, **Concluídos** e **Relatórios**.
- Pendentes: busca na própria página por nome ou Nº USP; um card por pedido com nome, Nº USP, ano de ingresso, data e os primeiros 90 caracteres da justificativa.
- Concluídos: os 10 mais recentes e a busca **no histórico todo** (nome, Nº USP ou e-mail; Enter ou **Buscar no histórico**). Os resultados abrem a mesma janela de ação.
- Janela do pedido: dados, justificativa completa e as caixas **Avisar aluno** e **Concluir solicitação**, com **Salvar**. Antes de enviar o e-mail, `confirm()` pergunta "Enviar e-mail de aviso para …?".
- Erros em `alert()`; reenvio confirmado em `confirm()`.

## Limites desta leitura

Análise estática dos dois arquivos e comparação com o repositório. Não houve execução no Apps Script nem no navegador, acesso à planilha ou à implantação. Nenhum teste é declarado aprovado.
