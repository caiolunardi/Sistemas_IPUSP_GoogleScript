# Gerenciador do BUSP

**Estado (29/11/2026):** em uso pela equipe do Serviço de Graduação, segundo o responsável, no projeto `GRADIP · Gerenciador BUSP · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)). Documentado a partir de cinco arquivos entregues por ele nesta data; proveniência e hashes no [inventário](INVENTARIO_LEGADO.md). **O código não entrou no Git:** tem o ID da planilha do BUSP escrito direto nele. A versão publicada no `/exec` e o manifesto (`appsscript.json`) **não foram conferidos**.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP. O gerenciador já tem uma Central de Ajuda própria (versão 1.0.0), mas não usa o tema GRADIP nem o seletor Sistema/Claro/Escuro. Isso está registrado como estado, não como pendência.

## Para que serve

É a terceira peça da [2ª via do BUSP](../README.md), a ferramenta da equipe. Ela mostra os pedidos em seis listas e permite três ações:

1. **Marcar como emitido**, depois que a equipe emitiu a 2ª via no Júpiter. Pode mandar ao aluno o e-mail "Emissão concluída".
2. **Cancelar** (o botão se chama "Excluir") um pedido de Roubo/Furto que ainda está em análise. A linha nunca é apagada.
3. **Avisar a retirada**, quando o cartão chega ao Instituto, com o e-mail "Disponível para retirada". Dá para reenviar.

O gerenciador **não emite o cartão**: a emissão acontece no Júpiter, fora do sistema.

| Lista na tela | Status gravado na planilha | Ação |
|---|---|---|
| Pendente de análise | `Pendente de Análise` (Roubo/Furto e pedidos antigos de Defeito) | marcar como emitido ou cancelar |
| Aguardando financeiro | `Aguardando Serviço Técnico de Apoio Financeiro` (Perda/Extravio) | só consulta |
| Pendente de emissão | `Pendente de Emissão` (Perda/Extravio já confirmado pelo Financeiro) | marcar como emitido |
| Aguardando aviso | `Emitido`, sem aviso de retirada | avisar o aluno |
| Avisados | `Emitido`, com aviso de retirada | reenviar o aviso |
| Cancelados | `Cancelado` | só consulta |

"Aguardando aviso" e "Avisados" não são status: os dois são o mesmo `Emitido`, separados pela coluna `Aviso Retirada Enviado`.

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Seis listas, marcar como emitido, cancelar, avisar e reenviar | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md)) |
| Autorização no servidor | **não existe**: qualquer pessoa com o link e uma conta Google lista os pedidos e age sobre eles ([G1](RISCOS_E_ACHADOS.md#g1)) |
| Carimbo de quem emitiu e de quem cancelou | **existe** na própria linha; o aviso de retirada não registra quem enviou ([G6](RISCOS_E_ACHADOS.md#g6)) |
| Central de Ajuda 1.0.0 | **existe** no código; descrita em [AJUDA.md](AJUDA.md), com as divergências em relação ao código e ao padrão do repositório |
| IDs pelo `ID_INDEX`, Script Property `AMBIENTE`, cópia de homologação | **não existem**: um ID literal ([G11](RISCOS_E_ACHADOS.md#g11)) |
| Lista de acesso `GERENCIADOR_BUSP` na `PERMISSOES_DE_ACESSO` | **prevista** na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google); o código não a lê |
| Testes automatizados | **não existem** |
| Identidade visual GRADIP e tema | **fora do escopo** por decisão de 29/11/2026 |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, funções do servidor e da página, constantes e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, listar, emitir, cancelar, avisar: passo a passo, o que é gravado e o que acontece em cada erro |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 14 achados da leitura do código, com cenário, efeito e correção possível (nada corrigido) |
| [DADOS_E_SEGURANCA.md](DADOS_E_SEGURANCA.md) | dados tratados, recursos, modelo do Web App, acesso e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | configuração atual, problemas comuns e como destravar um aviso |
| [AJUDA.md](AJUDA.md) | a Central de Ajuda que já existe: estrutura, cobertura e onde ela não bate com o código |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado (só leitura do código) e roteiro de testes para uma cópia |
| [../FLUXO_COMPLETO.md](../FLUXO_COMPLETO.md) | o caminho de cada tipo de pedido pelas três peças, com todos os e-mails |

## Versões

| Data | Versão | O que entrou |
|---|---|---|
| 24/09/2026 | código em uso, sem número de versão (a data é a das correções listadas no cabeçalho do código) | Cancelamento em "Pendente de análise"; contador da aba aberta; aviso na tela quando o e-mail de emissão falha. A Central de Ajuda declara a versão 1.0.0, sem data. |
| 29/11/2026 | o mesmo código | Documentação a partir dos arquivos entregues pelo responsável. Nada foi alterado no Google. |
