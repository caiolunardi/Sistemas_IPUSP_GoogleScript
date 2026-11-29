# Gerenciador de Trancamento Total de Matrícula

**Estado (29/11/2026):** em uso a **v1.0**, confirmada nesta data pelos arquivos que o responsável entregou ([inventário](INVENTARIO_LEGADO.md)). A **v1.1** está no repositório desde 15/10/2026, em [`sistemas/trancamento-total/gerenciador/`](../../../../sistemas/trancamento-total/gerenciador/README.md), e **nunca foi homologada nem implantada**. O que muda de uma para a outra e como atualizar: [produção × repositório](../PRODUCAO_X_REPOSITORIO.md#gerenciador-v10--v11).

O projeto no Google é o `GRADIP · Gerenciador de Trancamento Total de Matricula · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)). O código da v1.0 tem o ID da planilha de respostas escrito nele e por isso **não entrou no Git**; só os hashes estão no inventário.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP.

## Para que serve

É a peça da equipe do [Trancamento Total](../README.md). O Serviço de Graduação vê os pedidos feitos no formulário dos alunos, conclui cada um e avisa o aluno por e-mail. O card do [Painel de Sistemas](../../painel-servidores/README.md) leva a ele (chave `GERENCIADOR_TRANCAMENTO_TOTAL`), mas, com a implantação "Somente eu", só a conta institucional consegue abrir.

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Pendentes, concluídos, busca no histórico e relatórios | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md)) |
| Concluir, reabrir e avisar o aluno, com conferência de versão | **descrito pelo código**; na v1.0, a versão só sobe depois do e-mail ([G3](RISCOS_E_ACHADOS.md#g3)) |
| E-mail ao aluno | um texto só, "matrícula trancada", mesmo sem concluir ([G6](RISCOS_E_ACHADOS.md#g6)) |
| Conferência de quem acessa | **não existe** no código; depende da opção "Somente eu" da implantação ([G1](RISCOS_E_ACHADOS.md#g1)) |
| Registro ID e versão | criados pela página ao abrir, regravando todas as linhas ([G2](RISCOS_E_ACHADOS.md#g2)) |
| IDs pelo `ID_INDEX` | só na v1.1; sem `AMBIENTE` ([G7](RISCOS_E_ACHADOS.md#g7)) |
| Central de Ajuda, tema GRADIP | **não existem**; fora do escopo por decisão de 29/11/2026 |
| Testes automatizados | só da v1.1: [`testes/testar_backend.js`](../../../../sistemas/trancamento-total/gerenciador/testes/testar_backend.js), 19 casos |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, constantes, colunas, funções e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, listas, janela do pedido, salvar, e-mail, relatórios e o que é gravado, com as diferenças da v1.1 |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 13 achados, com o que a v1.1 corrige |
| [DADOS_E_SEGURANCA_GERENCIADOR.md](../DADOS_E_SEGURANCA_GERENCIADOR.md) | dados tratados, recursos, Web App e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | configuração, problemas comuns e correções na planilha |
| [AJUDA.md](AJUDA.md) | guia de uso para a equipe |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado e roteiro para uma cópia da v1.1 |
| [Dados fictícios](../dados-ficticios/README.md) | CSV para a cópia da planilha de respostas |

## Versões

| Versão | Situação | O que muda |
|---|---|---|
| v1.0 | **em uso** (confirmada em 29/11/2026) | ID da planilha no código |
| v1.1 | no repositório (15/10/2026), não implantada | ID pelo `ID_INDEX`, versão antes do e-mail, linha procurada de novo depois do envio, reserva com data, reabrir limpa a data de conclusão, e-mail validado, mensagens claras, nomes fora do registro de execuções. Interface igual |
