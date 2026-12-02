# Carrossel — Passou dos 7 dias de arrependimento? Ainda dá pra fazer algo (2026-12-02)

Gerado pela rotina automática `/carrossel-diario`. Tipo: carrossel texto puro (8 slides).
Ângulo: o que ainda dá pra fazer quando o prazo legal de 7 dias de arrependimento (CDC)
já passou e o comprador só quer devolver o perfume. Mostra que existem outros caminhos
com prazos próprios e independentes do arrependimento (defeito de fabricação, perfume
diferente do anunciado, extravio), e que fora desses casos a saída é negociar direto
com o vendedor e, se preciso, escalar pro Procon/consumidor.gov. Estágio da jornada
posterior ao de `carrossel-direito-de-arrependimento-perfume` (30/09), que ensina a usar
o direito ENQUANTO ele está aberto.

## Passo 1 — Sequência de capa

Pasta mais recente de fato existente em `marketing/conteudo/` é
`carrossel-perfume-solido-2026-12-01`, capa **preta** (confirmado no `carrossel.html`
dela: `<!-- SLIDE 1 — CAPA — preto -->`, `<div class="slide bg-black">`). Não há pasta em
`marketing/publicados/` mais recente que essa (a esteira de aprovação segue parada desde
09/09). As duas linhas marcadas `[agendado]` em `_temas-cobertos.md`
(`carrossel-perfume-tem-validade`, 17/09, e `carrossel-perfume-unissex-vale-a-pena`,
18/09) têm data de agendamento muito anterior a hoje (quase três meses), então não
contam como "o próximo a sair" pra fins de alternância — a referência real de sequência
é a pasta mais recente gerada pela própria rotina. Alternando a partir dela (preto →
branco), a capa de hoje é **branca**.

## Passo 0 — Trava de frescor

Lida `marketing/conteudo/_temas-cobertos.md` inteira antes de pesquisar (139 linhas, de
julho a dezembro de 2026, inclusive as `[descartado]`). O arquivo já cobre de forma
exaustiva: direito de arrependimento ENQUANTO aberto (30/09), garantia por defeito de
fabricação (26/10), item divergente do anúncio (27/10), extravio (03/11), devolução e
quem paga o frete (13/11), reembolso parcial (12/11), mediação formal (11/11), lacre
aberto e devolução (28/11), avaliar vendedor depois da compra (30/11) e variação de
lote (29/11). Buscas via WebSearch, em famílias diferentes de ângulo (prazo/direito do
consumidor depois que a janela fecha, qualidade alterada por transporte, leitura de
embalagem/celofane, e sumiço do próprio anúncio depois da venda):

1. perfume Mercado Livre chegou quente alterado calor transporte reclamação
2. passou prazo de 7 dias arrependimento perfume Mercado Livre o que fazer
3. perfume Mercado Livre caixa sem celofane é falso ou só embalagem
4. dúvidas comuns comprar perfume importado Mercado Livre fórum reddit

## Trava de frescor (Passo 0)

| Candidato | Linha coberta mais próxima | Veredito |
|---|---|---|
| Passou o prazo de 7 dias de arrependimento (só "não gostei do cheiro") e o comprador ainda quer devolver: quais outros caminhos existem, cada um com prazo e motivo próprios (defeito de fabricação, perfume diferente do anunciado, extravio), e o que resta quando nenhum desses se aplica (negociar direto, depois Procon/consumidor.gov) | `carrossel-direito-de-arrependimento-perfume` (30/09, na fila) | **APROVADO (escolhido)**: aquele carrossel ensina a usar o direito de arrependimento ENQUANTO o prazo de 7 dias ainda está aberto (testar no braço não anula o direito, como avisar o vendedor dentro do prazo). Aqui o ponto de partida é o oposto: o prazo já fechou. Pergunta de controle — depois de ler os dois, o leitor aprende coisas diferentes? Sim: aqui ele aprende que "passou o prazo" não é sinônimo de "perdeu tudo", porque defeito de fabricação, item divergente e extravio correm em prazos próprios que não dependem do arrependimento, e só quando nenhum desses motivos existe (só mudou de ideia, fora do prazo) é que realmente não há garantia e a saída vira negociação direta. Nenhuma linha anterior organiza esses caminhos como decisão pós-prazo |
| Perfume chegou "quente"/com cheiro alterado pelo calor do caminhão de entrega, sem estar quebrado nem vazando | `carrossel-perfume-atraso-transporte-inflamavel` (24/10, na fila) e `carrossel-perfume-tem-validade` (16/09, agendado) | REPROVADO: a busca não trouxe nenhuma fonte brasileira ou específica de Mercado Livre confirmando esse padrão (só reclamações genéricas de dano de transporte e um resultado de Portugal sem detalhe). Publicar sem fonte confiável seria especular. Além disso, calor acelerando degradação já é citado em `perfume-tem-validade`, e a classificação de transporte (aéreo redirecionado pro rodoviário por ser inflamável) já é o tema central de `atraso-transporte-inflamavel`: pouco espaço pra um ângulo realmente novo e bem sustentado |
| Anúncio sem celofane/sem caixa no Mercado Livre: é sinal de falsificação ou só o jeito que aquele anúncio vende o produto | `carrossel-lacre-aberto-devolucao-perfume` (28/11, na fila), `carrossel-perfume-original-ou-falso` (13/09, na fila) e `carrossel-perfume-tester-vale-a-pena` (28/09, na fila) | REPROVADO: coincidência de ângulo. `lacre-aberto` já ensina a ordem de ações antes de abrir a embalagem pra não perder a Compra Garantida; `original-ou-falso` já lista celofane/lacre como item de perícia física pós-entrega; `tester-vale-a-pena` já explica que embalagem simples sem caixa é característica normal dessa categoria de anúncio. A pergunta de controle falha: o que a busca trouxe (anúncio pode legitimamente vir "Sem Caixa"/"Sem Celofane" quando o próprio anúncio avisa isso) já está coberto, em partes, pelas três linhas |
| O vendedor despublica ou apaga o anúncio depois que você já comprou, e como provar o que comprou sem o anúncio no ar | `carrossel-contratipo-denuncia-marca` (08/11, na fila), `carrossel-perfume-divergente-anuncio` (27/10, na fila) e `carrossel-preco-mudou-carrinho-direito-consumidor` (09/11, na fila) | REPROVADO: a técnica central ("printe o anúncio antes de pagar, porque ele pode sair do ar ou mudar depois") já aparece, repetida, como recomendação de proteção em pelo menos três linhas diferentes (denúncia de marca, divergência de produto, mudança de preço). Isso é um tip recorrente dentro de temas já cobertos, não um tema novo que sustente um carrossel inteiro sozinho |

Tema escolhido: **Passou dos 7 dias de arrependimento? Ainda dá pra fazer algo**
Slug: `carrossel-passou-prazo-arrependimento-perfume-2026-12-02`.

Nota sobre as fontes: os prazos e mecanismos citados nos slides (7 dias de arrependimento
por CDC, 30 dias de garantia legal por vício oculto em bem não durável, cobertura de 28
dias por extravio, caminho de reclamação por item divergente) não foram pesquisados do
zero nesta rodada: são os mesmos fatos já levantados e documentados nos `texto.md` dos
carrosséis anteriores que tratam de cada um desses temas isoladamente
(`carrossel-direito-de-arrependimento-perfume`, `carrossel-garantia-defeito-fabricacao-perfume`,
`carrossel-perfume-extraviado-mercado-livre`, `carrossel-perfume-divergente-anuncio`),
reaproveitados aqui só pra montar a árvore de decisão de "o prazo de 7 dias já passou, e
agora". A busca nova (WebSearch, 2026-12-02) serviu pra confirmar que esse é um problema
real de quem compra online: um relato público mostrava exatamente um comprador com o
pedido de devolução de perfume negado mesmo dentro do prazo, com o vendedor sem resolver,
reforçando por que vale ensinar os outros caminhos possíveis quando o prazo simples de
arrependimento não resolve (ou já fechou).

## Slide 1 — CAPA (branco)
Kicker: Direito do consumidor
Título: Passou dos 7 dias? Ainda não acabou
Subtítulo: O que fazer quando o prazo de arrependimento já fechou e você quer devolver.

## Slide 2 — O que os 7 dias cobrem (preto)
Kicker: O que os 7 dias cobrem
H2: Esse prazo é só pra "não gostei"
Corpo: O direito de arrependimento do CDC serve pra desistir sem motivo, mesmo com o frasco já aberto pra testar. Ele conta a partir da entrega. Passado esse prazo, só ele não resolve mais.

## Slide 3 — Defeito tem outro prazo (branco)
Kicker: Defeito tem outro prazo
H2: Válvula ruim ou vazamento seguem outra regra
Corpo: Problema de fabricação (vício oculto) tem garantia legal própria de 30 dias, contados de quando o defeito aparece, não da compra. Isso roda separado do arrependimento e continua valendo mesmo depois dos 7 dias.

## Slide 4 — Não é o que você comprou (preto)
Kicker: Não é o que você comprou
H2: Perfume errado também sai desse prazo
Corpo: Recebeu fragrância, versão ou marca diferente da anunciada? Isso é "item divergente", reclamado com motivo próprio, com o frasco em si sem defeito nenhum. Não é o mesmo caminho do arrependimento nem do defeito.

## Slide 5 — Nunca chegou (branco)
Kicker: Nunca chegou
H2: Extravio tem cobertura separada
Corpo: Se o pacote nem chegou, a cobertura é de 28 dias a partir da compra pra reclamar, com reembolso automático quando o Mercado Livre confirma o extravio. De novo, nada a ver com o prazo de arrependimento.

## Slide 6 — Fora desses casos (preto)
Kicker: Fora desses casos
H2: Só mudou de ideia e passou o prazo? Negocia direto
Corpo: Sem defeito, sem divergência e sem extravio, a garantia automática já era. A saída é falar com o vendedor e pedir, sem certeza de aceite. Se achar que foi lesado mesmo assim, o passo seguinte é Procon ou consumidor.gov.br.

## Slide 7 — O que facilita qualquer um desses caminhos (branco)
Kicker: Guarda isso desde o 1º dia
H2: Print do anúncio e foto valem mais que lembrança
Corpo: Printar o anúncio antes de pagar e fotografar o perfume assim que chega serve de prova pra qualquer um dos caminhos acima, se precisar abrir reclamação depois.

## Slide 8 — CTA FINAL (laranja)
Título: A gente já confere isso antes de mandar pro grupo
Subtítulo: A Por Dentro Perfumes busca as melhores ofertas de perfume no Mercado Livre todo santo dia. Você não procura nada, só aproveita.
Badge: Entra no grupo
Hint: Link na bio ↑

## Fontes consultadas (WebSearch, 2026-12-02)
- Reclame Aqui, "Mercado Livre recusou devolução dentro do prazo legal de 7 dias e
  vendedor se recusa a ajudar" — relato real de comprador com pedido de devolução negado
  mesmo dentro do prazo, usado só pra confirmar que esse é um problema real de quem
  compra online, sem copiar número ou prazo diferente do já documentado nos `texto.md`
  dos carrosséis específicos de cada caminho (arrependimento, defeito, divergência,
  extravio).
- `texto.md` de `carrossel-direito-de-arrependimento-perfume` (30/09) — confirma o prazo
  de 7 dias corridos e que testar o cheiro não anula o direito.
- `texto.md` de `carrossel-garantia-defeito-fabricacao-perfume` (26/10) — confirma a
  garantia legal de 30 dias por vício oculto em bem não durável.
- `texto.md` de `carrossel-perfume-extraviado-mercado-livre` (03/11) — confirma a
  cobertura de 28 dias a partir da compra e o reembolso automático em extravio
  confirmado.
- `texto.md` de `carrossel-perfume-divergente-anuncio` (27/10) — confirma o motivo de
  reclamação "item divergente" como caminho distinto do arrependimento e do defeito.
