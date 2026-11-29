# Homologação — Gerenciador de Trancamento Total

**Estado (29/11/2026):** a v1.0 está em uso; a v1.1 do repositório **nunca foi homologada nem implantada**. Nenhum teste foi feito no Google.

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Código em uso × repositório | SHA-256 dos dois arquivos entregues pelo responsável ([inventário](INVENTARIO_LEGADO.md#fontes-recebidas)) | `Codigo.gs` igual à v1.0 recebida em 15/10/2026; `TrancamentoApp.html` igual ao do repositório, byte a byte |
| v1.0 × v1.1 | comparação linha a linha | só o `Codigo.gs` muda ([produção × repositório](../PRODUCAO_X_REPOSITORIO.md#gerenciador-v10--v11)) |
| Testes locais da v1.1 | `node sistemas/trancamento-total/gerenciador/testes/testar_backend.js` | 19 ok, 0 falha |
| CSV fictício com a v1.1 | `Codigo.gs` v1.1 rodando sobre o [`respostas.csv`](../dados-ficticios/respostas.csv) no Apps Script simulado dos testes | os resultados esperados do [README dos dados fictícios](../dados-ficticios/README.md#resultado-esperado-com-a-v11-do-repositório) |
| "Executar como" e "Quem pode acessar" | informados pelo responsável em 20/10/2026 | "Executar como: eu" e "Somente eu"; **não conferidos** na implantação |

O Apps Script simulado guarda o que é gravado como está: não reproduz a conversão de texto em fórmula ou em data que o Sheets faz. Por isso os achados [G2](RISCOS_E_ACHADOS.md#g2) e [G13](RISCOS_E_ACHADOS.md#g13) só se confirmam numa cópia no Google (casos TG2, TG4 e TG9).

## Roteiro para uma cópia de homologação da v1.1

**Nunca use a v1.0 numa cópia do projeto:** o ID da planilha real está no código, e a cópia gravaria nela e mandaria e-mails a alunos de verdade ([G7](RISCOS_E_ACHADOS.md#g7)).

A v1.1 não tem a propriedade `AMBIENTE` dos formulários ([ambiente de homologação](../../AMBIENTE_DE_HOMOLOGACAO.md)): ela lê sempre a coluna `ID de Produção` do `ID_INDEX`. Por isso a cópia aponta para um **`ID_INDEX` de teste**, nunca para o real.

### Preparação

1. **Planilha de teste.** Uma cópia vazia da planilha de respostas (só a linha 1). Se o ambiente de homologação do formulário já existe, use a planilha de teste dele. Preencha com o [CSV fictício](../dados-ficticios/README.md#como-importar), seguindo os quatro passos de lá.
2. **`ID_INDEX` de teste.** Uma planilha nova com a aba `Página1` e duas colunas: `Chave` e `ID de Produção`. Uma linha só: `TRANCAMENTO_TOTAL_MATRICULA` e o ID da planilha de teste.
3. **Projeto de homologação.** Projeto novo `GRADIP · Gerenciador de Trancamento Total de Matricula · HOMOLOGAÇÃO` ([nomes dos projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)), com dois arquivos: `Codigo` (conteúdo de [`src/Codigo.gs`](../../../../sistemas/trancamento-total/gerenciador/src/Codigo.gs)) e `TrancamentoApp` (conteúdo de [`src/TrancamentoApp.html`](../../../../sistemas/trancamento-total/gerenciador/src/TrancamentoApp.html)).
4. **Propriedade do script.** Em **Configurações do projeto → Propriedades do script**, `ID_INDEX_SPREADSHEET_ID` = o ID do `ID_INDEX` **de teste**.
5. **Diagnóstico.** No editor, rode `diagnosticarPlanilha` e aceite a autorização. Em **Execuções**, o registro deve mostrar o nome da aba da planilha de teste, `Total de linhas com nome: 10`, as situações `"pendente" | "Concluído" | "Concluido"`, 2 linhas concluídas e 2 com Registro ID. Nenhum nome de aluno deve aparecer.
6. **Link de teste.** Em **Implantar → Testar implantações**, copie o link `/dev`. Ele serve o código salvo no editor e só abre para quem edita o projeto. Os casos abaixo usam esse link.

### Casos

Rode na ordem: cada caso parte do estado deixado pelo anterior.

| # | Caso | Esperado com a v1.1 |
|---|---|---|
| TG1 | Abrir o link pela primeira vez | Na planilha, os Testes 21, 22, 25 e 26 ganham um UUID em `Registro ID` e `1` em `Versão`; o Teste 30 ganha um ID novo, e o 29 mantém o `…029`; a linha sem nome fica sem ID. Na página, contador 8 |
| TG2 | Logo depois do TG1, olhar a `Justificativa` dos Testes 25 e 26, na célula e na barra de fórmulas ([G2](RISCOS_E_ACHADOS.md#g2)) | **A confirmar.** Se o G2 acontece, a do 25 mostra um erro de fórmula e a do 26 mostra `2`, sem o `'` na barra. Se as duas continuam mostrando o texto, o G2 não se confirma nessa parte. Registrar também se o `Carimbo de data/hora` e o `Número USP` das outras linhas ficaram iguais |
| TG3 | Aba **Pendentes** | 8 cards em ordem de nome: Testes 21, 22, 24, 25, 26, 28, 29 e 30; o 27 (`Concluido`, sem acento) não aparece ([G11](RISCOS_E_ACHADOS.md#g11)). Busca da aba por `9900024`: só o Teste 24 |
| TG4 | Aba **Concluídos** ([G13](RISCOS_E_ACHADOS.md#g13)) | Antes, ver se a importação converteu o `E-mail Enviado` do Teste 23 em data (fica alinhado à direita, e **Formatar → Número** mostra data). Se ficou texto: 2 cards, o Teste 23 com "Aluno avisado — 03/09/2026 15:00" e o Teste 27. Se virou data: "Nenhum pedido concluído ainda." e contador 0, o que confirma o G13; para seguir, formate a célula como texto simples e digite de novo `03/09/2026 15:00` |
| TG5 | Busca no histórico e **Relatórios** | `teste`: 10 resultados; `t`: "Digite ao menos 2 caracteres pra buscar."; `9900023`: 1 resultado. Relatórios: total 10; ingresso 2025: 1, 2024: 1, 2023: 4, 2022: 2, 2021: 1, 2020: 1; meses 2026-11: 8, 2026-09: 1, 2026-08: 1 |
| TG6 | Painel dos servidores de homologação, se houver um apontando para a mesma planilha | 9 pedidos pendentes de trancamento total, contra 8 no gerenciador: o Painel conta o Teste 27 ([G11](RISCOS_E_ACHADOS.md#g11)) |
| TG7 | Abrir o Teste 28, deixar **Avisar aluno** marcada e salvar | "O e-mail desse pedido não parece válido…"; nada muda na linha (versão 1, `E-mail Enviado` vazio) |
| TG8 | Abrir o Teste 24 (`ENVIANDO…` sem data) e salvar com **Avisar aluno** | "Um envio anterior para esse aluno foi interrompido… Reenviar mesmo assim?". Aceitando, o e-mail chega à caixa de teste e `E-mail Enviado` fica com a data e a hora do envio ([G5](RISCOS_E_ACHADOS.md#g5)) |
| TG9 | Abrir o Teste 21 e salvar como a janela vem: **Avisar aluno** marcada e **Concluir** desmarcada | Pergunta "Enviar e-mail de aviso para …?". O e-mail chega com o assunto `Trancamento Total de Matrícula`, o remetente `Serviço de Graduação — IPUSP`, a resposta para `gradip@usp.br` e o texto "Informo que sua matrícula foi trancada conforme solicitado.", e o pedido **continua pendente** ([G6](RISCOS_E_ACHADOS.md#g6)). Na planilha, versão 3 (a v1.1 sobe a versão antes e depois do e-mail) e `E-mail Enviado` com `dd/mm/aaaa hh:mm`: registrar se a célula ficou texto ou data. Se virou data, a janela do Teste 21 não abre mais ([G13](RISCOS_E_ACHADOS.md#g13)) |
| TG10 | Abrir o Teste 21 de novo (se a janela não abrir, formate o `E-mail Enviado` dele como texto e digite de novo o valor), desmarcar **Avisar aluno**, marcar **Concluir** e salvar | `Concluído` e a data e hora em `Data de Conclusão`; versão 4; sem e-mail. O Teste 21 sai de Pendentes e entra em Concluídos (se o G13 não esvaziar a aba) |
| TG11 | Abrir o Teste 22 em duas abas do navegador; concluir na primeira; salvar na segunda | Na segunda: "Este pedido foi alterado por outra sessão desde que você o abriu…"; a conclusão da primeira fica |
| TG12 | Abrir o Teste 23 (por Concluídos ou pela busca), desmarcar **Concluir** (**Avisar aluno** já vem desmarcada) e salvar | Volta a `Pendente`, `Data de Conclusão` **apagada** ([G8](RISCOS_E_ACHADOS.md#g8)); aparece em Pendentes |
| TG13 | Abrir o Teste 26; na planilha, ordenar as linhas de dados por `Nome Completo`, de Z para A; voltar e concluir o Teste 26 sem aviso | A conclusão cai na linha do Teste 26, onde quer que ela esteja ([G4](RISCOS_E_ACHADOS.md#g4)) |

Os casos TG2, TG4, TG6, TG9 e TG12 também servem para a v1.0, que tem a mesma interface, mas só numa cópia do código com o ID trocado pelo da planilha de teste, nunca no projeto de produção.

Registrar aqui a data, o link usado (`/dev` da cópia), o hash do `Codigo.gs` copiado e o resultado de cada caso. Depois do TG13, a planilha de teste está fora da ordem do CSV: para repetir, apague as linhas e importe de novo.
