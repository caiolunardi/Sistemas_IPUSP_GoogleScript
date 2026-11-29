# Dados e segurança — Painel do Financeiro do BUSP

Modelo: [SYSTEM_SECURITY_TEMPLATE.md](../../../seguranca/SYSTEM_SECURITY_TEMPLATE.md). Preenchido a partir do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)); a implantação real não foi vista. Nenhum valor real aqui.

## 1. Escopo

- Sistema: Painel do Financeiro do BUSP (peça 2 de 3 da [2ª via do BUSP](../README.md)); código fora do Git.
- Público: Serviço Técnico de Apoio Financeiro (fora do Serviço de Graduação), pessoas cadastradas na aba `Permissoes`.
- Ambiente: só produção. Não existe cópia de homologação nem Script Property `AMBIENTE`.
- Responsável funcional: Serviço de Graduação do IPUSP.
- Última revisão: 29/11/2026 (leitura do código; nada testado no Google).

## 2. Dados tratados

| Categoria | Exemplo abstrato | Finalidade | Origem | Destino | Persistência | Classe |
|---|---|---|---|---|---|---|
| Identificação do aluno | nome, Nº USP | identificar o pedido | aba `Pedidos` | tela do Financeiro; nome nos arquivos e no e-mail | planilha do BUSP | Pessoal |
| CPF do aluno | `111.111.111-11` (fictício) | geração do recibo e do recolhimento (pelo texto do e-mail que o formulário manda ao Financeiro) | aba `Pedidos` | **navegador**, para todos os pedidos pendentes; mostrado no detalhe | planilha do BUSP | Pessoal/restrito |
| E-mail do aluno | `aluno.teste.01@exemplo.invalid` | mandar o Recibo e o Recolhimento | aba `Pedidos` | só servidor (não vai ao navegador) | planilha do BUSP | Pessoal |
| Comprovante de pagamento do aluno (só em linhas antigas) | link de arquivo no Drive | conferência pelo Financeiro, quando o formulário pedia o comprovante | aba `Pedidos` (`Anexo do Aluno`) | navegador (link) | Drive | Pessoal/financeiro |
| Observações | texto livre | contexto do pedido | aba `Pedidos` | navegador | planilha do BUSP | Pessoal (pode conter qualquer coisa) |
| Recibo e Recolhimento | PDF ou imagem | comprovar o recolhimento da taxa | upload do Financeiro | pasta do pedido no Drive; anexos no e-mail ao aluno; links na planilha (e no navegador, sem uso) | Drive, planilha, caixa do aluno, enviados da conta institucional | Pessoal/financeiro |
| Datas | data do pedido, data da confirmação | ordem e controle | aba `Pedidos` | navegador | planilha do BUSP | Operacional |
| Login de quem usa | e-mail `@usp.br` | autorizar | `Session.getActiveUser` | só servidor; aparece na mensagem de recusa | **não gravado** | Pessoal (equipe) |
| Lista de acesso | Nº USP, nome, e-mail, perfil de cada pessoa do Financeiro | autorizar | aba `Permissoes` | só servidor (só o e-mail e o perfil são lidos) | planilha do BUSP | Pessoal (equipe) |

## 3. Recursos externos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o código acha hoje | Público? | Uso |
|---|---|---|---|---|---|
| Planilha do BUSP | Sheets | `SEGUNDA_VIA_BUSP` | ID literal | Não | `Pedidos` (L/G), `Permissoes` (L) |
| Pasta raiz dos alunos | Drive | `PASTA_RAIZ_ALUNOS` | URL literal | Não | confere a pasta do pedido (L); cria os dois arquivos na pasta do pedido (G) |
| Cadastro central de alunos | Sheets | `PLANILHA_ALUNOS` | ID literal **sem uso** | Não | nenhum |
| Marcas IP e USP | imagens | — | URLs do servidor `datagrad` do IP | Sim | cabeçalho da página |

Outros sistemas que usam a mesma planilha: o Painel dos servidores (leitura, pela chave `SEGUNDA_VIA_BUSP`), o [formulário dos alunos](../formulario/DADOS_E_SEGURANCA.md) e o [gerenciador do BUSP](../gerenciador/DADOS_E_SEGURANCA.md), cujo código também está fora do Git. Além do que este painel mostra, o Financeiro recebe do formulário, por e-mail, o nome, o Nº USP, o CPF e o e-mail de cada pedido de Perda/Extravio. Ver [modelo de dados](../MODELO_DE_DADOS.md) e [contratos](../CONTRATOS_ENTRE_AS_PECAS.md).

## 4. Web App

- Quem pode acessar (pretendido, pelo comentário do código): **qualquer pessoa com uma conta do Google**. A implantação real não foi vista.
- Executa como: `USER_DEPLOYING`, a conta institucional `gradip@usp.br` (pelo comentário do código).
- Autorização no servidor: `exigirFinanceiroAutorizado_()` no início das três funções que a página chama (`obterPedidosPendentes`, `obterPedidosProcessados`, `confirmarPedido`): domínio exatamente `usp.br` e e-mail na aba `Permissoes` com perfil `Financeiro`. A lista é lida a cada chamada (sem cache). O `doGet` serve só a página vazia. Não há perfil só de leitura: quem entra pode confirmar.
- Dados enviados ao cliente: os da tabela da seção 2 marcados "navegador", para **todos** os pedidos pendentes e todos os `Pendente de Emissão`. O e-mail do aluno e os IDs de pasta não vão ao navegador.
- Operações privilegiadas: criar arquivos na pasta do pedido, mandar e-mail ao aluno em nome do Serviço de Graduação, mudar o status do pedido.
- Validações de entrada: `ID` em formato UUID; pasta dentro da raiz; arquivo com extensão fora de uma lista proibida, não vazio e até 15 MB ([R12](RISCOS_E_ACHADOS.md#r12)).

## 5. Configuração

Hoje, constantes no código (valores fora do repositório):

```text
ID_PLANILHA_BUSP             → no padrão: chave SEGUNDA_VIA_BUSP do ID_INDEX
PASTA_RAIZ_ID_BRUTO          → no padrão: chave PASTA_RAIZ_ALUNOS do ID_INDEX
ID_PLANILHA_ALUNOS_CENTRAL   → sem uso; no padrão: chave PLANILHA_ALUNOS
```

Não há Script Properties no código recebido. Ver [R13](RISCOS_E_ACHADOS.md#r13).

## 6. Logs e auditoria

- O código não usa `Logger.log` nem `console.log`: não registra payload, e-mail nem dados do aluno. Os erros aparecem só para quem usa e no registro de execuções do Google.
- **Não há auditoria**: não fica registrado quem confirmou cada pedido, nem as tentativas que falharam ([R10](RISCOS_E_ACHADOS.md#r10)). A única marca é a `Data Confirmação Financeiro`.
- Proibido em log, se um dia for acrescentado: CPF, e-mail do aluno, conteúdo dos arquivos, IDs de pasta.

## 7. Compartilhamento e acesso

- Planilha do BUSP: precisa ser editável pela conta que executa o painel. Quem mais pode editá-la pode também mudar a aba `Permissoes` e, com isso, o acesso ao painel ([R11](RISCOS_E_ACHADOS.md#r11)). Permissões reais não conferidas.
- Pasta raiz e pastas dos pedidos: a conta que executa cria os arquivos. O formulário compartilha a pasta de cada pedido de Perda/Extravio como leitor com as pessoas de perfil `Financeiro`, no momento do pedido; não há revogação ([F7](../formulario/RISCOS_E_ACHADOS.md#f7)). Para abrir um comprovante antigo pelo link, a pessoa precisa de permissão no arquivo com a própria conta ([R16](RISCOS_E_ACHADOS.md#r16)).
- Lista de acesso: descrever por papel ("pessoas do Serviço Técnico de Apoio Financeiro"); a revisão periódica da aba `Permissoes` é com o Serviço de Graduação.

## 8. Dados de teste

- Não há testes automatizados.
- CSVs fictícios das abas `Pedidos` e `Permissoes` em [dados-ficticios/](../dados-ficticios/README.md), para montar uma cópia.
- Uma cópia do projeto com o código atual **não isola nada**: os IDs literais levam à planilha e às pastas reais, e os e-mails saem de verdade. Antes de qualquer teste, trocar os IDs na cópia ([homologação](HOMOLOGACAO.md)).
- Prints para o repositório só com dados fictícios.

## 9. Pontos LGPD/institucionais

- Finalidade observada: comprovar ao aluno e ao Serviço de Graduação o recolhimento da taxa da 2ª via do BUSP.
- Base legal: `A VALIDAR INSTITUCIONALMENTE`.
- Retenção de Recibo, Recolhimento, comprovante e CPF: `A VALIDAR INSTITUCIONALMENTE`.
- Compartilhamento externo ao Serviço de Graduação: o Serviço Técnico de Apoio Financeiro vê nome, Nº USP, CPF, comprovante (em linhas antigas) e observações de todos os pedidos pendentes, recebe por e-mail os dados de cada pedido novo e lê as pastas dos pedidos de Perda/Extravio. Se ele precisa do CPF para o recolhimento: `A VALIDAR INSTITUCIONALMENTE`.
- Dados de alto impacto: CPF e comprovantes de pagamento.

## 10. Incidentes

- Canal: o do Serviço de Graduação, pelo [SECURITY.md](../../../../SECURITY.md) e por [INCIDENTES.md](../../../seguranca/INCIDENTES.md).
- Medidas específicas: para tirar o acesso de alguém, apagar a linha da pessoa na aba `Permissoes` (vale na próxima ação dela). E-mail mandado por engano ao aluno não pode ser desfeito; registrar e avisar o aluno.

## 11. Exceções

- Lista de acesso fora de `PERMISSOES_DE_ACESSO` e perfil `Financeiro` fora do par `LEITOR`/`ADMINISTRADOR` ([contratos D3](../CONTRATOS_ENTRE_AS_PECAS.md#4-divergências-entre-as-peças)).
- IDs literais no código, sem `ID_INDEX` ([R13](RISCOS_E_ACHADOS.md#r13)).
- Sem identidade visual GRADIP e sem Central de Ajuda, por decisão do responsável de 29/11/2026 (migração para o novo portal).

## 12. Homologação

[`SECURITY_CHECKLIST.md`](../../../seguranca/SECURITY_CHECKLIST.md) **não executado**: o código não entrou no repositório. O que foi verificado e o que falta: [HOMOLOGACAO.md](HOMOLOGACAO.md).
