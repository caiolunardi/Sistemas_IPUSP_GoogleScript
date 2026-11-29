# Homologação — Formulário da 2ª via do BUSP

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Leitura completa dos cinco arquivos | leitura estática dos arquivos entregues (hashes no [inventário](INVENTARIO_LEGADO.md)) | fluxos, regras e 16 achados documentados |
| Títulos da aba `Pedidos` e textos de status × painel do Financeiro e gerenciador | comparação das constantes | os 15 títulos e os textos de status são idênticos nas três peças |
| Cadastro central × Gerenciador de Diplomas | comparação com o [`DiplomasBackend.gs`](../../../../sistemas/emissao-diplomas/src/DiplomasBackend.gs) | as mesmas colunas A, B, D e E; o formulário também lê F (e-mail secundário) |
| Período × Painel de Solicitações | comparação com o [`Codigo.gs` do painel](../../../../sistemas/painel-solicitacoes/src/Codigo.gs) | o mesmo texto `2ª via do BUSP` na coluna A de `PERIODOS` |
| Alvos da ajuda do aluno | conferência de que cada seção chamada por um gatilho existe | os 17 alvos existem |
| Opção "Executar como" da implantação | — | **não verificada** ([F1](RISCOS_E_ACHADOS.md#f1)) |

**Não houve** execução no Apps Script, teste no navegador, acesso às planilhas, às pastas, às implantações ou ao manifesto. Nenhum teste é declarado aprovado.

## Primeira conferência, antes de qualquer teste

Na implantação real, **só olhando** (sem mudar nada): em **Implantar → Gerenciar implantações**, a opção "Executar como"; e quem tem acesso à planilha do BUSP, ao cadastro central, à planilha de períodos e à pasta raiz dos alunos. Registrar o resultado aqui e no [F1](RISCOS_E_ACHADOS.md#f1). Qualquer mudança é decisão do responsável.

## Roteiro para uma cópia de homologação

Para quando o formulário for reescrito ou migrado, ou para conferir o comportamento atual antes disso. **Não rode este roteiro numa cópia do projeto com o código atual sem trocar os IDs e o endereço:** ele gravaria na planilha real, criaria pastas reais, mudaria o cadastro central real e mandaria e-mails reais ao Financeiro ([F11](RISCOS_E_ACHADOS.md#f11)).

### Preparação

1. Cópias vazias da planilha do BUSP (abas `Pedidos` e `Permissoes`), do cadastro central e de `PERIODOS`, preenchidas com os quatro [CSVs fictícios](../dados-ficticios/README.md).
2. Pasta raiz de teste, com a pasta do marcador `PASTA_ALUNO_TESTE_01` do cadastro fictício **diretamente** dentro dela, e outra pasta **fora** dela para `PASTA_FORA_DA_RAIZ`.
3. Cópia do projeto com os IDs de teste, o endereço do painel do Financeiro de homologação (ou vazio), "Executar como: Eu" e o serviço avançado do Drive ativado.
4. Na cópia de `Permissoes`, troque os e-mails fictícios da linha 2 (perfil `Financeiro` e célula F2) por caixas de teste. No cadastro de teste, troque o e-mail do Aluno Teste 01 pelo da conta `@usp.br` que vai testar.

### Casos

| # | Caso | Esperado hoje (código atual) |
|---|---|---|
| FO1 | Abrir com a conta do Aluno Teste 01 (e-mail na coluna D) | nome e Nº USP preenchidos |
| FO2 | Conta cujo e-mail está só na coluna F (Aluno Teste 20) | nome e Nº USP preenchidos |
| FO3 | Conta `@usp.br` fora do cadastro | campos vazios; o console do navegador mostra o e-mail da linha 2 do cadastro ([F2](RISCOS_E_ACHADOS.md#f2)) |
| FO4 | Conta de fora da USP | "Login necessário" |
| FO5 | Em `PERIODOS`, trocar `Contínuo` por `Sazonal` com janelas no passado; depois renomear a linha | "Formulário fechado no momento"; depois, "Não encontrei a configuração deste formulário…" |
| FO6 | Escolher Defeito | tela de orientação; nada gravado, nenhuma chamada ao servidor |
| FO7 | Roubo/Furto sem B.O.; depois com um PDF | primeiro, "Anexe o boletim de ocorrência…"; depois, linha `Pendente de Análise`, pasta `<protocolo> - Roubo/Furto - <data>` com `BO - <nome>.pdf`, link em `Anexo do Aluno`; o protocolo na tela são os 8 primeiros caracteres do `ID` |
| FO8 | Perda/Extravio | linha `Aguardando Serviço Técnico de Apoio Financeiro`, `Anexo do Aluno` vazio; pasta do pedido vazia, compartilhada com a caixa de perfil `Financeiro` **sem** e-mail do Google; e-mail "Solicitação de 2ª via BUSP — Recolhimento e Recibo" na caixa da F2, com responder-para o aluno |
| FO9 | Perda/Extravio com a F2 vazia | o aluno vê a confirmação; nenhum e-mail; o registro de execuções mostra a falha ([F6](RISCOS_E_ACHADOS.md#f6)) |
| FO10 | CPF com 10 dígitos; depois `111.111.111-11` | "CPF inválido — precisa ter 11 dígitos."; depois, aceito ([F14](RISCOS_E_ACHADOS.md#f14)) |
| FO11 | Nome começando com `=` | gravado com `'` na frente, como texto |
| FO12 | Digitar o Nº USP do Aluno Teste 07 (sem pasta) estando logado como outro aluno; depois um Nº USP que não está no cadastro | pasta `<nome digitado> 9900007` criada na raiz e gravada na linha do Aluno Teste 07; depois, linha nova no cadastro com o número digitado ([F4](RISCOS_E_ACHADOS.md#f4)) |
| FO13 | Nº USP do Aluno Teste 21 (pasta fora da raiz) | "Erro de integridade: a pasta não está dentro da raiz gerenciada…"; nenhuma linha gravada |
| FO14 | B.O. `.exe`; `.zip`; PDF de 16 MB | recusado; aceito ([F14](RISCOS_E_ACHADOS.md#f14)); "Arquivo muito grande (máximo 15MB)." |
| FO15 | Tirar o título `Observações` da cópia e enviar | erro na tela; linha gravada pela metade, sem `Status`; pasta criada ([F3](RISCOS_E_ACHADOS.md#f3), [F5](RISCOS_E_ACHADOS.md#f5)) |
| FO16 | Dois alunos de teste enviando no mesmo segundo | pode haver linha misturada ([F3](RISCOS_E_ACHADOS.md#f3)); só para entender o risco |
| FO17 | Enviar o mesmo caso duas vezes | dois pedidos, duas pastas ([F9](RISCOS_E_ACHADOS.md#f9)) |
| FO18 | Ajuda do aluno | cada gatilho abre a seção da tabela de [AJUDA.md](AJUDA.md#como-se-abre); `Esc` fecha e devolve o foco; "pix" acha Perda ou extravio; "bo" acha o B.O. |
| FO19 | Painel de Solicitações de homologação apontando para a cópia de `PERIODOS` | o selo do card acompanha a linha `2ª via do BUSP` |

Os casos FO3, FO9, FO10, FO12, FO15 e FO16 mostram defeitos conhecidos: na reescrita, o esperado muda.

Registrar aqui a data, o ambiente (`/dev` ou `/exec` da cópia), o commit ou a versão e o resultado de cada caso.
