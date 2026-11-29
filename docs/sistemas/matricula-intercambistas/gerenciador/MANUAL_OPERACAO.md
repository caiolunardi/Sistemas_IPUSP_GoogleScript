# Manual de operação — Gerenciador de Matrícula dos Intercambistas

Para quem mantém o gerenciador no Serviço de Graduação. O código não está no repositório: tudo aqui descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)).

## 1. Onde está

- Projeto Apps Script `GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)), com dois arquivos: `Código.gs` e `GerenciadorIntercambistas.html`. Que o projeto tem exatamente os arquivos entregues **não foi conferido**.
- A equipe chega pelo card "Gerenciador de Matrícula de Intercambistas" do [Painel de Sistemas](../../painel-servidores/README.md), que guarda o endereço `/exec` na chave `GERENCIADOR_INTERCAMBISTAS`.
- Usa a mesma planilha dos pedidos que o [formulário](../formulario/README.md). Não usa `PERIODOS`.
- "Executar como" e "Quem pode acessar": **confira** antes de qualquer outra coisa ([G1](RISCOS_E_ACHADOS.md#g1)).

## 2. Configuração do dia a dia

Não há configuração na tela nem em Script Properties. A planilha é a do [modelo de dados](../MODELO_DE_DADOS.md): primeira aba, colunas A a J pelo formulário e K a N pelo gerenciador. **Não insira, apague nem reordene colunas, e não crie abas antes dela** ([G4](RISCOS_E_ACHADOS.md#g4)).

Não edite a planilha com o gerenciador aberto por outra pessoa salvando decisões: uma edição manual nas colunas A, L, M ou N, feita nos segundos de um **Salvar**, pode ser desfeita.

## 3. Problemas comuns

### Um pedido não aparece no gerenciador

Procure o protocolo (`INT-…`) na coluna C da planilha (Ctrl+F) e confira, na linha:

- A: `Pendente`, com P maiúsculo;
- D: `Inclusão` ou `Exclusão`, com acento;
- E: o e-mail preenchido;
- H: o código da disciplina preenchido.

Qualquer diferença deixa a linha fora das listas, mesmo que o Painel dos servidores a conte ([G7](RISCOS_E_ACHADOS.md#g7)).

### "Não encontrei essas disciplinas na planilha… Recarregue e tente de novo"

O pedido chegou depois que a página foi aberta e ainda não tem Registro ID ([G3](RISCOS_E_ACHADOS.md#g3)). Recarregue a **página inteira** (F5), não só a aba, e decida de novo.

### Salvei, mas uma disciplina continua pendente

Mesmo motivo: ela não tinha Registro ID e foi ignorada. Recarregue a página e decida só essa disciplina. O aluno recebe um segundo e-mail, só com ela.

### O aluno diz que não recebeu o resultado

Confira o e-mail na coluna E (o aluno pode ter digitado errado no formulário) e, no registro de execuções do projeto, a mensagem "Falha ao enviar e-mail de resultado". O gerenciador não mostra se o e-mail saiu ([G5](RISCOS_E_ACHADOS.md#g5)), e o sistema não tenta de novo: se não saiu, o aluno só fica sabendo do resultado se a equipe escrever a ele.

### Um pedido foi decidido errado

O gerenciador não reabre pedidos. Pelo código, uma linha volta para a lista quando a coluna A volta a ser `Pendente`; L, M e N são regravados na nova decisão, e o aluno recebe um novo e-mail. A mudança na planilha é decisão da equipe, com o cuidado da seção 2.

### Duas pessoas decidiram o mesmo aluno

Vale a última gravação, e o aluno recebeu dois e-mails ([G2](RISCOS_E_ACHADOS.md#g2)). A decisão que ficou está em L e M na planilha.

### O mesmo aluno aparece em dois cards, ou com outro nome

O card é por e-mail digitado ([G6](RISCOS_E_ACHADOS.md#g6)). Confira as linhas pela coluna E; um pedido feito por outra pessoa com o e-mail do aluno pode ser indeferido com o motivo.

### Um pedido concluído não aparece em Concluídos

A aba mostra só os 10 alunos mais recentes. Busque pelo nome, Nº USP ou e-mail (ao menos 2 caracteres).

## 4. Mudanças e publicação

- Mudança no código: hoje é feita no editor do Google, fora do repositório. Antes de mudar, leve o código para o repositório pelo preflight de [docs/sistemas/README.md](../../README.md) (IDs pelo `ID_INDEX`, `DADOS_E_SEGURANCA`, testes, cópia de homologação).
- Nova versão no `/exec`: **Implantar → Gerenciar implantações → editar → Nova versão** mantém o mesmo endereço. Só o responsável publica.
- Voltar atrás: na mesma tela, escolher a versão anterior.
- Nenhum agente de IA publica, edita o projeto ou roda `clasp` neste projeto sem ordem explícita do responsável ([fluxo de mudanças](../../../governanca/FLUXO_DE_MUDANCAS.md)).
