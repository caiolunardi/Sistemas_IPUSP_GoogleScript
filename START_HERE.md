# Comece aqui — GRADIP / Sistemas IPUSP

**Esta é a porta de entrada de navegação, não um STATUS geral e nem autorização para executar ações.**

## Quando uma IA recebe uma tarefa sem conhecer a conversa anterior

1. Leia [AGENTS.md](AGENTS.md) e [CLAUDE.md](CLAUDE.md): regras obrigatórias de autorização, segurança e alteração.
2. Localize a responsabilidade solicitada no **catálogo oficial** [docs/SISTEMAS.md](docs/SISTEMAS.md). Este arquivo não replica versões ou situações de implantação.
3. Leia a documentação específica em [docs/sistemas/](docs/sistemas/README.md) e a fonte correspondente em `sistemas/`, **se incorporada ao repositório**. Confirme qual projeto Apps Script é afetado.
4. Confira branch/HEAD, PRs, CI, código e registros de homologação/implantação. Um commit no Git **não** implica mudança no editor do Google nem na versão `/exec`.
5. Se o assunto cruzar sistemas, consulte o [mapa de contratos e chaves](docs/ARQUITETURA_GERAL.md) e o [guia de continuidade](docs/arquitetura/GUIA_DE_CONTINUIDADE_E_LEGADO.md). Identifique quem lê, quem grava e a responsabilidade por cada contrato.
6. Use o [contexto geral](docs/contexto/README.md) e a [continuidade](docs/contexto/CONTINUIDADE.md) para executar o mandato e deixar evidências para a próxima IA.

## Atalhos por nome ou atividade — somente ponteiros

| Tarefa ou nome informal | Documentação original |
| --- | --- |
| Estrutura Curricular, importação Júpiter, preparação da grade | [Estrutura Curricular](docs/sistemas/estrutura-curricular/README.md); contexto local, em adoção: [AGENTS da Estrutura](sistemas/estrutura-curricular/AGENTS.md) |
| Grade horária pública dos alunos | [Grade Horária visual](docs/sistemas/grade-horaria-visual/README.md) |
| Formulários de Exclusão e Trancamento | [Sistemas dos alunos](docs/SISTEMAS.md#alunos) |
| Painel interno e regras/períodos de solicitação | [Painel dos servidores](docs/sistemas/painel-servidores/README.md) |
| Busca de pessoas, cadastro de alunos/docentes/servidores | [Gerenciador de Pessoas](docs/sistemas/busca-alunos/README.md) |
| Habilitações | [Gerenciador de Habilitações](docs/sistemas/abertura-habilitacoes/README.md) (equipe); [formulário dos alunos](docs/sistemas/abertura-habilitacoes/formulario/README.md) (Web App que substituiu o Google Forms original) |
| Validação e proteção da planilha das secretarias | [Planilha das secretarias](docs/sistemas/planilha-grade-secretarias/README.md) |
| Diplomas e colação (equipe) | [Gerenciador de Colação de Grau e Diplomas](docs/sistemas/emissao-diplomas/README.md) |
| Formulário de colação (alunos) | [Inventário do formulário e fronteira de anexos](docs/sistemas/pedido-colacao-grau/README.md); legado não versionado; fonte 2.0 em `sistemas/pedido-colacao-grau/src/` (em PR, não implantada) |
| 2ª via do BUSP (formulário, painel do Financeiro/contabilidade, gerenciador) | [2ª via do BUSP](docs/sistemas/segunda-via-busp/README.md): documentação das três peças e do [fluxo completo](docs/sistemas/segunda-via-busp/FLUXO_COMPLETO.md); código de nenhuma das três peças no Git |
| Matrícula dos Intercambistas (formulário e gerenciador) | [Matrícula dos Intercambistas](docs/sistemas/matricula-intercambistas/README.md): documentação das duas peças e do [modelo de dados](docs/sistemas/matricula-intercambistas/MODELO_DE_DADOS.md); código de nenhuma das duas no Git |
| Trancamento Total (formulário e gerenciador) | [Trancamento Total](docs/sistemas/trancamento-total/README.md) e [gerenciador](docs/sistemas/trancamento-total/gerenciador/README.md); versões em uso × repositório em [produção × repositório](docs/sistemas/trancamento-total/PRODUCAO_X_REPOSITORIO.md); a v1.0 do gerenciador em uso não está no Git |
| Módulos ainda não incorporados | [Limites do acervo](docs/ARQUITETURA_GERAL.md#6-limites-conhecidos); conferir PRs/documentos autorizados antes de assumir código na main |

**Desambiguação:** nomes de processos acadêmicos podem corresponder a formulário, gerenciador e/ou script vinculado a planilha, com implantações independentes. Não escolher o primeiro caminho encontrado sem identificar o componente.

## Fronteiras

Cada Web App é um projeto Google Apps Script independente. A integração ocorre por planilhas, chaves `ID_INDEX` e links; a camada visual comum está em [shared/](shared/). Não há autorização para unificar backends.

Repositório **público**: nunca publicar dados reais de estudantes/servidores, IDs internos, URLs de ferramentas internas, segredos, valores de Script Properties ou logs privados. Leia a [política de publicação](docs/seguranca/REPOSITORIO_PUBLICO.md) e o [fluxo de mudanças](docs/governanca/FLUXO_DE_MUDANCAS.md).

**Adoção de contexto:** a estrutura geral está preparada. Estrutura Curricular: contexto local adotado (`ADOTADO`), a partir do [AGENTS da Estrutura](sistemas/estrutura-curricular/AGENTS.md); demais aplicativos ainda sem contexto local. O acervo anterior ao contexto fica congelado como histórico desde 04/11/2026. Cada aplicativo manterá STATUS e histórico próprios. Esta entrada não duplica nenhum estado vigente.
