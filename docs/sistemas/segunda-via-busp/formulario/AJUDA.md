# Ajuda do aluno — Formulário da 2ª via do BUSP

O formulário **já tem** uma ajuda para o aluno na própria tela (versão 1.0.0, arquivos `AjudaAluno.html`, `AjudaAlunoUI.html` e `AjudaAlunoEstilos.html`; [inventário](INVENTARIO_LEGADO.md#ajuda-do-aluno-três-arquivos)). Este documento descreve o que ela cobre e onde ela não bate com o código ou com o [padrão de ajuda](../../../ajuda/README.md) do repositório. **Nada foi alterado** (decisão de 29/11/2026: os sistemas vão para o novo portal do GRADIP). O texto da ajuda não é copiado aqui: a fonte é o arquivo do projeto.

O comentário do arquivo define o público ("aluno que nunca pediu 2ª via e não sabe o que fazer") e a regra editorial ("só o que o aluno precisa saber pra agir — nada de detalhe técnico"). A ajuda cumpre essa regra: não fala de planilhas, funções nem de como o sistema funciona por dentro.

## Como se abre

| Gatilho na tela | Abre em |
|---|---|
| "❓ Ajuda", no cabeçalho | Comece aqui |
| "❓ Precisa de ajuda com isso?", na tela de bloqueio | Problemas comuns |
| "❓ Não sei qual é o meu caso", na escolha do caso | Qual é o meu caso? |
| "❓ Mais dúvidas sobre cartão com defeito", na tela de defeito | Cartão com defeito |
| "❓ Como funciona este caso, passo a passo", no formulário | Roubo ou furto, ou Perda ou extravio, conforme o caso escolhido |
| "❓ Dúvidas sobre os campos (Nº USP, CPF, e-mail)" | Preenchendo o formulário |
| "❓ Como deve ser o B.O.?" | o quadro do B.O., dentro de Roubo ou furto |
| "❓ O que acontece agora?", na confirmação | o passo a passo do caso enviado, dentro de Depois de enviar |

## O que ela cobre

14 seções em quatro grupos, mais busca:

| Grupo | Seções |
|---|---|
| Comece por aqui | Comece aqui (os três casos em cartões, atalhos "O que você quer saber?"), O que é o BUSP (inclui a diferença para o Bilhete Único de Estudante, a 1ª via pelo Júpiter e a regra dos 5 minutos), Qual é o meu caso? (situações reais, inclusive "roubaram, mas não tenho B.O.") |
| Os três casos | Cartão com defeito, Roubo ou furto (o que ter em mãos, como deve ser o B.O., como fazer o B.O.), Perda ou extravio (pagamento por Pix depois do pedido; não anexar comprovante) |
| Passo a passo | Preenchendo o formulário, Depois de enviar (etapas por caso), Os e-mails que você recebe, Prazo e retirada |
| Deu algum problema? | Problemas comuns (14 cartões "o que significa / o que fazer"), Perguntas frequentes (28), O que significa… (14 termos), Ainda com dúvida? |

## Comportamento conferido no código

| Requisito do padrão de ajuda | Situação no código |
|---|---|
| Estática, sem `google.script.run` | atende |
| Abre direto na seção pertinente | atende, inclusive pelo caso escolhido e pelo caso enviado |
| `Esc`, foco preso, foco devolvido, rolagem da página bloqueada | atende (mesmo motor da ajuda do gerenciador) |
| Busca sem diferença de acento e maiúscula | atende; resultados anunciados (`aria-live`) |
| Busca por metadados **e** texto visível | só texto visível |
| Perguntas frequentes com `aria-expanded` **e** `aria-controls` | só `aria-expanded` |
| Sem detalhes técnicos | atende |
| Informações que mudam com o tempo sem repetição desnecessária | **não atende**: taxa, local, horário e prazo repetidos ([F13](RISCOS_E_ACHADOS.md#f13)) |
| Tema Sistema/Claro/Escuro | não tem (cores fixas); fora do escopo por decisão |

Nada foi testado no navegador; a tabela vem da leitura do código. Os 17 alvos chamados pelos gatilhos existem no conteúdo.

## Divergências entre a ajuda e o processo

| # | A ajuda diz | O que acontece | Onde está na ajuda |
|---|---|---|---|
| B1 | No caso de defeito, "você recebe um e-mail automático quando o cartão novo chegar ao Instituto" | o e-mail existe, mas sai do sistema da empresa do cartão quando ela despacha o cartão para a USP; o Serviço de Graduação não manda aviso próprio nesse caso ([F10](RISCOS_E_ACHADOS.md#f10)) | Cartão com defeito, Os e-mails que você recebe, FAQ; também a tela de defeito |
| B2 | Em Roubo/Furto e Perda/Extravio, o aluno recebe "2ª via BUSP — Emissão concluída" | esse e-mail é **opcional**: a equipe pode desmarcar a caixa ao marcar como emitido ([gerenciador](../gerenciador/FLUXOS_E_REGRAS.md#3-marcar-como-emitido)) | Depois de enviar, Os e-mails que você recebe, FAQ |
| B3 | O pedido fica "ligado ao e-mail USP de quem está conectado" e não pode ser feito por outra pessoa | o e-mail é mesmo o da sessão, mas o Nº USP e o nome são os digitados, sem conferência ([F4](RISCOS_E_ACHADOS.md#f4)) | FAQ |
| B4 | "Serviço de Apoio Financeiro" | o status e a equipe usam "Serviço **Técnico** de Apoio Financeiro"; os e-mails ao aluno usam a forma curta, como a ajuda | vários |

Os textos dos e-mails que a ajuda cita ("Recolhimento confirmado", "Emissão concluída", "Disponível para retirada") batem com os assuntos reais enviados pelo painel do Financeiro e pelo gerenciador.

## Para o novo portal

- Reaproveitar a estrutura por caso e as seções "Qual é o meu caso?" e "Depois de enviar", que respondem às dúvidas reais do processo.
- Em B1, dizer quem manda o aviso do defeito (hoje, o sistema da empresa do cartão; depois, também o aviso próprio do Serviço de Graduação que o responsável quer criar) e ajustar B2 ("você pode receber").
- Ter uma fonte única para taxa, local, horário e prazo.
- Acrescentar ao fim do envio um recibo por e-mail com o protocolo ([F8](RISCOS_E_ACHADOS.md#f8)) e, na ajuda, o que fazer se o aluno perdeu o protocolo.
