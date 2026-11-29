# Riscos e achados — Formulário da 2ª via do BUSP

Achados da leitura do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). **Nada foi corrigido nem testado no Google**: cada item diz o cenário, o efeito e uma correção possível para quando o formulário for reescrito ou migrado para o novo portal. A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir é do responsável. Os achados do painel do Financeiro usam a letra R ([lista](../painel-financeiro/RISCOS_E_ACHADOS.md)) e os do gerenciador, a letra G ([lista](../gerenciador/RISCOS_E_ACHADOS.md)).

| # | Achado | Gravidade |
|---|---|---|
| [F1](#f1) | O comentário manda executar como o aluno | crítica, **a conferir** |
| [F2](#f2) | O e-mail de outro aluno vai ao navegador | alta |
| [F3](#f3) | A linha do pedido é gravada sem trava, célula por célula | alta |
| [F4](#f4) | O Nº USP digitado decide a pasta e altera o cadastro central | alta |
| [F5](#f5) | Pasta, B.O. e compartilhamento são criados antes da linha | média |
| [F6](#f6) | O aviso ao Financeiro pode falhar em silêncio | média |
| [F7](#f7) | Compartilhamento com o Financeiro só no momento do pedido | média |
| [F8](#f8) | O aluno não recebe recibo do pedido | média |
| [F9](#f9) | Pedidos repetidos não são barrados | baixa |
| [F10](#f10) | Caso de defeito: o aviso de chegada vem só do sistema da empresa do cartão | baixa |
| [F11](#f11) | IDs e endereço `/exec` literais, sem homologação | média |
| [F12](#f12) | Dados pessoais no registro de execuções | baixa |
| [F13](#f13) | Taxa, endereço, horário e prazo repetidos em muitos lugares | baixa |
| [F14](#f14) | Validações fracas de CPF e de arquivo | baixa |
| [F15](#f15) | Robustez e acessibilidade da página | baixa |
| [F16](#f16) | Textos e comentários desatualizados | baixa |

---

<a id="f1"></a>
### F1. O comentário manda executar como o aluno (crítica, a conferir)

**Onde:** cabeçalho do `Codigo.gs` ("Executar como: Usuário que acessa o app da web").

**Cenário:** com essa opção, todo o código roda com as permissões de **cada aluno**. Para o formulário funcionar, cada aluno precisaria poder: editar a planilha do BUSP (que tem CPF e e-mail de todos os pedidos e a lista do Financeiro); editar o cadastro central de alunos; criar pastas dentro da pasta raiz dos alunos, que guarda as pastas de todos (inclusive documentos de diplomas); ler a planilha de períodos. Os e-mails ao Financeiro sairiam da caixa do próprio aluno, com o nome "Serviço de Graduação — IPUSP".

**Efeito:** se a implantação seguir o comentário, as planilhas e a pasta raiz estão compartilhadas para edição com os alunos, e qualquer um deles pode abrir a planilha e ver os dados dos outros. Os formulários de [Trancamento Parcial](../../trancamento-parcial/MANUAL_OPERACAO.md) e [Trancamento Total](../../trancamento-total/DADOS_E_SEGURANCA.md) traziam o mesmo comentário, e a implantação real deles usa "Executar como: Eu"; por isso o estado real do BUSP precisa ser conferido, não presumido.

**Correção possível:** conferir em **Implantar → Gerenciar implantações** qual opção está em uso e quem tem acesso à planilha do BUSP, ao cadastro central e à pasta raiz. O padrão do repositório é "Executar como: Eu", com os alunos **sem** acesso às planilhas e às pastas.

<a id="f2"></a>
### F2. O e-mail de outro aluno vai ao navegador (alta)

**Onde:** `buscarAlunoCentralPorEmail_` (campo `erroDebug`) e `receberDadosIniciais` (`console.log`).

**Cenário:** quando o e-mail da sessão não é achado no cadastro central, o servidor devolve ao navegador o diagnóstico "Nenhuma linha bateu com … Exemplo lido na linha 2, coluna E-mail: <e-mail>", e a página o escreve no console. Em caso de exceção, devolve a mensagem técnica do erro.

**Efeito:** qualquer pessoa com login `@usp.br` que não esteja no cadastro (calouro, aluno de outra unidade, servidor) recebe o e-mail de um aluno do IP, sempre o mesmo, visível nas ferramentas do navegador.

**Correção possível:** tirar o `erroDebug` da resposta; se o diagnóstico for necessário, registrá-lo no servidor sem dados de terceiros.

<a id="f3"></a>
### F3. A linha do pedido é gravada sem trava, célula por célula (alta)

**Onde:** `submeterPedido`, passo 8 do [fluxo](FLUXOS_E_REGRAS.md#4-enviar-o-pedido).

**Cenário:** o número da linha nova é "última linha + 1", calculado fora de qualquer trava, e as 11 colunas são gravadas uma a uma. A trava do script só protege a criação da pasta do aluno e é solta antes. Dois alunos enviando ao mesmo tempo podem calcular o mesmo número de linha. Se faltar um título no meio, a gravação para com parte das colunas já escrita.

**Efeito:** dois pedidos misturados na mesma linha (nome de um, CPF e status de outro) e um deles perdido, com a pasta criada e, em Perda/Extravio, o Financeiro avisado. Uma linha pela metade, sem status, não aparece em nenhuma tela. O aluno vê erro e tenta de novo, criando outra pasta.

**Correção possível:** montar a linha inteira e gravá-la com `appendRow` dentro da trava, depois de conferir todos os títulos; só então criar arquivos ou mandar e-mails.

<a id="f4"></a>
### F4. O Nº USP digitado decide a pasta e altera o cadastro central (alta)

**Onde:** `garantirPastaAlunoCentral_`.

**Cenário:** o Nº USP vem do campo da página (preenchido pelo cadastro, mas editável) e não é conferido com o e-mail da sessão. Ele é usado para achar a pasta do aluno no cadastro central, que é o mesmo índice de pastas do [Gerenciador de Diplomas](../../emissao-diplomas/README.md). Se o número não existir no cadastro, o formulário **acrescenta uma linha** com esse Nº USP, o nome digitado e o e-mail da sessão.

**Efeito:** um erro de digitação (ou um número de outra pessoa) cria uma subpasta `BUSP` e a pasta do pedido dentro da pasta de **outro aluno**, ou cria no cadastro central um aluno com Nº USP errado e uma pasta nova na raiz, que o Diplomas passa a enxergar. O pedido na planilha fica com o Nº USP errado, e a equipe pode emitir o cartão para o número errado no Júpiter.

**Correção possível:** usar o Nº USP do cadastro quando o e-mail da sessão for achado e bloquear o campo nesse caso; quando não for achado, não gravar no cadastro central e deixar a pasta para a equipe confirmar.

<a id="f5"></a>
### F5. Pasta, B.O. e compartilhamento são criados antes da linha (média)

**Onde:** `submeterPedido`, passos 6 a 8.

**Cenário:** pasta do aluno, pasta do pedido, arquivo do B.O. e o compartilhamento com o Financeiro vêm antes da gravação na planilha. Um erro depois (coluna ausente, planilha inacessível, limite de tempo) não desfaz nada.

**Efeito:** pastas de pedido sem pedido na planilha, B.O. órfãos, pastas compartilhadas com o Financeiro sem pedido correspondente, e duplicatas a cada nova tentativa do aluno.

**Correção possível:** conferir planilha e títulos antes de criar qualquer coisa; registrar o pedido primeiro com um status provisório e criar a pasta em seguida.

<a id="f6"></a>
### F6. O aviso ao Financeiro pode falhar em silêncio (média)

**Onde:** `enviarNotificacaoFinanceiro_` e `obterEmailDestinoPedidos_`.

**Cenário:** o destino é a célula F2 da aba `Permissoes`, lida sem conferir se é um e-mail. Se ela estiver vazia, errada, ou se a cota de e-mails acabar, o erro vai só para o registro de execuções; o aluno vê "pedido registrado". O e-mail leva nome, Nº USP, CPF e e-mail do aluno em texto aberto.

**Efeito:** o pedido de Perda/Extravio fica parado em "Aguardando financeiro" até alguém do Financeiro abrir o painel por conta própria ou a equipe notar no Painel dos servidores (selo amarelo). Dados pessoais circulam por e-mail, e quem mexe na célula F2 decide para onde eles vão.

**Correção possível:** guardar o destino como configuração da equipe (Script Property ou lista de acesso), validar o formato, registrar na linha se o aviso saiu e mostrar no gerenciador os pedidos cujo aviso falhou; avaliar se o CPF precisa ir no e-mail.

<a id="f7"></a>
### F7. Compartilhamento com o Financeiro só no momento do pedido (média)

**Onde:** `submeterPedido`, passo 7; `compartilharSemNotificar_`.

**Cenário:** a pasta de cada pedido de Perda/Extravio é compartilhada com as pessoas que têm perfil `Financeiro` **naquele momento**. Ninguém tira o acesso depois. O compartilhamento usa o serviço avançado do Drive; se ele não estiver ativado no projeto, todas as tentativas falham e só o registro de execuções sabe.

**Efeito:** quem entra no Financeiro depois não vê as pastas dos pedidos antigos; quem sai continua vendo as pastas (com Recibo e Recolhimento dos alunos) até alguém tirar o acesso à mão, pasta por pasta.

**Correção possível:** decidir se o Financeiro precisa abrir a pasta (o painel cria os arquivos pela conta institucional e não depende disso); se precisar, compartilhar com um grupo e revisar o grupo, em vez de pessoas pasta a pasta.

<a id="f8"></a>
### F8. O aluno não recebe recibo do pedido (média)

**Onde:** `submeterPedido`.

**Cenário:** o formulário não manda e-mail ao aluno nem à equipe. A prova do pedido é só o protocolo na tela. Em Roubo/Furto, ninguém é avisado; a equipe vê o pedido pelo contador do Painel dos servidores ou abrindo o gerenciador.

**Efeito:** o aluno que fecha a página sem anotar o protocolo não tem registro do pedido; a equipe não tem como localizar o protocolo pelo gerenciador ([G10](../gerenciador/RISCOS_E_ACHADOS.md#g10)).

**Correção possível:** mandar ao aluno um recibo com o protocolo e o próximo passo, como fazem os formulários de Trancamento Total e de Colação de Grau 2.0 do repositório.

<a id="f9"></a>
### F9. Pedidos repetidos não são barrados (baixa)

**Onde:** `submeterPedido`.

**Cenário:** nada impede o mesmo e-mail de enviar o mesmo caso várias vezes (duplo clique é evitado pelo botão desativado, mas não um novo envio depois de recarregar).

**Efeito:** pedidos duplicados na planilha, pastas duplicadas e, em Perda/Extravio, vários e-mails ao Financeiro. A ajuda orienta o aluno a procurar o Serviço de Graduação, e a equipe cancela o repetido no gerenciador (só funciona em Roubo/Furto; Perda/Extravio não tem cancelamento na tela).

**Correção possível:** avisar quando já houver pedido do mesmo e-mail em andamento e pedir confirmação.

<a id="f10"></a>
### F10. Caso de defeito: o aviso de chegada vem só do sistema da empresa do cartão (baixa)

**Onde:** tela de defeito do `FormularioBusp.html` e seções da ajuda do aluno.

**Cenário:** o caso de defeito é atendido no balcão, onde a equipe recolhe o cartão com defeito e emite a 2ª via no Júpiter, e nada é gravado na planilha. Segundo o responsável (29/11/2026), quando a empresa do cartão despacha o cartão novo para a USP, o sistema dela manda **automaticamente** um e-mail ao aluno avisando que o cartão chegou. O Serviço de Graduação não manda aviso próprio, e o gerenciador só avisa pedidos da planilha com status `Emitido`. A tela diz "Quando o cartão novo chegar ao Instituto, você recebe um e-mail avisando", e a ajuda fala em "e-mail automático", sem dizer quem manda.

**Efeito:** o aluno recebe o aviso, mas de um remetente que a ajuda não cita, e nenhuma peça registra a emissão nem a chegada desse cartão. O card do Painel de Solicitações também diz "em caso de defeito, roubo/furto ou perda/extravio", embora o defeito não tenha pedido online.

**Correção possível:** o responsável quer que o aluno também receba um aviso do Serviço de Graduação, por um endereço que não recebe respostas; o método fica para depois (melhoria para o novo portal). Até lá, a ajuda pode dizer que o e-mail vem do sistema da empresa do cartão.

<a id="f11"></a>
### F11. IDs e endereço `/exec` literais, sem homologação (média)

**Onde:** constantes `ID_PLANILHA_BUSP`, `ID_PLANILHA_ALUNOS_CENTRAL`, `PASTA_RAIZ_ID_BRUTO`, `ID_PLANILHA_PERIODOS` e `URL_PAINEL_FINANCEIRO`.

**Cenário:** os IDs e o endereço do painel do Financeiro estão no código, e não há Script Property `AMBIENTE`. Uma cópia do projeto para testes gravaria na planilha real, criaria pastas reais, mudaria o cadastro central real e mandaria e-mails reais ao Financeiro.

**Efeito:** não dá para versionar o código no repositório público como está (URLs `/exec` de ferramentas da equipe ficam em Script Properties), nem homologar uma mudança com segurança.

**Correção possível:** ler `SEGUNDA_VIA_BUSP`, `PLANILHA_ALUNOS`, `PASTA_RAIZ_ALUNOS` e `PERIODOS` do `ID_INDEX`, com a coluna Homologação quando `AMBIENTE=homologacao`, e o endereço do painel de uma Script Property ([ambiente de homologação](../../AMBIENTE_DE_HOMOLOGACAO.md)).

<a id="f12"></a>
### F12. Dados pessoais no registro de execuções (baixa)

**Onde:** `garantirPastaAlunoCentral_`, `submeterPedido`, `buscarAlunoCentralPorEmail_`.

**Cenário:** o cadastro automático registra Nº USP e nome do aluno; a falha de compartilhamento registra o e-mail da pessoa do Financeiro; a falha do autopreenchimento registra a mensagem do erro.

**Efeito:** dados pessoais ficam no registro de execuções do projeto, visível a quem edita o projeto. A [regra do repositório](../../../seguranca/MINIMIZACAO_E_DADOS_DE_TESTE.md) é não registrar dados pessoais em log.

**Correção possível:** registrar só o `ID` do pedido e o tipo do erro.

<a id="f13"></a>
### F13. Taxa, endereço, horário e prazo repetidos em muitos lugares (baixa)

**Onde:** `obterInstrucoesPagamento` (taxa), `FormularioBusp.html` (tela de defeito) e `AjudaAluno.html`.

**Cenário:** o valor da taxa aparece uma vez no código e 8 vezes na ajuda; o local do balcão, 9 vezes entre a tela e a ajuda; o prazo médio de 15 dias úteis, 9 vezes. São informações que mudam ([modelo de conteúdo da ajuda](../../../ajuda/HELP_CONTENT_MODEL.md)).

**Efeito:** uma mudança de taxa, sala ou horário exige editar muitos pontos; um esquecido deixa o aluno com a informação errada.

**Correção possível:** uma fonte única para esses valores no novo portal; até lá, conferir todas as ocorrências a cada mudança ([manual](MANUAL_OPERACAO.md#taxa-local-horário-e-prazo)).

<a id="f14"></a>
### F14. Validações fracas de CPF e de arquivo (baixa)

- O CPF só precisa ter 11 dígitos: `111.111.111-11` é aceito.
- O B.O. é validado por uma lista de extensões proibidas: qualquer outra é aceita, inclusive arquivo sem extensão; o tipo vem do navegador. É o mesmo do [R12](../painel-financeiro/RISCOS_E_ACHADOS.md#r12) do Financeiro.
- O arquivo vai inteiro em base64 numa só chamada; perto de 15 MB, o envio pode demorar ou falhar pelo tamanho da chamada (a conferir).

**Correção possível:** conferir os dígitos verificadores do CPF; aceitar só PDF, JPG e PNG, conferindo o conteúdo.

<a id="f15"></a>
### F15. Robustez e acessibilidade da página (baixa)

**Onde:** `FormularioBusp.html`.

- A leitura do arquivo não trata erro: se o navegador falhar ao ler o B.O., a página fica parada sem mensagem.
- Os campos não têm `for`/`id` ligando rótulo e campo, nem `autocomplete`; o Nº USP e o CPF não usam teclado numérico no celular.
- A zona do anexo é uma `div` clicável, fora da ordem do teclado.
- Erros de carga aparecem num `alert`; a página não usa o tema GRADIP.

**Correção possível:** tratar na reescrita para o novo portal.

<a id="f16"></a>
### F16. Textos e comentários desatualizados (baixa)

- O cabeçalho do código diz que o painel do Financeiro está "a construir" e que o gerenciador é "novo card no painel-graduacao existente"; os dois são projetos próprios e estão em uso.
- A constante `ABA_ALUNOS_CENTRAL` (`Página`) não é usada: o código lê a primeira aba (o Gerenciador de Diplomas declara `Página1`).
- O `doGet` serve `FormularioBUSP`, e o arquivo entregue se chama `FormularioBusp.html` ([inventário](INVENTARIO_LEGADO.md#fontes-recebidas)).
- Os textos ao aluno dizem "Serviço de Apoio Financeiro"; o status diz "Serviço **Técnico** de Apoio Financeiro".
- A saudação do e-mail ao Financeiro usa a hora do relógio do projeto, não a constante `TIMEZONE` (o mesmo do [R7](../painel-financeiro/RISCOS_E_ACHADOS.md#r7)).

**Correção possível:** revisar na reescrita.
