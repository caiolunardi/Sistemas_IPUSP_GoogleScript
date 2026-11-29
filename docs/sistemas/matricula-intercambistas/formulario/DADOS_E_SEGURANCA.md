# Dados e segurança — Formulário de Matrícula dos Intercambistas

Modelo: [SYSTEM_SECURITY_TEMPLATE.md](../../../seguranca/SYSTEM_SECURITY_TEMPLATE.md). Preenchido a partir do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)); a implantação real não foi vista. Nenhum valor real aqui.

## 1. Escopo

- Sistema: formulário de inclusão e exclusão de disciplinas dos intercambistas (peça dos alunos da [Matrícula dos Intercambistas](../README.md)); código fora do Git; nome do projeto no Google não confirmado.
- Público: estudantes intercambistas. O código **não confere** login nem domínio.
- Ambiente: só produção. Não existe cópia de homologação nem Script Property `AMBIENTE`.
- Responsável funcional: Serviço de Graduação do IPUSP.
- Última revisão: 29/11/2026 (leitura do código; nada testado no Google).

## 2. Dados tratados

| Categoria | Exemplo abstrato | Finalidade | Origem | Destino | Persistência | Classe |
|---|---|---|---|---|---|---|
| E-mail | `intercambista.teste.01@exemplo.invalid` | identificar o pedido e receber os avisos | **digitado** (pré-preenchido com o da sessão, quando há) | planilha dos pedidos; destinatário do e-mail | planilha | Pessoal |
| Nome e Nº USP | `Intercambista Teste 01`, `9900101` | identificar o aluno | digitados (ou trazidos de pedidos anteriores) | planilha | planilha | Pessoal |
| Disciplinas e turma | `PSA0000 — turma 1` | o pedido | digitadas ou marcadas | planilha; e-mail ao aluno | planilha; caixa do aluno | Pessoal (vida acadêmica) |
| Observações | texto livre | contexto | digitado | planilha | planilha | Pessoal (pode conter qualquer coisa) |
| Pedidos anteriores do e-mail | nome, Nº USP e disciplinas | autopreenchimento e lista de matriculadas | planilha | **navegador de quem digitar o e-mail** ([F2](RISCOS_E_ACHADOS.md#f2)) | — | Pessoal |
| Protocolo e carimbo | `INT-20261129101500-123` | controle | gerado | planilha; tela | planilha | Operacional |

## 3. Recursos externos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o código acha hoje | Público? | Uso |
|---|---|---|---|---|---|
| Planilha dos pedidos | Sheets | `MATRICULA_INTERCAMBISTAS` | ID literal | Não | primeira aba: lê A–J; acrescenta linhas; pode escrever o cabeçalho |
| Planilha de períodos | Sheets | `PERIODOS` | ID literal | Não | primeira aba, duas linhas (L) |
| Marcas IP e USP | imagens | — | URLs do servidor `datagrad` do IP | Sim | cabeçalho |

## 4. Web App

- Quem pode acessar e "Executar como": **não conferidos**. O comentário do código diz "usuário que acessa" ([F3](RISCOS_E_ACHADOS.md#f3)).
- Autorização no servidor: **nenhuma**. O servidor só confere o período no envio.
- Dados enviados ao cliente: o e-mail da sessão, o estado dos períodos e, para qualquer e-mail pedido, o nome, o Nº USP e as disciplinas ativas ([F2](RISCOS_E_ACHADOS.md#f2)).
- Operações privilegiadas: acrescentar linhas na planilha; escrever o cabeçalho; mandar e-mail em nome do Serviço de Graduação para o endereço digitado ([F1](RISCOS_E_ACHADOS.md#f1)).
- Validações de entrada: no servidor, só campos obrigatórios e ao menos uma disciplina; na página, formato do e-mail e Nº USP com dígitos. Sem limite de tamanho nem proteção contra fórmula ([F5](RISCOS_E_ACHADOS.md#f5)).

## 5. Configuração

Hoje, constantes no código (valores fora do repositório):

```text
SHEET_INTERCAMBISTAS_ID  → no padrão: chave MATRICULA_INTERCAMBISTAS do ID_INDEX
SHEET_PERIODOS_ID        → no padrão: chave PERIODOS
```

Configuração fora do código: as linhas `Matrícula dos Intercambistas - Inclusão` e `- Exclusão` em `PERIODOS`. Ver [F8](RISCOS_E_ACHADOS.md#f8).

## 6. Logs e auditoria

- `Logger.log` registra o e-mail do aluno a cada envio e a cada falha de e-mail ([F11](RISCOS_E_ACHADOS.md#f11)).
- Auditoria: a própria linha (carimbo, e-mail digitado). Não há registro de quem estava logado nem de tentativas recusadas.

## 7. Compartilhamento e acesso

- Com "Executar como: Eu", só a conta institucional precisa de acesso às duas planilhas. Com "usuário que acessa", cada aluno precisaria de edição na planilha dos pedidos, que tem os dados de todos ([F3](RISCOS_E_ACHADOS.md#f3)). **Não conferido.**

## 8. Dados de teste

- Não há testes automatizados.
- CSVs fictícios da planilha dos pedidos e de `PERIODOS` em [dados-ficticios/](../dados-ficticios/README.md).
- Uma cópia do projeto com o código atual **não isola nada**: os IDs literais levam às planilhas reais e o e-mail sai de verdade. Antes de qualquer teste, trocar os IDs na cópia ([homologação](HOMOLOGACAO.md)).

## 9. Pontos LGPD/institucionais

- Finalidade observada: receber pedidos de inclusão e exclusão de disciplinas de estudantes intercambistas.
- Base legal: `A VALIDAR INSTITUCIONALMENTE`.
- Retenção dos pedidos: `A VALIDAR INSTITUCIONALMENTE` (nenhuma peça apaga linhas).
- Aviso ao aluno sobre o uso dos dados: não há: `A VALIDAR INSTITUCIONALMENTE`.
- Dados de alto impacto: a combinação de e-mail, Nº USP e disciplinas, consultável por e-mail ([F2](RISCOS_E_ACHADOS.md#f2)).

## 10. Incidentes

- Canal: o do Serviço de Graduação, pelo [SECURITY.md](../../../../SECURITY.md) e por [INCIDENTES.md](../../../seguranca/INCIDENTES.md).
- O F2 permite a qualquer pessoa com o link ver dados de intercambistas pelo e-mail: tratar como exposição contínua até a correção.
- Se a conferência do F3 mostrar a planilha compartilhada com alunos, tratar como exposição: retirar o acesso, mudar a implantação para "Executar como: Eu" e registrar pelo procedimento de incidentes.

## 11. Exceções

- IDs literais no código ([F8](RISCOS_E_ACHADOS.md#f8)).
- Período que falha aberto ([F4](RISCOS_E_ACHADOS.md#f4)).
- Sem identidade visual GRADIP, sem tema e sem ajuda, pela decisão do responsável de 29/11/2026 (migração para o novo portal).

## 12. Homologação

[`SECURITY_CHECKLIST.md`](../../../seguranca/SECURITY_CHECKLIST.md) **não executado**: o código não entrou no repositório. O que foi verificado e o que falta: [HOMOLOGACAO.md](HOMOLOGACAO.md).
