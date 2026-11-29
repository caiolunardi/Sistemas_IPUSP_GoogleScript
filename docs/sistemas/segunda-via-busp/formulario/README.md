# Formulário da 2ª via do BUSP (alunos)

**Estado (29/11/2026):** em uso pelos alunos, segundo o responsável; é o card "2ª via do BUSP" do [Painel de Solicitações](../../painel-solicitacoes/README.md), na categoria Benefícios e serviços, e abre ou fecha pela linha `2ª via do BUSP` da planilha `PERIODOS`. Documentado a partir de cinco arquivos entregues pelo responsável nesta data; proveniência e hashes no [inventário](INVENTARIO_LEGADO.md). **O código não entrou no Git:** tem quatro IDs operacionais e o endereço `/exec` do painel do Financeiro escritos direto nele. A versão publicada, o manifesto (`appsscript.json`), o nome do projeto no Google e a opção "Executar como" da implantação **não foram conferidos**.

**Sem mudança de visual nem de ajuda nesta fase** (decisão do responsável, 29/11/2026): os sistemas serão migrados para o novo portal do GRADIP. O formulário já tem uma ajuda própria para o aluno (versão 1.0.0), mas não usa o tema GRADIP. Isso está registrado como estado, não como pendência.

## Para que serve

É a primeira peça da [2ª via do BUSP](../README.md). O aluno entra com o e-mail `@usp.br` e escolhe o caso:

| Caso | O que o formulário faz | Status inicial | Para onde vai |
|---|---|---|---|
| **Defeito no cartão** | mostra uma página de orientação; **não há pedido online**. O aluno leva o cartão ao balcão do Serviço de Graduação, que recolhe o cartão com defeito (regra confirmada pelo responsável em 29/11/2026) | — (nada é gravado) | balcão |
| **Roubo / Furto** | pede nome, Nº USP, CPF, observações e o **B.O.** (obrigatório); guarda o B.O. numa pasta do pedido no Drive | `Pendente de Análise` | equipe, no [gerenciador](../gerenciador/README.md) |
| **Perda / Extravio** | pede nome, Nº USP, CPF e observações, **sem anexo**; mostra a taxa; cria a pasta do pedido, compartilha essa pasta com as pessoas do Financeiro e manda um e-mail ao Financeiro | `Aguardando Serviço Técnico de Apoio Financeiro` | Financeiro, no [painel do Financeiro](../painel-financeiro/README.md) |

No fim, o aluno vê um **protocolo**: os 8 primeiros caracteres do `ID` do pedido. O formulário não manda e-mail ao aluno; os avisos seguintes vêm do Financeiro (o Pix, fora do sistema, e o "Recolhimento confirmado") e do gerenciador ("Emissão concluída" e "Disponível para retirada"). O caminho completo está em [FLUXO_COMPLETO.md](../FLUXO_COMPLETO.md).

## O que existe e o que falta

| Elemento | Estado |
|---|---|
| Login `@usp.br` conferido no servidor; período pela planilha `PERIODOS`; nome e Nº USP preenchidos pelo cadastro central de alunos | **descrito pelo código** ([fluxos](FLUXOS_E_REGRAS.md)) |
| Gravação do pedido, pasta no Drive, compartilhamento com o Financeiro, e-mail ao Financeiro | **descrito pelo código**; gravação sem trava ([F3](RISCOS_E_ACHADOS.md#f3)) |
| "Executar como" da implantação | **a conferir**: o comentário do código manda "Usuário que acessa o app da web", o que exigiria dar aos alunos edição na planilha do BUSP e nas pastas de todos ([F1](RISCOS_E_ACHADOS.md#f1)) |
| Ajuda do aluno 1.0.0 | **existe** no código; descrita em [AJUDA.md](AJUDA.md) |
| IDs pelo `ID_INDEX`, Script Property `AMBIENTE`, cópia de homologação | **não existem**: quatro IDs literais e uma URL `/exec` ([F11](RISCOS_E_ACHADOS.md#f11)) |
| Recibo do pedido por e-mail ao aluno | **não existe**; o aluno só tem o protocolo da tela ([F8](RISCOS_E_ACHADOS.md#f8)) |
| Testes automatizados | **não existem** |
| Identidade visual GRADIP e tema | **fora do escopo** por decisão de 29/11/2026 |

## Documentos

| Arquivo | Conteúdo |
|---|---|
| [INVENTARIO_LEGADO.md](INVENTARIO_LEGADO.md) | arquivos recebidos, hashes, funções do servidor e da página, constantes e interface |
| [FLUXOS_E_REGRAS.md](FLUXOS_E_REGRAS.md) | abrir, período, autopreenchimento, enviar o pedido: passo a passo, o que é gravado e o que acontece em cada erro |
| [RISCOS_E_ACHADOS.md](RISCOS_E_ACHADOS.md) | 16 achados da leitura do código, com cenário, efeito e correção possível (nada corrigido) |
| [DADOS_E_SEGURANCA.md](DADOS_E_SEGURANCA.md) | dados tratados, recursos, modelo do Web App e pontos LGPD |
| [MANUAL_OPERACAO.md](MANUAL_OPERACAO.md) | configuração atual (períodos, destino do e-mail do Financeiro, taxa) e problemas comuns |
| [AJUDA.md](AJUDA.md) | a ajuda do aluno que já existe: estrutura, cobertura e informações que mudam com o tempo |
| [HOMOLOGACAO.md](HOMOLOGACAO.md) | o que foi verificado (só leitura do código) e roteiro de testes para uma cópia |
| [../FLUXO_COMPLETO.md](../FLUXO_COMPLETO.md) | o caminho de cada tipo de pedido pelas três peças, com todos os e-mails |

## Versões

| Data | Versão | O que entrou |
|---|---|---|
| sem data | código em uso, sem número de versão | Defeito passou a ser só presencial e Perda/Extravio deixou de pedir comprovante (o Financeiro manda o Pix): os comentários do código dizem "não é mais pedido" e "não usa mais comprovante", sem data. A ajuda do aluno declara a versão 1.0.0. |
| 29/11/2026 | o mesmo código | Documentação a partir dos arquivos entregues pelo responsável. Nada foi alterado no Google. |
