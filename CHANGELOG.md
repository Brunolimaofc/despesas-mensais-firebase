# Histórico de versões (Builds) — Despesas Mensais Firebase

Cada solicitação vira um Build numerado, em ordem. Aqui fica registrado o que foi pedido e o que mudou em cada um, com o commit correspondente no GitHub. Assim dá para saber sempre o que foi feito em cada solicitação e manter o controle de versões.

## Como funciona

- Um Build = uma solicitação atendida e publicada no site.
- A numeração é sequencial e nunca volta: o próximo Build depois do 26 é o 27.
- Cada Build novo entra no topo desta lista, com data, a solicitação e o que mudou.

## Build 26 — 05/12/2026 — commit `9854e11a`
- Solicitação: "Em um celular o menu superior sumiu"
- Barra superior fixa no topo (não some ao rolar) e com respiro da área segura do aparelho, para não ficar escondida atrás do relógio e da ilha do celular.

## Build 25 — 05/12/2026 — commit `c5b38669`
- Solicitação: "Aquele símbolo vermelho perto do sino, coloca um pulso nele, fique verde se estiver conectado e vermelho se estiver sem internet, mas que funcione offline" + "E ao conectar ele envia o que foi feito"
- Indicador de conexão com pulso: verde com internet, vermelho sem, âmbar com pendências. Tudo feito offline fica guardado no aparelho e é enviado sozinho ao Firestore quando a internet volta.

## Build 24 — 05/12/2026 — commit `e3c9f996`
- Solicitação: "A cor de nova receita verde, e nova conta vermelha"
- Botão "Nova receita" verde e botão "Nova conta" vermelho, nos temas claro e escuro.

## Build 23 — 05/12/2026 — commit `cc648544`
- Solicitação: "Atualiza o leiame do git"
- README atualizado com abas de dono, botão Avisar, exportação em PDF, modo escuro AMOLED, "Lembrar login" e notificações do navegador.

## Build 22 — 05/12/2026 — commit `1a9c4cdf`
- Solicitação: "Lá no assistente deixa só o ícone, tira o nome Muse"
- Botão flutuante do assistente com só o ícone, sem o texto "Muse".

## Build 21 — 05/12/2026 — commit `9f3d8af7`
- Solicitação: "Ajusta modo escuro pra amoled"
- Modo escuro com preto verdadeiro (#000000) em fundo, cartões, botões e superfícies secundárias, com textos mais claros e cores vivas.

## Build 20 — 05/12/2026 — commit `adcc5e92`
- Solicitação: "tira essa mensagem aqui informa como configurar essa notificação dele"
- Cartão "Notificações do navegador" removido da tela; a inscrição do navegador continua funcionando.

## Build 19 — 05/12/2026 — commit `12cd040c`
- Solicitação: "Tira opção do cadastro no app do notfy, quero nativo nele já no navegador"
- ntfy removido por completo; inscrição de push do navegador via OneSignal (SDK + workers na raiz do site). O envio automático do "Avisar" pelo OneSignal não foi implementado — precisa de um servidor para guardar a chave.

## Build 18 — 05/12/2026 — commit `f3a4dbbe`
- Solicitação: "Consegue o push?"
- Push via ntfy adicionado ao botão "Avisar" (tópico `dmf-avisos-x8k2p9q7m4`), com cartão explicando a instalação do app ntfy.

## Build 17 — 05/12/2026 — commit `1c980fda`
- Solicitação: botão "Avisar" em cada conta
- Tocar em "Avisar" marca a conta no Firestore para todos que abrem o painel e notifica os aparelhos com o painel aberto em tempo real.

## Build 16 — 05/12/2026 — commit `36bf1890`
- Solicitação: "O geral vai ser todas"
- Aba "Contas gerais" passa a mostrar todas as contas (gerais + Bruno + Poliane), com o resumo total.

## Build 15 — 05/12/2026 — commit `4b952e54`
- Solicitação: abas de dono das contas
- Abas "Contas gerais", "Bruno" e "Poliane" acima da lista, com campo "Pertence a" no formulário e selo com o nome nas contas de cada um.

## Build 14 — 05/12/2026 — commit `6cc975bd`
- Solicitação: "Lembrar login"
- Caixa "Lembrar login" na tela de senha: abre direto na próxima visita naquele aparelho.

## Build 13 — 05/12/2026 — commit `9029e879`
- Solicitação: compartilhar o link do painel e tela de login mais bonita
- Ícone de compartilhar abaixo do "Entrar" (abre o compartilhamento do celular ou copia o link) e fundo da tela de login com contas flutuantes animadas.

## Build 12 — 05/12/2026 — commit `73772dd6`
- Solicitação: PDF do relatório "mais redondo, bonito e detalhado"
- Relatório PDF redesenhado: cabeçalho arredondado, cartões arredondados, barra de progresso grossa e tabela detalhada com categoria, parcela, observações e selos Pago/Pendente.

## Build 11 — 05/12/2026 — commit `fa6687a4`
- Solicitação: exportar relatório em PDF
- "Exportar relatório" no menu "..." baixa um PDF do mês visível (substituiu o CSV).

## Build 10 — 05/12/2026 — commit `d6eb69ce`
- Solicitação: exportar relatório
- Primeira versão da exportação do relatório do mês (CSV).

## Build 9 — 05/12/2026 — commit `cb8b352a`
- Solicitação: resumo mensal mais bonito
- Resumo com "Saldo previsto" em destaque, receitas e despesas lado a lado e barra de progresso mais grossa com o percentual pago.

## Build 8 — 05/12/2026 — commit `ab0e8102`
- Solicitação: botões "Nova receita" e "Nova conta" lado a lado
- Botões lado a lado e responsivos, com estilo refinado.

## Build 7 — 05/12/2026 — commit `71f4f300`
- Solicitação: descrição completa do projeto no repositório
- README completo: o que o painel faz, como funciona (GitHub Pages + Firestore) e para que serve.

## Build 6 — 05/12/2026 — commit `3665ec04`
- Solicitação: tirar a opção de configuração do Firebase da tela de login
- Nenhuma opção de configuração do Firebase no painel; a configuração fica só no código.

## Build 5 — 05/12/2026 — commit `beb483be`
- Solicitação: "os ícones superiores ficaram muito apertados" + opção de cor do painel
- Topo com só o ponto de conexão, o sino e o menu "..."; "Cor do painel" com 6 cores (azul, verde, roxo, vinho, laranja e grafite).

## Build 4 — 05/12/2026 — commit `56e73642`
- Solicitação: avisos de vencimento dentro do painel
- Sino com contador, painel "Avisos de vencimento" (vencidas e a vencer em 5 dias), selos por conta e botão de notificações no aparelho.

## Build 3 — 05/12/2026 — commit `19dcd244`
- Solicitação: assistente por voz no painel
- Bolha flutuante do assistente com comandos digitados ou falados (ex.: "Internet R$ 99,90 dia 20 fixa") e correção do PWA.

## Build 2 — 05/12/2026 — commit `0bbe70c5`
- Solicitação: tons verdes para azul escuro + tirar a configuração do login
- Painel em tons de azul escuro e tela de login só com senha e Entrar.

## Build 1 — 05/12/2026 — commit `21da24ec`
- Solicitação: painel de despesas mensais no Firebase com link público
- Primeira versão publicada: contas fixas, parceladas e únicas, receitas, resumo mensal, senha do painel e sincronização em tempo real pelo Firestore (projeto `despesas-mensais-72c32`), hospedado no GitHub Pages.

## Em andamento (próximos Builds)

- Gráficos (evolução do saldo e despesas por categoria)
- Busca e filtro de contas
- Orçamento por categoria
- Tema automático (segue o celular)
- Comparação entre meses e resumo do ano
- Backup dos dados (exportar/importar JSON)
- Marcar várias contas como pagas de uma só vez
- Login com Google, perfis por pessoa e convites (Geral = minhas contas, Compartilhadas = contas compartilhadas)
- Push automático do "Avisar" via servidor gratuito na Netlify
