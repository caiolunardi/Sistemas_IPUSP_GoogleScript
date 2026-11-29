# Dados e segurança — Formulário da 2ª via do BUSP

Modelo: [SYSTEM_SECURITY_TEMPLATE.md](../../../seguranca/SYSTEM_SECURITY_TEMPLATE.md). Preenchido a partir do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)); a implantação real não foi vista. Nenhum valor real aqui.

## 1. Escopo

- Sistema: formulário da 2ª via do BUSP (peça 1 de 3 da [2ª via do BUSP](../README.md)); código fora do Git; nome do projeto no Google não confirmado.
- Público: alunos com login `@usp.br`. O código aceita qualquer conta `@usp.br` (não confere se é aluno do IP).
- Ambiente: só produção. Não existe cópia de homologação nem Script Property `AMBIENTE`.
- Responsável funcional: Serviço de Graduação do IPUSP.
- Última revisão: 29/11/2026 (leitura do código; nada testado no Google).

## 2. Dados tratados

| Categoria | Exemplo abstrato | Finalidade | Origem | Destino | Persistência | Classe |
|---|---|---|---|---|---|---|
| E-mail do aluno | `aluno.teste.01@exemplo.invalid` | identificar quem pede e receber os avisos | sessão do Google | aba `Pedidos`; e-mail ao Financeiro (no corpo e como responder-para); cadastro central (se o aluno não estiver lá) | planilha do BUSP; cadastro central | Pessoal |
| Nome e Nº USP | `Aluno Teste 01`, `9900001` | identificar o pedido; achar a pasta | cadastro central (preenchido) ou digitados | aba `Pedidos`; nome da pasta do aluno e do B.O.; e-mail ao Financeiro; cadastro central | planilha do BUSP; Drive; cadastro central | Pessoal |
| CPF | `111.111.111-11` (fictício) | geração do recibo e do recolhimento pelo Financeiro (pelo texto do e-mail) | digitado | aba `Pedidos`; **e-mail ao Financeiro** | planilha do BUSP; caixas de e-mail | Pessoal/restrito |
| B.O. (Roubo/Furto) | PDF ou imagem | análise do pedido | upload do aluno | pasta do pedido; link na aba `Pedidos` | Drive | Pessoal/sensível (relato policial, pode citar terceiros) |
| Observações | texto livre | contexto | digitado | aba `Pedidos` | planilha do BUSP | Pessoal (pode conter qualquer coisa) |
| Tipo do caso | Roubo/Furto, Perda/Extravio | encaminhar | escolhido | aba `Pedidos`; nome da pasta do pedido | planilha do BUSP; Drive | Operacional |
| E-mail de terceiro | e-mail da linha 2 do cadastro central | **nenhuma** (diagnóstico) | cadastro central | **navegador de quem não está no cadastro** ([F2](RISCOS_E_ACHADOS.md#f2)) | console do navegador | Pessoal |
| Lista do Financeiro | e-mails de perfil `Financeiro`; e-mail da célula F2 | compartilhar a pasta; mandar o aviso | aba `Permissoes` | permissões do Drive; destinatário do e-mail | Drive; planilha do BUSP | Pessoal (equipe) |

O formulário não mostra ao aluno dados de outros pedidos.

## 3. Recursos externos

| Nome lógico | Tipo | Chave no padrão do repositório | Como o código acha hoje | Público? | Uso |
|---|---|---|---|---|---|
| Planilha do BUSP | Sheets | `SEGUNDA_VIA_BUSP` | ID literal | Não | `Pedidos` (G: acrescenta linhas; pode criar a coluna `ID Pasta Pedido`), `Permissoes` (L) |
| Cadastro central de alunos | Sheets | `PLANILHA_ALUNOS` | ID literal | Não | primeira aba: L (autopreenchimento, pasta) e **G** (acrescenta aluno; grava o ID da pasta) |
| Pasta raiz dos alunos | Drive | `PASTA_RAIZ_ALUNOS` | URL literal | Não | cria a pasta do aluno, a subpasta `BUSP`, a pasta do pedido e o B.O.; compartilha a pasta do pedido |
| Planilha de períodos | Sheets | `PERIODOS` | ID literal | Não | primeira aba, linha `2ª via do BUSP` (L) |
| Painel do Financeiro | Web App | (no padrão: Script Property) | URL `/exec` literal | Não | link no e-mail ao Financeiro |
| Marcas IP e USP | imagens | — | URLs do servidor `datagrad` do IP | Sim | cabeçalho |
| Links da ajuda | sites públicos | — | no HTML | Sim | SPTrans, Delegacia Digital, Prefeitura do Campus |

## 4. Web App

- Quem pode acessar (pretendido, pelo comentário do código): **qualquer pessoa com uma conta do Google**; o domínio `@usp.br` é conferido no código.
- Executa como (pretendido, pelo comentário): **usuário que acessa**. **A conferir**: o padrão do repositório e a prática dos outros formulários é "Eu" ([F1](RISCOS_E_ACHADOS.md#f1)).
- Autorização no servidor: `obterDadosIniciais` e `submeterPedido` exigem o login `@usp.br`; `submeterPedido` confere de novo o período. `obterInstrucoesPagamento` não confere login (devolve só o valor da taxa).
- Dados enviados ao cliente: o e-mail da sessão, o nome e o Nº USP do próprio aluno (do cadastro central) e, quando ele não é achado, o diagnóstico com o e-mail de outra pessoa.
- Operações privilegiadas: acrescentar linhas na aba `Pedidos` e no cadastro central; criar pastas e arquivos na pasta raiz; compartilhar pastas; mandar e-mail ao Financeiro.
- Validações de entrada: tipo na lista; Nº USP só dígitos; CPF com 11 dígitos; nome obrigatório; textos sem caracteres de controle e protegidos contra fórmula (`'` antes de `=`, `+`, `-`, `@`); B.O. obrigatório em Roubo/Furto, extensão fora da lista proibida, até 15 MB. O e-mail gravado é sempre o da sessão.

## 5. Configuração

Hoje, constantes no código (valores fora do repositório):

```text
ID_PLANILHA_BUSP             → no padrão: chave SEGUNDA_VIA_BUSP do ID_INDEX
ID_PLANILHA_ALUNOS_CENTRAL   → no padrão: chave PLANILHA_ALUNOS
PASTA_RAIZ_ID_BRUTO          → no padrão: chave PASTA_RAIZ_ALUNOS
ID_PLANILHA_PERIODOS         → no padrão: chave PERIODOS
URL_PAINEL_FINANCEIRO        → no padrão: Script Property (URL /exec de ferramenta da equipe)
```

Configuração fora do código: a linha `2ª via do BUSP` em `PERIODOS` (aberto ou fechado), a célula F2 da aba `Permissoes` (destino do aviso ao Financeiro) e as linhas de perfil `Financeiro` (com quem a pasta é compartilhada). O serviço avançado do Drive precisa estar ativado no projeto. Ver [F11](RISCOS_E_ACHADOS.md#f11).

## 6. Logs e auditoria

- `Logger.log` registra: o cadastro automático de aluno (com Nº USP e nome), a falha de compartilhamento (com o e-mail da pessoa do Financeiro), a falha do aviso ao Financeiro (com o `ID` do pedido) e a falha do autopreenchimento ([F12](RISCOS_E_ACHADOS.md#f12)).
- `console.log` no navegador: os dados do autopreenchimento do próprio aluno ou o diagnóstico com o e-mail de terceiro ([F2](RISCOS_E_ACHADOS.md#f2)).
- Auditoria: a própria linha do pedido (data, e-mail da sessão). Não há registro de tentativas recusadas.

## 7. Compartilhamento e acesso

- Com "Executar como: Eu" (padrão do repositório), só a conta institucional precisa de acesso às planilhas e à pasta raiz; os alunos não precisam de nenhum. Com "usuário que acessa" (comentário do código), cada aluno precisaria de edição nas três planilhas de dados e na pasta raiz. **Qual dos dois vale hoje não foi conferido** ([F1](RISCOS_E_ACHADOS.md#f1)).
- Pastas de pedido de Perda/Extravio: compartilhadas como leitor com as pessoas de perfil `Financeiro` no momento do pedido; não há revogação ([F7](RISCOS_E_ACHADOS.md#f7)).
- Pastas de Roubo/Furto (com o B.O.): não são compartilhadas pelo formulário; a equipe abre pelo link com a própria conta (permissões não conferidas).

## 8. Dados de teste

- Não há testes automatizados.
- CSVs fictícios das abas `Pedidos` e `Permissoes` (com a célula F2), do cadastro central e dos períodos em [dados-ficticios/](../dados-ficticios/README.md).
- Uma cópia do projeto com o código atual **não isola nada**: os IDs literais levam às planilhas e pastas reais, ao cadastro central real, e o e-mail ao Financeiro sai de verdade. Antes de qualquer teste, trocar os IDs e o endereço na cópia ([homologação](HOMOLOGACAO.md)).

## 9. Pontos LGPD/institucionais

- Finalidade observada: receber o pedido de 2ª via do BUSP e encaminhá-lo à equipe (Roubo/Furto) ou ao Financeiro (Perda/Extravio).
- Base legal: `A VALIDAR INSTITUCIONALMENTE`.
- Retenção dos pedidos, dos B.O. e das pastas: `A VALIDAR INSTITUCIONALMENTE`.
- Necessidade do CPF e do seu envio por e-mail ao Financeiro: `A VALIDAR INSTITUCIONALMENTE`.
- Aviso ao aluno sobre o uso dos dados: a ajuda não traz texto sobre isso: `A VALIDAR INSTITUCIONALMENTE`.
- Dados de alto impacto: CPF e B.O.

## 10. Incidentes

- Canal: o do Serviço de Graduação, pelo [SECURITY.md](../../../../SECURITY.md) e por [INCIDENTES.md](../../../seguranca/INCIDENTES.md).
- Se a conferência do F1 mostrar planilhas ou a pasta raiz compartilhadas com alunos, tratar como exposição: retirar o acesso, mudar a implantação para "Executar como: Eu" e registrar pelo procedimento de incidentes.
- O F2 expõe o e-mail de um aluno a cada acesso de quem não está no cadastro: tratar como exposição contínua até a correção.

## 11. Exceções

- IDs e endereço `/exec` literais no código ([F11](RISCOS_E_ACHADOS.md#f11)).
- Destino do aviso ao Financeiro numa célula da planilha de pedidos.
- Sem identidade visual GRADIP e sem tema, por decisão do responsável de 29/11/2026 (migração para o novo portal).

## 12. Homologação

[`SECURITY_CHECKLIST.md`](../../../seguranca/SECURITY_CHECKLIST.md) **não executado**: o código não entrou no repositório. O que foi verificado e o que falta: [HOMOLOGACAO.md](HOMOLOGACAO.md).
