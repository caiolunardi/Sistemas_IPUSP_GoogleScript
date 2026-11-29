# Inventário técnico e proveniência — Gerenciador de Matrícula dos Intercambistas

## Fontes recebidas

Material entregue pelo responsável em 29/11/2026, numa pasta "gerenciador de matricula dos intercambistas". O projeto de produção registrado é o `GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)). O projeto no editor do Google, o `scriptId`, a versão servida no `/exec` e o manifesto **não foram confrontados**; não se afirma que este é exatamente o código publicado.

| Arquivo recebido | Linhas | SHA-256 do arquivo entregue | Publicação |
|---|---:|---|---|
| `Código.gs` | 566 | `7ff0f8b1ba27e6aec695f1ef4378f087bb47789689c2d43b4d2385bcd38259d3` | **não versionar sem sanitizar** |
| `GerenciadorIntercambistas.html` | 646 | `c82855b898d1e79e390fe5e34c2f518f9fa02db0de84cd36098e55a62a3fdc1c` | idem (não tem ID, mas acompanha o `.gs`) |

Os hashes identificam só os arquivos entregues; não provam implantação. O `appsscript.json` não veio: fuso horário do projeto, escopos e as opções "Executar como" e "Quem pode acessar" **não foram conferidos**.

O `Código.gs` tem **um identificador operacional literal** (a planilha dos pedidos, a mesma do formulário). O valor não é reproduzido neste repositório.

## Configuração no código (por nome lógico)

| Constante | O que guarda | Equivalente no padrão do repositório |
|---|---|---|
| `SHEET_INTERCAMBISTAS_ID` | planilha dos pedidos | chave `MATRICULA_INTERCAMBISTAS` do `ID_INDEX` (já usada pelo Painel dos servidores) |
| `TIMEZONE` | `America/Sao_Paulo` | — |
| `EMAIL_REMETENTE` | `gradip@usp.br` (usado como responder-para) | — |
| `COL` | posições A a N da primeira aba | — |

O gerenciador **não lê** `PERIODOS`: a equipe processa pedidos com o prazo aberto ou fechado.

## Servidor (`Código.gs`) — 24 funções

**Chamáveis pela página** (sem `_` no fim), 8, e a página usa todas. **Nenhuma confere quem está chamando** ([G1](RISCOS_E_ACHADOS.md#g1)).

| Grupo | Funções | O que fazem |
|---|---|---|
| Página | `doGet`, `obterAba_` | cria os títulos de K a N se faltarem, gera o Registro ID das linhas sem ele e serve `GerenciadorIntercambistas` ([G3](RISCOS_E_ACHADOS.md#g3)) |
| Colunas | `garantirColunasGerenciador_`, `migrarRegistroId_` | escrevem `Registro ID`, `Resultado`, `Motivo` e `Data de Conclusão` nas células vazias da linha 1; dão um UUID a toda linha com disciplina e sem Registro ID |
| Leitura | `textoSeguro_`, `formatarDataParaExibicao_`, `timestampSeguro_`, `descreverDisciplina_` | nunca devolvem data crua nem vazio nulo à página; ordenam datas gravadas como data ou como texto `dd/mm/aaaa hh:mm[:ss]` |
| Pendentes | `obterPendentesInclusao`, `obterPendentesExclusao`, `obterPendentesPorTipo_`, `obterDetalhePendente` | um card por e-mail com as disciplinas `Pendente` do tipo; o detalhe traz cada disciplina com o Registro ID |
| Decisão | `salvarProcessamento` | grava situação, resultado, motivo e data sob a trava e manda o e-mail de resultado ([G2](RISCOS_E_ACHADOS.md#g2)) |
| Concluídos | `obterConcluidosRecentes`, `buscarConcluidos`, `obterTodosConcluidosAgrupados_`, `obterDetalheConcluido` | um card por e-mail com as linhas `Concluído`; os 10 mais recentes ou uma busca |
| E-mail | `enviarEmailInstitucional_`, `saudacaoPortugues_`, `saudacaoIngles_`, `pluralizar_`, `montarCorpoEmailResultado_`, `montarCorpoResultadoPt_`, `montarCorpoResultadoEn_` | e-mail de resultado em português seguido do mesmo texto em inglês |

O comentário do cabeçalho diz que o gerenciador é um "projeto autônomo (separado do Web App do aluno)". A trava `LockService.getScriptLock()` vale só dentro deste projeto: não coordena com o formulário.

## Página (`GerenciadorIntercambistas.html`)

HTML, CSS e JavaScript no mesmo arquivo, sem bibliotecas externas. As marcas IP e USP vêm do servidor `datagrad` do IP. Sem tema GRADIP, sem seletor Sistema/Claro/Escuro e sem Central de Ajuda.

Chamadas `google.script.run`: `obterPendentesInclusao()` ao abrir e ao voltar à primeira aba; `obterPendentesExclusao()` na segunda; `obterDetalhePendente(email, tipo)` ao clicar num card; `salvarProcessamento(email, tipo, decisoes)` no botão **Salvar**; `obterConcluidosRecentes()`, `buscarConcluidos(termo)` e `obterDetalheConcluido(email)` na terceira aba.

Os textos vindos do servidor entram sempre por `textContent`.

## Interface

- Cabeçalho "Gerenciador de Matrícula de Intercambistas", um resumo com o título da aba e um contador, e três abas: **Matrículas Pendentes**, **Exclusões Pendentes** e **Concluídos**.
- Pendentes: busca na própria página por nome ou Nº USP; um card por aluno com o nome, o Nº USP, a quantidade de disciplinas, o carimbo mais recente, as disciplinas e o selo "Pendente".
- Janela do pendente: Nº USP, e-mail e, para cada disciplina, as observações do aluno e duas caixas, **Incluir** / **Não incluir** (ou **Excluir** / **Não excluir**), que se excluem. "Não incluir" abre o campo do motivo, obrigatório. **Salvar** grava só as disciplinas marcadas.
- Concluídos: os 10 alunos com conclusão mais recente; busca por nome, Nº USP ou e-mail no servidor (Enter ou **Buscar**). A janela mostra, só para leitura, todas as disciplinas concluídas do aluno, com o tipo, o resultado, a data e o motivo dos indeferimentos.
- Erros aparecem em `alert()` ou numa faixa vermelha dentro da janela.

## Limites desta leitura

Análise estática dos dois arquivos. Não houve execução no Apps Script nem no navegador, acesso à planilha ou às implantações. Nenhum teste é declarado aprovado.
