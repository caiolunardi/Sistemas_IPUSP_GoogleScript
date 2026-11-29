# Riscos e achados — Gerenciador de Matrícula dos Intercambistas

Achados da leitura do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). **Nada foi corrigido nem testado no Google**: cada item diz o cenário, o efeito e uma correção possível para quando o gerenciador for reescrito ou migrado para o novo portal. A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir é do responsável.

| # | Achado | Gravidade |
|---|---|---|
| [G1](#g1) | Nenhuma conferência de quem usa o gerenciador | crítica, **a conferir** |
| [G2](#g2) | `salvarProcessamento` confia no que a página manda | alta |
| [G3](#g3) | O Registro ID só nasce quando alguém abre a página | média |
| [G4](#g4) | Colunas inteiras regravadas e planilha lida pela posição | média |
| [G5](#g5) | Sem registro de quem decidiu nem de se o e-mail saiu | média |
| [G6](#g6) | O card junta tudo pelo e-mail digitado e esconde o protocolo | média |
| [G7](#g7) | Contagens diferentes das do Painel dos servidores | baixa |
| [G8](#g8) | Tela, acessibilidade e registro de execuções | baixa |
| [G9](#g9) | ID literal e sem homologação | média |

---

<a id="g1"></a>
### G1. Nenhuma conferência de quem usa o gerenciador (crítica, a conferir)

**Onde:** as 8 funções chamáveis pela página ([inventário](INVENTARIO_LEGADO.md#servidor-códigogs--24-funções)).

**Cenário:** nenhuma função lê a conta da sessão nem consulta uma lista de acesso. A única barreira é a opção "Quem pode acessar" da implantação, que **não foi vista**. Se ela permitir mais gente do que a equipe (por exemplo, qualquer conta USP ou qualquer pessoa com o link), quem abrir o endereço vê nome, Nº USP, e-mail, disciplinas e observações de todos os intercambistas e pode decidir pedidos, o que manda e-mails em nome do Serviço de Graduação. A opção "Executar como" também não foi vista: com "usuário que acessa", cada pessoa da equipe precisa de edição na planilha e o e-mail sai da caixa dela.

**Efeito:** a proteção dos dados e das decisões depende de uma opção de implantação que ninguém registrou.

**Correção possível:** conferir, só olhando, as duas opções em **Implantar → Gerenciar implantações** e registrar no [roteiro](HOMOLOGACAO.md#primeira-conferência-antes-de-qualquer-teste). Na reescrita, autorização no servidor pela aba `GERENCIADOR_INTERCAMBISTAS` de `PERMISSOES_DE_ACESSO`, já indicada para o sistema na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google), como no Painel de Sistemas e no Gerenciador de Abertura de Habilitações ([Google Workspace e Apps Script](../../../seguranca/GOOGLE_WORKSPACE_E_APPS_SCRIPT.md)).

<a id="g2"></a>
### G2. `salvarProcessamento` confia no que a página manda (alta)

**Onde:** `salvarProcessamento(email, tipo, decisoes)`.

**Cenário:** o servidor acha as linhas só pelo Registro ID. Ele não confere que a linha ainda está `Pendente`, nem que ela é do e-mail e do tipo informados. O e-mail de resultado vai para o parâmetro `email`, não para o e-mail da linha, e o `tipo` só escolhe o assunto e o texto.

**Efeito:**

- Duas pessoas da equipe com o mesmo aluno aberto: a segunda que salvar **sobrescreve** a decisão da primeira (resultado, motivo e data) e o aluno recebe um segundo e-mail, que pode contradizer o primeiro.
- Uma chamada feita fora da página, por quem passa pela implantação ([G1](#g1)), pode concluir qualquer linha cujo Registro ID conheça e mandar, para **qualquer endereço**, um e-mail institucional com o nome e as disciplinas de outro aluno e um motivo de texto livre.
- Um tipo trocado manda "incluída" para uma exclusão, ou o contrário.

**Correção possível:** sob a trava, aceitar só linhas `Pendente` do e-mail e do tipo da decisão e recusar as outras com uma mensagem; mandar o e-mail para o endereço da linha; limitar o tamanho do motivo.

<a id="g3"></a>
### G3. O Registro ID só nasce quando alguém abre a página (média)

**Onde:** `doGet` e `migrarRegistroId_`; o formulário grava só A a J.

**Cenário:** uma linha nova não tem Registro ID até a próxima abertura da página. Com a página aberta, um pedido que chega aparece ao trocar de aba, mas a disciplina vai para a janela **sem ID**.

**Efeito:**

- Se todas as disciplinas marcadas estão sem ID, **Salvar** dá "Não encontrei essas disciplinas… Recarregue e tente de novo". Recarregar a lista não resolve: é preciso recarregar a página inteira.
- Se só algumas estão sem ID, essas são **ignoradas em silêncio**: a janela fecha como se tudo tivesse sido salvo, a disciplina volta a aparecer como pendente e o e-mail ao aluno não a cita.
- Abrir a página escreve na planilha; uma falha nessa escrita é engolida e a página abre assim mesmo.
- Copiar uma linha dentro da planilha copia também o Registro ID: uma decisão passa a concluir as duas linhas.

**Correção possível:** gerar o ID na gravação do pedido (no formulário) ou no próprio **Salvar**, nunca ao abrir a página; recusar ID repetido.

<a id="g4"></a>
### G4. Colunas inteiras regravadas e planilha lida pela posição (média)

**Onde:** `salvarProcessamento` (colunas A, L, M e N), `migrarRegistroId_` (coluna K), `COL`, `getSheets()[0]`.

**Cenário:** para mudar algumas linhas, o servidor lê A a N da planilha toda e regrava as colunas inteiras. A trava não alcança o formulário (outro projeto), mas o formulário só acrescenta linhas no fim, fora do trecho regravado. Uma edição manual feita na planilha, em outra linha, nos segundos entre a leitura e a gravação, é desfeita; uma fórmula nessas colunas vira valor fixo. As posições A a N e a primeira aba são fixas, e os títulos de K a N só são escritos quando a célula está vazia, sem conferir os que já existem.

**Efeito:** perda rara, e silenciosa, de uma correção manual; com uma coluna inserida ou uma aba nova antes da de pedidos, o gerenciador grava decisões no lugar errado sem erro na tela, e o formulário e o Painel dos servidores também ([F7 do formulário](../formulario/RISCOS_E_ACHADOS.md#f7)).

**Correção possível:** gravar só as células que mudam; achar a aba pelo nome e as colunas pelo título, com erro claro quando faltar uma.

<a id="g5"></a>
### G5. Sem registro de quem decidiu nem de se o e-mail saiu (média)

**Onde:** `salvarProcessamento`.

**Cenário:** a linha guarda a situação, o resultado, o motivo e a data, mas não quem decidiu. A falha no e-mail de resultado vai só para o registro de execuções, e a página fecha a janela sem dizer se o e-mail saiu. Não há auditoria no [modelo do repositório](../../../auditoria/MODELO.md).

**Efeito:** não dá para saber quem deferiu ou indeferiu uma disciplina, nem descobrir pela tela que um aluno ficou sem resposta.

**Correção possível:** gravar quem decidiu (ou adotar a auditoria do modelo) e devolver à página o estado do e-mail, com aviso quando falhar.

<a id="g6"></a>
### G6. O card junta tudo pelo e-mail digitado e esconde o protocolo (média)

**Onde:** `obterPendentesPorTipo_`, `obterDetalhePendente`, `obterTodosConcluidosAgrupados_`.

**Cenário:** o agrupamento é pelo e-mail que o aluno digitou no formulário, que não é conferido ([F1 do formulário](../formulario/RISCOS_E_ACHADOS.md#f1)). O card mostra o nome e o Nº USP da primeira linha do e-mail; a janela, os da última. O protocolo não aparece em nenhuma tela, e envios diferentes do mesmo tipo viram um card só.

**Efeito:**

- Um pedido feito por outra pessoa com o e-mail de um intercambista entra no card dele, com o nome que ela digitou, sem aviso de divergência.
- Um aluno que usou dois e-mails tem dois cards.
- Quando o aluno cita o protocolo, a equipe precisa procurá-lo na planilha.
- Em Concluídos, "N pedido(s)" conta disciplinas, não envios.

**Correção possível:** agrupar pelo protocolo dentro do card do aluno, mostrar o protocolo e destacar nome ou Nº USP divergentes.

<a id="g7"></a>
### G7. Contagens diferentes das do Painel dos servidores (baixa)

**Onde:** `obterPendentesPorTipo_` e `contarPendentesIntercambistas_` do [Painel dos servidores](../../../../sistemas/painel-servidores/src/Code.gs).

**Cenário:** o Painel conta **linhas** (disciplinas) com e-mail, normalizando maiúsculas e acentos, e mostra "N pedidos pendentes de inclusão". O gerenciador conta **alunos**, exige `Pendente` e `Inclusão` ou `Exclusão` exatos e o código da disciplina preenchido.

**Efeito:** um aluno com três disciplinas aparece como "3 pedidos pendentes" no Painel e como 1 no gerenciador. Uma linha com `pendente` em minúsculas, `Inclusao` sem acento ou sem código conta no Painel e não aparece no gerenciador.

**Correção possível:** a mesma regra nos dois lugares, com a unidade decidida pelo responsável (aluno, envio ou disciplina).

<a id="g8"></a>
### G8. Tela, acessibilidade e registro de execuções (baixa)

- Os cards são `div` clicáveis: não se abrem pelo teclado. As janelas fecham só pelo "×", que não é botão, sem Esc, sem prender o foco e sem devolvê-lo ao card.
- As duas opções de cada disciplina são caixas de marcar que se excluem, no lugar de opções de rádio.
- Erros aparecem em `alert()`; depois de salvar não há mensagem de sucesso.
- O motivo não tem limite de tamanho; um motivo começado por `=` vira fórmula.
- A busca dos concluídos devolve todos os resultados de uma vez.
- `Logger.log` registra o e-mail do aluno quando o e-mail de resultado falha.
- Um ponto positivo: tudo o que vem do servidor entra por `textContent`, sem risco de injetar HTML.

**Correção possível:** tratar na reescrita para o novo portal (decisão de 29/11/2026: sem mudança de visual ou ajuda agora).

<a id="g9"></a>
### G9. ID literal e sem homologação (média)

**Onde:** `SHEET_INTERCAMBISTAS_ID`.

**Cenário:** o ID da planilha dos pedidos está no código e não há Script Property `AMBIENTE`. Uma cópia do projeto para testes leria e gravaria a planilha real e mandaria e-mails de resultado reais.

**Efeito:** não dá para versionar o código no repositório público como está, nem homologar uma mudança com segurança.

**Correção possível:** ler a chave `MATRICULA_INTERCAMBISTAS` do `ID_INDEX`, com a coluna Homologação quando `AMBIENTE=homologacao`.
