# Fluxos e regras — Formulário de Matrícula dos Intercambistas

Tudo aqui foi lido do código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)). Onde o comportamento depende de algo fora do código, está marcado como "a conferir".

## 1. Abrir a página

1. O `doGet` serve a página para qualquer pessoa que chegue ao link. Não há conferência de login nem de domínio, nem no `doGet` nem nas funções que a página chama.
2. Ao carregar, a página chama `obterDadosIniciais()`, que devolve:
   - o e-mail da sessão (`Session.getActiveUser`), ou vazio;
   - os dados do aluno, se esse e-mail já tem pedidos na planilha (seção 3);
   - o estado dos dois períodos (seção 2).
3. Com o e-mail da sessão, o campo vem preenchido com "Detectamos automaticamente o e-mail da sua conta Google." O campo continua **editável**.
4. Um erro nessa chamada não aparece na tela: a página fica com os dois botões abertos (o valor inicial).

Quando o Google informa o e-mail de quem acessa depende da opção "Executar como" da implantação ([F3](RISCOS_E_ACHADOS.md#f3)).

## 2. Períodos

Inclusão e exclusão têm janelas independentes, cada uma numa linha da **primeira aba** de `PERIODOS`, achada pelo texto exato da coluna A: `Matrícula dos Intercambistas - Inclusão` e `Matrícula dos Intercambistas - Exclusão` (os mesmos do Painel de Solicitações).

| Situação na linha | Resultado |
|---|---|
| Coluna C `Contínuo` (sem diferença de acento e maiúscula) | aberto |
| Coluna C `Sazonal` | aberto só dentro de D/E a F/G (1º semestre) ou H/I a J/K (2º semestre) |
| Fora das janelas | fechado: "Fora do período de matrícula. Consulte o Serviço de Graduação para mais informações." |
| Linha não encontrada | **aberto** |
| Qualquer outro valor em C | **aberto** |
| Erro ao ler a planilha | **aberto** |

O formulário **falha aberto**: sem a linha, com outro tipo ou com a planilha inacessível, o pedido é aceito ([F4](RISCOS_E_ACHADOS.md#f4)). As datas podem estar como data ou como texto `dd/mm/aaaa`; as horas como data ou `hh:mm`. Hora em branco vale `00:00`, e o fim da janela vale até o minuto indicado. Tudo é comparado no fuso de São Paulo. O período é conferido de novo no envio.

## 3. Disciplinas já pedidas

`buscarAluno(email)` lê a **primeira aba** da planilha dos pedidos, colunas A a J, e junta todas as linhas cujo e-mail (coluna E) é igual ao procurado, sem diferença de maiúsculas.

- Nome e Nº USP: os da última linha que os tiver.
- Disciplinas de inclusão: todo código que aparece numa linha de `Inclusão`, **qualquer que seja a situação ou o resultado** (pendente, deferida ou indeferida).
- Uma disciplina sai da lista quando há uma linha de `Exclusão` do mesmo código com situação `Concluído`, **qualquer que seja o resultado** (deferida ou indeferida).
- Uma exclusão `Pendente` do mesmo código desativa a caixa e mostra "Solicitação de exclusão em análise pelo Serviço de Graduação".

Por isso uma inclusão indeferida aparece como "matriculada", e uma exclusão indeferida some da lista ([F6](RISCOS_E_ACHADOS.md#f6)).

A página chama `buscarAluno` com o e-mail da sessão e, de novo, com o que estiver no campo quando ele perde o foco: digitar o e-mail de outra pessoa traz o nome, o Nº USP e as disciplinas dela ([F2](RISCOS_E_ACHADOS.md#f2)).

## 4. Enviar o pedido

### Na página

- Exige e-mail com formato válido, nome, Nº USP só com dígitos e ao menos uma disciplina.
- Inclusão: as linhas preenchidas (código ou nome, turma opcional).
- Exclusão: as caixas marcadas mais as linhas preenchidas.
- O botão fica desativado durante o envio.

### No servidor (`gravarSolicitacao`), nesta ordem

| Passo | O que acontece | Se falhar aqui |
|---|---|---|
| 1 | Confere o período do tipo (seção 2) | a mensagem do período; nada é gravado |
| 2 | Exige e-mail, nome, Nº USP e ao menos uma disciplina com código | "Dados incompletos." ou "Nenhuma disciplina válida informada."; nada é gravado |
| 3 | Pega a trava do script (espera até 30 s) | erro de trava; nada é gravado |
| 4 | Escreve o cabeçalho, se a célula A1 estiver vazia | — |
| 5 | Gera o protocolo `INT-aaaammddhhmmss-NNN` (três dígitos aleatórios) e o carimbo `dd/MM/yyyy HH:mm:ss` em texto | — |
| 6 | Grava **uma linha por disciplina** depois da última linha com conteúdo, todas com o mesmo protocolo, a situação `Pendente` e as mesmas observações; solta a trava | erro na tela; nada parcial (as linhas vão numa gravação só) |
| 7 | Manda o e-mail de confirmação (seção 5) ao **e-mail enviado pela página** | o pedido continua gravado; a falha vai só para o registro de execuções |
| 8 | Devolve o protocolo e a quantidade; a página mostra a confirmação | — |

O e-mail, o nome e o Nº USP gravados são **os que a página mandou**: o servidor não usa o e-mail da sessão nem confere o domínio ([F1](RISCOS_E_ACHADOS.md#f1)). Os textos não passam por limpeza nem por limite de tamanho; um texto começado por `=` vira fórmula na planilha ([F5](RISCOS_E_ACHADOS.md#f5)). Nada impede o mesmo pedido de ser enviado de novo.

## 5. E-mail de confirmação ao aluno

| Campo | Valor |
|---|---|
| Serviço | `MailApp.sendEmail`, pela conta que executa o Web App ([F3](RISCOS_E_ACHADOS.md#f3)) |
| Para | o e-mail do formulário |
| Nome do remetente | `Serviço de Graduação — IPUSP` |
| Responder para | `gradip@usp.br` |
| Assunto | `Solicitação de Inclusão de Disciplinas / Course Inclusion Request` ou `Solicitação de Exclusão de Disciplinas / Course Removal Request` |
| Formato | texto simples, português e depois inglês, separados por uma linha |

```text
<Bom dia | Boa tarde | Boa noite>, <primeiro nome>.

Informo que a(s) seguinte(s) disciplina(s) está(ão) em análise para ser(em) incluída(s) na | excluída(s) da sua matrícula:
<código> — turma <turma>
...

Assim que processarmos seu pedido, você receberá um aviso neste endereço de e-mail.

Atenciosamente,
Equipe do Serviço de Graduação

------------------------------

<Good morning | Good afternoon | Good evening>, <primeiro nome>.

This is to inform you that the following course(s) is/are under review for inclusion in | removal from your enrollment:
...

Once we process your request, you will receive a notification at this email address.

Best regards,
Undergraduate Studies Office Team
```

A saudação usa a hora de São Paulo (`TIMEZONE`). O singular ou o plural sai conforme a quantidade de disciplinas. O e-mail não traz o protocolo.

## 6. Linha gravada

| Col. | Valor |
|---|---|
| A | `Pendente` |
| B | carimbo `dd/MM/yyyy HH:mm:ss`, escrito como texto (a planilha pode convertê-lo em data, conforme a localidade) |
| C | protocolo, igual para todas as disciplinas do envio |
| D | `Inclusão` ou `Exclusão` |
| E | e-mail do formulário, em minúsculas |
| F | nome do formulário |
| G | Nº USP do formulário |
| H | código ou nome da disciplina, como digitado |
| I | turma, ou vazio |
| J | observações, repetidas em cada linha do envio |

As colunas K a N são do [gerenciador](../gerenciador/FLUXOS_E_REGRAS.md). O formulário grava pela **posição** na primeira aba; mudar a ordem das colunas ou das abas quebra as duas peças e o Painel dos servidores ([modelo de dados](../MODELO_DE_DADOS.md)).
