# Carrossel — Cancelar o pedido do perfume antes do envio (2026-12-22)

> Gerado pela rotina automática `/carrossel-diario` em 2026-12-22.
> Tipo: carrossel texto puro (9 slides).
> Ângulo: mecânica de cancelamento feito pelo PRÓPRIO COMPRADOR antes de o pedido
> ser despachado (mudou de ideia, achou mais barato, errou a variação) + Mercado
> Livre. Sem slide de "achado do grupo com preço real": rotina automática não tem
> acesso a oferta ao vivo.

## Passo 1 — Sequência de capa

Linha mais recente de `marketing/conteudo/_temas-cobertos.md` (ordem decrescente
de data) é `carrossel-perfume-cota-alfandega-viagem` (2026-12-21). Confirmado
abrindo o `carrossel.html` dela: `<!-- SLIDE 1 — CAPA — branco -->`. As únicas
linhas marcadas `[agendado]` no arquivo são de 2026-09-16 e 2026-09-15 (datas
muito antigas pra ainda estarem de fato na fila do Buffer três meses depois,
bookkeeping claramente desatualizado), então não servem como "próxima a sair"
de verdade. Seguindo a regra de nunca repetir capa em sequência, a capa de hoje
é **preta**.

## Passo 0 — Trava de frescor

Lida `marketing/conteudo/_temas-cobertos.md` inteira antes de pesquisar (161
linhas, seção "Cobertos" completa até julho/2026, inclusive todas as linhas
`[descartado]`). Buscas via WebSearch: cancelar pedido de perfume antes do
envio no Mercado Livre e diferença pra arrependimento; pagar compra com pontos
Livelo/Smiles como desconto; embrulho de presente no checkout do Mercado Livre;
revender perfume no Mercado Livre sem CNPJ; cupom de primeira compra pra novo
usuário; favoritar produto e receber aviso de queda de preço.

| Candidato | Linha coberta mais próxima | Veredito |
|---|---|---|
| Comprador cancela o próprio pedido de perfume ANTES do envio (mudou de ideia, achou mais barato em outro lugar, errou a variação): a janela é a transportadora ainda não ter retirado o pacote ("despachado"), como fazer isso direto em "Minhas compras" sem precisar justificar, por que é mais rápido que esperar chegar e devolver pelo direito de arrependimento, o que muda depois que já despachou (vira devolução de verdade, 7 dias de CDC), aviso de que a janela fecha mais rápido do que parece, e o cuidado de não usar isso pra tentar resolver endereço errado | `carrossel-venda-cancelada-vendedor-mercado-livre` (15/10, na fila) e `carrossel-mudar-endereco-entrega-perfume` (20/12, na fila) | **APROVADO (escolhido)**: abri os dois `texto.md`. O de 15/10 é cancelamento decidido pelo VENDEDOR por falta de estoque (o comprador não tem ação nenhuma, só espera o estorno); aqui quem decide cancelar é o comprador, por motivo próprio, e o ensinamento central é a janela de tempo e o processo que ele mesmo aciona. O de 20/12 tem um slide (o 6º) com um aviso de uma linha ("cancelar por conta própria pode sair caro") dentro de um carrossel sobre CORRIGIR ENDEREÇO, mas nunca ensina a mecânica completa de cancelamento legítimo (onde clicar, quando é automático, por que é melhor que esperar e devolver). Pra não repetir o conselho de reembolso por forma de pagamento que já apareceu em 15/10 (Pix/saldo rápido x cartão devagar), este carrossel evita esse ponto de propósito e foca em tempo/esforço poupado, não em prazo de estorno. |
| Comprando perfume no Mercado Livre o CPF acumula pontos Livelo (programa de fidelidade externo), convertíveis em passagem aérea ou produtos no Shopping Livelo | `carrossel-cashback-meliuz-perfume` (09/12, na fila) | REPROVADO: mesma promessa ao leitor. O de 09/12 já ensina a mecânica de "programa de fidelidade de empresa separada do Mercado Pago, ativado comprando no Mercado Livre com o mesmo CPF, saldo liberado depois da entrega". Livelo só reembala essa mesma mecânica com outra marca e outra moeda de resgate (milha em vez de dinheiro), sem ensinar nada estrutural novo. Pesquisa também não confirmou forma de PAGAR no Mercado Livre com pontos Livelo, só de ganhá-los. |
| Embrulho de presente como opção no checkout do Mercado Livre | nenhuma linha trata do termo | REPROVADO: a pesquisa não confirmou nenhum recurso oficial de embrulho de presente no checkout do Mercado Livre, só o vale-troca (já coberto em 19/11 e 10/12). Publicar sem lastro arrisca inventar um recurso que não existe. |
| Vender/revender perfume no Mercado Livre sem CNPJ, usando CPF | nenhuma linha trata do termo | REPROVADO: público errado. Toda a lista de temas cobertos fala com quem COMPRA perfume pro próprio uso, não com quem quer virar vendedor na plataforma — foge do ângulo custo-benefício + Mercado Livre da marca. |
| Cupom de primeira compra pra conta nova no Mercado Livre, e alerta de queda de preço ao favoritar um anúncio de perfume | nenhuma linha trata dos dois termos | REPROVADO: pesquisa não encontrou confirmação oficial consistente (valores do cupom variam entre R$20-50 e "até 12%" conforme a fonte, nenhuma é a página oficial do Mercado Livre; o recurso de aviso de queda de preço também não tem documentação oficial pro usuário final). Risco alto de publicar valor ou mecânica errada pro leitor. |

Tema escolhido: **Mudou de ideia depois de pagar o perfume? Antes do envio,
cancelar é bem mais simples do que esperar e devolver.**
Slug: `carrossel-cancelar-pedido-antes-envio-perfume-2026-12-22`.

## Slide 1 — CAPA (preto)
Kicker: Mudou de ideia depois de pagar
Título: Cancelar o pedido do perfume antes do envio é bem mais simples
Subtítulo: Quem decide se ainda dá tempo é a transportadora já ter coletado o pacote ou não.

## Slide 2 — Por que isso acontece (branco)
Kicker: Por que isso acontece
H2: Achou mais barato, errou a variação, ou só desistiu
Corpo: Não precisa de motivo grave pra cancelar. Encontrou o mesmo perfume mais barato em outro anúncio, clicou na variação errada, ou simplesmente mudou de ideia. Qualquer um desses casos segue o mesmo caminho.

## Slide 3 — A janela que decide tudo (preto)
Kicker: A janela que decide tudo
H2: Antes de virar "despachado", ainda dá tempo
Corpo: O pedido muda de status quando a transportadora retira o pacote com o vendedor. Até esse momento, cancelar ainda é simples. Depois disso, o jogo muda.

## Slide 4 — Como cancelar (branco)
Kicker: Como cancelar
H2: Direto em "Minhas compras", sem precisar justificar
Corpo: Abra o pedido no app, procure a opção de cancelar a compra. Muitos vendedores processam automático quando o pacote ainda não saiu. Se o botão não aparecer, chame o vendedor pelo chat do próprio pedido.

## Slide 5 — Por que vale fazer isso (preto)
Kicker: Por que vale fazer isso
H2: Poupa o processo inteiro de devolução
Corpo: Cancelar antes do envio pula esperar o produto chegar, embalar de volta, mandar pelos Correios e aguardar validação. O cancelamento resolve tudo numa etapa só.

## Slide 6 — Depois que despachou (branco, NÚMERO)
Kicker: Depois que despachou
Número: 7 dias
Corpo: Aí já não é mais cancelamento, é devolução de verdade: espera chegar, usa o direito de arrependimento do CDC dentro desse prazo, e manda o perfume de volta pra reaver o dinheiro.

## Slide 7 — Cuidado com o motivo errado (preto)
Kicker: Cuidado com o motivo errado
H2: Endereço errado não se resolve cancelando
Corpo: Já teve comprador que cancelou o próprio pedido achando que assim corrigia o endereço, e a conta acabou bloqueada pela loja. Endereço errado tem correção própria, não precisa cancelar nada.

## Slide 8 — Decida rápido (branco)
Kicker: Decida rápido
H2: A janela é mais curta do que parece
Corpo: Vendedor pode embalar e despachar em poucas horas. Se vai cancelar, faça assim que perceber, antes que o pedido saia da mão dele.

## Slide 9 — CTA FINAL (laranja)
Título: Antes de cancelar ou comprar de novo, compara com a gente
Subtítulo: A Por Dentro Perfumes busca as melhores ofertas de perfume no Mercado Livre todo santo dia. Você não procura nada, só aproveita.
Botão: Entra no grupo
Hint: Link na bio ↑

## Legenda

Ver `legenda.md` na mesma pasta.
