# Inventário técnico e proveniência — Formulário de Matrícula dos Intercambistas

## Fontes recebidas

Material entregue pelo responsável em 29/11/2026, numa pasta "formulario de matricula intercambistas". O projeto no editor do Google, o `scriptId`, a versão servida no `/exec` e o manifesto **não foram confrontados**; não se afirma que este é exatamente o código publicado.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue | Publicação |
|---|---:|---|---|
| `Código.gs` | 469 | `f6fe8f3903d86f1d25b30d8c15c2248697b765b49ea6f042003562d89c9cf1a7` | **não versionar sem sanitizar** |
| `IntercambistaApp.html` | 447 | `ce9e3fd5495af41f1ee795cf87fb547e2ca09567ffc82305699f2a9059d9912a` | idem (não tem ID, mas acompanha o `.gs`) |

Os hashes identificam só os arquivos entregues; não provam implantação. O `appsscript.json` não veio: fuso horário do projeto e escopos **não foram conferidos**.

O `Código.gs` tem **dois identificadores operacionais literais** (a planilha dos pedidos e a planilha de períodos). Os valores não são reproduzidos neste repositório.

## Configuração no código (por nome lógico)

| Constante | O que guarda | Equivalente no padrão do repositório |
|---|---|---|
| `SHEET_INTERCAMBISTAS_ID` | planilha dos pedidos (a mesma do gerenciador) | chave `MATRICULA_INTERCAMBISTAS` do `ID_INDEX` (já usada pelo Painel dos servidores) |
| `SHEET_PERIODOS_ID` | planilha de períodos | chave `PERIODOS` |
| `IDENTIFICACAO_PERIODO_INCLUSAO`, `IDENTIFICACAO_PERIODO_EXCLUSAO` | `Matrícula dos Intercambistas - Inclusão` e `Matrícula dos Intercambistas - Exclusão` (coluna A de `PERIODOS`) | os mesmos textos do [Painel de Solicitações](../../painel-solicitacoes/README.md) |
| `TIMEZONE` | `America/Sao_Paulo` | — |
| `EMAIL_REMETENTE` | `gradip@usp.br` (usado como responder-para) | — |
| `COL` | posições A a J da planilha | — |

O comentário de `autorizarEnvioDeEmail` diz que o Web App "roda como 'usuário que acessa'". A implantação real não foi vista ([F3](RISCOS_E_ACHADOS.md#f3)).

## Servidor (`Código.gs`) — 28 funções

**Chamáveis pela página** (sem `_` no fim), 17. A página usa só cinco: `obterDadosIniciais`, `buscarAluno`, `enviarInclusao` e `enviarExclusao`, além do `doGet`. As outras ficam expostas sem necessidade ([F10](RISCOS_E_ACHADOS.md#f10)). **Nenhuma confere quem está chamando.**

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet` | serve `IntercambistaApp` como modelo, sempre (o bloqueio de período é por tipo, na tela) |
| Período | `verificarPeriodo`, `identificacaoPeriodo_`, `normalizarTexto_`, `construirJanela`, `converterParaComparavel`, `formatarDataParte_`, `formatarHoraParte_`, `pad`, `dentroDaJanela` | leem a linha de `PERIODOS` pelo texto da coluna A e comparam a data e hora de São Paulo com as janelas, como texto `aaaa-mm-ddThh:mm` |
| Aluno | `obterDadosIniciais`, `obterEmailLogado`, `buscarAluno` | e-mail da sessão, estado dos dois períodos e, por e-mail, nome, Nº USP e disciplinas "ativas" lidas dos pedidos anteriores |
| Pedido | `enviarInclusao`, `enviarExclusao`, `gravarSolicitacao`, `gerarProtocolo` | conferem o período, gravam uma linha por disciplina sob a trava do script e mandam o e-mail de confirmação |
| E-mail | `enviarEmailInstitucional_`, `saudacaoPortugues_`, `saudacaoIngles_`, `pluralizar_`, `montarCorpoEmailSolicitacao_`, `montarCorpoPt_`, `montarCorpoEn_` | e-mail em português seguido do mesmo texto em inglês |
| Manutenção | `configurarPlanilhaIntercambistas`, `autorizarEnvioDeEmail`, `escreverCabecalho`, `garantirCabecalho` | escrevem o cabeçalho A–J e formatam a coluna E como texto; `autorizarEnvioDeEmail` manda um e-mail de teste à conta que executa |

## Página (`IntercambistaApp.html`)

HTML, CSS e JavaScript no mesmo arquivo, sem bibliotecas externas. As marcas IP e USP vêm do servidor `datagrad` do IP. Sem tema GRADIP, sem seletor Sistema/Claro/Escuro, sem Central de Ajuda e só em português.

Chamadas `google.script.run`: `obterDadosIniciais()` ao abrir e ao voltar ao início; `buscarAluno(email)` quando o campo de e-mail perde o foco; `enviarInclusao(dados)` ou `enviarExclusao(dados)` no envio, com e-mail, nome, Nº USP, disciplinas e observações.

Os textos vindos do servidor entram por `textContent` ou passam por `escapeHtml` antes de entrar em `innerHTML`.

## Interface

- Tela inicial: dois botões, "Matrícula em disciplinas" (inclusão) e "Exclusão de disciplinas". Um período fechado desativa o botão e mostra o motivo.
- Formulário: e-mail (preenchido com o da conta, mas **editável**), nome completo e Nº USP (preenchidos quando o e-mail já tem pedidos), disciplinas e observações. A seção das disciplinas só aparece com os três primeiros campos preenchidos.
- Inclusão: lista "Disciplinas já solicitadas anteriormente" e linhas para código ou nome e turma.
- Exclusão: caixas para as disciplinas "atualmente matriculadas" (desativadas quando já há exclusão em análise) e linhas para outras.
- Confirmação: "Solicitação enviada", o protocolo e a quantidade de disciplinas.

## Limites desta leitura

Análise estática dos dois arquivos. Não houve execução no Apps Script nem no navegador, acesso às planilhas ou às implantações. Nenhum teste é declarado aprovado.
