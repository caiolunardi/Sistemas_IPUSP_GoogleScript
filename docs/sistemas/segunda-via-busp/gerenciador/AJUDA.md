# Central de Ajuda — Gerenciador do BUSP

O gerenciador **já tem** uma Central de Ajuda na própria tela (versão 1.0.0, arquivos `BUSPAjuda.html`, `BUSPAjudaUI.html` e `BUSPAjudaEstilos.html`; [inventário](INVENTARIO_LEGADO.md#central-de-ajuda-três-arquivos)). Este documento descreve o que ela cobre e onde ela não bate com o código ou com o [padrão de ajuda](../../../ajuda/README.md) do repositório. **Nada foi alterado** (decisão de 29/11/2026: os sistemas vão para o novo portal do GRADIP). O texto da ajuda não é copiado aqui: a fonte é o arquivo do projeto.

## Como se abre

| Gatilho na tela | Abre em |
|---|---|
| "❓ Ajuda", no cabeçalho | Comece aqui |
| "?" ao lado do título da lista | a seção da lista aberta (análise, aguardando financeiro, emissão, aguardando aviso, avisados, cancelados) |
| "?" em "Dados do pedido", na janela do pedido | Modal do pedido |
| "❓ Sobre marcar como emitido", "❓ Sobre cancelar/excluir", "❓ Sobre avisar/reenviar", na janela do pedido | a seção da ação |

## O que ela cobre

25 seções em seis grupos, mais busca:

| Grupo | Seções |
|---|---|
| Primeiros passos | Comece aqui (atalhos "O que você quer fazer?"), Fluxo geral (os três apps), Tipos de pedido (com fluxogramas por tipo) |
| Filas do Gerenciador | As seis abas (tabela), uma seção para cada aba |
| Ações | Modal do pedido, Marcar como emitido, Cancelar uma solicitação, Avisar retirada / Reenviar |
| Integrações | E-mails, Documentos e anexos, Pastas no Drive, O que o Financeiro faz, Como o pedido chega aqui, Máquina de estados, Segurança e concorrência |
| Suporte | Problemas comuns (16 cartões "o que significa / o que fazer"), FAQ (32 perguntas), Glossário (20 termos) |
| Manutenção | Detalhes técnicos (12 blocos recolhíveis) |

Pontos que a ajuda acerta e que vale manter no portal:

- O gerenciador **não emite** o cartão: a emissão é no Júpiter, e "Marcar como emitido" só registra.
- "Excluir" é cancelamento: nada é apagado, e o pedido fica na aba Cancelados.
- "Aguardando aviso" e "Avisados" não são status; os dois são `Emitido`.
- Os dois e-mails ao aluno são diferentes ("Emissão concluída" × "Disponível para retirada") e uma falha no primeiro não desfaz a emissão.
- Recibo e Recolhimento são do Financeiro, não comprovantes do aluno.

## Comportamento conferido no código

| Requisito do padrão de ajuda | Situação no código |
|---|---|
| Estática, sem `google.script.run` | atende |
| Abre direto na seção pertinente | atende (mapa da aba aberta para a seção) |
| `Esc`, foco preso, foco devolvido, rolagem da página bloqueada e restaurada | atende |
| Busca sem diferença de acento e maiúscula | atende; ignora também pontuação ("bo" acha "B.O.") e indexa seções, perguntas e cartões de problema separadamente |
| Busca por metadados **e** texto visível | só texto visível (não há palavras-chave escondidas por item) |
| Perguntas frequentes com `aria-expanded` **e** `aria-controls` | só `aria-expanded` |
| Tema Sistema/Claro/Escuro | não tem (cores fixas); fora do escopo por decisão |
| Sem detalhes técnicos na ajuda do usuário | **não atende**: seção "Detalhes técnicos" |

Nada foi testado no navegador; a tabela vem da leitura do código.

## Divergências entre a ajuda e o código

| # | A ajuda diz | O código faz | Onde está na ajuda |
|---|---|---|---|
| A1 | Defeito é um tipo de pedido que chega pelo formulário e entra em "Pendente de análise" | o formulário atual **recusa** Defeito; o caso é atendido no balcão, onde a equipe recolhe o cartão (regra confirmada pelo responsável). Só pedidos antigos de Defeito podem estar na planilha | Comece aqui, Tipos de pedido, Pendente de análise, Como o pedido chega aqui, FAQ, Glossário; também o subtítulo da aba na tela |
| A2 | "Recarregue a lista (troque de aba e volte, ou recarregue a página)" | trocar de aba mostra a cópia guardada; só recarregar a página atualiza ([G5](RISCOS_E_ACHADOS.md#g5)) | Problemas comuns |
| A3 | "Quem emitiu ou cancelou é sempre identificado pelo próprio servidor" | com uma conta de fora da USP, o carimbo grava `desconhecido`; não há lista de acesso ([G1](RISCOS_E_ACHADOS.md#g1)) | Segurança e concorrência, Detalhes técnicos |
| A4 | "Financeiro: Serviço de Apoio Financeiro" | o status diz "Serviço **Técnico** de Apoio Financeiro" | Glossário |
| A5 | "Defeito e Perda/Extravio nunca têm esse anexo" (B.O.) | pedidos antigos de Perda/Extravio podem ter um comprovante do aluno em `Anexo do Aluno`, que aparece como "Ver anexo do aluno" | Problemas comuns |
| A6 | Seção "Detalhes técnicos": nomes de funções, serviços do Apps Script, cache do navegador, travas e como publicar | o [modelo de conteúdo](../../../ajuda/HELP_CONTENT_MODEL.md) pede que a ajuda do usuário não explique funções nem arquitetura | Detalhes técnicos |

## Para o novo portal

- Reaproveitar a estrutura (seis listas, ações, e-mails, problemas comuns) e os pontos que a ajuda acerta.
- Corrigir A1 a A5 e levar o conteúdo de "Detalhes técnicos" para a documentação de manutenção ([manual](MANUAL_OPERACAO.md)).
- Acrescentar o que falta: como achar um pedido pelo protocolo que o aluno informa ([G10](RISCOS_E_ACHADOS.md#g10)), o que fazer com um aviso preso em `ENVIANDO…` ([G2](RISCOS_E_ACHADOS.md#g2)) e onde o aluno retira o cartão (os e-mails não dizem).
