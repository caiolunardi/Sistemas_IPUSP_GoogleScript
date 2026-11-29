# Inventário técnico e proveniência — Formulário da 2ª via do BUSP

## Fontes recebidas

Material entregue pelo responsável em 29/11/2026 como o código do formulário dos alunos. O projeto no editor do Google, o `scriptId`, a versão servida no `/exec`, o manifesto e o nome do projeto **não foram confrontados**; não se afirma que este é exatamente o código publicado.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue | Publicação |
|---|---:|---|---|
| `Codigo.gs` | 855 | `df04f6a62d796fe8e727d426550b6e71f57accf93b4d777592badb6436583989` | **não versionar sem sanitizar** |
| `FormularioBusp.html` | 1118 | `07082372895fd6d3a5bf849c782ba4cf568704bf0cfb433276700c3b73f351a6` | idem (não tem ID, mas acompanha o `.gs`) |
| `AjudaAluno.html` | 591 | `80df1539b70cc979ec1f2d5328447a84df43958f8d2ea794dab4f4454fe51b32` | idem |
| `AjudaAlunoUI.html` | 393 | `8d18aac15ce333b98c6272619fc66378d037a8d4b560bb0e2a918a73fdebf83d` | idem |
| `AjudaAlunoEstilos.html` | 834 | `dc11602c71bdce1423389f7a1fc043a73e95ee4e3b78e7c46b44eb06da30ab91` | idem |

Os hashes identificam só os arquivos entregues; não provam implantação. O `appsscript.json` não veio: fuso horário do projeto, escopos e a ativação do serviço avançado do Drive **não foram conferidos**. O `doGet` serve o arquivo `FormularioBUSP` (com "BUSP" em maiúsculas); o arquivo entregue se chama `FormularioBusp.html`. No projeto, o nome precisa ser o que o `doGet` usa; a diferença pode ser só da cópia entregue (a conferir).

O `Codigo.gs` tem **quatro identificadores operacionais literais** (planilha do BUSP, cadastro central de alunos, URL da pasta raiz e planilha de períodos) e **o endereço `/exec` do painel do Financeiro**, que é de uma ferramenta da equipe. Nenhum desses valores é reproduzido neste repositório.

## Configuração no código (por nome lógico)

| Constante | O que guarda | Equivalente no padrão do repositório |
|---|---|---|
| `ID_PLANILHA_BUSP` | ID da planilha do BUSP | chave `SEGUNDA_VIA_BUSP` do `ID_INDEX` |
| `ABA_PEDIDOS`, `ABA_PERMISSOES` | `Pedidos`, `Permissoes` | — |
| `ID_PLANILHA_ALUNOS_CENTRAL` | ID do cadastro central de alunos | chave `PLANILHA_ALUNOS` |
| `ABA_ALUNOS_CENTRAL` | `Página` (**sem uso**: o código lê a primeira aba) | — |
| `COL_ALUNOS_CENTRAL_*` | posições no cadastro central: Nº USP (A), nome (B), e-mail (D), ID da pasta (E), e-mail secundário (F) | as mesmas A, B, D e E do Gerenciador de Diplomas |
| `PASTA_RAIZ_ID_BRUTO` | URL da pasta raiz dos alunos; `obterPastaRaizId_` extrai o ID | chave `PASTA_RAIZ_ALUNOS` |
| `ID_PLANILHA_PERIODOS` | ID da planilha de períodos | chave `PERIODOS` |
| `IDENTIFICACAO_PERIODOS` | `2ª via do BUSP` (texto da coluna A em `PERIODOS`) | o mesmo `identificacaoPeriodos` do card no [Painel de Solicitações](../../../../sistemas/painel-solicitacoes/src/Codigo.gs) |
| `URL_PAINEL_FINANCEIRO` | endereço `/exec` do painel do Financeiro, posto no e-mail ao Financeiro | no padrão: Script Property (URLs de ferramentas da equipe não ficam no código) |
| `EMAIL_REMETENTE` | `gradip@usp.br` (responder-para padrão) | — |
| `TIMEZONE` | `America/Sao_Paulo` | — |
| `MAX_UPLOAD_BYTES`, `EXTENSOES_PROIBIDAS` | 15 MB; as mesmas 16 extensões do painel do Financeiro e do Gerenciador de Diplomas | — |
| `TIPOS_PEDIDO` | `Roubo/Furto` e `Perda/Extravio` (Defeito é recusado) | — |
| `STATUS_*` | `Pendente de Análise`, `Aguardando Serviço Técnico de Apoio Financeiro`, `Pendente de Emissão`, `Emitido` (só os dois primeiros são gravados) | — |
| `CABECALHOS_PEDIDOS` | os mesmos 15 títulos do painel do Financeiro | — |
| `DOMINIO_PERMITIDO` | `usp.br` | — |

O comentário de abertura manda publicar com **Executar como** "Usuário que acessa o app da web" e **Quem pode acessar** "Qualquer pessoa com uma conta do Google", com o domínio conferido no código. A implantação real não foi vista ([F1](RISCOS_E_ACHADOS.md#f1)).

## Servidor (`Codigo.gs`) — 41 funções

**Chamáveis pela página** (sem `_` no fim), 5: `doGet`, `obterDadosIniciais`, `submeterPedido`, `obterInstrucoesPagamento` (devolve só o valor da taxa, sem conferir login) e `obterDadosAlunoLogado` (mantida "por compatibilidade"; a página não chama).

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet`, `include_` | serve `FormularioBUSP` como modelo; `include_` cola os três arquivos da ajuda |
| Planilha do BUSP | `obterAbaPedidos_`, `mapearCabecalhos_`, `obterColunaPedido_`, `obterOuCriarColunaPedido_`, `obterAbaPermissoes_`, `obterEmailsPorPerfil_`, `obterEmailDestinoPedidos_` | aba `Pedidos` pelo nome, colunas pelo título; na aba `Permissoes`, os e-mails do perfil `Financeiro` (colunas A–D) e o e-mail da célula F2 |
| Validação | `sanitizarTextoPlano_`, `normalizarNUsp_`, `normalizarCpf_`, `validarTipoPedido_`, `sanitizarNomeArquivo_`, `obterExtensao_`, `extrairIdDaUrl_`, `obterPastaRaizId_` | texto sem caracteres de controle e com `'` na frente de `=`, `+`, `-`, `@`; Nº USP só dígitos (até 15); CPF com 11 dígitos; tipo na lista; nome de arquivo seguro |
| Períodos | `paraTextoDataBR_`, `paraTextoHoraBR_`, `combinarDataHora_`, `formatarData_`, `anoEmBrasilia_`, `buscarLinhaPeriodo_`, `verificarPeriodo_` | lê a linha `2ª via do BUSP` da primeira aba de `PERIODOS`: Contínuo ou Sazonal com duas janelas por ano |
| Login e cadastro | `obterDadosIniciais`, `exigirUsuarioAutenticado_`, `obterEmailLogado_`, `buscarAlunoCentralPorEmail_`, `obterDadosAlunoLogado` | e-mail da sessão terminando em `@usp.br`; nome e Nº USP pelo e-mail (principal ou secundário) no cadastro central |
| Pastas | `obterAbaAlunosCentral_`, `localizarLinhaAlunoCentral_`, `validarPastaGerenciada_`, `garantirPastaAlunoCentral_`, `garantirSubpastaBUSP_`, `criarSubpastaPedido_`, `compartilharSemNotificar_` | pasta do aluno pelo Nº USP no cadastro central (cria se faltar), subpasta `BUSP`, pasta do pedido; compartilhamento sem e-mail do Google pelo serviço avançado do Drive |
| E-mail | `enviarEmailInstitucional_`, `saudacaoPorHorario_`, `enviarNotificacaoFinanceiro_` | aviso ao Financeiro de pedido de Perda/Extravio |
| Pedido | `submeterPedido` | valida, cria pasta e arquivo, grava a linha, avisa o Financeiro ([fluxo](FLUXOS_E_REGRAS.md#4-enviar-o-pedido)) |
| Taxa | `obterInstrucoesPagamento` | devolve o valor fixo da taxa, escrito no código |

Serviços do Google usados: `SpreadsheetApp`, `DriveApp`, serviço avançado `Drive` (permissões), `MailApp`, `LockService`, `Session.getActiveUser`, `HtmlService`, `Utilities`.

## Página (`FormularioBusp.html`) — 17 funções

`receberDadosIniciais`, `mostrarBloqueio`, `mostrarLoading`, `esconderLoading`, `mostrarErroGlobal`, `mostrarErroFormulario`, `esconderErroFormulario`, `mostrarTelaDefeito`, `selecionarTipo`, `carregarInstrucoesPagamento`, `exibirInstrucoesPagamento`, `voltarParaTipos`, `configurarArquivo`, `resetarZonaUpload`, `enviarPedido`, `dispararEnvio`, `exibirConfirmacao`, mais o `window.onload` e a leitura do arquivo.

Chamadas `google.script.run`: `obterDadosIniciais()` ao abrir; `obterInstrucoesPagamento()` ao escolher Perda/Extravio; `submeterPedido(dados)` ao enviar, com o anexo em base64, nome e tipo.

Os textos entram na página por `textContent`; a exceção é o valor da taxa, que vem do servidor (constante) e entra por `innerHTML`. O console do navegador recebe os dados do autopreenchimento ou o diagnóstico `erroDebug` ([F2](RISCOS_E_ACHADOS.md#f2)).

## Ajuda do aluno (três arquivos)

| Arquivo | O que tem |
|---|---|
| `AjudaAluno.html` | o conteúdo: 14 seções em 4 grupos, 14 cartões de problemas comuns, 28 perguntas frequentes e 14 termos explicados |
| `AjudaAlunoUI.html` | o comportamento: o mesmo motor da ajuda do gerenciador com o prefixo `ajudaAluno`; abre a seção do caso escolhido e, na confirmação, a do "depois de enviar" daquele caso; versão `1.0.0` no rodapé |
| `AjudaAlunoEstilos.html` | estilos próprios, cores fixas (azul `#005AA9`), quebras em 768 e 480 px |

Detalhes em [AJUDA.md](AJUDA.md).

## Interface

- Cabeçalho branco com a marca do IP, título "2ª via do BUSP", subtítulo "Serviço de Graduação — IPUSP", botão "❓ Ajuda" e a marca da USP, carregadas do servidor `datagrad` do IP (somem se não carregarem); barra azul.
- Tela de bloqueio para "Login necessário", "Formulário fechado no momento" e "Erro ao carregar", com atalho para a ajuda.
- Tela 1, "Qual é o seu caso?": três botões (Defeito no cartão; Roubo / Furto; Perda / Extravio) e "❓ Não sei qual é o meu caso".
- Tela de defeito: orientação para ir ao balcão, com local e horário escritos na página, dica da regra dos 5 minutos da catraca, passo a passo, aviso sobre cartões com sinais de mau uso, "Por que o atendimento é presencial?" (recolhível) e atalhos para os outros dois casos.
- Tela 2, formulário: nome, Nº USP, CPF, e-mail (preenchido e bloqueado), B.O. (só Roubo/Furto; clique ou arraste; PDF, JPG ou PNG), observações e "Enviar pedido". Em Perda/Extravio, a caixa "Sobre o pagamento" com a taxa e o aviso de que o Pix chega por e-mail.
- Tela 3, confirmação: texto do caso, "Protocolo: <8 caracteres>", dica para anotar e "❓ O que acontece agora?".
- Erros do envio aparecem numa faixa acima do formulário; o botão volta a funcionar.

## Limites desta leitura

Análise estática dos cinco arquivos, comparada com o código do [gerenciador](../gerenciador/INVENTARIO_LEGADO.md), do [painel do Financeiro](../painel-financeiro/INVENTARIO_LEGADO.md), do [Painel dos servidores](../../painel-servidores/README.md), do [Painel de Solicitações](../../painel-solicitacoes/README.md) e do [Gerenciador de Diplomas](../../emissao-diplomas/README.md). Não houve execução no Apps Script nem no navegador, nem acesso às planilhas, às pastas, às implantações ou ao manifesto. Nenhum teste é declarado aprovado.
