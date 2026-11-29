# Catálogo de sistemas — GRADIP / IPUSP

Este catálogo apresenta os sistemas incorporados ao repositório e separa **documentação**, **fonte versionada** e **estado de implantação**. A versão implantada de cada sistema é a que está publicada no Google; o Git não a atualiza sozinho. Estado conferido em 20/10/2026 (Gerenciador de Abertura de Habilitações em 21/10/2026).

## Alunos

| Sistema | Finalidade | Documentação | Fonte no Git | Estado documentado |
|---|---|---|---|---|
| Painel de Solicitações | entrada para os formulários acadêmicos, contagem de créditos, grade horária e atendimento online | [docs](sistemas/painel-solicitacoes/README.md) | [fonte v1.5](../sistemas/painel-solicitacoes/README.md) | v1.3/v1.4 implantadas em 15/10/2026; v1.5 (Atendimento online pelo WhatsApp) ainda não implantada |
| Grade Horária visual | grade do curso por semestre, grades anteriores e PDF | [docs](sistemas/grade-horaria-visual/README.md) | [fonte v2.1](../sistemas/grade-horaria-visual/README.md) | verificada localmente; homologação no `/exec` pendente |
| Exclusão de Disciplinas | pedido de exclusão de disciplinas do semestre | [docs](sistemas/exclusao-disciplinas/README.md) | [formulário v1.2](../sistemas/exclusao-disciplinas/README.md) | verificado localmente; homologação pendente; gerenciador da equipe fora do repositório |
| Trancamento Parcial de Matrícula | pedido de trancamento de disciplinas específicas | [docs](sistemas/trancamento-parcial/README.md) | [formulário v1.2](../sistemas/trancamento-parcial/README.md) | verificado localmente; homologação pendente; gerenciador da equipe fora do repositório |
| Trancamento Total de Matrícula | pedido de trancamento total | [docs](sistemas/trancamento-total/README.md) | [formulário v1.3](../sistemas/trancamento-total/README.md) | verificado localmente; em produção a v1.2 (29/11/2026); v1.3 não implantada |
| Abertura de Habilitação | pedido de abertura do Bacharelado e/ou da Licenciatura em Psicologia | [docs](sistemas/abertura-habilitacoes/formulario/README.md) | [formulário v2.0](../sistemas/abertura-habilitacoes/formulario/README.md) | Web App próprio (substituiu o Google Forms original, cujos registros continuam na mesma planilha); v2.0 **implantada em 05/11/2026** no lugar da v1.0 (que estava fora do repositório) |
| 2ª via do BUSP | pedido de 2ª via do cartão BUSP por roubo/furto (com B.O.) ou perda/extravio; o caso de defeito é orientado para o balcão | [docs](sistemas/segunda-via-busp/formulario/README.md) | **fora do Git** (quatro IDs literais e o `/exec` do painel do Financeiro; cinco arquivos entregues em 29/11/2026) | em uso, segundo o responsável; "Executar como" a conferir ([F1](sistemas/segunda-via-busp/formulario/RISCOS_E_ACHADOS.md#f1)); sem mudança de visual por decisão de 29/11/2026. Processo completo em [2ª via do BUSP](sistemas/segunda-via-busp/README.md) |
| Matrícula dos Intercambistas | pedido de inclusão ou de exclusão de disciplinas pelos estudantes intercambistas, com prazos separados | [docs](sistemas/matricula-intercambistas/formulario/README.md) | **fora do Git** (dois IDs literais; dois arquivos entregues em 29/11/2026) | em uso, segundo o responsável; **sem conferência de login** ([F1](sistemas/matricula-intercambistas/formulario/RISCOS_E_ACHADOS.md#f1)) e "Executar como" a conferir ([F3](sistemas/matricula-intercambistas/formulario/RISCOS_E_ACHADOS.md#f3)); sem mudança de visual por decisão de 29/11/2026. Processo completo em [Matrícula dos Intercambistas](sistemas/matricula-intercambistas/README.md) |
| Pedido de Colação de Grau | entrada de solicitações de colação e documentos; mesmo nº USP pode ter colações distintas | [inventário do legado](sistemas/pedido-colacao-grau/README.md) | [entrada e fonte 2.0](../sistemas/pedido-colacao-grau/README.md) — **2.0 em PR** | Legado (dois arquivos privados de 06/11/2026) segue fora do Git e em uso. 2.0.0 em PR: recebimento com protocolo persistido, idempotência, `PEDIDOS_COLACAO`, "Meus pedidos" e recibo; **não homologada nem implantada**; 2.1.0 em PR empilhado: tema GRADIP e Central de Ajuda (PR 7); integração com o Gerenciador de Diplomas no PR 4, reutilização de anexos no PR 6 |

## Equipe do Serviço de Graduação

| Sistema | Finalidade | Documentação | Fonte no Git | Estado documentado |
|---|---|---|---|---|
| Painel de Sistemas (servidores) | entrada para os sistemas internos, avisos de pendência, períodos dos formulários e Regras Curriculares | [docs](sistemas/painel-servidores/README.md) | [fonte](../sistemas/painel-servidores/README.md) | 1.4: planilhas pelo `ID_INDEX`, sem IDs no código (implantação pendente); 1.3: auditoria de acessos, navegação e alterações ([modelo](auditoria/README.md)), publicada no `/exec` em 20/10/2026; 1.2: saudação com o nome; 1.1: acesso pela aba `PAINEL_SERVIDORES` |
| Grade Horaria - Config (Estrutura Curricular e Grade Horária) | importar o Júpiter, preparar e enviar a grade, auditar o preenchimento | [docs](sistemas/estrutura-curricular/README.md) | [fonte](../sistemas/estrutura-curricular/README.md) | documentação até 1.13.0 (proteção B2 do OCR, no `main` desde 26/10/2026, sem Release); homologação no Google não concluída (PR #32) |
| Planilha das secretarias | validações e proteção da planilha que as secretarias preenchem | [docs](sistemas/planilha-grade-secretarias/README.md) | [fonte](../sistemas/estrutura-curricular/planilha-grade/README.md) | `Validacoes.gs` 1.1 (caixa de aviso de conflito) e `Protecao.gs`; colagem e teste no Google pendentes |
| Gerenciador de Pessoas (antes Comunidade IPUSP e Busca de Alunos) | busca de alunos, docentes, servidores e setores; ficha e exportação | [docs](sistemas/busca-alunos/README.md) | [fonte v1.3](../sistemas/busca-alunos/README.md) | v1.3 verificada localmente, homologação pendente; v1.4 (autorização no servidor pela aba `PESSOAS_IPUSP`, perfis LEITOR/ADMINISTRADOR) e v1.5 (fila de cadastro dos pedidos de colação) em PR, não enviadas ao Google |
| Gerenciador de Abertura de Habilitações | tratamento dos pedidos de abertura de habilitação enviados pelo formulário dos alunos: pendentes, concluídos, histórico 2021–2022, observações, conclusão, aviso por e-mail e relatórios | [docs](sistemas/abertura-habilitacoes/README.md) | [fonte v2.1](../sistemas/abertura-habilitacoes/gerenciador/README.md) | v2.1 **implantada em 22/10/2026** (nome no cabeçalho e auditoria); a v2.0 entrou em 21/10/2026 no lugar da v1.0 |
| Gerenciador de Trancamento Total | tratamento dos pedidos de trancamento total | [docs](sistemas/trancamento-total/gerenciador/README.md) | [fonte v1.1](../sistemas/trancamento-total/gerenciador/README.md) | em uso a v1.0, fora do Git (29/11/2026); v1.1 não implantada nem homologada |
| Gerenciador de Colação de Grau e Diplomas | acompanhamento de cada aluno até o diploma: etapas, pasta no Drive, análise do histórico, certificado, ofício, lista de formandos e e-mails | [docs](sistemas/emissao-diplomas/README.md) | [fonte 4.0.0](../sistemas/emissao-diplomas/README.md) | 4.0.0 (projeto autônomo, acesso LEITOR/ADMINISTRADOR, tema GRADIP): homologação parcial e implantação em produção confirmada pelo responsável em 06/11/2026; desligamento da 3.x do projeto vinculado com o responsável. 4.0.1 (integridade) e 4.1.0 (encaminhador dos pedidos do formulário de colação) em PR, não enviadas ao Google |
| Painel do Financeiro do BUSP (2ª via do BUSP) | usado pelo Serviço Técnico de Apoio Financeiro: confirmar o recolhimento da taxa com Recibo e Recolhimento, avisar o aluno por e-mail e liberar o pedido para emissão | [docs](sistemas/segunda-via-busp/painel-financeiro/README.md) | **fora do Git** (código com IDs literais, documentado a partir de dois arquivos entregues em 29/11/2026) | em uso, segundo o responsável; implantação e nome do projeto não conferidos; sem mudança de visual por decisão de 29/11/2026 |
| Gerenciador do BUSP (`GRADIP · Gerenciador BUSP · PRODUÇÃO`) | analisar os pedidos de 2ª via do BUSP, registrar a emissão feita no Júpiter, cancelar e avisar o aluno da retirada | [docs](sistemas/segunda-via-busp/gerenciador/README.md) | **fora do Git** (ID literal; cinco arquivos entregues em 29/11/2026) | projeto de produção; implantação real não conferida; **sem autorização no servidor** ([G1](sistemas/segunda-via-busp/gerenciador/RISCOS_E_ACHADOS.md#g1)); sem mudança de visual por decisão de 29/11/2026 |
| Gerenciador de Matrícula dos Intercambistas (`GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO`) | decidir cada disciplina dos pedidos de inclusão e de exclusão dos intercambistas e avisar o aluno por e-mail | [docs](sistemas/matricula-intercambistas/gerenciador/README.md) | **fora do Git** (ID literal; dois arquivos entregues em 29/11/2026) | projeto de produção; implantação real não conferida; **sem autorização no servidor** ([G1](sistemas/matricula-intercambistas/gerenciador/RISCOS_E_ACHADOS.md#g1)); sem mudança de visual por decisão de 29/11/2026 |

## Ideias em desenvolvimento

| Ideia | Público | Finalidade | Documentação | Estado |
|---|---|---|---|---|
| Gerenciador de Ofícios e Modelos | equipe | numerar, gerar e arquivar ofícios a partir de modelos, com rascunho de e-mail | [ideia](sistemas/gerenciador-oficios/README.md) | ideia em desenvolvimento, sem código |

## Guias comuns

- [Arquitetura geral](ARQUITETURA_GERAL.md) e [glossário](GLOSSARIO.md)
- [Como participar](../CONTRIBUTING.md)
- [Como reaproveitar um sistema em outro setor](COMO_REAPROVEITAR.md)
- [Ambiente de homologação dos formulários](sistemas/AMBIENTE_DE_HOMOLOGACAO.md)
- [Repositório público: o que pode entrar](seguranca/REPOSITORIO_PUBLICO.md)

## Regra de promoção

Um sistema pode ter a documentação incorporada antes da fonte quando o material ainda estiver aguardando auditoria independente. A pasta `sistemas/<nome>/` deve deixar esse estado explícito para não confundir **pacote recebido** com **baseline auditada**.
