# Produção × repositório — Trancamento Total (29/11/2026)

O responsável pediu para conferir o que está atualizado no repositório e ainda não está em produção. Em 29/11/2026 ele entregou os arquivos em uso do formulário dos alunos (9) e do gerenciador da equipe (2). Cada arquivo foi comparado com o repositório pelo SHA-256, depois de normalizar as quebras de linha (os arquivos entregues têm CRLF; os do repositório, LF, menos o `TrancamentoApp.html`). Se esses arquivos são exatamente o que cada `/exec` serve **não foi conferido** na implantação.

## Resumo

| Peça | Em uso | No repositório | O que falta levar |
|---|---|---|---|
| Formulário dos alunos | **v1.2** | v1.3 (16/10/2026) | 2 arquivos, que só acrescentam o modo de homologação. Em produção, nada muda para o aluno |
| Gerenciador da equipe | **v1.0** | v1.1 (15/10/2026) | 1 arquivo e 1 propriedade do script. Corrige 6 dos 13 achados, mas nunca foi testada no Google |

Nos dois casos, quem atualiza é o responsável, no editor do Apps Script. As pastas desses projetos não têm `appsscript.json` no Git, então o `clasp push` não serve para eles ([implantação](../../IMPLANTACAO.md#2-inventário-20102026)).

## Formulário: v1.2 → v1.3

### Comparação

| Arquivo entregue | SHA-256 do arquivo entregue | Normalizado, igual a |
|---|---|---|
| `Codigo.gs` | `005cd97e3ff289da273e9cd9811ab6cc83f9e928fffc179e6cef83f3e40a732d` | v1.2 (`c0192a1a…`); a v1.3 é outra |
| `TrancamentoFormApp.html` | `d151019e160234ab996caaad50617b03f14410fb967f9958ffcdf486ce816c7b` | v1.2 (`6137ea31…`); a v1.3 é outra |
| `GradiparcaIPUSP.html` (sic) | `8a913c704fdf172e832ac510572100e86b6b6cd21c8f0e60e3c552695415ff03` | `GradipMarcaIPUSP.html` da v1.2 e da v1.3 |
| `GradipMarcaUSP.html` | `686b232ddf41268e5b98697d0f95399622b91c82495658ef1a8fe97f198f63f4` | v1.2 e v1.3 |
| `GradipTema.html` | `b3cf5a365ba09d665fdd35c2a4e530fd57a69a0fdcd962691a7693ffd5fe8639` | v1.2 e v1.3 |
| `GradipTemaControle.html` | `41b631df4795f7ab074a30f2c0ebb563c782207fce5eb8c52fe0b9643103d315` | v1.2 e v1.3 |
| `TrancamentoFormAjuda.html` | `44f838271786717ffdb493bc52e181f172b32f096b375a76a78b1ee835981734` | v1.2 e v1.3 |
| `TrancamentoFormAjudaEstilos.html` | `3ffc98928e9b6e7264ceaaac00fd86a4c0ebf45f0e11f9a797cdb8aecfeed533` | v1.2 e v1.3 |
| `TrancamentoFormAjudaUI.html` | `5637a2b35defb42290abac97a39ac48c09af53bf257e4151d9bd264dc0a02b7b` | v1.2 e v1.3 |

Os hashes da v1.2 e da v1.3 estão na [homologação do formulário](HOMOLOGACAO.md).

**Nome de arquivo a conferir:** o arquivo da marca IPUSP veio como `GradiparcaIPUSP.html`, e a página inclui `GradipMarcaIPUSP`. Com esse nome no projeto, o formulário não abriria. Como ele está em uso, o mais provável é que o nome tenha mudado só na cópia entregue. Basta olhar no editor.

### O que a v1.3 muda

Só o modo de homologação: numa **cópia** do projeto, a propriedade `AMBIENTE` = `homologacao` faz o formulário ler as planilhas da coluna `Homologação` do `ID_INDEX`, com faixa de aviso na página e `[HOMOLOGAÇÃO]` no título e no assunto do recibo ([ambiente de homologação](../AMBIENTE_DE_HOMOLOGACAO.md)). Sem a propriedade, que é o caso da produção, a v1.3 funciona como a v1.2. Não pede autorização nova: a propriedade é lida pelo mesmo serviço que já lê o `ID_INDEX_SPREADSHEET_ID`.

O ganho de levar a v1.3 à produção é deixar o projeto igual ao repositório, para a cópia de homologação e a produção rodarem o mesmo código. Sem urgência.

### Como atualizar

1. No projeto do formulário em produção, troque o conteúdo de `Codigo` e de `TrancamentoFormApp` pelo de [`formulario/src/Codigo.gs`](../../../sistemas/trancamento-total/formulario/src/Codigo.gs) e [`formulario/src/TrancamentoFormApp.html`](../../../sistemas/trancamento-total/formulario/src/TrancamentoFormApp.html). Os outros 7 arquivos ficam como estão.
2. **Não** crie a propriedade `AMBIENTE` nesse projeto.
3. **Implantar → Gerenciar implantações → editar (lápis) → Versão: Nova versão → Implantar.** Anote antes o número da versão em uso. O link continua o mesmo.
4. Abra o link com a sua conta: a página deve abrir sem a faixa de homologação e com o título de sempre.

**Voltar atrás:** em **Gerenciar implantações**, escolha a versão anotada ([voltar atrás](../../IMPLANTACAO.md#7-voltar-atrás)).

## Gerenciador: v1.0 → v1.1

### Comparação

| Arquivo entregue | Linhas | Igual a |
|---|---:|---|
| `Codigo.gs` (`8f0b24ae…0618a`) | 921 | v1.0 recebida em 15/10/2026; a v1.1 do repositório tem 1046 linhas |
| `TrancamentoApp.html` (`dff45d41…4675d`) | 1149 | repositório, byte a byte (a v1.1 não mudou a interface) |

Hashes completos no [inventário do gerenciador](gerenciador/INVENTARIO_LEGADO.md#fontes-recebidas).

### O que a v1.1 muda

Só o `Codigo.gs`:

| Mudança | Achado |
|---|---|
| ID da planilha pelo `ID_INDEX` (chave `TRANCAMENTO_TOTAL_MATRICULA`), em vez de escrito no código | [G7](gerenciador/RISCOS_E_ACHADOS.md#g7), em parte |
| A versão do pedido sobe antes do e-mail | [G3](gerenciador/RISCOS_E_ACHADOS.md#g3) |
| Depois do envio, a linha é procurada de novo pelo Registro ID | [G4](gerenciador/RISCOS_E_ACHADOS.md#g4) |
| A reserva `ENVIANDO…` leva data e hora; com mais de 10 minutos, ou sem data, pede confirmação de reenvio | [G5](gerenciador/RISCOS_E_ACHADOS.md#g5) |
| Reabrir um pedido apaga a data de conclusão | [G8](gerenciador/RISCOS_E_ACHADOS.md#g8) |
| E-mail com formato inválido é recusado antes do envio; trava ocupada tem mensagem em português; busca limitada a 100 caracteres | [G9](gerenciador/RISCOS_E_ACHADOS.md#g9) |
| Nomes de alunos fora do registro de execuções | [G10](gerenciador/RISCOS_E_ACHADOS.md#g10) |

**Não corrige:** a falta de conferência de quem usa ([G1](gerenciador/RISCOS_E_ACHADOS.md#g1)), a regravação das linhas ao abrir a página ([G2](gerenciador/RISCOS_E_ACHADOS.md#g2)), o aviso "matrícula trancada" marcado por padrão sem concluir ([G6](gerenciador/RISCOS_E_ACHADOS.md#g6)), o critério de "concluído" diferente do Painel ([G11](gerenciador/RISCOS_E_ACHADOS.md#g11)), a tela ([G12](gerenciador/RISCOS_E_ACHADOS.md#g12)) e a data do aviso que pode virar data no Sheets ([G13](gerenciador/RISCOS_E_ACHADOS.md#g13)).

A planilha não precisa de nenhuma mudança: a v1.1 lê as mesmas colunas, e uma reserva `ENVIANDO…` antiga, sem data, passa a pedir confirmação de reenvio em vez de bloquear.

### Antes de atualizar

1. **Homologar a v1.1** numa cópia, com o [roteiro](gerenciador/HOMOLOGACAO.md#roteiro-para-uma-cópia-de-homologação-da-v11) e o [CSV fictício](dados-ficticios/README.md). Ela nunca rodou no Google.
2. Conferir que a chave `TRANCAMENTO_TOTAL_MATRICULA` do `ID_INDEX` aponta para a mesma planilha que a v1.0 usa. O formulário v1.2 em produção já grava por essa chave, então é o esperado.

### Como atualizar

1. No projeto `GRADIP · Gerenciador de Trancamento Total de Matricula · PRODUÇÃO`, anote o número da versão em uso em **Implantar → Gerenciar implantações**.
2. Com a v1.0 ainda no editor, rode `diagnosticarPlanilha` e anote o nome da aba e os totais do registro de execuções. Na v1.0, o registro pode trazer nomes de alunos ([G10](gerenciador/RISCOS_E_ACHADOS.md#g10)): não copie para fora do Google.
3. Em **Configurações do projeto → Propriedades do script**, crie `ID_INDEX_SPREADSHEET_ID` com o mesmo valor usado nos outros sistemas.
4. Troque o conteúdo de `Codigo` pelo de [`gerenciador/src/Codigo.gs`](../../../sistemas/trancamento-total/gerenciador/src/Codigo.gs). `TrancamentoApp` fica como está. Salve.
5. Rode `diagnosticarPlanilha` de novo. A aba e os totais devem ser os mesmos do passo 2. Se o Google pedir autorização, aceite com a conta institucional.
6. **Implantar → Gerenciar implantações → editar (lápis) → Versão: Nova versão → Implantar.** "Executar como" e "Quem pode acessar" (**Somente eu**) não mudam. O link continua o mesmo.
7. Abra o link e confira as listas de Pendentes e Concluídos. Não avise nenhum aluno só para testar.

**Voltar atrás:** em **Gerenciar implantações**, escolha a versão anotada no passo 1. O `/exec` volta a servir a v1.0 na hora. O editor continua com a v1.1 até alguém colar a v1.0 de volta; o arquivo da v1.0 está com o responsável, porque não entra no Git.

## Depois de atualizar

Registrar a data e o número da versão implantada no [README do Trancamento Total](README.md), no [README do gerenciador](gerenciador/README.md) e no [inventário da implantação](../../IMPLANTACAO.md#2-inventário-20102026).
