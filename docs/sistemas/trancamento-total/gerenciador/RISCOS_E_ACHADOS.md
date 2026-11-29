# Riscos e achados — Gerenciador de Trancamento Total (v1.0 em uso)

Achados da leitura do código em uso, entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)), e da comparação com a v1.1 do repositório. **Nada foi corrigido nem testado no Google.** A gravidade é uma estimativa de impacto para o aluno e para o processo; a decisão de corrigir e de implantar é do responsável.

| # | Achado | Gravidade | A v1.1 do repositório corrige? |
|---|---|---|---|
| [G1](#g1) | Nenhuma conferência de quem usa o gerenciador | alta, contida pela implantação | não |
| [G2](#g2) | Abrir a página regrava todas as linhas quando chega um pedido novo | alta, **a confirmar na homologação** | não |
| [G3](#g3) | A versão do pedido só sobe depois do e-mail | média | **sim** |
| [G4](#g4) | Depois do e-mail, a gravação usa o número da linha guardado antes | média | **sim** |
| [G5](#g5) | Uma reserva `ENVIANDO…` interrompida bloqueia o aviso para sempre | média | **sim** |
| [G6](#g6) | O aviso diz "matrícula trancada" mesmo sem concluir, e é o padrão da janela | alta | não |
| [G7](#g7) | ID literal e sem homologação | média | em parte (ID pelo `ID_INDEX`; sem `AMBIENTE`) |
| [G8](#g8) | Reabrir mantém a data de conclusão antiga | baixa | **sim** |
| [G9](#g9) | Mensagens e validações | baixa | **sim** |
| [G10](#g10) | Nomes de alunos no registro de execuções | baixa | **sim** |
| [G11](#g11) | "Concluído" tem critério diferente do Painel dos servidores | baixa | não |
| [G12](#g12) | Tela, acessibilidade e exposição da justificativa | baixa | não (interface igual) |
| [G13](#g13) | A data do aviso pode voltar como data e esvaziar Concluídos ou travar a janela | média, **a confirmar na homologação** | não |

---

<a id="g1"></a>
### G1. Nenhuma conferência de quem usa o gerenciador (alta, contida pela implantação)

**Onde:** as 8 funções chamáveis pela página ([inventário](INVENTARIO_LEGADO.md#servidor-codigogs-v10--31-funções)).

**Cenário:** nenhuma função lê a conta da sessão nem a aba `GERENCIADOR_TRANCAMENTO_TOTAL` de `PERMISSOES_DE_ACESSO`. Hoje, segundo o responsável, a implantação é "Somente eu", e só a conta institucional abre a página. Se o acesso for aberto a outra conta ou ao domínio, quem tiver o link lê as justificativas (que podem trazer dados de saúde) e manda e-mails em nome do Serviço de Graduação.

**Efeito:** a proteção depende de uma opção da implantação que ninguém confere no código. Já registrado em [dados e segurança](../DADOS_E_SEGURANCA_GERENCIADOR.md#autorização-server-side).

**Correção possível:** autorização no servidor pela aba `GERENCIADOR_TRANCAMENTO_TOTAL`, como no Painel de Sistemas e no Gerenciador de Abertura de Habilitações, antes de abrir o acesso a mais contas.

<a id="g2"></a>
### G2. Abrir a página regrava todas as linhas quando chega um pedido novo (alta, a confirmar na homologação)

**Onde:** `migrarParaRegistroId_`, chamada pelo `doGet`. Igual na v1.1.

**Cenário:** o formulário não grava Registro ID. Por isso, depois de cada pedido novo, a primeira abertura do gerenciador lê todas as linhas, da coluna A até a última entre `Nome Completo`, `Registro ID` e `Versão`, e as **regrava inteiras** com `setValues`, só para preencher o ID e a versão das linhas novas.

**Efeito:**

- O formulário põe `'` na frente dos textos que começam com `=`, `+`, `-` ou `@`, para não virarem fórmula. A leitura devolve o texto sem o `'`, e a regravação o entrega de novo ao Sheets como se fosse digitado: uma justificativa que começa com `- ` ou `=` pode virar fórmula ou erro, e o texto deixa de aparecer na janela.
- Textos que parecem número ou data podem ser convertidos na regravação.
- Uma correção feita à mão em outra linha, nos segundos entre a leitura e a gravação, é desfeita.

O formulário grava em outra linha, depois da última, fora do trecho regravado: o pedido novo não é atingido.

**Correção possível:** gravar só as células de `Registro ID` e `Versão` que mudam; melhor ainda, o formulário gravar o Registro ID e a versão na hora do pedido, e a página deixar de gravar ao abrir. O efeito exato no Sheets precisa ser confirmado numa cópia ([homologação](HOMOLOGACAO.md), caso TG2).

<a id="g3"></a>
### G3. A versão do pedido só sobe depois do e-mail (média)

**Onde:** `salvarPedido`.

**Cenário:** a v1.0 grava a situação, solta a trava, manda o e-mail e só então sobe a versão. Enquanto o e-mail sai, outra sessão que abriu o mesmo pedido antes ainda tem a versão "atual" e consegue salvar por cima.

**Efeito:** a segunda gravação pode desfazer a conclusão da primeira. Com uma conta só usando o sistema ("Somente eu"), o risco vem de duas abas abertas no mesmo navegador ou de duas pessoas na mesma conta.

**Na v1.1:** a versão sobe ainda dentro da primeira trava.

<a id="g4"></a>
### G4. Depois do e-mail, a gravação usa o número da linha guardado antes (média)

**Onde:** `salvarPedido`, gravação final e devolução da reserva em caso de falha.

**Cenário:** a v1.0 acha a linha pelo Registro ID no começo e guarda o **número** dela. Depois do envio, que fica fora da trava e pode levar segundos, grava a data do aviso e a versão nesse número de linha. Se alguém ordenou a planilha, inseriu ou apagou linhas nesse meio-tempo, a gravação cai em **outro pedido**.

**Efeito:** "aluno avisado" e versão em outra linha; o pedido certo fica com `ENVIANDO…` ([G5](#g5)).

**Na v1.1:** a linha é procurada de novo pelo Registro ID antes de cada gravação.

<a id="g5"></a>
### G5. Uma reserva `ENVIANDO…` interrompida bloqueia o aviso para sempre (média)

**Onde:** `salvarPedido`.

**Cenário:** antes do e-mail, a v1.0 grava `ENVIANDO…` em `E-mail Enviado`. Se a execução morre depois disso (tempo esgotado, cota de e-mail, queda), a célula fica com a reserva. Toda tentativa seguinte de avisar aquele aluno dá "Já existe um envio em andamento…".

**Efeito:** só apagando a célula na planilha o aviso volta a funcionar, e ninguém sabe se o primeiro e-mail saiu.

**Na v1.1:** a reserva leva data e hora; com mais de 10 minutos, ou sem data (a da v1.0), conta como interrompida e o sistema pede confirmação de reenvio.

<a id="g6"></a>
### G6. O aviso diz "matrícula trancada" mesmo sem concluir, e é o padrão da janela (alta)

**Onde:** `preencherModal` e `salvarPedido`. Igual na v1.1 (a interface é a mesma).

**Cenário:** ao abrir um pedido pendente, a janela vem com **Avisar aluno** marcada e **Concluir solicitação** desmarcada (o comentário do código diz que as duas viriam marcadas). Quem clica em **Salvar** e confirma o envio manda ao aluno "Informo que sua matrícula foi trancada conforme solicitado." e o pedido continua `Pendente`. O e-mail tem o mesmo texto em qualquer combinação das caixas.

**Efeito:** o aluno recebe a confirmação do trancamento com o pedido ainda pendente na planilha e no Painel dos servidores. Ao concluir depois, a janela vem de novo com **Avisar aluno** marcada; confirmar o reenvio manda um segundo e-mail, e recusar cancela também a conclusão.

**Correção possível:** abrir o pendente com as duas caixas marcadas, ou mandar o e-mail só junto com a conclusão; texto do aviso diferente quando o pedido não é concluído.

<a id="g7"></a>
### G7. ID literal e sem homologação (média)

**Onde:** `ID_PLANILHA`.

**Cenário:** o ID da planilha de respostas está no código. Uma cópia do projeto para testes gravaria na planilha real e mandaria e-mails reais.

**Na v1.1:** o ID vem do `ID_INDEX`, pela Script Property `ID_INDEX_SPREADSHEET_ID`. Ainda não há `AMBIENTE`: uma cópia de homologação precisa apontar essa propriedade para um `ID_INDEX` de teste ([homologação](HOMOLOGACAO.md)).

<a id="g8"></a>
### G8. Reabrir mantém a data de conclusão antiga (baixa)

**Cenário:** desmarcar **Concluir** e salvar põe `Pendente`, mas deixa a `Data de Conclusão`.

**Efeito:** relatórios e leituras da planilha podem tratar como concluído um pedido reaberto.

**Na v1.1:** reabrir apaga a data.

<a id="g9"></a>
### G9. Mensagens e validações (baixa)

- Trava ocupada dá o erro genérico do Google, em inglês. **v1.1:** "Outra gravação está em andamento. Aguarde alguns segundos e tente de novo."
- O e-mail do pedido não é conferido antes do envio. **v1.1:** recusa formato inválido.
- O termo da busca não tem limite de tamanho. **v1.1:** 100 caracteres.

<a id="g10"></a>
### G10. Nomes de alunos no registro de execuções (baixa)

**Onde:** `migrarParaRegistroId_` (ID repetido corrigido) e `diagnosticarPlanilha` (linha concluída sem Registro ID).

**Cenário:** as duas escrevem o nome do aluno no registro de execuções. A regra do repositório é não registrar dados pessoais em log.

**Na v1.1:** só o número da linha.

<a id="g11"></a>
### G11. "Concluído" tem critério diferente do Painel dos servidores (baixa)

**Onde:** `estaConcluido_` e `contarPendentesTrancamentoTotal_` do [Painel dos servidores](../../../../sistemas/painel-servidores/src/Code.gs).

**Cenário:** o gerenciador considera concluída a situação que **contém** `conclu` (`Concluído`, `Concluido`, `concluída`…). O Painel conta como pendente toda linha com nome cuja situação não é exatamente `concluído` (sem diferença de maiúsculas). O gerenciador acha as colunas pelo título; o Painel lê a A e a D pela posição.

**Efeito:** uma situação digitada como `Concluido`, sem acento, some da lista de pendentes do gerenciador e continua contando no Painel. Já registrado como divergência geral em [contratos a preservar](../../../arquitetura/GUIA_DE_CONTINUIDADE_E_LEGADO.md#4-o-que-não-se-deve-modificar-inadvertidamente).

<a id="g12"></a>
### G12. Tela, acessibilidade e exposição da justificativa (baixa)

- Os cards são `div` clicáveis, sem acesso pelo teclado; a janela fecha só pelo "×", que não é botão, sem Esc nem retorno de foco; erros e confirmações em `alert()` e `confirm()`.
- A lista de pendentes mostra os primeiros 90 caracteres da justificativa de cada aluno, que pode trazer dado de saúde, para quem estiver vendo a tela.
- Um pedido sem Registro ID (chegado com a página aberta) só aparece depois de recarregar a página.
- Depois de salvar não há mensagem de sucesso.
- Ponto positivo: tudo o que vem do servidor entra por `textContent`.

**Correção possível:** tratar na migração para o novo portal (decisão de 29/11/2026: sem mudança de visual agora).

<a id="g13"></a>
### G13. A data do aviso pode voltar como data e esvaziar Concluídos ou travar a janela (média, a confirmar na homologação)

**Onde:** `salvarPedido` grava em `E-mail Enviado` o texto `dd/MM/yyyy HH:mm`; `obterConcluidosRecentes` e `obterDetalhe` devolvem essa célula como está. Igual na v1.1.

**Cenário:** o Sheets costuma converter em data um texto gravado que parece data. Se a célula virar data, a resposta a `google.script.run` passa a ter um `Date`, e a página recebe `null` sem erro (comportamento já registrado no [Gerenciador de Abertura de Habilitações](../../abertura-habilitacoes/ARQUITETURA.md)).

**Efeito, se acontecer:** a aba Concluídos mostra "Nenhum pedido concluído ainda." mesmo com pedidos avisados, e a janela de um pedido avisado não abre. Os contadores de diagnóstico que o código escreve no registro de execuções de `obterConcluidosRecentes` sugerem que a lista vazia já foi investigada; a causa não está registrada.

**Correção possível:** formatar a célula antes de devolver (como já é feito com as outras datas) e gravar a data do aviso como data. Confirmar na cópia ([homologação](HOMOLOGACAO.md), caso TG5).
