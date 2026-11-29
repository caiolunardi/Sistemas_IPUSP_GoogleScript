# Dados e segurança — Gerenciador do BUSP

Modelo: [SYSTEM_SECURITY_TEMPLATE.md](../../../seguranca/SYSTEM_SECURITY_TEMPLATE.md). Preenchido a partir do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)); a implantação real não foi vista. Nenhum valor real aqui.

## 1. Escopo

- Sistema: Gerenciador do BUSP (peça 3 de 3 da [2ª via do BUSP](../README.md)), projeto `GRADIP · Gerenciador BUSP · PRODUÇÃO`; código fora do Git.
- Público pretendido: equipe do Serviço de Graduação. **O código não restringe**: qualquer pessoa com o link e uma conta Google ([G1](RISCOS_E_ACHADOS.md#g1)).
- Ambiente: só produção. Não existe cópia de homologação nem Script Property `AMBIENTE`.
- Responsável funcional: Serviço de Graduação do IPUSP.
- Última revisão: 29/11/2026 (leitura do código; nada testado no Google).

## 2. Dados tratados

| Categoria | Exemplo abstrato | Finalidade | Origem | Destino | Persistência | Classe |
|---|---|---|---|---|---|---|
| Identificação do aluno | nome, Nº USP | identificar o pedido e emitir no Júpiter | aba `Pedidos` | navegador (todas as listas) | planilha do BUSP | Pessoal |
| CPF do aluno | `111.111.111-11` (fictício) | conferência na emissão (a confirmar) | aba `Pedidos` | **navegador**, para todos os pedidos de todas as listas; mostrado na janela do pedido | planilha do BUSP | Pessoal/restrito |
| E-mail do aluno | `aluno.teste.01@exemplo.invalid` | mandar os dois e-mails | aba `Pedidos` | só servidor | planilha do BUSP | Pessoal |
| B.O. (Roubo/Furto) | link de arquivo no Drive | análise do pedido | aba `Pedidos` (`Anexo do Aluno`) | navegador (link) | Drive, pasta do pedido | Pessoal/sensível (relato policial) |
| Recibo e Recolhimento | links de arquivos no Drive | conferência do pagamento | aba `Pedidos` | navegador (links) | Drive | Pessoal/financeiro |
| Observações | texto livre do aluno e motivo do cancelamento | contexto | aba `Pedidos` | navegador | planilha do BUSP | Pessoal (pode conter qualquer coisa) |
| Carimbos | `Emitido em … por <e-mail>`, `Cancelado em … por <e-mail>`, `Enviado em …` | controle | gravados pelo gerenciador | planilha; navegador | planilha do BUSP | Pessoal (equipe) e operacional |
| Login de quem usa | e-mail | carimbos | `Session.getActiveUser` | planilha (nos carimbos) | planilha do BUSP | Pessoal (equipe) |

## 3. Recursos externos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o código acha hoje | Público? | Uso |
|---|---|---|---|---|---|
| Planilha do BUSP | Sheets | `SEGUNDA_VIA_BUSP` | ID literal | Não | `Pedidos` (L/G; pode acrescentar duas colunas no fim) |
| Marcas IP e USP | imagens | — | URLs do servidor `datagrad` do IP | Sim | cabeçalho da página |

O gerenciador não abre o Drive: os links são abertos pelo navegador, com a conta de quem usa. Para ver o B.O., o Recibo ou o Recolhimento, a pessoa da equipe precisa de permissão nesses arquivos no Drive; como isso é dado hoje **não foi conferido**. Outras peças que usam a mesma planilha: [modelo de dados](../MODELO_DE_DADOS.md).

## 4. Web App

- Quem pode acessar (pretendido, pelo comentário do código): **qualquer pessoa com uma conta do Google**. A implantação real não foi vista.
- Executa como: `USER_DEPLOYING`, a conta institucional `gradip@usp.br` (pelo comentário do código).
- Autorização no servidor: **nenhuma**. O comentário justifica que "o acesso de fato é uma questão de quem tem o link". Isso contraria a regra do repositório de que a autorização é validada no backend e não por URL obscura ([G1](RISCOS_E_ACHADOS.md#g1)).
- Dados enviados ao cliente: os da seção 2 marcados "navegador", para **todos** os pedidos de cada lista aberta. O e-mail do aluno não vai ao navegador.
- Operações privilegiadas: mudar o status (`Emitido`, `Cancelado`), escrever em `Observações`, mandar e-mails ao aluno em nome do Serviço de Graduação, criar colunas na aba `Pedidos`.
- Validações de entrada: `ID` em formato UUID; status atual conferido dentro da trava em cada ação. O motivo do cancelamento é gravado como veio, sem limite de tamanho nem tratamento de texto que comece com `=`.

## 5. Configuração

Hoje, uma constante no código (valor fora do repositório):

```text
ID_PLANILHA_BUSP   → no padrão: chave SEGUNDA_VIA_BUSP do ID_INDEX
```

Não há Script Properties no código recebido. Ver [G11](RISCOS_E_ACHADOS.md#g11).

## 6. Logs e auditoria

- Um único `Logger.log` de ação: a falha do e-mail de emissão, com o `ID` do pedido e a mensagem de erro (sem e-mail nem nome). Os contadores registram falhas de leitura.
- Auditoria: só os carimbos na própria linha (emissão e cancelamento com e-mail de quem fez; aviso sem autor, e o reenvio sobrescreve). Não segue o [modelo de auditoria](../../../auditoria/MODELO.md) ([G6](RISCOS_E_ACHADOS.md#g6)).
- Proibido em log, se um dia for acrescentado: CPF, e-mail do aluno, links de arquivos, conteúdo das observações.

## 7. Compartilhamento e acesso

- Planilha do BUSP: precisa ser editável pela conta que executa. Permissões reais não conferidas.
- Arquivos do Drive: abertos pela conta de quem usa; permissões não conferidas.
- Lista de acesso: **não existe** no código. A aba prevista é `GERENCIADOR_BUSP` na `PERMISSOES_DE_ACESSO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)).
- O link `/exec` deve ser tratado como dado restrito enquanto o G1 não for corrigido: não colar em documentos, chats abertos ou no repositório.

## 8. Dados de teste

- Não há testes automatizados.
- CSV fictício da aba `Pedidos` em [dados-ficticios/](../dados-ficticios/README.md), com casos para as seis listas.
- Uma cópia do projeto com o código atual **não isola nada**: o ID literal leva à planilha real e os e-mails saem de verdade. Antes de qualquer teste, trocar o ID na cópia ([homologação](HOMOLOGACAO.md)).

## 9. Pontos LGPD/institucionais

- Finalidade observada: registrar a emissão da 2ª via do BUSP e avisar o aluno de que o cartão pode ser retirado.
- Base legal: `A VALIDAR INSTITUCIONALMENTE`.
- Retenção dos pedidos, dos B.O. e dos pedidos cancelados (nunca apagados): `A VALIDAR INSTITUCIONALMENTE`.
- Necessidade do CPF na tela da equipe: `A VALIDAR INSTITUCIONALMENTE`.
- Dados de alto impacto: CPF, B.O. (relato de ocorrência policial) e comprovantes de pagamento.

## 10. Incidentes

- Canal: o do Serviço de Graduação, pelo [SECURITY.md](../../../../SECURITY.md) e por [INCIDENTES.md](../../../seguranca/INCIDENTES.md).
- Link do gerenciador encaminhado a quem não é da equipe: como não há lista de acesso, a única medida imediata é publicar uma nova implantação com outro endereço (o antigo deixa de funcionar ao ser arquivado) e avisar a equipe. Registrar a exposição pelo procedimento de incidentes.
- E-mail mandado por engano ao aluno não pode ser desfeito; registrar e avisar o aluno.

## 11. Exceções

- Sem autorização no servidor ([G1](RISCOS_E_ACHADOS.md#g1)).
- ID literal no código, sem `ID_INDEX` ([G11](RISCOS_E_ACHADOS.md#g11)).
- Sem identidade visual GRADIP e sem tema, por decisão do responsável de 29/11/2026 (migração para o novo portal).

## 12. Homologação

[`SECURITY_CHECKLIST.md`](../../../seguranca/SECURITY_CHECKLIST.md) **não executado**: o código não entrou no repositório. O que foi verificado e o que falta: [HOMOLOGACAO.md](HOMOLOGACAO.md).
