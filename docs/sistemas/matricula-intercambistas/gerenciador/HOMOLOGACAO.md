# Homologação — Gerenciador de Matrícula dos Intercambistas

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Leitura completa dos dois arquivos | leitura estática dos arquivos entregues (hashes no [inventário](INVENTARIO_LEGADO.md)) | fluxos, regras e 9 achados documentados |
| Colunas A–N × formulário | comparação das constantes `COL` das duas peças | as mesmas posições de A a J; K a N só no gerenciador |
| Textos de situação e tipo × formulário | comparação do que o formulário grava com o que o gerenciador filtra | `Pendente`, `Inclusão` e `Exclusão` iguais nas duas peças |
| Contagem × Painel dos servidores | comparação com o [`Code.gs` do Painel](../../../../sistemas/painel-servidores/src/Code.gs) | regras e unidades diferentes ([G7](RISCOS_E_ACHADOS.md#g7)) |
| Opções "Executar como" e "Quem pode acessar" | — | **não verificadas** ([G1](RISCOS_E_ACHADOS.md#g1)) |

**Não houve** execução no Apps Script, teste no navegador, acesso à planilha ou às implantações. Nenhum teste é declarado aprovado.

## Primeira conferência, antes de qualquer teste

Na implantação real, **só olhando**: em **Implantar → Gerenciar implantações**, as opções "Executar como" e "Quem pode acessar"; e quem tem acesso à planilha dos pedidos. Registrar aqui e no [G1](RISCOS_E_ACHADOS.md#g1). Qualquer mudança é decisão do responsável.

## Roteiro para uma cópia de homologação

**Não rode este roteiro numa cópia do projeto com o código atual sem trocar o ID:** ele gravaria na planilha real e mandaria e-mails reais ([G9](RISCOS_E_ACHADOS.md#g9)).

### Preparação

1. Cópia vazia da planilha dos pedidos, preenchida com o [CSV fictício](../dados-ficticios/README.md).
2. Cópia do projeto com o ID de teste e "Executar como: Eu".
3. Na cópia da planilha, troque o e-mail fictício do Intercambista Teste 02 pelo de uma caixa de teste, para ver os e-mails de resultado.

### Casos

| # | Caso | Esperado hoje (código atual) |
|---|---|---|
| GI1 | Abrir a página com a planilha recém-preenchida | K1–N1 com os títulos; toda linha com disciplina e sem Registro ID ganha um UUID em K; a do Intercambista Teste 06 (sem disciplina) fica sem; as duas do Teste 07 mantêm o ID repetido |
| GI2 | Matrículas Pendentes | 4 cards (Testes 01, 02, 04 e 07), em ordem de nome; contador 4; o Teste 02 com as 2 disciplinas de dois envios num card só; o card do Teste 04 com o nome dele e a janela com "Outra Pessoa Teste" e outro Nº USP ([G6](RISCOS_E_ACHADOS.md#g6)) |
| GI3 | Exclusões Pendentes | só o card do Teste 01, com `PSE0003`; contador 1 |
| GI4 | Decidir as duas disciplinas do Teste 02, uma deferida e uma indeferida com motivo | A `Concluído`, L, M (só no indeferido) e N preenchidos; um e-mail bilíngue com os dois blocos |
| GI5 | Indeferir sem motivo | "Informe o motivo pra: …"; nada gravado |
| GI6 | Com a página aberta, enviar pelo formulário de homologação uma inclusão para o Teste 02; trocar de aba e voltar; decidir só ela | "Não encontrei essas disciplinas…"; depois de F5, a decisão grava ([G3](RISCOS_E_ACHADOS.md#g3)) |
| GI7 | Abrir o mesmo aluno em duas abas do navegador e salvar decisões diferentes nas duas | vale a segunda; dois e-mails ([G2](RISCOS_E_ACHADOS.md#g2)) |
| GI8 | Painel dos servidores de homologação apontando para a cópia | "8 pedidos pendentes de inclusão" e "2 pedidos pendentes de exclusão", contra 4 e 1 no gerenciador: contam as disciplinas, a linha `pendente`/`Inclusao` do Teste 05 e a linha sem disciplina do Teste 06, que o gerenciador não mostra ([G7](RISCOS_E_ACHADOS.md#g7)) |
| GI9 | Concluídos | no máximo 10 cards, do mais recente para o mais antigo; busca com 1 letra dá "Digite ao menos 2 caracteres…" |
| GI10 | Janela de concluído do Teste 01 | 4 disciplinas, inclusões e exclusões juntas, da mais recente para a mais antiga; o card diz "4 pedido(s)" |
| GI11 | Deferir só `PSA0009` do Teste 07 | as **duas** linhas do Teste 07 ficam `Concluído` e `Deferido` (ID repetido) ([G3](RISCOS_E_ACHADOS.md#g3)) |

Os casos GI6, GI7, GI8 e GI11 mostram defeitos conhecidos: na reescrita, o esperado muda.

Registrar aqui a data, o ambiente (`/dev` ou `/exec` da cópia), o commit ou a versão e o resultado de cada caso.
