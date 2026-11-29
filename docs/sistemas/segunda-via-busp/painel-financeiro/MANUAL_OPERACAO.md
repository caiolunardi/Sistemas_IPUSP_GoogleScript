# Manual de operação — Painel do Financeiro do BUSP

Para quem mantém o painel no Serviço de Graduação. O guia de quem usa no Financeiro está em [AJUDA.md](AJUDA.md). O código não está no repositório: tudo aqui descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)).

## 1. Onde está

- Projeto Apps Script com dois arquivos: `Codigo.gs` e `DashboardFinanceiro.html`. O **nome do projeto no Google não está registrado** na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google); quando o responsável confirmar, ele entra lá (no padrão seria `GRADIP · Painel do Financeiro do BUSP · PRODUÇÃO`, mas o nome do Google é o oficial).
- O endereço `/exec` é de uma ferramenta interna e **não vai para o repositório**. Ele é o mesmo para todos os pedidos e é passado ao Financeiro diretamente.
- Implantação pretendida (comentário do código): **Executar como** "Eu" (a conta institucional) e **Quem pode acessar** "Qualquer pessoa com uma conta do Google". O comentário explica por que não se usa "Qualquer pessoa da USP": a opção restrita ao domínio dá erro de conta em navegadores com mais de um login.

## 2. Configuração

Não há Script Properties. A configuração está em constantes no topo do `Codigo.gs`: planilha do BUSP, pasta raiz dos alunos e uma constante do cadastro central de alunos que não é usada ([DADOS_E_SEGURANCA §5](DADOS_E_SEGURANCA.md#5-configuração)). Trocar a planilha ou a pasta exige editar o código e publicar uma nova versão.

A planilha do BUSP precisa ter:

- a aba `Pedidos` com os títulos da [tabela](../MODELO_DE_DADOS.md#2-aba-pedidos), escritos exatamente assim (o formulário e o gerenciador usam os mesmos títulos);
- a aba `Permissoes` com Nº USP, nome, e-mail e perfil nas colunas A a D, a partir da linha 2. Ao lado, na célula F2, fica o e-mail que recebe o aviso de cada pedido novo; quem lê essa célula é o formulário ([manual do formulário](../formulario/MANUAL_OPERACAO.md#para-onde-vai-o-aviso-de-perdaextravio)).

**Não renomeie** os títulos `Recibo (link)`, `Recolhimento (link)` e `Data Confirmação Financeiro`: sem eles o aluno recebe o e-mail e a confirmação falha depois ([R1](RISCOS_E_ACHADOS.md#r1)). **Não mova** a aba `Pedidos` da primeira posição nem as colunas `Nome` (D) e `Status` (I): o Painel dos servidores depende disso ([R9](RISCOS_E_ACHADOS.md#r9)).

## 3. Dar e tirar acesso

1. Abra a planilha do BUSP, aba `Permissoes`.
2. Para dar acesso: numa linha livre da tabela, preencha Nº USP, nome, o e-mail `@usp.br` da pessoa (coluna C) e `Financeiro` na coluna D, com F maiúsculo e sem espaço a mais.
3. Para tirar: apague a linha da pessoa.
4. Vale na próxima vez que a pessoa abrir ou recarregar o painel. Não é preciso publicar nova versão.

Não coloque nada abaixo da tabela nas colunas A a D: o painel lê até a última linha da aba ([R11](RISCOS_E_ACHADOS.md#r11)). A tabela das colunas F e G pode ficar onde está.

A mesma lista vale para o Drive: o formulário compartilha a pasta de cada pedido novo de Perda/Extravio, como leitor, com as pessoas de perfil `Financeiro` naquele momento. Quem entra depois não recebe as pastas dos pedidos anteriores; quem sai continua com acesso às que já recebeu. Ao tirar alguém, retire também esse acesso no Drive ([F7](../formulario/RISCOS_E_ACHADOS.md#f7)).

## 4. Problemas comuns

### "Login necessário"

A pessoa não está logada com o e-mail `@usp.br` no navegador, ou está com várias contas e o Google mandou outra. Peça para abrir o link numa janela anônima e entrar só com o e-mail USP.

### "Acesso não autorizado"

O e-mail mostrado na mensagem não está na aba `Permissoes`, ou o perfil não está escrito exatamente `Financeiro`. Corrija a linha (seção 3).

### "Erro ao carregar" com "Não encontrei a coluna …"

Um título da aba `Pedidos` foi mudado. Volte o título para o texto exato da [tabela](../MODELO_DE_DADOS.md#2-aba-pedidos).

### Pedido sumiu da lista: preso em `PROCESSANDO…`

Um pedido que não aparece nem em "Pendentes" nem em "Já processados" provavelmente está com `PROCESSANDO…` na coluna `Status` ([R2](RISCOS_E_ACHADOS.md#r2)). Antes de mexer:

1. Pergunte ao Financeiro se alguém está confirmando aquele pedido agora. Se sim, espere alguns minutos.
2. Abra a pasta do pedido (coluna `ID Pasta Pedido`) e veja se há `Recibo - …` e `Recolhimento - …`.
3. Pergunte ao aluno, ou confira nos enviados da conta institucional, se o e-mail "2ª via BUSP — Recolhimento confirmado" saiu.
4. Decida:
   - **e-mail saiu e os dois arquivos estão na pasta:** preencha à mão `Recibo (link)` e `Recolhimento (link)` com os links dos arquivos, `Data Confirmação Financeiro` com a data do e-mail e `Status` = `Pendente de Emissão`;
   - **e-mail não saiu:** apague os arquivos que sobraram na pasta do pedido e volte o `Status` para `Aguardando Serviço Técnico de Apoio Financeiro`, copiando o texto exato. O Financeiro confirma de novo.
5. Anote o que fez nas `Observações` do pedido.

### O aluno recebeu o e-mail duas vezes, ou há arquivos repetidos na pasta

Sinal de que a confirmação falhou depois do e-mail ([R1](RISCOS_E_ACHADOS.md#r1), [R4](RISCOS_E_ACHADOS.md#r4)). Confira primeiro os três títulos da seção 2. Deixe na pasta só o par de arquivos que vale e confira que a linha do pedido tem os links desse par.

### Erro de tamanho ou de envio de e-mail

Os dois arquivos juntos podem passar do limite de anexos do e-mail ([R5](RISCOS_E_ACHADOS.md#r5)). Peça ao Financeiro para reduzir os arquivos (PDF comprimido, imagem menor) e apague da pasta os que sobraram da tentativa anterior.

### Os pedidos aparecem fora de ordem

É um defeito conhecido da ordenação ([R6](RISCOS_E_ACHADOS.md#r6)). Até a correção, o Financeiro deve olhar a data de cada cartão, não a posição.

### O Financeiro não recebeu o aviso de um pedido novo

O aviso sai do formulário, não deste painel. Confira a célula F2 da aba `Permissoes` e siga o [manual do formulário](../formulario/MANUAL_OPERACAO.md#o-financeiro-não-recebeu-o-aviso-de-um-pedido-de-perdaextravio). O pedido aparece no painel mesmo sem o aviso.

### O Painel dos servidores mostra "aguardando financeiro" e o Financeiro não vê nada

O status foi gravado com outra grafia ([R8](RISCOS_E_ACHADOS.md#r8)). Copie o texto exato `Aguardando Serviço Técnico de Apoio Financeiro` para a célula.

## 5. Mudanças e publicação

- Mudança no código: hoje é feita no editor do Google, fora do repositório. Antes de mudar, leve o código para o repositório pelo preflight de [docs/sistemas/README.md](../../README.md) (IDs pelo `ID_INDEX`, `DADOS_E_SEGURANCA`, testes, cópia de homologação).
- Nova versão no `/exec`: **Implantar → Gerenciar implantações → editar → Nova versão** mantém o mesmo endereço. Só o responsável publica.
- Voltar atrás: na mesma tela, escolher a versão anterior.
- Nenhum agente de IA publica, edita o projeto ou roda `clasp` neste projeto sem ordem explícita do responsável ([fluxo de mudanças](../../../governanca/FLUXO_DE_MUDANCAS.md)).
