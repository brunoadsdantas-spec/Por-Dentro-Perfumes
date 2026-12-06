# Carrossel — Caixa diferente da foto do anúncio? Nem sempre é furada (2026-12-06)

Gerado pela rotina automática `/carrossel-diario`. Tipo: carrossel texto puro (8 slides).
Ângulo: categoria de situação inédita. Marca atualiza o design da caixa ou do frasco de vez
em quando sem trocar a fórmula por dentro; o anúncio no Mercado Livre pode estar com foto do
design antigo enquanto o estoque já chegou na leva nova (ou o contrário). Ensina a diferença
entre essa mudança visual legítima e um sinal real de alerta (lote/código de barras não
batendo, nome do produto diferente, concentração diferente), usando os mesmos checks de
lote/código de barras já ensinados em outro carrossel como forma de confirmar.

## Passo 1 — Sequência de capa

Pasta mais recente de fato existente em `marketing/conteudo/` (por data no nome, não por
mtime do checkout) é `carrossel-perfume-capilar-hair-mist-2026-12-05`, capa **preta**
(confirmado no `carrossel.html` dela: `<!-- SLIDE 1` com `class="slide bg-black"`).
Não há pasta em `marketing/publicados/` mais recente que isso (esteira de aprovação humana
parada desde 09/09) nem carrossel `[agendado]` com data futura real: os dois agendados de
setembro (`carrossel-perfume-tem-validade`, capa branca, e `carrossel-perfume-unissex-vale-a-pena`,
capa preta) tinham hora marcada em 17/09 e 18/09, muito antes de hoje, então ou já saíram ou
ficaram presos sem confirmação; nenhum dos dois é mais recente que o hair mist de ontem.
Alternando a partir da capa preta de 12-05 (preto → branco), a capa de hoje é **branca**.

## Passo 0 — Trava de frescor

Lida `marketing/conteudo/_temas-cobertos.md` inteira antes de pesquisar (142 linhas, de
julho a 05/12/2026, inclusive as `[descartado]`). Buscas via WebSearch, em famílias de
ângulo que a seção "Cobertos" ainda não tinha (leitura de embalagem/visual do anúncio sem
ser sobre falsificação, calendário de escassez antes de acontecer, programa de fidelidade
externo, categoria de produto):
1. dúvidas comprar perfume Mercado Livre embalagem redesign mesma fórmula
2. clube de assinatura perfume mensal vale a pena comprar avulso mercado livre
3. perfume caixa diferente da foto do anúncio mercado livre reclamação
4. como saber se perfume vai ser descontinuado comprar antes de sair de linha
5. reclame aqui perfume embalagem diferente da foto anúncio mas original lote confere
6. marca de perfume mudou design da caixa nova embalagem mesma fórmula anúncio antigo

## Trava de frescor (Passo 0)

| Candidato | Linha coberta mais próxima | Veredito |
|---|---|---|
| Embalagem/frasco do perfume mudou de design pela própria marca (caixa, logo, tampa), mesma fórmula por dentro; como não confundir essa atualização normal com sinal de falsificação, e como confirmar com lote/código de barras | Nenhuma linha trata de mudança de embalagem como evento normal da marca. Mais próximas: `carrossel-perfume-reformulado-mudou-formula` (27/11) e `carrossel-variacao-anuncio-perfume` (04/10) | **APROVADO (escolhido)**: reformulado é sobre a marca trocar o INGREDIENTE/CHEIRO oficialmente pra sempre (confirmado pelo SAC), sem necessariamente mudar a caixa, e a solução ali é confirmar a reformulação com a marca e escolher a versão pelo lote. Aqui é o oposto: só o visual da embalagem muda (cor, logo, tampa), a fórmula segue a mesma, e o risco não é "qual versão escolher" e sim "o comprador estranhar e achar que é falso ou produto errado sem ser". Variação de anúncio é sobre um SELETOR escondendo tamanho/versão diferente dentro do mesmo anúncio; aqui não tem seletor nenhum, é o próprio design oficial que mudou com o tempo, foto do anúncio desatualizada. Pergunta de controle: o leitor aprende algo diferente? Sim, aqui ele aprende a distinguir mudança de embalagem (normal) de sinal de falsificação de verdade (nome/concentração diferente, lote não batendo), o que nenhuma linha anterior ensina lado a lado |
| Sinais de que um perfume vai sair de linha antes de ficar raro e caro (preço subindo, saindo do catálogo oficial da marca, antes de já estar escasso) | `carrossel-perfume-descontinuado-vale-mais-caro` (19/10) | VÁLIDO, não escolhido hoje: a linha de 19/10 ensina a decidir se vale pagar o prêmio DEPOIS que o item já está raro (confirmar descontinuação, preço por ml, desvalorização sem caixa, reformulação, lote). Este candidato ensinaria a perceber ANTES, pra comprar enquanto ainda é fácil achar. É ângulo genuinamente diferente (antes x depois), mas a diferença de timing é mais sutil que a do candidato escolhido, e a pesquisa não trouxe sinal de alerta brasileiro/Mercado Livre específico, só fórum internacional de colecionador. Fica reservado pra outra rodada, com pesquisa mais robusta |
| Perfume favoritado pra acompanhar queda de preço automaticamente no app | `carrossel-quando-perfume-fica-mais-barato` (26/09) | REPROVADO: essa linha já traz "favoritar e acompanhar o preço por alguns dias" como ponto do próprio carrossel. Mesmo conselho, nenhum slide novo sobrevive |
| Devolução por reação alérgica depois de já ter usado o perfume | `carrossel-perfume-alergia-pele` (29/10) + `carrossel-direito-de-arrependimento-perfume` (30/09) | REPROVADO: a primeira já cobre alérgenos no rótulo e quando procurar dermatologista, a segunda já cobre o prazo de 7 dias mesmo testando no braço. Pergunta de controle: nada sobrevive sem repetir uma das duas |

Tema escolhido: **Caixa diferente da foto do anúncio? Nem sempre é furada**
Slug: `carrossel-embalagem-mudou-mesmo-perfume-2026-12-06`.

Nota sobre as fontes: a busca confirmou, num caso real registrado no Reclame Aqui (dentro de
uma reclamação sobre suspeita de falsificação de perfume comprado em marketplace), que uma
empresa respondeu atribuindo a diferença visual a uma mudança no frasco e na embalagem, não
a produto falso. Não foi possível abrir a página original pra citar o nome exato da marca
(`reclameaqui.com.br` não está liberado na rede deste ambiente agora); o relato chega aqui
via o resumo da busca, então os slides ficam no nível de "isso acontece e já foi resposta
oficial de empresa em caso real", sem cravar marca, data ou percentual que a fonte não deu
com segurança. Um blog de perfumaria (resultado da busca) também confirma que reformulação de
fórmula e mudança de frasco/embalagem são decisões independentes de marketing, e que nenhuma
das duas costuma vir anunciada na própria caixa.

## Slide 1 — CAPA (branco)
Kicker: Fica tranquilo
Título: Caixa diferente da foto? Nem sempre é furada
Subtítulo: Marca às vezes troca o design da embalagem sem trocar o perfume por dentro.

## Slide 2 — O que acontece (preto)
Kicker: O que acontece
H2: A marca redesenha a caixa de vez em quando
Corpo: Cor nova, logo reposicionado, tampa em outro formato. Acontece por decisão de marketing da própria marca, sem mexer em nada da fórmula.

## Slide 3 — Por que assusta (branco)
Kicker: Por que assusta
H2: O anúncio pode estar com a foto antiga
Corpo: Vendedor nem sempre atualiza a foto a cada leva nova de estoque. Você compra esperando uma caixa e chega outra, só que é o mesmo perfume lá dentro.

## Slide 4 — Isso não é sinal de alerta (preto)
Kicker: Isso NÃO é sinal de alerta
H2: Só o visual mudou, o resto bate
Corpo: Cor da caixa, fonte do logo, formato da tampa. Se o nome do perfume e a concentração (EDT, EDP) seguem exatamente os mesmos da sua compra, calma, é só design novo.

## Slide 5 — Isso sim é sinal de alerta (branco)
Kicker: Isso SIM é sinal de alerta
H2: Aqui o cuidado é outro nível
Corpo: Nome do produto diferente, concentração diferente, lote ou código de barras que não batem entre caixa e frasco, vidro com peso ou acabamento fora do padrão. Isso não é redesign, é motivo pra reclamar.

## Slide 6 — Como confirmar (preto)
Kicker: Como confirmar
H2: Lote e código de barras tiram a dúvida
Corpo: Compare o lote da caixa com o do frasco. Ferramentas gratuitas como CheckCosmetic leem o código e mostram a data de fabricação. Bateu? Segue tranquilo.

## Slide 7 — Antes de comprar (branco)
Kicker: Antes de comprar
H2: Pergunta pro vendedor qual caixa ele tem agora
Corpo: Foto do anúncio parece antiga? Manda uma pergunta na seção de perguntas e respostas perguntando a versão que está no estoque. Assim você não estranha na entrega.

## Slide 8 — CTA FINAL (laranja)
Título: A gente já confere isso antes de mandar pro grupo
Subtítulo: A Por Dentro Perfumes busca as melhores ofertas de perfume no Mercado Livre todo santo dia. Você não procura nada, só aproveita.
Badge: Entra no grupo
Hint: Link na bio ↑

## Fontes consultadas (WebSearch, 2026-12-06)
- Reclame Aqui (via resumo da busca, página original bloqueada na rede deste ambiente): caso
  real de reclamação por suspeita de falsificação em que a empresa respondeu que a diferença
  visual vinha de mudança no frasco/embalagem, não de produto falso.
- Blog de perfumaria (resultado da busca): confirma que reformulação de fórmula e mudança de
  frasco/embalagem são decisões de marketing independentes, e que nenhuma das duas costuma vir
  anunciada na própria caixa.
- Checagem direta no repositório: `carrossel-perfume-reformulado-mudou-formula` e
  `carrossel-variacao-anuncio-perfume` (texto.md de cada) confirmam que nenhuma das duas trata
  de mudança de design de embalagem como tema central.
