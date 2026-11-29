# Manual de operação — Gerenciador do BUSP

Para quem mantém o gerenciador no Serviço de Graduação. O guia de quem usa está na Central de Ajuda da própria tela, descrita em [AJUDA.md](AJUDA.md). O código não está no repositório: tudo aqui descreve o código entregue em 29/11/2026 ([inventário](INVENTARIO_LEGADO.md)).

## 1. Onde está

- Projeto Apps Script `GRADIP · Gerenciador BUSP · PRODUÇÃO` ([lista de projetos](../../../IMPLANTACAO.md#nome-dos-projetos-no-google)), com cinco arquivos: `Código.gs`, `GerenciadorBUSP.html`, `BUSPAjuda.html`, `BUSPAjudaUI.html` e `BUSPAjudaEstilos.html`. Os três da ajuda são colados na página por `include_`: os nomes precisam ficar exatamente assim.
- O endereço `/exec` é de uma ferramenta interna e **não vai para o repositório**. Ele aparece no card "2ª Via do BUSP" do [Painel dos servidores](../../painel-servidores/README.md), que o lê da Script Property `URLS_SISTEMAS_EQUIPE` (chave `GERENCIADOR_BUSP`).
- Implantação pretendida (comentário do código): **Executar como** "Eu" (a conta institucional) e **Quem pode acessar** "Qualquer pessoa com uma conta do Google". Sem lista de acesso no código: quem tem o link entra ([G1](RISCOS_E_ACHADOS.md#g1)).

## 2. Configuração

Não há Script Properties. O ID da planilha do BUSP está numa constante no topo do `Código.gs`; trocá-lo exige editar o código e publicar uma nova versão.

A aba `Pedidos` precisa ter, escritos exatamente assim, os títulos `ID`, `Timestamp`, `NUSP`, `Nome`, `CPF`, `Tipo` e `Status` (sem eles nenhuma lista abre), `E-mail` (para os dois e-mails) e `Data Emissão/Responsável` (para marcar como emitido). As colunas `Aviso Retirada Enviado` e `Data Cancelamento/Responsável` são criadas pelo próprio gerenciador no fim da aba, na primeira vez que forem necessárias. **Não mude o título delas depois** ([G3](RISCOS_E_ACHADOS.md#g3)). A lista completa de colunas e de quem grava cada uma está no [modelo de dados](../MODELO_DE_DADOS.md#2-aba-pedidos).

## 3. Problemas comuns

### "Não encontrei a coluna …"

Um título da aba `Pedidos` foi mudado. Volte o título para o texto exato do [modelo de dados](../MODELO_DE_DADOS.md#2-aba-pedidos).

### Um pedido novo não aparece

A lista fica guardada no navegador enquanto a página está aberta ([G5](RISCOS_E_ACHADOS.md#g5)). Recarregue a página (F5); trocar de aba não basta. Se ainda não aparecer, confira na planilha o texto exato do `Status`: com outra grafia, o pedido não entra em nenhuma lista. Pedidos com `PROCESSANDO…` estão presos no painel do Financeiro ([manual do Financeiro](../painel-financeiro/MANUAL_OPERACAO.md#pedido-sumiu-da-lista-preso-em-processando)).

### O aluno informou o protocolo e não acho o pedido

O gerenciador não mostra o protocolo ([G10](RISCOS_E_ACHADOS.md#g10)). Na planilha do BUSP, aba `Pedidos`, procure (Ctrl+F) os 8 caracteres do protocolo: o `ID` do pedido começa por eles. O nome da pasta do pedido no Drive também começa pelo protocolo.

<a id="aviso-preso-em-enviando"></a>
### "Já existe um envio em andamento para esse aluno" que não passa

A coluna `Aviso Retirada Enviado` do pedido ficou com `ENVIANDO…` ([G2](RISCOS_E_ACHADOS.md#g2)). Antes de mexer:

1. Pergunte à equipe se alguém está avisando aquele aluno agora. Se sim, espere alguns minutos.
2. Confira nos enviados da conta institucional se o e-mail "2ª via BUSP — Disponível para retirada" saiu para o aluno.
3. Decida:
   - **saiu:** escreva na célula `Enviado em dd/MM/aaaa HH:mm` com a data do e-mail; o pedido passa para "Avisados";
   - **não saiu:** apague o conteúdo da célula; o pedido volta a "Aguardando aviso" e o aviso pode ser mandado de novo.
4. Anote o que fez nas `Observações` do pedido.

### O pedido foi emitido, mas o e-mail não saiu

A emissão está gravada. Avise o aluno por outro meio, se for o caso. Não volte o status para marcar de novo: isso mudaria o carimbo de emissão. Se a mensagem citava cota, o limite diário de e-mails da conta institucional foi atingido; os envios voltam no dia seguinte.

### Pedido cancelado por engano

Na planilha, volte o `Status` para `Pendente de Análise` (texto exato) e acrescente nas `Observações` quem desfez e por quê. O carimbo de cancelamento continua na linha, como registro. O pedido volta à análise depois de recarregar a página.

### Os emitidos voltaram todos para "Aguardando aviso"

O título da coluna `Aviso Retirada Enviado` foi mudado e o gerenciador criou outra coluna ([G3](RISCOS_E_ACHADOS.md#g3)). **Não avise ninguém até corrigir:** os e-mails sairiam de novo sem a pergunta de reenvio. Copie os carimbos da coluna antiga para a nova (ou corrija o título da antiga e apague a nova, vazia) e recarregue a página.

### Os pedidos aparecem fora de ordem

É um defeito conhecido da ordenação ([G4](RISCOS_E_ACHADOS.md#g4)). Olhe a data de cada cartão para atender primeiro o mais antigo.

### Carimbo "por desconhecido"

A ação foi feita por uma conta cujo e-mail o Google não informou, em geral uma conta de fora da USP ([G1](RISCOS_E_ACHADOS.md#g1)). Confira com a equipe quem foi e trate como possível acesso indevido se ninguém reconhecer.

## 4. Caso de defeito no cartão

O formulário não registra o caso de defeito: o aluno vai ao balcão, a equipe recolhe o cartão com defeito e emite a 2ª via no Júpiter (regra confirmada pelo responsável em 29/11/2026). Esses atendimentos **não entram** na planilha nem no gerenciador. O aviso de chegada sai automaticamente do sistema da empresa do cartão, quando ela despacha o cartão para a USP; a equipe não manda aviso próprio pelo gerenciador ([F10](../formulario/RISCOS_E_ACHADOS.md#f10)). Um aviso do Serviço de Graduação também nesse caso é melhoria prevista para depois.

## 5. Mudanças e publicação

- Mudança no código: hoje é feita no editor do Google, fora do repositório. Antes de mudar, leve o código para o repositório pelo preflight de [docs/sistemas/README.md](../../README.md) (IDs pelo `ID_INDEX`, autorização no servidor, `DADOS_E_SEGURANCA`, testes, cópia de homologação).
- Nova versão no `/exec`: **Implantar → Gerenciar implantações → editar → Nova versão** mantém o mesmo endereço. Só o responsável publica.
- Voltar atrás: na mesma tela, escolher a versão anterior.
- Nenhum agente de IA publica, edita o projeto ou roda `clasp` neste projeto sem ordem explícita do responsável ([fluxo de mudanças](../../../governanca/FLUXO_DE_MUDANCAS.md)).
