# Despesas Mensais Firebase

Painel de despesas e receitas mensais, sincronizado em tempo real pelo Firebase. Funciona em qualquer navegador e pode ser instalado como aplicativo no celular (PWA).

**Site no ar:** https://brunolimaofc.github.io/despesas-mensais-firebase/

## O que faz

- **Contas a pagar:** fixas (todo mês), parceladas (ex.: Parcela 3/10) e avulsas, com valor, dia do vencimento, categoria e observações.
- **Receitas:** entradas de dinheiro (salário, freelance, vendas etc.), separadas das despesas.
- **Pagamento por mês:** cada conta pode ser marcada como paga no mês, com resumo de quanto já foi pago, quanto falta pagar e quanto foi recebido.
- **Saldo previsto:** receitas do mês menos despesas do mês.
- **Avisos de vencimento:** sino com contador, painel com contas vencidas e as que vencem nos próximos 5 dias, selos de "Atrasada há X dias", "Vence hoje" e "Vence amanhã", e botão para ativar a notificação no aparelho.
- **Assistente Muse:** bolha flutuante no painel que entende pedidos digitados ou falados — por exemplo, "Internet R$ 99,90 dia 20 fixa" ou "Salário R$ 5.000 dia 5" — e já lança a conta no banco. Também responde "quanto falta pagar?" e "qual o saldo?".
- **Personalização:** tema claro/escuro e 6 cores para o painel (azul, verde, roxo, vinho, laranja e grafite), com a escolha salva no aparelho.
- **Senha do painel:** na primeira abertura, cria-se uma senha que passa a ser pedida em qualquer navegador ou aparelho.

## Como funciona

O painel é um site estático (um único `index.html`, com `manifest.webmanifest`, `sw.js` e ícones do PWA) hospedado gratuitamente no **GitHub Pages**. Os dados não ficam no navegador: ficam no **Firestore**, o banco de dados do Firebase, no projeto `despesas-mensais-72c32` (plano Spark, gratuito).

- Coleção **`contas`**: cada documento é uma conta ou receita, com nome, valor em reais, dia do vencimento, tipo (fixa, parcelada ou única), natureza (despesa ou receita), categoria, observações e mês (para contas únicas).
- Coleção **`pagamentos`**: cada documento `<contaId>_<AAAA-MM>` marca que aquela conta foi paga naquele mês.

Como o banco é compartilhado, uma conta adicionada no celular aparece na mesma hora no computador, e vice-versa. Os dados continuam ao vivo mesmo offline: a casca do aplicativo fica em cache, e as chamadas ao Firebase passam direto pela rede.

### Automações ligadas ao painel

- **Importação de Pix (todo dia às 20h):** os comprovantes de Pix enviado do Gmail (Google Pay e Mercado Pago) viram contas avulsas já marcadas como pagas, automaticamente. Pix com falha e Pix recebido não entram.
- **Aviso diário (todo dia às 8h):** mensagem com as contas a vencer nos próximos 3 dias e as já vencidas e não pagas.

## Para que serve

Organizar as contas do mês em um só lugar, sempre sincronizado entre os aparelhos, sem precisar instalar nada: basta abrir o link, criar a senha do painel e começar a lançar contas — digitando, ou falando com o assistente.

## Tecnologias

- HTML, CSS e JavaScript (site estático, sem build)
- Firebase Firestore (banco de dados em tempo real, plano Spark gratuito)
- PWA: manifest, service worker e ícones (instalável na tela inicial)
- Hospedagem: GitHub Pages (gratuita, sem cartão)

## Como atualizar o site

Cada mudança no painel é publicada subindo o novo `index.html` (junto com `manifest.webmanifest` e `sw.js`, quando alterados) para a branch `main` deste repositório. O GitHub Pages republica o site sozinho em poucos minutos.
