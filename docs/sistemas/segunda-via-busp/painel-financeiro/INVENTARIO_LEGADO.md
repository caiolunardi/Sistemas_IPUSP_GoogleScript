# Inventário técnico e proveniência — Painel do Financeiro do BUSP

## Fontes recebidas

Material entregue pelo responsável em 29/11/2026 como o código que a contabilidade usa. O projeto no editor do Google, o `scriptId`, a versão servida no `/exec` e o manifesto **não foram confrontados**; não se afirma que este é exatamente o código publicado.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue | Publicação |
|---|---:|---|---|
| `Codigo.gs` | 536 | `34271cb47237dc6070b73c61793855056eb27980d662bfa2ad22f57b554cd590` | **não versionar sem sanitizar** |
| `DashboardFinanceiro.html` | 749 | `6a400658eda695c87a52af3609592a7ddcbfaa3ce4b4c5239fd933ab9a82c768` | idem (não tem ID, mas acompanha o `.gs`) |

Os hashes identificam só os arquivos entregues; não provam implantação. O `appsscript.json` não veio: fuso horário do projeto e escopos declarados **não foram conferidos** (ver [R7](RISCOS_E_ACHADOS.md#r7)).

O `Codigo.gs` tem **três identificadores operacionais literais** (planilha do BUSP, cadastro central de alunos e URL da pasta raiz). Seus valores não são reproduzidos neste repositório.

## Configuração no código (por nome lógico)

| Constante | O que guarda | Equivalente no padrão do repositório |
|---|---|---|
| `ID_PLANILHA_BUSP` | ID da planilha do BUSP | chave `SEGUNDA_VIA_BUSP` do `ID_INDEX` |
| `ID_PLANILHA_ALUNOS_CENTRAL` | ID do cadastro central de alunos (**sem uso** no código) | chave `PLANILHA_ALUNOS` |
| `PASTA_RAIZ_ID_BRUTO` | URL da pasta raiz dos alunos; `obterPastaRaizId_` extrai o ID | chave `PASTA_RAIZ_ALUNOS` |
| `ABA_PEDIDOS`, `ABA_PERMISSOES` | `Pedidos`, `Permissoes` | — |
| `EMAIL_REMETENTE` | `gradip@usp.br` (usado como responder-para) | — |
| `TIMEZONE` | `America/Sao_Paulo` (só na formatação das datas) | — |
| `DOMINIO_PERMITIDO` | `usp.br` | — |
| `MAX_UPLOAD_BYTES` | 15 MB por arquivo | — |
| `EXTENSOES_PROIBIDAS` | 16 extensões recusadas (`.exe`, `.js`, `.html`, `.ps1`…) | a mesma lista do Gerenciador de Diplomas |
| `STATUS_AGUARDANDO`, `STATUS_CONFIRMADO` | os dois status ([modelo de dados](../MODELO_DE_DADOS.md#valores-da-coluna-status)) | — |
| `CABECALHOS_PEDIDOS` | os 15 títulos da aba `Pedidos` | — |

O comentário de abertura registra a implantação pretendida: **Executar como** "Eu" (a conta institucional `gradip@usp.br`) e **Quem pode acessar** "Qualquer pessoa com uma conta do Google", com a autorização feita no código. A implantação real não foi vista.

## Servidor (`Codigo.gs`) — 24 funções

**Chamáveis pela página** (sem `_` no fim): `doGet`, `obterPedidosPendentes`, `obterPedidosProcessados`, `confirmarPedido`. As três últimas começam por `exigirFinanceiroAutorizado_()`. O `doGet` serve a página sem conferir o login; a página não traz dados, e eles só chegam pelas três funções protegidas.

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet`, `include_` | serve `DashboardFinanceiro` como modelo; `include_` **não é usada** (a página não tem scriptlets) |
| Planilha | `obterAbaPedidos_`, `obterAbaPermissoes_`, `mapearCabecalhos_`, `obterColunaPedido_`, `obterColunaOpcionalPedido_` | abrem as abas e acham colunas pelo título da linha 1; a versão "obrigatória" lança erro com o título que falta |
| Formatação | `formatarDataSeValida_`, `extrairIdDaUrl_`, `obterPastaRaizId_` | data só quando a célula é `Date` válida (célula inválida vira texto vazio, não "31/12/1969"); ID extraído de URL |
| Autorização | `exigirFinanceiroAutorizado_`, `obterEmailsPorPerfil_` | login `@usp.br` e e-mail na aba `Permissoes` com perfil `Financeiro`; erros com prefixo `NAO_AUTENTICADO:` ou `NAO_AUTORIZADO:` |
| Drive | `pastaEstaDentroDaRaiz_`, `validarPastaPedido_` | sobe até 5 níveis de pastas-mãe procurando a raiz; recusa pasta inexistente ou fora da raiz |
| Validação | `validarFormatoUuid_`, `sanitizarNomeArquivo_`, `obterExtensao_`, `decodificarArquivo_` | UUID do pedido; nome do arquivo sem caracteres de controle nem barras, até 150 caracteres; extensão fora da lista proibida; conteúdo não vazio e até 15 MB |
| Listas | `obterPedidosPendentes`, `obterPedidosProcessados` | pedidos com `Status` = aguardando / = `Pendente de Emissão` |
| E-mail | `saudacaoPorHorario_`, `enviarEmailInstitucional_`, `enviarEmailConfirmacaoAluno_` | saudação pela hora; `MailApp.sendEmail` com nome "Serviço de Graduação — IPUSP" e responder-para `gradip@usp.br` |
| Confirmação | `confirmarPedido` | reserva, arquivos, e-mail, gravação final e reversão no erro ([fluxo](FLUXOS_E_REGRAS.md#4-confirmar-um-pedido)) |

Serviços do Google usados: `SpreadsheetApp`, `DriveApp` (leitura de pastas e criação de arquivos), `MailApp`, `LockService` (trava do script), `Session.getActiveUser`, `HtmlService`, `Utilities`.

## Página (`DashboardFinanceiro.html`) — 14 funções

`tratarErroCarregamento`, `mostrarBloqueio`, `trocarAba`, `renderizarLista`, `abrirModal`, `fecharModal`, `configurarUpload`, `definirArquivo`, `resetarZonaUpload`, `atualizarBotaoConfirmar`, `lerArquivoComoBase64_`, `confirmarPedidoAtual`, `mostrarLoading`, `esconderLoading`, mais o `window.onload`.

Chamadas `google.script.run`: `obterPedidosPendentes()` ao abrir; `obterPedidosProcessados()` na primeira vez que se abre "Já processados" (e de novo depois de cada confirmação); `confirmarPedido(dados)` ao confirmar, com os dois arquivos em base64, nome e tipo de cada um.

Os textos vindos da planilha entram na página por `textContent` (não por HTML), o que evita injeção de código pelo nome ou pelas observações. A exceção é o link do comprovante, que recebe o valor da coluna `Anexo do Aluno` direto no `href` ([R16](RISCOS_E_ACHADOS.md#r16)).

## Interface

- Cabeçalho branco com a marca do IP (à esquerda) e da USP (à direita), carregadas do servidor `datagrad`, título "BUSP — Painel do Financeiro" e subtítulo "Serviço de Graduação — IPUSP", e barra azul.
- Cartão de resumo "Pedidos aguardando confirmação" com o contador de pendentes (sempre o número de pendentes, mesmo na outra aba).
- Duas abas: **Pendentes** (cartões com nome, nº USP e data do pedido, selo "Aguardando"; clicáveis) e **Já processados** (nome, nº USP e data da confirmação, selo "Confirmado"; não clicáveis).
- Janela do pedido: nome no topo, nº USP, CPF, data do pedido, link "Ver comprovante de pagamento do aluno" (quando há), observações (quando há), duas áreas de anexo (clique ou arraste; `accept` de PDF, JPG e PNG) e o botão "✅ Confirmar recolhimento", que só se habilita com os dois arquivos.
- Tela de bloqueio com ícone, título e texto para "Login necessário", "Acesso não autorizado" e "Erro ao carregar".
- Camada "Processando..." durante as chamadas; erros da confirmação aparecem num `alert`.
- Estilo próprio com cores fixas (azul `#005AA9`); sem tema, sem Central de Ajuda, largura máxima de 900 px.

## Limites desta leitura

Análise estática dos dois arquivos, comparada com o código versionado do [Painel dos servidores](../../painel-servidores/README.md) e do [Gerenciador de Diplomas](../../emissao-diplomas/README.md). Não houve execução no Apps Script nem no navegador, acesso às planilhas, ao Drive ou às implantações, nem leitura do formulário e do gerenciador do BUSP, que chegaram depois e estão documentados nas próprias pastas. Nenhum teste é declarado aprovado.
