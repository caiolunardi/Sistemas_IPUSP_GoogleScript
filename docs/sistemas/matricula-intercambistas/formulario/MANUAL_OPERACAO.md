# Manual de operação — Formulário de Matrícula dos Intercambistas

Para quem mantém o formulário no Serviço de Graduação. O código não está no repositório: tudo aqui descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)).

## 1. Onde está

- Projeto Apps Script com dois arquivos: `Código.gs` e `IntercambistaApp.html`. O **nome do projeto no Google não está registrado** na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google); quando o responsável confirmar, ele entra lá.
- O aluno chega pelo card de intercambistas do [Painel de Solicitações](../../painel-solicitacoes/README.md), que guarda o endereço `/exec`.
- "Executar como" e "Quem pode acessar": **confira** antes de qualquer outra coisa ([F3](RISCOS_E_ACHADOS.md#f3)).

## 2. Configuração do dia a dia

### Abrir e fechar a inclusão e a exclusão

Na planilha `PERIODOS`, primeira aba, duas linhas com o texto exato na coluna A:

- `Matrícula dos Intercambistas - Inclusão`;
- `Matrícula dos Intercambistas - Exclusão`.

Em cada uma, `Contínuo` na coluna C deixa aberto; `Sazonal` abre só entre as datas de D/E e F/G (1º semestre) ou H/I e J/K (2º semestre). As mesmas linhas controlam o selo do card no Painel de Solicitações.

**Cuidado:** sem a linha, com outro valor na coluna C ou com a planilha inacessível, o formulário fica **aberto** ([F4](RISCOS_E_ACHADOS.md#f4)). Para fechar, use `Sazonal` com as datas no passado; não apague a linha.

### A planilha dos pedidos

Primeira aba, colunas A a J pelo formulário e K a N pelo gerenciador ([modelo de dados](../MODELO_DE_DADOS.md)). **Não insira, apague nem reordene colunas, e não crie abas antes dela**: as duas peças e o Painel dos servidores leem pela posição ([F7](RISCOS_E_ACHADOS.md#f7)).

## 3. Problemas comuns

### O aluno diz que enviou, mas o pedido não aparece no gerenciador

Peça o protocolo (`INT-…`) e procure-o na coluna C (Ctrl+F). Se a linha existe, confira a coluna A (`Pendente`) e a D (`Inclusão` ou `Exclusão`, com acento). O gerenciador lista por e-mail: confira se a coluna E está preenchida.

### O aluno não recebeu o e-mail de confirmação

O pedido fica gravado mesmo se o e-mail falhar. Confira o e-mail na coluna E (o aluno pode ter digitado errado) e o registro de execuções do projeto. Se a mensagem for "Você não tem permissão para chamar MailApp.sendEmail", o comentário do código manda rodar `autorizarEnvioDeEmail` pelo editor com a conta afetada.

### Um pedido em nome de outra pessoa

O formulário aceita qualquer e-mail digitado ([F1](RISCOS_E_ACHADOS.md#f1)). Se o aluno não reconhecer um pedido, ele pode ter sido feito por outra pessoa; um pedido falso pode ser indeferido no gerenciador com o motivo.

### A lista de disciplinas matriculadas está errada

A lista vem dos pedidos anteriores, não do Júpiter, e ignora o resultado ([F6](RISCOS_E_ACHADOS.md#f6)). Oriente o aluno a digitar a disciplina numa linha nova.

### O formulário está aberto fora do prazo

Confira as duas linhas de `PERIODOS` (texto da coluna A, tipo da coluna C, datas e horas) ([F4](RISCOS_E_ACHADOS.md#f4)).

### Uma célula mostra um resultado de fórmula

Um texto começado por `=` virou fórmula ([F5](RISCOS_E_ACHADOS.md#f5)). Troque o conteúdo pelo texto, com `'` na frente.

## 4. Mudanças e publicação

- Mudança no código: hoje é feita no editor do Google, fora do repositório. Antes de mudar, leve o código para o repositório pelo preflight de [docs/sistemas/README.md](../../README.md) (IDs pelo `ID_INDEX`, `DADOS_E_SEGURANCA`, testes, cópia de homologação).
- Nova versão no `/exec`: **Implantar → Gerenciar implantações → editar → Nova versão** mantém o mesmo endereço, que está no Painel de Solicitações. Só o responsável publica.
- Voltar atrás: na mesma tela, escolher a versão anterior.
- Nenhum agente de IA publica, edita o projeto ou roda `clasp` neste projeto sem ordem explícita do responsável ([fluxo de mudanças](../../../governanca/FLUXO_DE_MUDANCAS.md)).
