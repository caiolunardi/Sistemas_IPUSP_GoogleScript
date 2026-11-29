# Homologação — Painel do Financeiro do BUSP

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Leitura completa de `Codigo.gs` e `DashboardFinanceiro.html` | leitura estática dos arquivos entregues (hashes no [inventário](INVENTARIO_LEGADO.md)) | fluxos, regras e 17 achados documentados |
| Títulos da aba `Pedidos` × posições do Painel dos servidores | comparação com o [`Code.gs` do Painel dos servidores](../../../../sistemas/painel-servidores/src/Code.gs) | `Nome` e `Status` aparecem como 4º e 9º títulos no código do Financeiro, as mesmas posições D e I do painel; a ordem real da planilha **não** foi conferida |
| Pasta do aluno compartilhada com o Diplomas | comparação com o [`DiplomasBackend.gs`](../../../../sistemas/emissao-diplomas/src/DiplomasBackend.gs) | o Diplomas cita o BUSP como usuário do mesmo índice de pastas por Nº USP; o painel do Financeiro só lê a pasta do pedido |
| Títulos da aba `Pedidos` e textos de status × formulário e gerenciador do BUSP | comparação das constantes dos três códigos | idênticos; o roteiro das outras peças está na homologação do [formulário](../formulario/HOMOLOGACAO.md) e do [gerenciador](../gerenciador/HOMOLOGACAO.md) |

**Não houve** execução no Apps Script, teste no navegador, acesso às planilhas, ao Drive, às implantações ou ao manifesto. Nenhum teste é declarado aprovado.

## Roteiro para uma cópia de homologação

Para quando o painel for reescrito ou migrado, ou para conferir o comportamento atual antes disso. **Não rode este roteiro numa cópia do projeto com o código atual sem trocar os IDs:** ele leria e gravaria a planilha e as pastas reais e mandaria e-mails reais ([R13](RISCOS_E_ACHADOS.md#r13)).

### Preparação

1. Cópia vazia da planilha do BUSP com as abas `Pedidos` e `Permissoes`, preenchidas com os [CSVs fictícios](../dados-ficticios/README.md). A mesma cópia serve para o formulário e o gerenciador.
2. Pasta raiz de teste, com subpastas fictícias `Aluno Teste 0N / BUSP / <pedido>`; os IDs dessas pastas vão na coluna `ID Pasta Pedido` da cópia, no lugar dos marcadores `PASTA_TESTE_0N`.
3. Cópia do projeto com os IDs da planilha e da pasta de teste (nunca os reais).
4. Na cópia da aba `Permissoes`, troque o e-mail fictício da linha 2 pelo seu `@usp.br`, e na linha do pedido usado para o e-mail o e-mail fictício pelo da sua caixa de teste.

### Casos

| # | Caso | Esperado hoje (código atual) |
|---|---|---|
| H1 | Abrir com a conta da linha 2 de `Permissoes` (perfil `Financeiro`) | lista dos pendentes do CSV |
| H2 | Abrir com conta `@usp.br` fora da lista | "Acesso não autorizado" com o e-mail lido |
| H3 | Abrir com perfil `financeiro` (minúsculo) | "Acesso não autorizado" |
| H4 | Abrir com conta de fora da USP | "Login necessário" |
| H5 | Pedido com status em outra grafia (linha do CSV) | **não aparece** na lista ([R8](RISCOS_E_ACHADOS.md#r8)) |
| H6 | Pedidos de meses diferentes | ordem errada entre meses ([R6](RISCOS_E_ACHADOS.md#r6)) |
| H7 | Pedido com `Timestamp` em texto | data em branco, no topo da lista |
| H8 | Confirmar com dois PDFs pequenos | arquivos na pasta do pedido, e-mail na caixa de teste, links, data e `Pendente de Emissão` na linha; pedido em "Já processados" |
| H9 | Confirmar o mesmo pedido em duas abas do navegador | a segunda recebe "já não está mais aguardando confirmação" |
| H10 | Pedido sem `E-mail` | erro "não tem e-mail"; **dois arquivos ficam na pasta**; status volta ([R4](RISCOS_E_ACHADOS.md#r4)) |
| H11 | Pedido com pasta fora da raiz de teste | "Erro de integridade"; nada criado |
| H12 | Renomear o título `Recibo (link)` na cópia e confirmar | **e-mail sai**, gravação falha, status volta a `Aguardando…` ([R1](RISCOS_E_ACHADOS.md#r1)) |
| H13 | Dois arquivos de 14 MB | falha no envio do e-mail depois dos arquivos criados ([R5](RISCOS_E_ACHADOS.md#r5)); conferir a mensagem |
| H14 | Arquivo `.exe` renomeado para `.pdf`; arquivo `.zip` | o primeiro passa (só a extensão é vista); o `.zip` passa ([R12](RISCOS_E_ACHADOS.md#r12)) |
| H15 | Ordenar a aba `Pedidos` durante uma confirmação lenta (arquivos grandes) | gravação pode cair noutra linha ([R3](RISCOS_E_ACHADOS.md#r3)); só para entender o risco |
| H16 | Saudação do e-mail em três horários | confere com a hora de São Paulo se o fuso do projeto for `America/Sao_Paulo` ([R7](RISCOS_E_ACHADOS.md#r7)) |
| H17 | Card "2ª Via do BUSP" do Painel dos servidores de homologação apontando para a cópia | vermelho e amarelo batem com os status do CSV; `PROCESSANDO…` não é contado |

Os casos H10, H12, H13 e H15 mostram defeitos conhecidos: na reescrita, o esperado passa a ser "nada é enviado nem criado quando a confirmação não pode terminar".

Registrar aqui a data, o ambiente (`/dev` ou `/exec` da cópia), o commit ou a versão e o resultado de cada caso.
