# Assistente de TI — apresentação profissional

**Documentação revisada em 22/12/2026 · aplicação privada na versão 4.0.1**

Aplicação privada desenvolvida para organizar atendimentos de TI, acompanhar ordens de serviço, consultar soluções anteriores e manter uma biblioteca técnica. Esta apresentação não oferece acesso à aplicação nem divulga código privado ou registros reais.

## Atualização da versão 4.0.1 — 21/12/2026

- Captura Rápida com mini chat persistente para anotações e registros preliminares.
- Aviso dentro do aplicativo ao abrir quando há anotações rápidas ainda não tratadas.
- Ações para validar/concluir ou excluir logicamente anotações; a exclusão lógica não apaga OS oficiais.
- Google Sheets permanece como armazenamento principal.
- A versão 4.0.1 foi validada pelo usuário no PC em 21/12/2026.
- Notificações push reais com o PWA fechado continuam fora desta entrega.

## Recursos documentados

- **Ordens de serviço:** cadastro, continuação, edição, conclusão validada e histórico de alterações. Novas OS seguem para OS Geral, inclusive com datas retroativas; registros antigos permanecem em suas abas de origem.
- **Dois dashboards:** painel operacional e painel comparativo apresentados lado a lado em telas amplas. O segundo inclui distribuição circular e detalhamento por categoria; em telas menores, os painéis têm navegação horizontal responsiva.
- **Indicadores:** totais, conclusão, pendências, categorias estimadas, natureza do trabalho, setores e evolução mensal. São análises derivadas dos registros disponíveis, não métricas homologadas de produtividade ou SLA.
- **Pendências e recorrências:** agrupamentos por local/equipamento, idade das pendências e causas classificadas somente quando há evidência textual suficiente.
- **Base de Conhecimento:** comandos Windows/CMD, procedimentos, casos atípicos e artigos pessoais, com filtros por sistema, favoritos e vínculo de referência com a OS de origem.
- **Gemini opcional:** o contexto passa por revisão de privacidade antes de qualquer envio; a biblioteca não é enviada automaticamente.
- **Acesso privado:** Google OAuth, sessões com expiração por inatividade, gerenciamento de dispositivos e controle de navegador confiável.

## Minha participação

Identifiquei necessidades da minha rotina de suporte, defini campos e fluxos e validei o uso. O desenvolvimento utiliza apoio de IA, com revisão e ajustes a partir dos testes. A apresentação pública não divulga dados internos nem atribui resultados operacionais não medidos.

## Tecnologias e decisões

React, TypeScript e CSS no frontend; Node.js e Express no backend. Google OAuth e Google Sheets para autenticação e dados; Gemini sob demanda. Hospedagem no Render e versionamento no GitHub.

A planilha continua como armazenamento principal. Os indicadores são derivados dos registros existentes, sem reescrever automaticamente textos ou completar campos desconhecidos. Categorias e identificação de sistemas são estimativas, não métricas de diagnóstico homologadas.

## Exemplo fictício

Uma OS de impressora pode ser registrada rapidamente e complementada após os testes. Os painéis apresentam o estado dos registros; um procedimento incomum pode originar um rascunho de artigo, revisado antes de integrar a biblioteca. Este exemplo não representa um chamado real.

## Privacidade e limites

Código-fonte, credenciais, configurações privadas e dados operacionais permanecem no ambiente privado. Não são fornecidos pacientes, usuários, chamados reais ou acesso ao sistema. O portfólio apresenta uma captura real do formulário vazio, sem dados pessoais ou relatos de atendimentos. A demonstração interativa usa dados fictícios.

Esta documentação descreve os recursos da versão 4.0.1, publicada no Render em 21/12/2026 e validada pelo usuário no PC na mesma data. A validação prática não implica disponibilidade contínua das integrações externas. Testes locais e simulações não comprovam disponibilidade contínua das integrações externas.

[Notas da evolução](RELEASES.md).
