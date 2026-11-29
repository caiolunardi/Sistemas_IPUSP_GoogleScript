# Inventário técnico e proveniência — Gerenciador do BUSP

## Fontes recebidas

Material entregue pelo responsável em 29/11/2026 como o código do `GRADIP · Gerenciador BUSP · PRODUÇÃO`. O projeto no editor do Google, o `scriptId`, a versão servida no `/exec` e o manifesto **não foram confrontados**; não se afirma que este é exatamente o código publicado.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue | Publicação |
|---|---:|---|---|
| `Código.gs` (entregue como `Código.gs.txt`) | 577 | `e98c0237b37f8cd98cb41232fbad69274228bdf2703bce40caf226a74348ea83` | **não versionar sem sanitizar** |
| `GerenciadorBUSP.html` | 950 | `f0975490ea23c2ef93f3ab1ec8269c9f77c594486c488755a0fbd0ac4a9ed765` | idem (não tem ID, mas acompanha o `.gs`) |
| `BUSPAjuda.html` | 749 | `2711c06d54ae6dd41f799bf1e25b7d34c92a34103c420acafe60eae14e1355f7` | idem |
| `BUSPAjudaUI.html` | 377 | `3931d5a9831f5746ead447c116de1ea48d8c7bdd61469da0aed115e205348986` | idem |
| `BUSPAjudaEstilos.html` | 778 | `32778651c49a45b12f7755c87c384ae67a2de197034b5f044aad19514f348dce` | idem |

Os hashes identificam só os arquivos entregues; não provam implantação. O `appsscript.json` não veio: fuso horário do projeto e escopos declarados **não foram conferidos**.

O `Código.gs` tem **um identificador operacional literal** (a planilha do BUSP). Seu valor não é reproduzido neste repositório.

## Configuração no código (por nome lógico)

| Constante | O que guarda | Equivalente no padrão do repositório |
|---|---|---|
| `ID_PLANILHA_BUSP` | ID da planilha do BUSP (a mesma do painel do Financeiro e do formulário) | chave `SEGUNDA_VIA_BUSP` do `ID_INDEX` |
| `ABA_PEDIDOS` | `Pedidos` | — |
| `TIMEZONE` | `America/Sao_Paulo` (só na formatação das datas e carimbos) | — |
| `STATUS_PENDENTE_ANALISE`, `STATUS_AGUARDANDO_FINANCEIRO`, `STATUS_PENDENTE_EMISSAO`, `STATUS_EMITIDO`, `STATUS_CANCELADO` | os cinco status ([modelo de dados](../MODELO_DE_DADOS.md#valores-da-coluna-status)) | — |
| `STATUS_ACIONAVEIS` | `Pendente de Análise` e `Pendente de Emissão`: os dois de onde se pode marcar como emitido | — |
| `CABECALHOS_PEDIDOS` | 17 títulos: os 15 do painel do Financeiro mais `Aviso Retirada Enviado` e `Data Cancelamento/Responsável` | — |
| `EMAIL_REMETENTE` | `gradip@usp.br` (usado como responder-para) | — |

O comentário de abertura registra a implantação pretendida: **Executar como** "Eu" (a conta institucional `gradip@usp.br`) e **Quem pode acessar** "Qualquer pessoa com uma conta do Google", "sem checagem extra de perfil no código", porque o acesso "de fato é uma questão de quem tem o link". A implantação real não foi vista.

## Servidor (`Código.gs`) — 25 funções

**Chamáveis pela página** (sem `_` no fim), 12: `doGet`, as seis listas, os dois contadores, `cancelarPedido`, `marcarComoEmitido` e `avisarDisponibilidadeRetirada`. **Nenhuma confere quem está chamando** ([G1](RISCOS_E_ACHADOS.md#g1)).

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet`, `include_` | serve `GerenciadorBUSP` como modelo; `include_` cola os três arquivos da Central de Ajuda |
| Planilha | `obterAbaPedidos_`, `mapearCabecalhos_`, `obterColunaPedido_`, `obterColunaOpcionalPedido_`, `obterOuCriarColunaPedido_` | abrem a aba `Pedidos` pelo nome e acham colunas pelo título da linha 1; a versão "obrigatória" lança erro com o título que falta; a última **cria** a coluna no fim da aba se ela não existir |
| Formatação e validação | `formatarDataSeValida_`, `validarFormatoUuid_` | data `dd/MM/yyyy HH:mm` só quando a célula é `Date`; `ID` no formato UUID |
| Listas | `lerPedidosPorStatus_`, `obterPedidosPendenteAnalise`, `obterPedidosAguardandoFinanceiro`, `obterPedidosPendenteEmissao`, `obterPedidosEmitidosAguardandoAviso`, `obterPedidosEmitidosAvisados`, `obterPedidosCancelados` | filtram pelo `Status` exato e, nas duas de aviso, pela coluna do aviso ([fluxo](FLUXOS_E_REGRAS.md#2-as-seis-listas)) |
| Contadores | `obterContadorPendentes`, `obterContadoresDetalhados` | mantidos "por compatibilidade"; a página não chama e o Painel dos servidores conta lendo a planilha por conta própria |
| Ações | `cancelarPedido`, `marcarComoEmitido`, `avisarDisponibilidadeRetirada` | mudam o pedido com a trava do script ([fluxos](FLUXOS_E_REGRAS.md)) |
| E-mail | `saudacaoPorHorario_`, `enviarEmailInstitucional_`, `enviarEmailEmissaoConcluida_`, `enviarEmailAvisoRetirada_` | `MailApp.sendEmail` com nome "Serviço de Graduação — IPUSP" e responder-para `gradip@usp.br` |

Serviços do Google usados: `SpreadsheetApp`, `MailApp`, `LockService` (trava do script), `Session.getActiveUser`, `HtmlService`, `Utilities`. O gerenciador **não usa o Drive**: só mostra os links gravados pelas outras peças.

## Página (`GerenciadorBUSP.html`) — 14 funções

`trocarAba`, `carregarAba`, `renderizarLista`, `abrirModal`, `configurarLink`, `fecharModal`, `marcarEmitidoAtual`, `executarCancelamento`, `excluirPedidoAtual`, `dispararAvisoRetirada`, `dispararAvisoRetiradaModal`, `mostrarLoading`, `esconderLoading`, `mostrarErro`, mais o `window.onload`.

Chamadas `google.script.run`: a função de lista da aba aberta (a primeira vez que a aba é aberta; depois a lista fica guardada no navegador, em `cachePorAba`), `marcarComoEmitido(id, avisarPorEmail)`, `cancelarPedido(id, motivo)` e `avisarDisponibilidadeRetirada(id, reenviar)`.

Os textos vindos da planilha entram na página por `textContent`, o que evita injeção de código pelo nome ou pelas observações. Os três links (anexo do aluno, Recibo, Recolhimento) vão direto para o `href`, sem conferir se são endereços `https://`.

## Central de Ajuda (três arquivos)

| Arquivo | O que tem |
|---|---|
| `BUSPAjuda.html` | o conteúdo: 25 seções em 6 grupos, 16 cartões de problemas comuns, 32 perguntas frequentes e 20 termos de glossário |
| `BUSPAjudaUI.html` | o comportamento: abrir, fechar, navegar, busca sem acento, perguntas que abrem e fecham, `Esc`, foco preso e devolvido, rolagem da página bloqueada; versão `1.0.0` no rodapé |
| `BUSPAjudaEstilos.html` | estilos próprios com prefixo `buspAjuda`, cores fixas (azul `#005AA9`), quebras em 768 e 390 px, camada acima de tudo (`z-index` 11000) |

A ajuda é estática: não chama o servidor. Detalhes e divergências em [AJUDA.md](AJUDA.md).

## Interface

- Cabeçalho branco com a marca do IP (à esquerda), título "Gerenciador de BUSP", subtítulo "Serviço de Graduação — IPUSP", botão "❓ Ajuda" e a marca da USP (à direita), com as marcas carregadas do servidor `datagrad` do IP; barra azul.
- Cartão de resumo com o título e o subtítulo da lista aberta, um botão "?" que abre a ajuda daquela lista e o contador da lista aberta.
- Seis abas ([README](README.md#para-que-serve)). Cada cartão mostra nome, tipo, Nº USP e data do pedido, e um selo ("Analisar", "Aguardando", "Pronto p/ emitir", "Aguardando aviso", "Avisado", "Cancelado"). Na análise, o cartão tem "🗑️ Excluir"; nas duas abas de aviso, "📧 Avisar aluno" ou "🔁 Reenviar".
- Janela do pedido: nome, tipo, Nº USP, CPF, data do pedido, links "📎 Ver anexo do aluno", "📄 Ver recibo" e "📄 Ver recolhimento" (quando há), observações, carimbos de emissão, de aviso e de cancelamento conforme a aba; caixa "Avisar aluno por e-mail" (marcada) e os botões "✅ Marcar como emitido", "🗑️ Excluir solicitação" e "📧 Avisar aluno"/"🔁 Reenviar aviso", conforme a aba; três atalhos para a ajuda.
- Confirmações por janelas nativas do navegador (`confirm`, `prompt`, `alert`); camada "Processando..." durante as chamadas.
- O `ID` do pedido (e o protocolo de 8 caracteres que o aluno recebe) **não aparece** em lugar nenhum ([G10](RISCOS_E_ACHADOS.md#g10)).

## Limites desta leitura

Análise estática dos cinco arquivos, comparada com o código do [formulário](../formulario/INVENTARIO_LEGADO.md), do [painel do Financeiro](../painel-financeiro/INVENTARIO_LEGADO.md) e do [Painel dos servidores](../../painel-servidores/README.md). Não houve execução no Apps Script nem no navegador, nem acesso às planilhas, às implantações ou ao manifesto. Nenhum teste é declarado aprovado.
