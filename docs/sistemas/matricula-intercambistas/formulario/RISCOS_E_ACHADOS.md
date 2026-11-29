# Riscos e achados — Formulário de Matrícula dos Intercambistas

Achados da leitura do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). **Nada foi corrigido nem testado no Google**: cada item diz o cenário, o efeito e uma correção possível para quando o formulário for reescrito ou migrado para o novo portal. A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir é do responsável.

| # | Achado | Gravidade |
|---|---|---|
| [F1](#f1) | O e-mail do pedido é o digitado, sem conferência de login | crítica |
| [F2](#f2) | Qualquer pessoa consulta os pedidos de qualquer e-mail | crítica |
| [F3](#f3) | O comentário diz que o Web App roda como o aluno | crítica, **a conferir** |
| [F4](#f4) | O período falha aberto | alta |
| [F5](#f5) | Textos gravados sem limpeza: fórmulas e tamanho | média |
| [F6](#f6) | A lista de disciplinas "matriculadas" ignora o resultado | média |
| [F7](#f7) | A planilha é lida e gravada pela posição | média |
| [F8](#f8) | IDs literais e sem homologação | média |
| [F9](#f9) | Rastro e protocolo | baixa |
| [F10](#f10) | Funções do servidor expostas sem necessidade | média |
| [F11](#f11) | Dados pessoais no registro de execuções | baixa |
| [F12](#f12) | Tela só em português e sem ajuda | baixa |

---

<a id="f1"></a>
### F1. O e-mail do pedido é o digitado, sem conferência de login (crítica)

**Onde:** `gravarSolicitacao` usa `dados.email`, `dados.nome` e `dados.numeroUSP` vindos da página; o campo de e-mail é editável.

**Cenário:** o servidor não compara o e-mail do pedido com o da sessão nem confere o domínio. Qualquer pessoa com o link, inclusive sem conta USP, pode registrar inclusões e exclusões em nome de outro e-mail, nome e Nº USP.

**Efeito:** pedidos falsos de exclusão ou de inclusão em nome de um intercambista; o e-mail de confirmação, em nome do Serviço de Graduação, vai para **qualquer endereço digitado**, o que permite usar o formulário para mandar mensagens a terceiros. O gerenciador agrupa os pedidos por esse e-mail.

**Correção possível:** gravar sempre o e-mail da sessão e recusar o envio sem ele; decidir com o responsável qual conta os intercambistas usam (USP ou pessoal) e conferir isso no servidor.

<a id="f2"></a>
### F2. Qualquer pessoa consulta os pedidos de qualquer e-mail (crítica)

**Onde:** `buscarAluno(emailBusca)`, chamável pela página.

**Cenário:** a página chama a função com o que estiver no campo de e-mail. O servidor responde com o nome, o Nº USP e as disciplinas de quem já fez pedido com aquele e-mail, sem conferir se é o próprio aluno.

**Efeito:** basta digitar o e-mail de um intercambista para ver os dados e as disciplinas dele, ou chamar a função em série para descobrir quem tem pedidos.

**Correção possível:** buscar só pelo e-mail da sessão, dentro do servidor, e não aceitar o e-mail como parâmetro.

<a id="f3"></a>
### F3. O comentário diz que o Web App roda como o aluno (crítica, a conferir)

**Onde:** comentário de `autorizarEnvioDeEmail`.

**Cenário:** o comentário diz que o Web App "roda como 'usuário que acessa'" e que cada conta precisa autorizar o envio de e-mail. Nesse modo, o código abre as duas planilhas **com a conta do aluno**: cada intercambista precisaria de edição na planilha dos pedidos (com os dados de todos) e de leitura em `PERIODOS`. O e-mail de confirmação sairia da caixa do próprio aluno, com o nome "Serviço de Graduação — IPUSP".

**Efeito:** se for assim, todos os alunos com acesso à planilha podem ler e mudar os pedidos de todos, inclusive as decisões do gerenciador. Se a implantação for "Executar como: Eu", essa exposição não existe, mas o e-mail da sessão só é informado para contas do mesmo domínio da conta que publicou.

**Correção possível:** conferir, só olhando, a opção em **Implantar → Gerenciar implantações** e quem tem acesso à planilha. O padrão do repositório é "Executar como: Eu", com a conferência de identidade no servidor.

<a id="f4"></a>
### F4. O período falha aberto (alta)

**Onde:** `verificarPeriodo`.

**Cenário:** sem a linha em `PERIODOS`, com um valor diferente de `Contínuo` e `Sazonal` na coluna C, ou com qualquer erro de leitura, o período é considerado **aberto**. O comentário diz que isso é de propósito ("não deve travar o acesso do aluno").

**Efeito:** renomear a linha, digitar outro tipo ou perder o acesso à planilha abre a inclusão e a exclusão fora do prazo, sem aviso a ninguém. Os outros formulários do repositório fecham nesse caso.

**Correção possível:** fechar com uma mensagem clara quando a linha não for achada ou não puder ser lida.

<a id="f5"></a>
### F5. Textos gravados sem limpeza: fórmulas e tamanho (média)

**Onde:** `gravarSolicitacao`, gravação com `setValues`.

**Cenário:** nome, código da disciplina, turma e observações vão para a planilha como vieram. O Sheets trata um texto começado por `=` como fórmula. Não há limite de tamanho nem remoção de caracteres de controle.

**Efeito:** uma fórmula gravada pode mostrar outro valor, buscar dados de outras células ou quebrar a leitura do gerenciador; um texto muito longo passa a ocupar a planilha e o e-mail.

**Correção possível:** como nos outros formulários do repositório: limite de tamanho, remoção de caracteres de controle e `'` antes de `=`, `+`, `-` e `@`.

<a id="f6"></a>
### F6. A lista de disciplinas "matriculadas" ignora o resultado (média)

**Onde:** `buscarAluno`.

**Cenário:** toda linha de `Inclusão` conta como disciplina matriculada, mesmo pendente ou **indeferida**. Uma linha de `Exclusão` com situação `Concluído` tira a disciplina da lista, mesmo quando a exclusão foi **indeferida**. O código é comparado como texto exato: `PSA0101` e `psa0101` são disciplinas diferentes.

**Efeito:** na exclusão, o aluno vê como matriculada uma disciplina que não foi incluída, e deixa de ver uma que continua matriculada porque a exclusão foi negada. Na inclusão, a lista "já solicitadas" mistura as três situações.

**Correção possível:** considerar a coluna `Resultado` (L): incluída = inclusão deferida sem exclusão deferida depois; comparar códigos normalizados.

<a id="f7"></a>
### F7. A planilha é lida e gravada pela posição (média)

**Onde:** `COL` e `getSheets()[0]`.

**Cenário:** o formulário, o gerenciador e o Painel dos servidores usam a **primeira aba** e as colunas pela posição (A a N). Nada confere os títulos.

**Efeito:** inserir uma coluna, reordenar ou criar uma aba antes da de pedidos faz as três peças lerem e gravarem no lugar errado, sem erro na tela.

**Correção possível:** achar a aba pelo nome e as colunas pelo título, com erro claro quando faltar uma.

<a id="f8"></a>
### F8. IDs literais e sem homologação (média)

**Onde:** `SHEET_INTERCAMBISTAS_ID` e `SHEET_PERIODOS_ID`.

**Cenário:** os IDs estão no código e não há Script Property `AMBIENTE`. Uma cópia do projeto para testes leria `PERIODOS` real, gravaria na planilha real e mandaria e-mails reais.

**Efeito:** não dá para versionar o código no repositório público como está, nem homologar uma mudança com segurança.

**Correção possível:** ler as chaves `MATRICULA_INTERCAMBISTAS` e `PERIODOS` do `ID_INDEX`, com a coluna Homologação quando `AMBIENTE=homologacao`.

<a id="f9"></a>
### F9. Rastro e protocolo (baixa)

- O protocolo é a data e a hora com três dígitos aleatórios. Dentro da trava, dois envios no mesmo segundo têm uma chance em 900 de repetir o protocolo.
- O carimbo vai como texto `dd/MM/yyyy HH:mm:ss`; a planilha pode ou não convertê-lo em data, conforme a localidade.
- O e-mail de confirmação não traz o protocolo, e o gerenciador não o mostra: o aluno tem o número só na tela.
- Nada registra se o e-mail de confirmação saiu.

**Correção possível:** protocolo sem colisão (por exemplo, sequencial sob a trava), gravar a data como data e incluir o protocolo no e-mail e no gerenciador.

<a id="f10"></a>
### F10. Funções do servidor expostas sem necessidade (média)

**Onde:** as 17 funções sem `_` no fim ([inventário](INVENTARIO_LEGADO.md#servidor-códigogs--28-funções)).

**Cenário:** além das cinco que a página usa, ficam chamáveis por qualquer visitante, entre outras: `gravarSolicitacao(dados, tipo)` com **qualquer** texto de tipo (um tipo desconhecido é conferido contra o período de exclusão e gravado como veio), `configurarPlanilhaIntercambistas` (reescreve o cabeçalho e o formato da coluna E) e `autorizarEnvioDeEmail` (manda um e-mail de teste).

**Efeito:** linhas com tipos que nenhuma tela mostra, mas que o Painel dos servidores ignora e o gerenciador nunca lista; mudanças de formato na planilha por quem só tem o link.

**Correção possível:** terminar com `_` toda função que a página não precisa chamar e validar o tipo no servidor.

<a id="f11"></a>
### F11. Dados pessoais no registro de execuções (baixa)

**Onde:** `Logger.log` em `gravarSolicitacao`.

**Cenário:** cada envio grava duas linhas no registro de execuções com o e-mail do aluno, e uma falha grava o e-mail com o erro. A regra do repositório é não registrar dados pessoais em log ([minimização](../../../seguranca/MINIMIZACAO_E_DADOS_DE_TESTE.md)).

**Correção possível:** registrar só o protocolo e o tipo.

<a id="f12"></a>
### F12. Tela só em português e sem ajuda (baixa)

- O card do Painel de Solicitações e os e-mails são bilíngues ("For exchange students"), mas a tela do formulário está só em português.
- Não há Central de Ajuda nem texto sobre o que acontece depois do envio, além do protocolo.
- Um erro ao carregar os dados iniciais não aparece na tela.
- O campo de disciplina aceita "código e/ou nome": o gerenciador e a lista do aluno comparam o texto exato.

**Correção possível:** tratar na reescrita para o novo portal (decisão de 29/11/2026: sem mudança de visual ou ajuda agora).
