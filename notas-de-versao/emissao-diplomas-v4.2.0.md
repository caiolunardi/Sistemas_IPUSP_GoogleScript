**Gerenciador de Colação de Grau e Diplomas** — versão 4.2.0, de 09/12/2026.

Filtro de colação antecipada:

- **Botão "Só colação antecipada"** nas etapas Dados Pessoais, Histórico Escolar e Colação de Grau. Mostra só quem respondeu "Sim" em "Colação antecipada (Urgência)" no formulário (coluna `Colação Antecipada?` da aba `Diplomas`; vale `SIM` ou `Sim`). O número entre parênteses é quantos há na aba. O filtro combina com a busca, continua ligado ao trocar entre essas três etapas e não aparece na Emissão de Diploma.
- **Etiqueta "⚡ Colação antecipada"** no card desses alunos nas três etapas.
- "Selecionar todos" e as ações em lote respeitam o filtro: quem some da lista sai da seleção.
- Só leitura: nada novo é gravado. Sem a coluna, ninguém aparece como antecipado (a página não dá erro).
- Central de Ajuda 1.4: item novo em "Lista de alunos".

**Implantação:** `clasp push` no projeto de produção e nova versão da implantação existente, com autorização do responsável. Detalhes: [HOMOLOGACAO.md](https://github.com/caiolunardi/Sistemas_IPUSP_GoogleScript/blob/main/docs/sistemas/emissao-diplomas/HOMOLOGACAO.md).
