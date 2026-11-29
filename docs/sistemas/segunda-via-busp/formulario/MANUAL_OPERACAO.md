# Manual de operação — Formulário da 2ª via do BUSP

Para quem mantém o formulário no Serviço de Graduação. O guia do aluno é a ajuda da própria tela, descrita em [AJUDA.md](AJUDA.md). O código não está no repositório: tudo aqui descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)).

## 1. Onde está

- Projeto Apps Script com cinco arquivos: `Codigo.gs`, `FormularioBUSP` (página), `AjudaAluno`, `AjudaAlunoUI` e `AjudaAlunoEstilos`. Os três da ajuda são colados na página por `include_`: os nomes precisam ficar exatamente assim. O **nome do projeto no Google não está registrado** na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google); quando o responsável confirmar, ele entra lá.
- O aluno chega pelo card "2ª via do BUSP" do [Painel de Solicitações](../../painel-solicitacoes/README.md), que guarda o endereço `/exec` no próprio código.
- Implantação pretendida (comentário do código): **Quem pode acessar** "Qualquer pessoa com uma conta do Google" e **Executar como** "Usuário que acessa o app da web". **Confira** qual opção está em uso antes de qualquer outra coisa ([F1](RISCOS_E_ACHADOS.md#f1)).
- O projeto precisa do **serviço avançado do Drive** ativado (Serviços → Drive API) para compartilhar as pastas com o Financeiro sem o e-mail automático do Google.

## 2. Configuração do dia a dia

Nada disso exige mexer no código.

### Abrir e fechar o formulário

Na planilha `PERIODOS`, primeira aba, linha com `2ª via do BUSP` na coluna A (texto exato):

- `Contínuo` na coluna C deixa o formulário sempre aberto;
- outro valor (por exemplo `Sazonal`) abre só entre as datas de D/E e F/G (1º semestre) ou H/I e J/K (2º semestre), em `dd/mm/aaaa` e `hh:mm`. Sem hora, o fechamento acontece no **começo** do dia indicado.

A mesma linha controla o selo "Aberto/Fechado para respostas" do card no Painel de Solicitações. Apagar ou renomear a linha fecha o formulário com uma mensagem de erro para o aluno.

### Para onde vai o aviso de Perda/Extravio

Célula **F2** da aba `Permissoes` da planilha do BUSP (a "Tabela 2": E-mail na coluna F, Setor na G). Coloque ali o e-mail do setor do Financeiro. Vazia ou errada, o aluno não percebe nada e o Financeiro não é avisado ([F6](RISCOS_E_ACHADOS.md#f6)).

### Com quem a pasta do pedido é compartilhada

Com cada e-mail da coluna C da aba `Permissoes` cujo perfil (coluna D) seja exatamente `Financeiro`, **no momento do pedido**. Quem entrar na lista depois não recebe as pastas antigas; quem sair continua com acesso às pastas que já recebeu ([F7](RISCOS_E_ACHADOS.md#f7)). Ao tirar alguém do Financeiro, retire também o acesso dessa pessoa às pastas de pedido (no Drive, pela busca de itens compartilhados com ela).

### Taxa, local, horário e prazo

Esses valores estão escritos em vários lugares ([F13](RISCOS_E_ACHADOS.md#f13)). Ao mudar um deles, mude em todos e confira na homologação:

| Informação | Onde aparece |
|---|---|
| Valor da taxa de Perda/Extravio | `obterInstrucoesPagamento` no `Codigo.gs`; `AjudaAluno` (cartão inicial, "Qual é o meu caso?", Roubo ou furto, Perda ou extravio, depois de enviar, e-mails, FAQ) |
| Local e horário do balcão | tela de defeito no `FormularioBUSP`; `AjudaAluno` (defeito, depois de enviar, prazo e retirada, FAQ, "Ainda com dúvida?") |
| Prazo médio de chegada do cartão | tela de defeito; `AjudaAluno` (defeito, depois de enviar, prazo e retirada, problemas comuns, FAQ) |

## 3. Problemas comuns

### "Login necessário" para um aluno

O aluno não está logado com o e-mail `@usp.br`, ou o navegador tem várias contas e o Google mandou outra. Oriente a abrir o link numa janela anônima e entrar só com o e-mail USP.

### "Formulário fechado no momento" sem querer

Confira a linha `2ª via do BUSP` em `PERIODOS` (texto exato na coluna A, tipo na coluna C, datas e horas). A mensagem "Não encontrei a configuração deste formulário" quer dizer que a linha não foi achada.

### O aluno diz que enviou, mas o pedido não aparece

1. Peça o protocolo (8 caracteres). Procure-o na coluna `ID` da aba `Pedidos` (Ctrl+F): o `ID` começa por ele.
2. Se não achar, procure no Drive uma pasta cujo nome comece pelo protocolo, dentro de `<Nome> <Nº USP>/BUSP`. Pasta sem linha na planilha quer dizer que o envio falhou depois de criar a pasta ([F5](RISCOS_E_ACHADOS.md#f5)): o aluno precisa enviar de novo (ou a equipe lança a linha à mão, copiando o protocolo para o início do `ID`).
3. Uma linha sem `Status` foi gravada pela metade ([F3](RISCOS_E_ACHADOS.md#f3)): complete à mão conferindo os dados com o aluno, ou apague a linha se o aluno já reenviou.

### Dois pedidos misturados na mesma linha

Sinal de dois envios ao mesmo tempo ([F3](RISCOS_E_ACHADOS.md#f3)). Os nomes das pastas de pedido (protocolo, tipo e data) e os e-mails ao Financeiro ajudam a reconstruir os dois pedidos. Fale com os dois alunos.

### O Financeiro não recebeu o aviso de um pedido de Perda/Extravio

Confira a célula F2 da aba `Permissoes` e, no editor do projeto, o registro de execuções (mensagem "Falha ao enviar notificação ao financeiro" com o `ID` do pedido). Avise o Financeiro diretamente; o pedido já aparece no painel dele.

### "Erro de integridade: a pasta não está dentro da raiz gerenciada"

A pasta registrada para aquele Nº USP no cadastro central (coluna E) não está diretamente dentro da pasta raiz dos alunos (foi movida, ou é de outro sistema). Corrija com cuidado: a mesma pasta é usada pelo Gerenciador de Diplomas.

### Pasta do pedido criada dentro da pasta de outro aluno

O aluno digitou o Nº USP errado ([F4](RISCOS_E_ACHADOS.md#f4)). Mova a pasta do pedido para a pasta certa, corrija `NUSP` e `ID Pasta Pedido` na linha do pedido se preciso e, se o formulário criou uma linha nova no cadastro central com o número errado, avise quem mantém o cadastro antes de apagá-la.

### Aluno do caso de defeito pergunta pelo e-mail de chegada

O caso de defeito não passa pelo sistema ([F10](RISCOS_E_ACHADOS.md#f10)). O aviso de chegada sai automaticamente do sistema da empresa do cartão, quando ela despacha o cartão para a USP; o Serviço de Graduação não manda aviso próprio.

## 4. Mudanças e publicação

- Mudança no código: hoje é feita no editor do Google, fora do repositório. Antes de mudar, leve o código para o repositório pelo preflight de [docs/sistemas/README.md](../../README.md) (IDs pelo `ID_INDEX`, endereço do painel em Script Property, `DADOS_E_SEGURANCA`, testes, cópia de homologação).
- Nova versão no `/exec`: **Implantar → Gerenciar implantações → editar → Nova versão** mantém o mesmo endereço, que está no Painel de Solicitações. Só o responsável publica.
- Voltar atrás: na mesma tela, escolher a versão anterior.
- Nenhum agente de IA publica, edita o projeto ou roda `clasp` neste projeto sem ordem explícita do responsável ([fluxo de mudanças](../../../governanca/FLUXO_DE_MUDANCAS.md)).
