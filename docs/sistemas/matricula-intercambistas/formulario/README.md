# Formulário de Matrícula dos Intercambistas

**Estado (29/11/2026):** em uso, segundo o responsável. Documentado a partir de dois arquivos entregues por ele nesta data; proveniência e hashes no [inventário](INVENTARIO_LEGADO.md). **O código não entrou no Git:** tem dois IDs operacionais escritos direto nele. A versão publicada no `/exec`, o manifesto, a opção "Executar como" e o nome do projeto no Google **não foram conferidos**.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP.

## Para que serve

É a peça dos alunos da [Matrícula dos Intercambistas](../README.md). O estudante intercambista pede a **inclusão** ou a **exclusão** de disciplinas, cada uma com o próprio prazo em `PERIODOS`. Cada disciplina vira uma linha `Pendente` na planilha dos pedidos, todas com o mesmo protocolo, e o aluno recebe uma confirmação por e-mail em português e inglês. A equipe trata os pedidos no [gerenciador](../gerenciador/README.md).

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Períodos independentes de inclusão e exclusão | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md#2-períodos)); falha aberto ([F4](RISCOS_E_ACHADOS.md#f4)) |
| Gravação do pedido e e-mail de confirmação | **descrito pelo código** |
| Conferência de login e de domínio | **não existe**: o e-mail do pedido é o digitado ([F1](RISCOS_E_ACHADOS.md#f1)) e qualquer e-mail pode ser consultado ([F2](RISCOS_E_ACHADOS.md#f2)) |
| "Executar como" da implantação | **a conferir**: o comentário fala em "usuário que acessa" ([F3](RISCOS_E_ACHADOS.md#f3)) |
| IDs pelo `ID_INDEX`, Script Property `AMBIENTE`, cópia de homologação | **não existem** ([F8](RISCOS_E_ACHADOS.md#f8)) |
| Central de Ajuda, versão em inglês da tela, tema GRADIP | **não existem**; fora do escopo por decisão de 29/11/2026 |
| Testes automatizados | **não existem** |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, constantes, funções e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, períodos, disciplinas já pedidas, envio, e-mail e linha gravada |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 12 achados com cenário, efeito e correção sugerida (nada corrigido) |
| [DADOS_E_SEGURANCA.md](DADOS_E_SEGURANCA.md) | dados tratados, recursos, Web App e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | períodos, planilha e problemas comuns |
| [AJUDA.md](AJUDA.md) | guia de uso para o aluno |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado e roteiro para uma cópia |

## Versões

| Data | Versão | O que entrou |
|---|---|---|
| 29/11/2026 | código em uso, sem número de versão | Documentação a partir dos arquivos entregues pelo responsável. Os comentários do código registram duas correções sem data na leitura dos períodos (tipo sem acento e datas gravadas como data pelo Painel dos servidores). Nada foi alterado no Google. |
