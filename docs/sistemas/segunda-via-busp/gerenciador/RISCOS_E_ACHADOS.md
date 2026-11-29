# Riscos e achados — Gerenciador do BUSP

Achados da leitura do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). **Nada foi corrigido nem testado no Google**: cada item diz o cenário, o efeito e uma correção possível para quando o gerenciador for reescrito ou migrado para o novo portal. A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir é do responsável. Os achados do painel do Financeiro usam a letra R ([lista](../painel-financeiro/RISCOS_E_ACHADOS.md)) e os do formulário, a letra F ([lista](../formulario/RISCOS_E_ACHADOS.md)).

| # | Achado | Gravidade |
|---|---|---|
| [G1](#g1) | Nenhuma conferência de quem usa | crítica |
| [G2](#g2) | O aviso pode ficar preso em `ENVIANDO…` e grava pelo número da linha | alta |
| [G3](#g3) | Título da coluna do aviso mudado faz os emitidos voltarem a "Aguardando aviso" | média |
| [G4](#g4) | Ordenação pela data em texto `dd/MM` | média |
| [G5](#g5) | Listas guardadas no navegador até recarregar a página | média |
| [G6](#g6) | Rastro incompleto do que a equipe fez | média |
| [G7](#g7) | Emissão gravada pela metade se faltar a coluna do carimbo | baixa |
| [G8](#g8) | Nada registra se o e-mail de emissão saiu | baixa |
| [G9](#g9) | Regras que dependem só do status | baixa |
| [G10](#g10) | O protocolo do aluno não aparece no gerenciador | média |
| [G11](#g11) | ID literal e sem homologação | média |
| [G12](#g12) | A Central de Ajuda não bate com o código em alguns pontos | baixa |
| [G13](#g13) | Robustez e acessibilidade da página | baixa |
| [G14](#g14) | Textos dos e-mails | baixa |

---

<a id="g1"></a>
### G1. Nenhuma conferência de quem usa (crítica)

**Onde:** todas as funções chamáveis pela página; o cabeçalho do código diz "sem checagem extra de perfil no código".

**Cenário:** o Web App é pretendido como "Qualquer pessoa com uma conta do Google", executando como a conta institucional. Quem tiver o link (encaminhado, salvo no histórico de um computador compartilhado, vazado) abre a página e chama as funções diretamente, sem passar pela tela.

**Efeito:** a pessoa vê nome, Nº USP, CPF, observações e os links de B.O., Recibo e Recolhimento de **todos** os pedidos, em seis listas; pode marcar pedidos como emitidos, cancelá-los e disparar e-mails aos alunos em nome do Serviço de Graduação. Se a conta for de fora da USP, o Google não informa o e-mail dela e os carimbos gravam `por desconhecido`. Os links do Drive só abrem para quem tem permissão nos arquivos, mas a lista de dados pessoais não depende disso.

**Correção possível:** conferir no servidor, em toda função chamável, o login `@usp.br` e a presença na aba `GERENCIADOR_BUSP` da planilha `PERMISSOES_DE_ACESSO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)), como fazem o Painel dos servidores e o Gerenciador de Abertura de Habilitações; recusar quando o e-mail vier vazio. Até lá, tratar o link como dado restrito.

<a id="g2"></a>
### G2. O aviso pode ficar preso em `ENVIANDO…` e grava pelo número da linha (alta)

**Onde:** `avisarDisponibilidadeRetirada`, passos 6 a 9 do [fluxo](FLUXOS_E_REGRAS.md#5-avisar-a-retirada-e-reenviar).

**Cenário:** a reserva `ENVIANDO…` é gravada, a trava é solta, o e-mail sai e só então o carimbo final é gravado, com uma trava nova de até 10 s e no número de linha achado no começo. Se a trava final não sair, se a escrita falhar ou se a execução for interrompida depois do e-mail, nada volta a célula. Se nesse intervalo alguém ordenar ou apagar linhas da aba `Pedidos`, a linha guardada aponta para outro pedido (o mesmo problema do [R3](../painel-financeiro/RISCOS_E_ACHADOS.md#r3) do Financeiro).

**Efeito:** o aluno recebeu o aviso, mas a célula fica `ENVIANDO…`. O pedido continua em "Aguardando aviso" e qualquer nova tentativa recebe "Já existe um envio em andamento", para sempre. Com a linha trocada, o carimbo ou a reserva vão parar no pedido de outro aluno.

**Correção possível:** gravar com a reserva a data e quem reservou; considerar vencida a reserva com mais de alguns minutos; achar a linha de novo pelo `ID` antes de cada gravação. Enquanto isso, o [manual](MANUAL_OPERACAO.md#aviso-preso-em-enviando) traz como destravar à mão.

<a id="g3"></a>
### G3. Título da coluna do aviso mudado faz os emitidos voltarem a "Aguardando aviso" (média)

**Onde:** `obterOuCriarColunaPedido_` e `lerPedidosPorStatus_`.

**Cenário:** as colunas `Aviso Retirada Enviado` e `Data Cancelamento/Responsável` são opcionais na leitura e criadas no fim da aba quando faltam. Se alguém mudar o título de uma delas (um acento, um espaço), a leitura passa a tratá-la como ausente e a próxima ação cria **outra** coluna com o título certo, vazia.

**Efeito:** todos os pedidos `Emitido` voltam a aparecer em "Aguardando aviso", e "Avisar aluno" manda o e-mail de novo **sem** a confirmação de reenvio, porque a coluna nova está vazia. Os carimbos antigos ficam na coluna de título errado.

**Correção possível:** tratar as colunas como obrigatórias depois de criadas (falhar com mensagem clara em vez de criar outra); manter um teste que confira os títulos.

<a id="g4"></a>
### G4. Ordenação pela data em texto `dd/MM` (média)

**Onde:** `lerPedidosPorStatus_`.

**Cenário:** a data é formatada `dd/MM/yyyy HH:mm` e as listas são ordenadas pelo texto. As listas de emitidos e cancelados invertem essa ordem para mostrar "mais recentes primeiro". Pedido sem data válida fica com texto vazio.

**Efeito:** entre meses diferentes, a ordem fica errada (um pedido de 01/12 aparece antes de um de 22/11), tanto na fila de análise quanto em "Aguardando aviso". Pedido sem data vai para o topo das filas e para o fim das listas invertidas. É o mesmo defeito do [R6](../painel-financeiro/RISCOS_E_ACHADOS.md#r6).

**Correção possível:** ordenar pela data (`Date`) antes de formatar; ordenar os emitidos pela data da emissão, não pela do pedido.

<a id="g5"></a>
### G5. Listas guardadas no navegador até recarregar a página (média)

**Onde:** `trocarAba` e `cachePorAba` em `GerenciadorBUSP.html`.

**Cenário:** cada lista é buscada uma vez e guardada. Trocar de aba e voltar mostra a cópia guardada. Não há botão de atualizar.

**Efeito:** pedidos novos não aparecem enquanto a página estiver aberta; um pedido que outra pessoa já tratou continua na tela até a ação ser recusada pelo servidor. A Central de Ajuda orienta "troque de aba e volte, ou recarregue a página", mas só recarregar funciona ([G12](#g12)).

**Correção possível:** botão "Atualizar" e recarga ao voltar para a aba depois de alguns minutos; corrigir o texto da ajuda.

<a id="g6"></a>
### G6. Rastro incompleto do que a equipe fez (média)

**Onde:** `avisarDisponibilidadeRetirada`, `cancelarPedido`, `marcarComoEmitido`.

- O carimbo do aviso (`Enviado em …`) não diz quem enviou; o reenvio substitui o carimbo anterior.
- O motivo do cancelamento é descartado sem aviso se a coluna `Observações` não existir.
- Não há registro de tentativas que falharam, nem de quem abriu as listas.
- Com o [G1](#g1), quem fez pode estar gravado como `desconhecido`.

**Efeito:** diante de uma reclamação ("não recebi o aviso", "quem cancelou meu pedido?"), a planilha só responde em parte.

**Correção possível:** seguir o [modelo de auditoria](../../../auditoria/MODELO.md) do repositório (registro de cada alteração com quem, quando, antes e depois) e acrescentar ao carimbo do aviso o e-mail de quem enviou.

<a id="g7"></a>
### G7. Emissão gravada pela metade se faltar a coluna do carimbo (baixa)

**Onde:** `marcarComoEmitido`, passo 6.

**Cenário:** o status `Emitido` é gravado **antes** de procurar a coluna `Data Emissão/Responsável`. Se o título dela estiver diferente, a procura falha depois do status.

**Efeito:** a página mostra erro, mas o pedido já está `Emitido`, sem carimbo, e sai da fila. Quem tentar de novo recebe "não está mais numa etapa acionável".

**Correção possível:** procurar todas as colunas antes de gravar qualquer uma.

<a id="g8"></a>
### G8. Nada registra se o e-mail de emissão saiu (baixa)

**Onde:** `marcarComoEmitido`, passo 7.

**Cenário:** o resultado do e-mail volta só para a tela de quem clicou. Nome e e-mail são lidos fora da trava, no número de linha guardado.

**Efeito:** depois, ninguém sabe pela planilha se o aluno recebeu "Emissão concluída". Se a linha mudar de lugar no meio, o e-mail pode ir para outro aluno.

**Correção possível:** gravar o resultado do envio (data ou motivo da falha); ler nome e e-mail dentro da trava, junto com o status.

<a id="g9"></a>
### G9. Regras que dependem só do status (baixa)

**Onde:** `STATUS_ACIONAVEIS` e `marcarComoEmitido`.

**Cenário:** o servidor aceita marcar como emitido qualquer pedido em `Pendente de Análise` ou `Pendente de Emissão`, sem olhar o `Tipo`. A análise do B.O. é só uma pergunta na tela. Hoje o formulário nunca grava Perda/Extravio em `Pendente de Análise`, então a regra se sustenta pelo status.

**Efeito:** se o status de um pedido de Perda/Extravio for mudado à mão para `Pendente de Análise`, ele pode ser emitido sem passar pelo Financeiro.

**Correção possível:** conferir no servidor o par tipo e status (Roubo/Furto: análise; Perda/Extravio: só depois do Financeiro).

<a id="g10"></a>
### G10. O protocolo do aluno não aparece no gerenciador (média)

**Onde:** `renderizarLista` e `abrirModal`.

**Cenário:** o formulário mostra ao aluno, como protocolo, os 8 primeiros caracteres do `ID` do pedido e pede que ele o informe ao procurar o Serviço de Graduação. O gerenciador não mostra o `ID` em lugar nenhum e não tem busca.

**Efeito:** com o protocolo na mão, a equipe precisa procurar na planilha (coluna `ID`, que começa pelo protocolo) ou no nome da pasta do pedido, que também começa por ele.

**Correção possível:** mostrar o protocolo no cartão e na janela, e permitir buscar por ele, por nome e por Nº USP.

<a id="g11"></a>
### G11. ID literal e sem homologação (média)

**Onde:** constante `ID_PLANILHA_BUSP`.

**Cenário:** o ID da planilha está no código e não há Script Property `AMBIENTE`. Uma cópia do projeto para testes leria e gravaria a planilha real e mandaria e-mails reais.

**Efeito:** não dá para versionar o código no repositório público como está, nem homologar uma mudança com segurança.

**Correção possível:** ler a chave `SEGUNDA_VIA_BUSP` do `ID_INDEX`, com a coluna Homologação quando `AMBIENTE=homologacao` ([ambiente de homologação](../../AMBIENTE_DE_HOMOLOGACAO.md)).

<a id="g12"></a>
### G12. A Central de Ajuda não bate com o código em alguns pontos (baixa)

**Onde:** `BUSPAjuda.html`. Detalhes em [AJUDA.md](AJUDA.md#divergências-entre-a-ajuda-e-o-código).

- Descreve Defeito como pedido que chega pelo formulário em "Pendente de análise"; o formulário atual recusa Defeito (o caso é tratado no balcão).
- Manda "trocar de aba e voltar" para atualizar a lista, o que não recarrega nada ([G5](#g5)).
- Diz que quem emitiu ou cancelou "é sempre identificado pelo próprio servidor"; com uma conta de fora da USP, o carimbo grava `desconhecido` ([G1](#g1)).
- Tem uma seção "Detalhes técnicos" com nomes de funções e de serviços do Apps Script, o que o [padrão de ajuda](../../../ajuda/HELP_CONTENT_MODEL.md) do repositório deixa fora da ajuda do usuário.

**Correção possível:** revisar na reescrita para o novo portal; a parte técnica vai para a documentação de manutenção.

<a id="g13"></a>
### G13. Robustez e acessibilidade da página (baixa)

**Onde:** `GerenciadorBUSP.html`.

- A janela do pedido não fecha com `Esc`, não prende o foco e o "×" de fechar é um `span` sem teclado; os cartões são `div` clicáveis, fora da ordem do teclado.
- Confirmações por `confirm`, `prompt` e `alert` do navegador.
- A página principal não tem regras para telas pequenas (só a ajuda tem); não usa o tema GRADIP.
- Com a aba `Pedidos` só com a linha de títulos, as três ações dão um erro técnico do Google em vez de "Pedido não encontrado".
- Os links do Drive entram no `href` sem conferir se são `https://`.

**Correção possível:** tratar na reescrita para o novo portal.

<a id="g14"></a>
### G14. Textos dos e-mails (baixa)

- A saudação usa a hora do relógio do projeto, não a constante `TIMEZONE` (o mesmo do [R7](../painel-financeiro/RISCOS_E_ACHADOS.md#r7)).
- "Emissão concluída" escreve "Bilhete único USP" com minúscula; "Disponível para retirada" usa "Informo" (primeira pessoa) e o outro usa "Informamos".
- Nenhum dos dois diz onde e quando retirar.

**Correção possível:** revisar os textos com o Serviço de Graduação na reescrita.
