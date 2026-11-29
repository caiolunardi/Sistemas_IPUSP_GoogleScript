# Painel do Financeiro do BUSP

**Estado (29/11/2026):** em uso pelo Serviço Técnico de Apoio Financeiro, segundo o responsável. Documentado a partir de dois arquivos entregues por ele nesta data, `Codigo.gs` (536 linhas) e `DashboardFinanceiro.html` (749 linhas); proveniência e hashes no [inventário](INVENTARIO_LEGADO.md). **O código não entrou no Git:** tem três IDs operacionais escritos direto nele. A versão publicada no `/exec`, o manifesto (`appsscript.json`) e o nome do projeto no Google **não foram conferidos**.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP. A tela continua no estilo antigo (cabeçalho IPUSP/USP, barra azul, cores fixas, sem tema Sistema/Claro/Escuro e sem Central de Ajuda), e isso está registrado como estado, não como pendência.

## Para que serve

É a página do Serviço Técnico de Apoio Financeiro (chamado no código de "Financeiro" e, pela equipe, de contabilidade) no meio do processo da [2ª via do BUSP](../README.md). Quando o aluno pede a 2ª via por Perda/Extravio, o formulário grava o pedido com o status `Aguardando Serviço Técnico de Apoio Financeiro` e manda um e-mail ao Financeiro com o link deste painel. A pessoa do Financeiro gera o QR Code/código Pix da taxa e o manda ao aluno **fora do sistema**. Depois do pagamento, abre este painel e anexa dois arquivos ao pedido: o **Recibo** e o **Recolhimento**. Ao confirmar, o painel:

1. guarda os dois arquivos na pasta do pedido no Drive;
2. manda ao aluno um e-mail com os dois arquivos anexados, dizendo que o pedido está em emissão;
3. grava na planilha os links dos arquivos, a data da confirmação e o status `Pendente de Emissão`, que leva o pedido para a equipe do Serviço de Graduação emitir o cartão.

É um link fixo, o mesmo para todos os pedidos. Quem entra é conferido no servidor, a cada chamada, pela aba `Permissoes` da planilha do BUSP.

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Lista de pedidos pendentes e aba "Já processados" | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md)) |
| Autorização no servidor (login `@usp.br` + perfil `Financeiro` na aba `Permissoes`) | **descrito pelo código**; layout real da aba não conferido |
| Confirmação com Recibo e Recolhimento, e-mail ao aluno | **descrito pelo código**; ordem das gravações tem riscos ([R1–R5](RISCOS_E_ACHADOS.md)) |
| IDs pelo `ID_INDEX`, Script Property `AMBIENTE`, cópia de homologação | **não existem**: três IDs literais no código |
| Registro de quem confirmou (auditoria) | **não existe** ([R10](RISCOS_E_ACHADOS.md#r10)) |
| Testes automatizados | **não existem** |
| Identidade visual GRADIP, tema e Central de Ajuda | **fora do escopo** por decisão de 29/11/2026 |
| Formulário dos alunos e gerenciador da equipe | **documentados** em [formulario/](../formulario/README.md) e [gerenciador/](../gerenciador/README.md); contratos entre as peças em [CONTRATOS_ENTRE_AS_PECAS.md](../CONTRATOS_ENTRE_AS_PECAS.md) |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, funções do servidor e da página, constantes e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, autorizar, listar, confirmar: passo a passo, ordem das gravações e o que acontece em cada erro |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 17 achados da leitura do código, com cenário, efeito e correção sugerida (nada corrigido) |
| [DADOS_E_SEGURANCA.md](DADOS_E_SEGURANCA.md) | dados tratados, recursos, modelo do Web App, permissões e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | configuração atual, como dar acesso, como destravar um pedido e problemas comuns |
| [AJUDA.md](AJUDA.md) | guia de uso para quem trabalha no Financeiro, em linguagem de quem usa |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado (só leitura do código) e roteiro de testes para uma cópia |
| [../MODELO_DE_DADOS.md](../MODELO_DE_DADOS.md) | planilha do BUSP, abas `Pedidos` e `Permissoes`, pastas |
| [../FLUXO_COMPLETO.md](../FLUXO_COMPLETO.md) | o caminho de cada caso pelas três peças, com todos os e-mails |

## Versões

| Data | Versão | O que entrou |
|---|---|---|
| 29/11/2026 | código em uso, sem número de versão | Documentação a partir dos arquivos entregues pelo responsável. Nada foi alterado no Google. |
