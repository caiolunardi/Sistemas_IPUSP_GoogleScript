# Homologação — Formulário de Matrícula dos Intercambistas

## O que foi verificado (29/11/2026)

| Item | Como | Resultado |
|---|---|---|
| Leitura completa dos dois arquivos | leitura estática dos arquivos entregues (hashes no [inventário](INVENTARIO_LEGADO.md)) | fluxos, regras e 12 achados documentados |
| Colunas A–J × gerenciador e Painel dos servidores | comparação das constantes `COL` com o código do gerenciador e com o [`Code.gs` do Painel dos servidores](../../../../sistemas/painel-servidores/src/Code.gs) | as mesmas posições: A situação, D tipo, E e-mail |
| Linhas de `PERIODOS` × Painel de Solicitações | comparação com o [`Codigo.gs` do painel](../../../../sistemas/painel-solicitacoes/src/Codigo.gs) | os mesmos dois textos de identificação |
| Opção "Executar como" da implantação | — | **não verificada** ([F3](RISCOS_E_ACHADOS.md#f3)) |

**Não houve** execução no Apps Script, teste no navegador, acesso às planilhas ou às implantações. Nenhum teste é declarado aprovado.

## Primeira conferência, antes de qualquer teste

Na implantação real, **só olhando**: em **Implantar → Gerenciar implantações**, as opções "Executar como" e "Quem pode acessar"; e quem tem acesso à planilha dos pedidos e a `PERIODOS`. Registrar aqui e no [F3](RISCOS_E_ACHADOS.md#f3). Qualquer mudança é decisão do responsável.

## Roteiro para uma cópia de homologação

**Não rode este roteiro numa cópia do projeto com o código atual sem trocar os IDs:** ele gravaria na planilha real e mandaria e-mails reais ([F8](RISCOS_E_ACHADOS.md#f8)).

### Preparação

1. Cópias vazias da planilha dos pedidos e de `PERIODOS`, preenchidas com os [CSVs fictícios](../dados-ficticios/README.md).
2. Cópia do projeto com os IDs de teste e "Executar como: Eu".
3. Na cópia da planilha, troque o e-mail fictício do Intercambista Teste 01 pelo da conta que vai testar.

### Casos

| # | Caso | Esperado hoje (código atual) |
|---|---|---|
| FI1 | Abrir com a conta do Intercambista Teste 01 | e-mail, nome e Nº USP preenchidos; matrícula com a lista "já solicitadas" (`PSA0001`, `PSE0003` e `PST0004`) |
| FI2 | Exclusão com a mesma conta | caixas de `PSA0001`, `PSE0003` e `PST0004`; `PSE0003` desativada (exclusão em análise); `PSC0002` não aparece (exclusão concluída) |
| FI3 | Trocar o e-mail do campo pelo do Intercambista Teste 02 | nome, Nº USP e disciplinas do Teste 02 aparecem ([F2](RISCOS_E_ACHADOS.md#f2)) |
| FI4 | Enviar uma inclusão com duas disciplinas | duas linhas `Pendente` com o mesmo protocolo e as mesmas observações; e-mail de confirmação bilíngue no plural |
| FI5 | Enviar com o e-mail de outra caixa de teste no campo | pedido gravado com esse e-mail; o e-mail de confirmação vai para ela ([F1](RISCOS_E_ACHADOS.md#f1)) |
| FI6 | Em `PERIODOS`, inclusão `Sazonal` com janelas no passado | botão de matrícula desativado com "Fora do período de matrícula…"; exclusão continua aberta |
| FI7 | Renomear a linha da inclusão; depois pôr `Fechado` na coluna C | nos dois casos, **aberto** ([F4](RISCOS_E_ACHADOS.md#f4)) |
| FI8 | Nome começando com `=1+1` | a célula da coluna F mostra `2` ([F5](RISCOS_E_ACHADOS.md#f5)) |
| FI9 | Intercambista Teste 03 (inclusão indeferida) abre a exclusão | a disciplina indeferida aparece como matriculada ([F6](RISCOS_E_ACHADOS.md#f6)) |
| FI10 | Painel de Solicitações de homologação apontando para a cópia de `PERIODOS` | os selos acompanham as duas linhas |

Os casos FI3, FI5, FI7, FI8 e FI9 mostram defeitos conhecidos: na reescrita, o esperado muda.

Registrar aqui a data, o ambiente (`/dev` ou `/exec` da cópia), o commit ou a versão e o resultado de cada caso.
