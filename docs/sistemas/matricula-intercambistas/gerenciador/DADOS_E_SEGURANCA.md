# Dados e segurança — Gerenciador de Matrícula dos Intercambistas

Modelo: [SYSTEM_SECURITY_TEMPLATE.md](../../../seguranca/SYSTEM_SECURITY_TEMPLATE.md). Preenchido a partir do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)); a implantação real não foi vista. Nenhum valor real aqui.

## 1. Escopo

- Sistema: gerenciador de inclusão e exclusão de disciplinas dos intercambistas (peça da equipe da [Matrícula dos Intercambistas](../README.md)); código fora do Git; projeto `GRADIP · Gerenciador de Matrícula dos Intercambistas · PRODUÇÃO`.
- Público: equipe do Serviço de Graduação. O código **não confere** quem acessa: a aba `GERENCIADOR_INTERCAMBISTAS` de `PERMISSOES_DE_ACESSO`, indicada para o sistema na [lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google), não é lida ([G1](RISCOS_E_ACHADOS.md#g1)).
- Ambiente: só produção. Não existe cópia de homologação nem Script Property `AMBIENTE`.
- Responsável funcional: Serviço de Graduação do IPUSP.
- Última revisão: 29/11/2026 (leitura do código; nada testado no Google).

## 2. Dados tratados

| Categoria | Exemplo abstrato | Finalidade | Origem | Destino | Persistência | Classe |
|---|---|---|---|---|---|---|
| E-mail, nome e Nº USP | `intercambista.teste.01@exemplo.invalid`, `Intercambista Teste 01`, `9900101` | identificar o aluno no card e mandar o resultado | planilha (digitados no formulário) | tela de quem abre; destinatário do e-mail | planilha | Pessoal |
| Disciplinas, turma e observações | `PSA0001 — turma 1` | o pedido | planilha | tela; e-mail ao aluno (sem as observações) | planilha; caixa do aluno | Pessoal (vida acadêmica; observações podem conter qualquer coisa) |
| Resultado, motivo e data de conclusão | `Indeferido`, motivo em texto livre | a decisão | digitados pela equipe | planilha; e-mail ao aluno | planilha; caixa do aluno | Pessoal |
| Registro ID | UUID | achar a linha no **Salvar** | gerado ao abrir a página | planilha; página | planilha | Operacional |

## 3. Recursos externos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o código acha hoje | Público? | Uso |
|---|---|---|---|---|---|
| Planilha dos pedidos | Sheets | `MATRICULA_INTERCAMBISTAS` | ID literal | Não | primeira aba: lê A–N; escreve K ao abrir e A, L, M, N ao salvar; escreve os títulos K1–N1 |
| Marcas IP e USP | imagens | — | URLs do servidor `datagrad` do IP | Sim | cabeçalho e carregamento |

## 4. Web App

- Quem pode acessar e "Executar como": **não conferidos** ([G1](RISCOS_E_ACHADOS.md#g1)).
- Autorização no servidor: **nenhuma**.
- Dados enviados ao cliente: todos os pendentes (nome, Nº USP, e-mail, disciplinas), o detalhe com observações e Registro ID, e o histórico de concluídos de qualquer e-mail pedido.
- Operações privilegiadas: concluir linhas (situação, resultado, motivo e data), gerar Registro ID, escrever títulos e mandar e-mail em nome do Serviço de Graduação para o endereço que a página informar ([G2](RISCOS_E_ACHADOS.md#g2)).
- Validações de entrada: resultado só `Deferido` ou `Indeferido` e motivo obrigatório no indeferido. Sem conferência de situação, e-mail ou tipo da linha, sem limite de tamanho e sem proteção contra fórmula ([G8](RISCOS_E_ACHADOS.md#g8)).

## 5. Configuração

Hoje, constante no código (valor fora do repositório):

```text
SHEET_INTERCAMBISTAS_ID  → no padrão: chave MATRICULA_INTERCAMBISTAS do ID_INDEX
```

Ver [G9](RISCOS_E_ACHADOS.md#g9).

## 6. Logs e auditoria

- `Logger.log` registra o e-mail do aluno quando o e-mail de resultado falha, e o erro da preparação das colunas ao abrir a página ([G8](RISCOS_E_ACHADOS.md#g8)).
- Auditoria: só a data de conclusão na linha. Não há registro de quem decidiu, do valor anterior nem de se o e-mail saiu ([G5](RISCOS_E_ACHADOS.md#g5)).

## 7. Compartilhamento e acesso

- Com "Executar como: Eu", só a conta institucional precisa de edição na planilha, e o acesso à tela depende de "Quem pode acessar". Com "usuário que acessa", cada pessoa da equipe precisa de edição na planilha e o e-mail sai da caixa dela. **Não conferido.**
- A mesma planilha é gravada pelo [formulário](../formulario/DADOS_E_SEGURANCA.md) e lida pelo Painel dos servidores.

## 8. Dados de teste

- Não há testes automatizados.
- CSVs fictícios em [dados-ficticios/](../dados-ficticios/README.md).
- Uma cópia do projeto com o código atual **não isola nada**: o ID literal leva à planilha real e o e-mail sai de verdade ([homologação](HOMOLOGACAO.md)).

## 9. Pontos LGPD/institucionais

- Finalidade observada: decidir os pedidos de inclusão e exclusão de disciplinas de estudantes intercambistas e avisar o resultado.
- Base legal: `A VALIDAR INSTITUCIONALMENTE`.
- Retenção dos pedidos e das decisões: `A VALIDAR INSTITUCIONALMENTE` (nenhuma peça apaga linhas).
- Dados de alto impacto: a lista completa de intercambistas, com e-mail, Nº USP, disciplinas, observações e motivos de indeferimento.

## 10. Incidentes

- Canal: o do Serviço de Graduação, pelo [SECURITY.md](../../../../SECURITY.md) e por [INCIDENTES.md](../../../seguranca/INCIDENTES.md).
- Se a conferência do G1 mostrar a implantação aberta além da equipe, tratar como exposição: restringir o acesso e registrar pelo procedimento de incidentes.

## 11. Exceções

- ID literal no código ([G9](RISCOS_E_ACHADOS.md#g9)).
- Sem autorização no servidor ([G1](RISCOS_E_ACHADOS.md#g1)).
- Sem identidade visual GRADIP, sem tema e sem ajuda, pela decisão do responsável de 29/11/2026 (migração para o novo portal).

## 12. Homologação

[`SECURITY_CHECKLIST.md`](../../../seguranca/SECURITY_CHECKLIST.md) **não executado**: o código não entrou no repositório. O que foi verificado e o que falta: [HOMOLOGACAO.md](HOMOLOGACAO.md).
