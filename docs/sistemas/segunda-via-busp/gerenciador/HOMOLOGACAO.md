# Homologação — Gerenciador do BUSP

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Leitura completa dos cinco arquivos | leitura estática dos arquivos entregues (hashes no [inventário](INVENTARIO_LEGADO.md)) | fluxos, regras e 14 achados documentados |
| Títulos da aba `Pedidos` × formulário e painel do Financeiro | comparação dos três `CABECALHOS_PEDIDOS` | os 15 títulos do formulário e do Financeiro são iguais; o gerenciador acrescenta 2, criados no fim da aba ([modelo de dados](../MODELO_DE_DADOS.md#2-aba-pedidos)) |
| Textos de status × formulário, Financeiro e Painel dos servidores | comparação das constantes | os textos são idênticos nas três peças; o Painel dos servidores compara em minúsculas |
| Alvos da Central de Ajuda | conferência de que cada seção chamada por um gatilho existe | os 25 alvos existem |
| Ajuda × código | leitura cruzada | 6 divergências ([AJUDA.md](AJUDA.md#divergências-entre-a-ajuda-e-o-código)) |

**Não houve** execução no Apps Script, teste no navegador, acesso às planilhas, às implantações ou ao manifesto. Nenhum teste é declarado aprovado.

## Roteiro para uma cópia de homologação

Para quando o gerenciador for reescrito ou migrado, ou para conferir o comportamento atual antes disso. **Não rode este roteiro numa cópia do projeto com o código atual sem trocar o ID:** ele leria e gravaria a planilha real e mandaria e-mails reais ([G11](RISCOS_E_ACHADOS.md#g11)).

### Preparação

1. Cópia vazia da planilha do BUSP com a aba `Pedidos` como **primeira** aba, preenchida com o [CSV fictício](../dados-ficticios/README.md).
2. Cópia do projeto com o ID da planilha de teste (nunca o real).
3. Na cópia da planilha, troque o e-mail fictício das linhas usadas para e-mail pelo de uma caixa de teste.
4. Opcional: um Painel dos servidores de homologação apontando para a cópia, para os contadores.

### Casos

Linhas citadas são as do [`pedidos.csv`](../dados-ficticios/pedidos.csv).

| # | Caso | Esperado hoje (código atual) |
|---|---|---|
| M1 | Abrir com uma conta da equipe | "Pendente de análise" com 2 pedidos, Aluno Teste 12 (01/12) **antes** de Aluno Teste 07 (22/11) ([G4](RISCOS_E_ACHADOS.md#g4)); contador 2 |
| M2 | Abrir com uma conta Google de fora da USP | abre e mostra as listas, com CPF ([G1](RISCOS_E_ACHADOS.md#g1)); na reescrita, o esperado é recusar |
| M3 | Aba "Aguardando financeiro" | 7 pedidos, sem botões; os mesmos da lista "Pendentes" do Financeiro |
| M4 | Aba "Pendente de emissão" | Aluno Teste 06, com os links de Recibo e Recolhimento na janela |
| M5 | Marcar Aluno Teste 07 como emitido, caixa marcada | `Emitido`, carimbo `Emitido em … por <e-mail>`; e-mail "Emissão concluída" na caixa de teste; o pedido aparece em "Aguardando aviso" |
| M6 | Marcar Aluno Teste 06 como emitido, caixa desmarcada | `Emitido`, sem e-mail |
| M7 | O mesmo pedido em duas abas do navegador; emitir nas duas | a segunda recebe "não está mais numa etapa acionável" |
| M8 | Cancelar Aluno Teste 12 com um motivo | `Cancelado`, carimbo, `Motivo do cancelamento: …` nas `Observações`; o pedido aparece em "Cancelados" |
| M9 | Cancelar e fechar a caixa do motivo | nada muda |
| M10 | Numa cópia sem a coluna `Data Cancelamento/Responsável`, cancelar | a coluna é criada no fim da aba; o Painel dos servidores continua contando certo |
| M11 | Avisar Aluno Teste 13 | e-mail "Disponível para retirada"; `Enviado em …`; o pedido passa para "Avisados" |
| M12 | Reenviar para Aluno Teste 14 | pergunta de confirmação; o carimbo é substituído pela nova data |
| M13 | Avisar Aluno Teste 15 (`ENVIANDO…`) | "Já existe um envio em andamento" ([G2](RISCOS_E_ACHADOS.md#g2)) |
| M14 | Avisar Aluno Teste 17 (sem e-mail) | "não tem e-mail cadastrado"; a célula volta vazia; o carimbo de emissão mostra `por desconhecido` |
| M15 | Mudar o título `Aviso Retirada Enviado` na cópia e avisar Aluno Teste 14 | Aluno Teste 14 volta a "Aguardando aviso"; o aviso sai **sem** confirmação e uma coluna nova é criada ([G3](RISCOS_E_ACHADOS.md#g3)); só para entender o risco |
| M16 | Com a página aberta, incluir um pedido na planilha; trocar de aba e voltar; depois recarregar | só aparece depois de recarregar ([G5](RISCOS_E_ACHADOS.md#g5)) |
| M17 | Tirar o título `Data Emissão/Responsável` na cópia e marcar como emitido | erro na tela, mas o pedido já ficou `Emitido` sem carimbo ([G7](RISCOS_E_ACHADOS.md#g7)) |
| M18 | Central de Ajuda | o "?" de cada aba abre a seção da aba; `Esc` fecha e devolve o foco ao botão; "emissao" acha "Emissão"; "bo" acha "B.O." |
| M19 | Card "2ª Via do BUSP" no Painel dos servidores de homologação | vermelho 3 (linhas 7, 8 e 13), amarelo 8; emitidos e cancelados não contam |

Os casos M2, M13, M15 e M17 mostram defeitos conhecidos: na reescrita, o esperado muda.

Registrar aqui a data, o ambiente (`/dev` ou `/exec` da cópia), o commit ou a versão e o resultado de cada caso.
