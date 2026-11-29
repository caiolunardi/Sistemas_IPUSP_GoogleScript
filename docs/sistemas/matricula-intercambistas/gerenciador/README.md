# Gerenciador de Matrícula dos Intercambistas

**Estado (29/11/2026):** em uso, segundo o responsável. Documentado a partir de dois arquivos entregues por ele nesta data; proveniência e hashes no [inventário](INVENTARIO_LEGADO.md). **O código não entrou no Git:** tem o ID da planilha escrito direto nele. O projeto no Google é o `GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO`, registrado em 26/10/2026 na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google); se os arquivos entregues são o que ele serve no `/exec`, e as opções "Executar como" e "Quem pode acessar", **não foram conferidos**.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP.

## Para que serve

É a peça da equipe da [Matrícula dos Intercambistas](../README.md), aberta pelo card do [Painel de Sistemas](../../painel-servidores/README.md). O Serviço de Graduação vê os pedidos de inclusão e de exclusão de disciplinas feitos no [formulário](../formulario/README.md), um card por aluno, e decide cada disciplina: incluída (ou excluída) ou não, com o motivo. A decisão vai para a planilha dos pedidos e para o aluno, num e-mail em português e inglês.

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Listas de pendentes de inclusão e de exclusão, e concluídos com busca | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md)) |
| Decisão por disciplina e e-mail de resultado | **descrito pelo código**; o servidor confia no que a página manda ([G2](RISCOS_E_ACHADOS.md#g2)) |
| Conferência de quem acessa | **não existe** no código: a aba `GERENCIADOR_INTERCAMBISTAS` de `PERMISSOES_DE_ACESSO` não é lida; depende da implantação, não vista ([G1](RISCOS_E_ACHADOS.md#g1)) |
| Registro de quem decidiu e de se o e-mail saiu | **não existe** ([G5](RISCOS_E_ACHADOS.md#g5)) |
| IDs pelo `ID_INDEX`, Script Property `AMBIENTE`, cópia de homologação | **não existem** ([G9](RISCOS_E_ACHADOS.md#g9)) |
| Central de Ajuda, tema GRADIP | **não existem**; fora do escopo por decisão de 29/11/2026 |
| Testes automatizados | **não existem** |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, constantes, funções e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, listas, decisão, concluídos, e-mail de resultado e o que é gravado |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 9 achados com cenário, efeito e correção sugerida (nada corrigido) |
| [DADOS_E_SEGURANCA.md](DADOS_E_SEGURANCA.md) | dados tratados, recursos, Web App e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | planilha e problemas comuns |
| [AJUDA.md](AJUDA.md) | guia de uso para a equipe |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado e roteiro para uma cópia |

## Versões

| Data | Versão | O que entrou |
|---|---|---|
| 29/11/2026 | código em uso, sem número de versão | Documentação a partir dos arquivos entregues pelo responsável. Nada foi alterado no Google. |
