# Riscos e achados — Painel do Financeiro do BUSP

Achados da leitura do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). **Nada foi corrigido nem testado no Google**: cada item diz o cenário, o efeito e uma correção possível para quando o painel for reescrito ou migrado para o novo portal. A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir é do responsável.

| # | Achado | Gravidade |
|---|---|---|
| [R1](#r1) | O e-mail ao aluno sai antes da gravação na planilha | alta |
| [R2](#r2) | O pedido pode ficar preso em `PROCESSANDO…`, invisível | alta |
| [R3](#r3) | A gravação final usa o número da linha, não o `ID` | alta |
| [R4](#r4) | Arquivos órfãos e duplicados no Drive | média |
| [R5](#r5) | Dois anexos de 15 MB podem passar do limite do e-mail | média |
| [R6](#r6) | Ordenação pela data em texto `dd/MM` | média |
| [R7](#r7) | Saudação pelo fuso do projeto | baixa |
| [R8](#r8) | Status comparado de jeitos diferentes pelas peças | média |
| [R9](#r9) | Painel dos servidores lê a planilha pela posição | média |
| [R10](#r10) | Não registra quem confirmou | média |
| [R11](#r11) | Lista de acesso própria e leitura da aba inteira | média |
| [R12](#r12) | Arquivo validado por lista de bloqueio | baixa |
| [R13](#r13) | IDs literais e sem homologação | média |
| [R14](#r14) | "Já processados" não é histórico; dados enviados sem uso | baixa |
| [R15](#r15) | Robustez da página | baixa |
| [R16](#r16) | Links do Drive abrem com a conta de quem usa | baixa |
| [R17](#r17) | Textos que não batem com o status | baixa |

---

<a id="r1"></a>
### R1. O e-mail ao aluno sai antes da gravação na planilha (alta)

**Onde:** `confirmarPedido`, passos 11 e 12 do [fluxo](FLUXOS_E_REGRAS.md#4-confirmar-um-pedido).

**Cenário:** o e-mail é enviado e só depois o código procura as colunas `Recibo (link)`, `Recolhimento (link)` e `Data Confirmação Financeiro` e grava. Qualquer erro nessa etapa cai na reversão, que volta o status para `Aguardando…`. Gatilhos concretos: um desses três títulos renomeado ou apagado na planilha; a trava final não sair em 15 s; erro de escrita na planilha. Uma gravação parcial também é possível (por exemplo, os links gravados e o status não).

**Efeito:** o aluno recebe "recolhimento confirmado", mas o pedido volta para a lista de pendentes do Financeiro, que confirma de novo: **segundo e-mail** ao aluno e **mais dois arquivos** iguais na pasta. Se o título estiver errado, a cada tentativa sai outro e-mail.

**Correção possível:** procurar todas as colunas exigidas antes de começar (junto com a reserva); gravar links, data e status antes do e-mail, ou gravar um estado intermediário (por exemplo, "arquivos guardados, e-mail pendente") e mandar o e-mail por último, sem reverter o status se só o e-mail falhar; registrar se o e-mail saiu.

<a id="r2"></a>
### R2. O pedido pode ficar preso em `PROCESSANDO…`, invisível (alta)

**Onde:** reserva no passo 5 e reversão no `catch` de `confirmarPedido`.

**Cenário:** a volta para `Aguardando…` depende de pegar a trava em até 15 s e de conseguir escrever na planilha. Se a trava não sair, a própria reversão lança outro erro (que substitui a mensagem original). Se a execução for encerrada antes de chegar ao `catch` (por exemplo, pelo limite de tempo de execução do Apps Script durante um envio lento), a reversão nem roda.

**Efeito:** o pedido fica com `PROCESSANDO…`. Ele não aparece em "Pendentes" nem em "Já processados", e o Painel dos servidores não o conta (só conta três status). Ninguém é avisado. O aluno pode ter recebido o e-mail ou não, e os arquivos podem existir ou não.

**Correção possível:** gravar com a reserva a data e o e-mail de quem reservou; mostrar no painel (e contar no Painel dos servidores) pedidos em `PROCESSANDO…` há mais de alguns minutos, com opção de liberar; preservar a mensagem do erro original quando a reversão falhar. Enquanto isso, o [manual](MANUAL_OPERACAO.md#pedido-sumiu-da-lista-preso-em-processando) traz como destravar à mão.

<a id="r3"></a>
### R3. A gravação final usa o número da linha, não o `ID` (alta)

**Onde:** `confirmarPedido`: a linha é achada no passo 4 e reutilizada nos passos 12 e na reversão.

**Cenário:** entre a reserva e a gravação final passam o upload, a criação dos arquivos e o envio do e-mail, sem trava ativa. Se nesse intervalo alguém ordenar a aba `Pedidos`, apagar ou inserir uma linha acima, o número da linha passa a apontar para outro pedido. O formulário e o gerenciador não fazem isso (o formulário só acrescenta linhas no fim, e o gerenciador não mexe em linhas); o risco vem de edição manual na planilha, ou de um filtro que ordene a aba.

**Efeito:** links, data e `Pendente de Emissão` gravados na linha de **outro aluno**, ou a reversão devolvendo outro pedido para `Aguardando…`. O pedido certo fica em `PROCESSANDO…` (R2).

**Correção possível:** antes de cada gravação, achar a linha de novo pelo `ID` e conferir que o status ainda é `PROCESSANDO…`; recusar e registrar se não for.

<a id="r4"></a>
### R4. Arquivos órfãos e duplicados no Drive (média)

**Onde:** passos 9 a 12.

**Cenário:** os dois arquivos são criados **antes** de conferir se o pedido tem e-mail e antes do envio e da gravação. Qualquer erro depois disso reverte o status, mas não apaga os arquivos. O nome é fixo (`Recibo - <Nome>`), e o Drive aceita nomes repetidos.

**Efeito:** a cada tentativa, mais um par de arquivos na pasta do pedido; a equipe e o Financeiro não sabem qual é o válido. Se só o primeiro arquivo foi criado, fica um Recibo sem Recolhimento.

**Correção possível:** fazer todas as validações (e-mail, colunas, tamanho somado) antes de criar arquivos; no erro depois da criação, mandar os arquivos criados para a lixeira ou reaproveitá-los na próxima tentativa; gravar o ID do arquivo na planilha logo após criá-lo.

<a id="r5"></a>
### R5. Dois anexos de 15 MB podem passar do limite do e-mail (média)

**Onde:** `MAX_UPLOAD_BYTES` (15 MB por arquivo) e `enviarEmailConfirmacaoAluno_`.

**Cenário:** o servidor aceita até 15 MB em cada arquivo, ou seja, até 30 MB no total. As cotas publicadas do Apps Script limitam o tamanho somado dos anexos de uma mensagem a 25 MB (conferir na página de cotas do Google na hora da correção). A página não confere tamanho antes de enviar: os dois arquivos sobem em base64, cerca de um terço maiores.

**Efeito:** com dois arquivos grandes, o envio falha depois de os arquivos estarem no Drive (R4), e o status volta. O Financeiro vê uma mensagem técnica do Google e tenta de novo, com o mesmo resultado.

**Correção possível:** limitar o total (por exemplo, 20 MB somados) e conferir o tamanho já na página; ou mandar links em vez de anexos.

<a id="r6"></a>
### R6. Ordenação pela data em texto `dd/MM` (média)

**Onde:** `obterPedidosPendentes` e `obterPedidosProcessados` ordenam com `localeCompare` sobre o texto `dd/MM/yyyy HH:mm`.

**Cenário:** o texto começa pelo dia. Exemplo: um pedido de 02/12/2026 vem **antes** de um de 15/11/2026 na lista de pendentes, que deveria estar do mais antigo para o mais novo. Pedidos com data inválida (texto vazio) vão para o topo.

**Efeito:** o pedido mais antigo pode ficar no meio da lista e esperar mais; "Já processados" também sai fora de ordem.

**Correção possível:** ordenar pelo valor da data (milissegundos) e formatar só para mostrar.

<a id="r7"></a>
### R7. Saudação pelo fuso do projeto (baixa)

**Onde:** `saudacaoPorHorario_` usa `new Date().getHours()`.

**Cenário:** `getHours()` usa o fuso configurado no manifesto do projeto (`appsscript.json`), que **não foi entregue**. A constante `TIMEZONE` (`America/Sao_Paulo`) só é usada para formatar datas.

**Efeito:** se o fuso do projeto não for o de São Paulo, o aluno recebe "Bom dia" à tarde, por exemplo. Se for, não há problema hoje.

**Correção possível:** calcular a hora com `Utilities.formatDate(new Date(), TIMEZONE, "H")`; conferir o `timeZone` do manifesto.

<a id="r8"></a>
### R8. Status comparado de jeitos diferentes pelas peças (média)

**Onde:** o Financeiro, o formulário e o gerenciador comparam exatamente; o Painel dos servidores compara em minúsculas.

**Cenário:** as três peças usam hoje textos de status idênticos ([modelo de dados](../MODELO_DE_DADOS.md#valores-da-coluna-status)). Mas se alguém corrigir um status à mão com outra grafia (`Aguardando serviço técnico de apoio financeiro`, sem acento, com espaço duplo), o Painel dos servidores ainda conta o pedido no selo amarelo, e o painel do Financeiro **não o lista**.

**Efeito:** a equipe vê "1 aguardando financeiro" e o Financeiro vê "Nenhum pedido pendente".

**Correção possível:** uma só função de normalização do status (minúsculas, sem acento, espaços colapsados) usada por todas as peças ([contratos C3 e D2](../CONTRATOS_ENTRE_AS_PECAS.md#4-divergências-entre-as-peças)).

<a id="r9"></a>
### R9. Painel dos servidores lê a planilha pela posição (média)

**Onde:** `contarPendentesBusp_` e `contarAguardandoFinanceiroBusp_` no [`Code.gs` do Painel dos servidores](../../../../sistemas/painel-servidores/src/Code.gs): primeira aba, coluna D (nome) e coluna I (status).

**Cenário:** o painel do Financeiro acha as colunas pelo título e continua funcionando se alguém inserir uma coluna antes de `Status` ou mover a aba `Pedidos`. O Painel dos servidores não.

**Efeito:** contagem zerada ou errada no card "2ª Via do BUSP", sem erro na tela (a falha vai só para o log).

**Correção possível:** no Painel dos servidores, achar a aba pelo nome e as colunas pelo título. Até lá, manter `Pedidos` como primeira aba e `Nome`/`Status` em D/I ([contratos C10–C11](../CONTRATOS_ENTRE_AS_PECAS.md#2-contratos-que-o-painel-dos-servidores-impõe)).

<a id="r10"></a>
### R10. Não registra quem confirmou (média)

**Onde:** passo 12 grava só a data em `Data Confirmação Financeiro`.

**Cenário:** o e-mail de quem confirmou é conhecido (a autorização o lê), mas não é gravado em lugar nenhum. Não há auditoria no padrão de [`docs/auditoria/MODELO.md`](../../../auditoria/MODELO.md), nem registro de tentativas que falharam.

**Efeito:** num processo que envolve pagamento, não dá para saber, pela planilha, quem confirmou cada recolhimento, nem reconstruir o que aconteceu num erro (R1, R2).

**Correção possível:** gravar o e-mail de quem confirmou numa coluna nova ou adotar o modelo de auditoria do repositório na reescrita.

<a id="r11"></a>
### R11. Lista de acesso própria e leitura da aba inteira (média)

**Onde:** `obterEmailsPorPerfil_` lê as colunas A a D da linha 2 até a última linha da aba `Permissoes`.

**Cenário:** a lista fica dentro da planilha do BUSP, fora da planilha comum `PERMISSOES_DE_ACESSO`. Quem pode editar a planilha do BUSP (a equipe e a conta que executa as peças) pode dar acesso ao painel do Financeiro. A mesma lista decide com quem o formulário compartilha a pasta de cada pedido ([formulário](../formulario/FLUXOS_E_REGRAS.md#4-enviar-o-pedido)). Pelo código do formulário, a aba tem a "Tabela 1" em A a D e a "Tabela 2" **ao lado**, em F e G (o e-mail que recebe o aviso de pedido novo, na célula F2); a Tabela 2 não entra na leitura. Só uma tabela **abaixo** da Tabela 1, nas mesmas colunas, seria lida também.

**Efeito:** acesso concedido sem passar pela lista oficial; possível acesso indevido se alguém escrever, abaixo da Tabela 1, um e-mail na coluna C e `Financeiro` na D.

**Correção possível:** mover a lista para uma aba própria em `PERMISSOES_DE_ACESSO` (como os outros sistemas) ou limitar a leitura à tabela 1 por título; conferir o layout atual da aba.

<a id="r12"></a>
### R12. Arquivo validado por lista de bloqueio (baixa)

**Onde:** `decodificarArquivo_`.

**Cenário:** o servidor recusa 16 extensões e aceita qualquer outra (`.zip`, `.docx`, `.svg`, sem extensão). O tipo (MIME) é o que o navegador informa. O filtro `accept` da página só vale para a escolha por clique; arrastar um arquivo passa por cima dele.

**Efeito:** um arquivo inesperado pode ir anexado ao e-mail do aluno e ficar na pasta do pedido. Quem envia é alguém autorizado do Financeiro, o que reduz o risco.

**Correção possível:** aceitar só PDF, JPG e PNG no servidor, conferindo a extensão e os primeiros bytes do conteúdo.

<a id="r13"></a>
### R13. IDs literais e sem homologação (média)

**Onde:** constantes `ID_PLANILHA_BUSP`, `ID_PLANILHA_ALUNOS_CENTRAL` (sem uso) e `PASTA_RAIZ_ID_BRUTO`.

**Cenário:** os IDs estão no código, e não há Script Property `AMBIENTE`. Uma cópia do projeto para testes leria e gravaria a planilha real e mandaria e-mails reais.

**Efeito:** não dá para versionar o código no repositório público como está, nem homologar uma mudança com segurança.

**Correção possível:** ler as chaves `SEGUNDA_VIA_BUSP` e `PASTA_RAIZ_ALUNOS` do `ID_INDEX`, com a coluna Homologação quando `AMBIENTE=homologacao` ([ambiente de homologação](../../AMBIENTE_DE_HOMOLOGACAO.md)); apagar a constante sem uso.

<a id="r14"></a>
### R14. "Já processados" não é histórico; dados enviados sem uso (baixa)

**Onde:** `obterPedidosProcessados` e `renderizarLista`.

**Cenário:** a aba só lista `Pendente de Emissão`. Quando o gerenciador marca o pedido como `Emitido`, ele some dali. O servidor manda os links do Recibo e do Recolhimento de cada pedido, que a página não mostra. O CPF de todos os pendentes vai ao navegador ao abrir a página, embora só apareça no detalhe.

**Efeito:** o Financeiro não tem um histórico do que confirmou; dados pessoais e links trafegam sem uso.

**Correção possível:** decidir se o Financeiro precisa de histórico (e de quais campos); mandar ao navegador só o que a tela mostra, e o CPF só ao abrir o detalhe.

<a id="r15"></a>
### R15. Robustez da página (baixa)

**Onde:** `DashboardFinanceiro.html`.

- `lerArquivoComoBase64_` não trata erro de leitura: se o navegador falhar ao ler o arquivo, a camada "Processando..." não some.
- Depois de confirmar, a janela fecha sem mensagem de sucesso.
- Um erro ao abrir "Já processados" mostra a tela de bloqueio **por cima** da lista, que continua visível.
- A classe `arrastando` é aplicada ao arrastar, mas não tem estilo: não há retorno visual.
- O "×" de fechar é um `span` sem teclado; a janela não fecha com Esc e não prende o foco.
- Com a aba `Pedidos` sem nenhuma linha de dados, confirmar dá um erro técnico do Google em vez de "Pedido não encontrado".

**Correção possível:** tratar na reescrita para o novo portal.

<a id="r16"></a>
### R16. Links do Drive abrem com a conta de quem usa (baixa)

**Onde:** link "Ver comprovante de pagamento do aluno" (`Anexo do Aluno`).

**Cenário:** o script roda como a conta institucional, mas o link é aberto pelo navegador com a conta da pessoa do Financeiro. O formulário atual não pede mais comprovante em Perda/Extravio: o link só aparece em linhas antigas ou preenchidas à mão ([contratos D6](../CONTRATOS_ENTRE_AS_PECAS.md#4-divergências-entre-as-peças)). Para os pedidos novos, o formulário compartilha a **pasta do pedido** como leitor com cada pessoa de perfil `Financeiro`, no momento do pedido ([F7](../formulario/RISCOS_E_ACHADOS.md#f7)); quem entrar no Financeiro depois não recebe as pastas antigas. O valor da célula vai direto para o `href`, sem conferir se é um endereço `https://`.

**Efeito:** "Você precisa de acesso" ao abrir um comprovante antigo, se a permissão não existir; uma pessoa nova no Financeiro não abre as pastas dos pedidos anteriores à entrada dela.

**Correção possível:** na reescrita, tirar o link de comprovante (ou renomeá-lo) e aceitar só links `https://drive.google.com/`; compartilhar pelo perfil, não pessoa a pessoa.

<a id="r17"></a>
### R17. Textos que não batem com o status (baixa)

- O e-mail diz "Serviço de Apoio Financeiro"; o status diz "Serviço **Técnico** de Apoio Financeiro".
- O e-mail diz "Em emissão pelo Serviço de Graduação" quando o status é `Pendente de Emissão`.
- A saudação usa o primeiro nome do campo `Nome` da planilha, que é o nome digitado pelo aluno no formulário (ou trazido do cadastro central). Se o aluno usa nome social e ele não é o que foi digitado, o e-mail não o usa.

**Correção possível:** revisar os textos com o Serviço de Graduação na reescrita.
