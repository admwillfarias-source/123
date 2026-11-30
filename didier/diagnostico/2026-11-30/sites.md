# Auditoria dos sites AWR: 30/11/2026

Somente leitura, tudo lido via WebFetch (o shell não sai: `curl: (56) CONNECT tunnel failed, response 403`). O WebFetch devolve o texto da página processado por um modelo, sem os `<script>`. Por isso **schema JSON-LD e tags GTM/GA4/Ads não puderam ser verificados**: o "não visível" abaixo não quer dizer "ausente". Nenhum pedido foi enviado.

## Erros de leitura (exatos)
| URL | Erro |
|---|---|
| https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://awrbaterias.com.br/&strategy=mobile | `{"error_type":"PROVENANCE_REQUIRED","source":"target","message":"The permission request for this URL was not answered in time. Do not retry. Continue without this page and report the blocked URL in your findings."}` |
| https://awrbaterias.com.br/carrinho/ | `failed at its site (client_error), and nothing of the page was retrieved` (provável 404: o carrinho real fica em /cart/) |
| https://awrbaterias.com.br/finalizar-compra/ | o mesmo `client_error` (o checkout real fica em /checkout/) |
| awr-sitemap-veiculos*.xml (7 arquivos) e veiculoscidade (6) | não contados: o 1º arquivo tem cerca de 575 mil caracteres e o WebFetch leu só 100 mil |

---

## SITE A: awrbaterias.com.br

### robots.txt e sitemaps
- **robots.txt:** `Allow: /` para todos, com Content-Signal `search=yes,ai-train=no,use=reference`. Bloqueia dezenas de robôs de IA (GPTBot, ClaudeBot, CCBot, Google-Extended, Amazonbot, Applebot-Extended etc.), wp-admin, logs e transients do Woo, `add-to-cart`, parâmetros de busca (`q`, `veiculo`, `ano`), /widget-busca/, /pedido-confirmado/ e /wp-json/awr/. Libera o Storebot-Google. Indica 2 sitemaps: `awr-sitemap.xml` e `bateria-estacionaria-sitemap.xml`.
  - Atenção: bloquear Google-Extended e os robôs de IA reduz a presença em respostas de IA (Gemini, ChatGPT, Claude). É uma decisão de negócio, não um erro técnico.
- **awr-sitemap.xml:** índice com 21 sub-sitemaps. O que foi contado:

| Sub-sitemap | URLs | Conteúdo |
|---|---|---|
| cidades | 204 | 136 `/baterias-em/<cidade>/` (61 RS, 25 SC, 25 SP, 25 PR) + 68 `/bateria/<marca>/<cidade>/` (Moura, Heliar, Zetta, Excell × 17 cidades) |
| bairros | 206 | 5 zonas de POA + 11 `/baterias-bairro/<cidade>/` + 190 bairros (POA 48, NH 20, Canoas 16, SL 16...) |
| conteúdo | 105 | home, 15 páginas avulsas, 31 `/baterias/amperagem/N/`, 10 `/baterias-para/<modelo>/`, 29 posts de blog, /loja/c/ e /categorias/ (6+6) |
| produtos | 88 | `/produto/` |
| skus | 172 | 115 `/produto/` + **57 `/bateria/<sku>/`** |
| bateria-estacionaria-sitemap | 115 | `/bateria-estacionaria/`, 4 UFs, 110 cidades (RS 30, SC 24, PR 25, SP 31) |
| veiculos (7) + veiculoscidade (6) | não contado | `/baterias/<marca>/<modelo>/<ano>/`. Pela amostra, são milhares de URLs (estimativa) |
| marcas, segmentos, lojas | não aberto | — |

  - Produtos: 88 + 115 = 203, o mesmo que a Store API. Os 57 `/bateria/<sku>/` são uma segunda camada de URLs por SKU. Vale conferir se são canônicas ou duplicadas das `/produto/`.
  - **Há 136 páginas de cidade, sendo 75 fora do RS (SC, PR, SP)**, além de 61 no RS. Só 16 cidades têm entrega e instalação.

### Páginas

| Página | Title | H1 | Canonical | WhatsApp | tel: |
|---|---|---|---|---|---|
| Home | Baterias em Porto Alegre \| Entrega e Troca em 35 Min \| AWR | "Bateria arriou? Não fique parado! A AWR leva e instala sua bateria em até 35 minutos!" | própria | cerca de 30 links, todos 5551993199486 ✅ | +555135165472 (central) + 5 lojas, com +55 ✅ |
| /baterias-de-carro/ | Baterias de Carro em Porto Alegre: Preços e Entrega \| AWR | igual ao title | própria | só 5551993199486 ✅ | 6 números ✅ |
| /baterias-para-moto/ | Bateria de Moto por Modelo e Ano \| Preço e Instalação | "Bateria de moto por modelo e ano, com instalação no local" | própria | ✅ | ✅ |
| /baterias-estacionarias/ | Bateria Estacionária: Nobreak, Solar e Telecom \| AWR | "Baterias estacionárias com dimensionamento, preço e entrega" | própria | ✅ | ✅ |
| /bateria-estacionaria/ | Bateria Estacionária 12V: Nobreak, Solar e Telecom \| AWR | "Bateria Estacionária em Porto Alegre, RS, SC, PR e SP" | própria (awrbaterias) | ✅ | ❌ `tel:5135165472` (sem 55) e `tel:555135165472` (sem +) |
| /baterias-em/porto-alegre/ | Baterias em Porto Alegre: compra e instalação em 35 min | "Troca de bateria em Porto Alegre com instalação em até 35 minutos!" | própria | ✅ | ✅ |
| /baterias-em/canoas/ | Bateria em Canoas \| Troca no Local em até 35 min | "Bateria nova em Canoas com entrega e instalação em até 35 minutos!" | própria | ✅ **corrigido** (em 25/11 era wa.me/5551999686238) | +555130312222 (loja); o botão "Ligar" do bloco AWR Express usa o número da Medianeira |
| /baterias-em/sapiranga/ | Bateria em Sapiranga: Entrega no Mesmo Dia | "...instalação durante o dia para pedidos confirmados até as 17h" | — | ✅ | ❌ `tel:5131340070` (NH, sem +55) |
| /baterias-em/curitiba/ | Bateria de Carro em Curitiba \| Envio Rápido | "Bateria automotiva em Curitiba" | própria | ✅ | ✅ |
| /produto/bateria-moura-60ah/ (M60AD) | Bateria Moura 60Ah M60AD \| Preço e Instalação Grátis | Bateria Moura 60Ah M60AD | própria | ✅ | ✅ |
| /produto/bateria-heliar-60ah-he60dd/ | Bateria Heliar 60Ah HE60DD \| Preço e Instalação Grátis | Bateria Heliar 60Ah HE60DD | própria | ✅ | ✅ |
| /lojas/ | Lojas de Bateria em Porto Alegre \| Visite Uma Loja | "Nossas Lojas em Porto Alegre e Grande POA" | própria | ✅ | ❌ as 6 lojas em `tel:51XXXXXXXX` (sem +55) |
| /cart/ (= /checkout/ com carrinho vazio) | **Cart \| AWR Baterias** | **"Cart"** | /cart/ | ✅ | ✅ |
| /loja/ | Comprar Loja de baterias On-line \| Entrega em 35 min | "Loja de baterias com entrega em 35 min" | própria | ✅ | +555135165472 |

**Meta descriptions:**
- **Home:** "Baterias Moura, Heliar, Zetta e Excell com entrega e instalação grátis em até 35 min em Porto Alegre, Canoas, Gravataí e região. Pague na entrega."
- **POA:** "...instalação em até 35 minutos. Lojas Medianeira e Petrópolis. Pagamento na entrega."
- **HE60DD:** traz preço fixo (R$ 510,00) e "entrega grátis das **08:30 às 18h**", com o texto cortado em "Chame".
- **M60AD:** traz preço fixo de R$ 499,00.

**Preço e troca:** todos os cards dizem "Total à vista, com troca" ou "com a entrega da bateria usada (casco)", e o produto mostra quanto custa sem a usada (M60AD: + R$ 80,37; HE60DD: + R$ 82,65). Pix tem 3% de desconto (M60AD R$ 484,03) e o cartão vai a 10x sem juros. "A partir de R$ 329" corresponde à Eletran 60APD (R$ 329) ✅.

**Divergências de preço encontradas:**
- **Moura EFB MF60AD:** R$ 699 na home, em Canoas, em /baterias-de-carro/ e na Store API, mas **R$ 729 na página /baterias-em/porto-alegre/**. A divergência de 25/11 passou de Canoas para Porto Alegre.
- **Tabela "preço por marca e amperagem"** (POA e /baterias-de-carro/) não bate com os cards:

| Bateria | Tabela | Card |
|---|---|---|
| Moura 60Ah | R$ 485 | R$ 499 |
| Excell 60Ah | R$ 345 | R$ 369 |
| Zetta 60Ah | R$ 400 | R$ 429 |

  - **Heliar 80Ah aparece na tabela a R$ 2.415**, contra Moura 80Ah a R$ 910. O único Heliar 80Ah do catálogo é o AGM HAGM80KD (R$ 2.379).
- **Faixas "a partir de"** em /baterias-de-carro/ (40–50Ah R$ 339, 70–75Ah R$ 499, 100Ah R$ 639) também não batem com a tabela da mesma página (R$ 325, R$ 484, R$ 619).

**Prazos:**
- "Até 35 min" aparece dezenas de vezes (title, H1, meta). Nenhuma ocorrência de "50 minutos".
- Sapiranga: mesmo dia, para pedidos até 17h. Guaíba: dia seguinte ✅.
- Canoas mistura "**tempo médio** de entrega: 35 min" com "**até** 35 min". O guia de Canoas na home diz "**até 40 min**".
- **Curitiba:** a página diz que a instalação é por conta do cliente, mas mantém "Preço final com instalação inclusa" e o rodapé de 35 min.
- **Pix antecipado** para transportadora aparece no produto, mas não na página de Curitiba, que fala em "Pix com desconto".
- **Taxa de R$ 25** para Alvorada, Viamão e Sapiranga aparece no produto, enquanto o title diz "Instalação Grátis".

**Horário:**
- Home e produtos: seg–sáb 8h–18h, dom 10h–18h ✅. A home tem ainda plantão das 06:00 às 08:29 e das 18:01 às 22:00 (taxa de R$ 60) e taxa de R$ 90 em domingo e feriado.
- Lojas: seg–sex abrem às **08:30** (São Leopoldo às 09:00). Sábado vai até 18h (Medianeira e Canoas), 16h (Gravataí e SL) ou 14h (NH), e Petrópolis não informa sábado. Nenhuma loja tem domingo.
- Meta e trecho do HE60DD: "08:30 às 18h, seg a sáb" (resíduo antigo).
- FAQ de POA: entrega seg–sáb 8:30–18h, mais plantão "até as 22h".
- "Estamos de plantão / Atende agora" aparece sem horário. O texto também diz "**Não atendemos 24 horas**" ✅ (nenhuma ocorrência de 24/7 no Site A, exceto na /bateria-estacionaria/).

**Lojas:**
- O site cita sempre **6 lojas** (Medianeira, Petrópolis, Canoas-Fátima, Gravataí-Bom Princípio, São Leopoldo-São José e NH-Hamburgo Velho). Nenhuma ocorrência de "9 lojas".
- **Caxias do Sul aparece como "(envio)"**, mas o contexto da AWR lista uma loja em Caxias. A descrição curta padrão dos produtos diz "Caxias do Sul e demais cidades do RS: envio por transportadora".
- Medianeira e a central usam o mesmo número, (51) 3516-5472.

**Garantia:**
- Por produto, de forma coerente: Moura e Heliar 24 meses, Excell/Zetta 18, Eletran/EXF100LE 12, MA5D 6 meses, Freedom 2 anos.
- Divergências: Heliar "15 a 24 meses" em /baterias-de-carro/; "12 a 24 meses" no FAQ de Curitiba contra 12–18 na tabela; "Global 90 dias" e "Duran 90 dias" em /baterias-estacionarias/ (sem produto Duran).
- A página **/bateria-estacionaria/** traz "**12 meses** de garantia oficial em **todas** as baterias", ao lado de 24 meses para Freedom e MN.

**Página /bateria-estacionaria/ (Site A):**
- É praticamente cópia do Site B: lojas seg–sex 8h–**19h**, sáb 8h–13h; rodapé "POA: **6h–22h**"; "operações 24/7"; "1.500+ clientes" contra "1935 avaliações"; "+15 anos" contra "desde 2010".
- O mesmo vale para as **110 páginas `/bateria-estacionaria-<uf>-<cidade>/`**. A de Porto Alegre tem title, H1 e H2 **idênticos** ao Site B, e o canonical aponta para o próprio Site A. É conteúdo duplicado entre domínios, que compete com o Site B.

**Fluxo de pedido (Site A):**
- **Produto:** o botão "Comprar" não tem destino visível no texto. "Pedir pelo WhatsApp" abre wa.me/5551993199486 com mensagem pronta. O texto diz "paga na entrega, ao técnico" (Pix, débito ou crédito). Não há pagamento online ✅.
- **/loja/:** os cards dizem "Comprar Online" sem link, "Fale com um Atendente" (wa.me com SKU) e "Ligar" (tel:+55). O contador mostra "**0 produtos**" com os cards na tela.
- **Carrinho:** /carrinho/ e /finalizar-compra/ dão erro. /cart/ está **em inglês** ("Cart", "Your cart is currently empty!", "New in store") e não traz nenhuma forma de pagamento nem aviso de que o pedido será confirmado por WhatsApp. /checkout/ com carrinho vazio cai no /cart/. O fluxo com item no carrinho não foi testado, porque seria preciso adicionar um produto.

**Páginas de cidade duplicadas:**
- POA e Canoas têm cerca de **60–70% de texto modelo** (benefícios, serviços, "como escolher", FAQ, marcas, catálogo idêntico). O que muda é endereço, telefone e bairros.
- Curitiba tem cerca de 70–75% genérico, e Joinville (estacionária) é modelo trocando o nome da cidade. Estimativas do WebFetch, não medidas.
- Com **136 `/baterias-em/` + 68 marca×cidade + 190 bairros + 110 estacionária×cidade + milhares de veículo×cidade**, o risco de "conteúdo de pouco valor/escala" é alto.

**Desempenho (PageSpeed):** bloqueado (erro na tabela do início). A /loja/ tem cerca de 190 mil caracteres de texto, e a home e as páginas de cidade são muito longas (24–26 H2). Isso é um sinal de peso, não uma medição.

---

## SITE B: awrbateriaestacionaria.com.br

### robots.txt e sitemaps
- **robots.txt:** bloqueia wp-admin (libera admin-ajax), pastas do Woo e `?add-to-cart=`. O bloco do Yoast tem `Disallow:` vazio. Indica 2 sitemaps: `bateria-estacionaria-sitemap.xml` e `sitemap_index.xml`.
- **sitemap_index.xml:** post, page, product, category, product_brand, product_cat, author e bateria-estacionaria.
  - **page-sitemap (6 URLs):** /, **/sample-page/**, **/checkout/**, **/my-account/**, **/cart/** e /shop/.
  - **product-sitemap:** 35 URLs (/shop/ + 34 produtos).
  - **bateria-estacionaria-sitemap:** 116 URLs (home, /empresas/, 4 UFs, 110 cidades).
  - **author-sitemap:** publicado (expõe o usuário autor).
- **/sample-page/** é a página de exemplo padrão do WordPress, **indexável** (`index, follow`) e presente no menu.

### Páginas
- **Home:**
  - title "Bateria Estacionária RS, SC, PR e SP \| AWR Baterias"; H1 "Bateria Estacionária com envio para todo o Brasil"; canonical própria.
  - WhatsApp só 5551993199486 ✅.
  - tel: **misto**: `tel:555135165472` (sem +) e `tel:5135165472` (sem 55, na hero e em 5 lojas).
  - Preços de R$ 138 a R$ 2.200 (31 itens), iguais aos da Store API.
  - Prazos: "entrega no mesmo dia na Grande POA", "pedido aprovado até as 16h chega hoje", transportadora em 1–5 dias úteis.
  - **Horário: lojas seg–sex 8h–19h, sáb 8h–13h; rodapé "POA: 6h–22h \| Demais: 8:30–18h"**. Nada disso bate com o oficial (seg–sáb 8–18, dom 10–18).
  - "operações 24/7" (sobre os clientes).
  - Garantia: 12 meses (Moura Clean/Solar/Global) e 24 meses (Freedom DF/Moura MN).
  - A calculadora sugere DF1000 como "~59Ah/63Ah" enquanto a tabela diz 70Ah.
  - O formulário "Solicite seu Orçamento" (nome, telefone, cidade, aplicação, empresa, mensagem) envia para o WhatsApp.
  - Nenhum JSON-LD ou ID de GTM aparece (não verificável via WebFetch).
- **/empresas/:**
  - title "Bateria Estacionária para Empresas e Condomínios \| AWR"; H1 "Bateria estacionária para empresas, com faturamento no CNPJ".
  - Contato: wa.me ✅ e tel:555135165472.
  - Não há formulário de lead, só a calculadora que envia para o WhatsApp. Horário POA 6h–22h.
- **/bateria-estacionaria-rs-porto-alegre/:** title "Bateria Estacionária em Porto Alegre \| Entrega no Mesmo Dia", **idêntico ao da página homônima do Site A**. Não há preço nem formulário. Diz "sem transportadora" e, no CTA, "envio rápido por transportadora". Garantia "12 meses todas as marcas" contra 24 da Freedom.
- **/bateria-estacionaria-sc-joinville/:** é modelo, com envio de 2–4 dias úteis e sem loja em SC. O FAQ põe Florianópolis no "Norte Catarinense".
- **Produto Freedom DF1000 70Ah:**
  - title com "\| Pronta Entrega - AWR Baterias Estacionárias"; **sem meta description** (só og:description "Bateria nova em até 35 minutos!").
  - R$ 459, "60 em estoque", garantia de 2 anos.
  - **Botão "Adicionar ao carrinho" (checkout WooCommerce), sem WhatsApp e sem telefone na página.**
  - "Em até 10x" sem citar Pix.
  - Diz "35 min" para POA, Canoas, **Caxias do Sul**, Gravataí, Cachoeirinha, NH e SL.
  - Especificação C100 = 93Ah contra 70Ah no título.
  - Menu em inglês: Cart, Checkout, My account, Shop e Sample Page.
- **/checkout/:** com carrinho vazio cai em /cart/ ("Cart - AWR Baterias Estacionárias", `noindex`), com a mensagem "Seu carrinho está vazio no momento!". Não foi possível ver as formas de pagamento sem adicionar um item.

---

## CATÁLOGO A (Store API funcionou hoje, pela 1ª vez)
Fonte: `/wp-json/wc/store/v1/products?per_page=100&page=1,2,3` (100 + 100 + 3 = **203 produtos**, ids únicos) e `/products/categories`. O JSON tem cerca de 920 mil caracteres por página e foi lido em fatias de 100 mil. O `_fields` foi ignorado pela API.
- **Os campos id, nome, URL, categoria, preço, estoque e imagem saíram do JSON.**
- **Os tamanhos de descrição são aproximados** (estimados pelo leitor do WebFetch).
- Os nomes que contêm "|" estão gravados com "|" no CSV (`;` é o separador).

CSV: `/tmp/claude-0/-home-claude-123/7002001c-bca5-55eb-bce1-5f86c1805084/scratchpad/diag/catalogo_A.csv`. As colunas extras são qtd_imagens, imagem_principal_id, marca e tem_amperagem_no_nome. Os campos com "?" ficaram ilegíveis no corte entre fatias.

- **Categorias (API):**

| Categoria | Produtos |
|---|---|
| Automotiva | 120 |
| Moto | 44 |
| Estacionária | 31 |
| Alta Performance | 16 |
| Náutica | 3 |
| Cadeira de Rodas | 2 |

  - A soma é 216 por causa de produtos com mais de uma categoria. A /loja/ mostra Automotiva 118 e Moto 46, uma diferença de cache ou contagem.
- **Preço zero ou vazio:** 0. **Promoção (sale ≠ regular):** 0. **Sem estoque:** 0 (todos `is_in_stock: true`). **Sem imagem:** 0.
- **Imagem principal repetida:** 110 produtos em 31 imagens. A 90519 (Moura genérica) aparece em 15 produtos, a 90593 (Excell) em 8 e a 90597 (Heliar) em 7. Confere com o relatório de 27/11.
- **Descrição curta < 300 caracteres:** 6. São os MTX7L 90433 (~143) e 415 (~145), MBTZ10S 419, Global EV12-16 331, Global EV12-27 317 e Moura Boat 220 314.
- **Descrição longa < 300:** só o 90433 (~289). Há 28 produtos com descrição < 800, quase todos de moto: as linhas Moura MA e MV "ref. Yuasa" têm cerca de 550 caracteres e a Motobatt de 600 a 780.
- **Nome sem amperagem:** 30. São 17 de moto (MV/MA e Motobatt), 7 Moura NoBreak 12MNxxxx, MX10E, H180TD, Global EV12-27 e outros (a lista está no CSV).
- **Nome duplicado:** "Bateria Motobatt MTX7L AGM 12V 7Ah" (415 a R$ 240 e 90433 a R$ 272): **mesmo produto com dois preços**.
- **Sem marca no nome:** 425 "Bateria H180TE 180Ah Original | Entrega e Instalação Rápida" e 414 "Bateria H180TD | Entrega e Instalação Grátis". Esses dois ainda têm o sufixo de marketing no nome.
- **Slug × nome:**
  - 90619: slug "heliar-45ah-h45be", nome "48Ah H48BE".
  - 243: "EXF90MD" com nome "95Ah".
  - Cadastros que parecem duplicados (Heliar 150/180Ah: 426/413/185, 222/428/425, 427/414) continuam iguais ao relatório de 27/11.
- **Marcas (quantidade e faixa de preço à vista com troca):**

| Marca | Qtd | Mín | Máx | Mediana |
|---|---|---|---|---|
| Moura (inclui moto, nobreak, Boat, AGM) | 83 | R$ 138 | R$ 3.229 | R$ 630 |
| Heliar | 39 (+2 sem marca no nome) | R$ 440 | R$ 2.625 | R$ 879 |
| Excell | 27 | R$ 339 | R$ 1.299 | R$ 579 |
| Motobatt | 25 | R$ 210 | R$ 1.540 | R$ 559 |
| Zetta | 8 | R$ 379 | R$ 1.150 | R$ 799 |
| Freedom | 8 | R$ 349 | R$ 1.599 | R$ 819 |
| eCON | 5 | R$ 599 | R$ 2.100 | R$ 1.129 |
| Global | 4 | R$ 399 | R$ 2.200 | R$ 1.596 |
| Eletran | 2 | R$ 329 | R$ 359 | — |

- **Preços-chave conferidos na API:**

| Produto | Preço |
|---|---|
| M60AD | R$ 499 |
| M60GD | R$ 499 |
| MF60AD | R$ 699 |
| HE60DD | R$ 510 |
| Z60D | R$ 429 |
| EXF60DPD | R$ 369 |
| Eletran 60APD | R$ 329 |
| DF1000 | R$ 459 |

## CATÁLOGO B
Fonte: Store API do awrbateriaestacionaria.com.br, page=1 (250 mil caracteres). **34 produtos**, o mesmo número do product-sitemap. CSV: `/tmp/claude-0/-home-claude-123/7002001c-bca5-55eb-bce1-5f86c1805084/scratchpad/diag/catalogo_B.csv`.
- **Categorias:** Estacionária 31, Náutica 3, Cadeira de Rodas 2 (com sobreposição de 2).
- **Preço zero:** 0. **Promoção:** 0. **Sem estoque:** 0. **Sem imagem:** 0. Os preços são **iguais aos do Site A** para os mesmos modelos ✅.
- **Descrição curta < 300 caracteres:** 27 de 34. Três estão **vazias** (Global EV12-16, kit EV12-16 e kit EV12-27), e muitas têm 47 a 76 caracteres.
- **Descrição longa < 300:** 3 (DF2000 ~200; cadeira de rodas 26Ah e 33Ah ~215). Os 8 Freedom têm cerca de 760.
- **Nome sem amperagem:** 11 (todos os Moura 12MNxxxx e os Global EV12-27).
- **Nomes com sufixo de marketing:** "| Pronta Entrega", "| Pronta Entrega e Nota Fiscal" e "| Entrega e Instalação Grátis" aparecem em 26 de 34. Há grafia inconsistente ("12mn500", "12v 5ah", "16AH2"). **O slug do Boat 220Ah diz "2200ah".**
- **Imagem repetida:** 15 produtos em 6 imagens (a 90846 serve 5 Moura MN).
- **Marcas:**

| Marca | Qtd | Mín | Máx |
|---|---|---|---|
| Moura | 22 | R$ 138 | R$ 2.080 |
| Freedom | 8 | R$ 349 | R$ 1.599 |
| Global | 4 | R$ 399 | R$ 2.200 |

  - As 3 Moura Boat (náutica) e as 2 de cadeira de rodas também estão neste site de estacionária.
- **Não há linha Heliar nem Moura Clean/Solar**, embora as páginas as anunciem com garantia de 12 meses.

---

## PROBLEMAS PRIORIZADOS

| # | URL | O que está errado | Impacto comercial provável | Correção sugerida |
|---|---|---|---|---|
| 1 | https://awrbaterias.com.br/baterias-em/porto-alegre/ | MF60AD a **R$ 729**, contra R$ 699 em todo o resto (API, home, Canoas, categoria) | Cliente de POA, a cidade de maior verba, vê preço maior ou briga no WhatsApp. Também gera divergência com o feed e os anúncios | Puxar o preço do card do WooCommerce (sem valor fixo no template). Revisar o cache da página |
| 2 | /baterias-em/porto-alegre/ e /baterias-de-carro/ (tabela "preço por marca e amperagem") | A tabela não bate com os cards (Moura 60Ah 485 × 499; Excell 60Ah 345 × 369; Zetta 60Ah 400 × 429), tem **Heliar 80Ah a R$ 2.415** e as faixas "a partir de" divergem | Promessa de preço menor que o cobrado, atrito no fechamento e risco de reclamação ou Procon | Gerar a tabela a partir do menor preço real por marca e amperagem, ou removê-la |
| 3 | https://awrbaterias.com.br/cart/ (+ /carrinho/ e /finalizar-compra/ com erro) | Carrinho **em inglês** ("Cart", "Your cart is currently empty!", "New in store"). Não diz que não há pagamento online nem que o pedido é confirmado por WhatsApp. O botão "Comprar" e o "Comprar Online" da /loja/ não têm destino visível. As URLs em português dão erro | Quem tenta comprar pelo site cai num fluxo confuso. Pedidos podem ser abandonados ou ficar parados sem contato | Traduzir o carrinho e o checkout. No checkout, avisar: "Pedido não é cobrado agora. Confirmamos por WhatsApp em até X min e você paga na entrega". Redirecionar /carrinho/ → /cart/ e /finalizar-compra/ → /checkout/. Testar um pedido com a equipe (eu não testei) |
| 4 | https://awrbaterias.com.br/bateria-estacionaria/ e as 110 /bateria-estacionaria-uf-cidade/ do Site A | Cópia do Site B (titles e H1 idênticos, canonical no próprio A). Horário 8h–19h, sáb 8h–13h, rodapé 6h–22h, "12 meses em todas as baterias" contra 24, tel: sem +55, "24/7" | Os dois domínios disputam a mesma busca (canibalização). A estacionária B, que tem +R$ 1.200 de verba, perde força. Horário e garantia errados geram reclamação | Escolher um dono: canonical ou 301 das 115 páginas do A para as equivalentes no B (ou o inverso), e manter só um link do A para o B |
| 5 | Site B inteiro (home, /empresas/, páginas de cidade) | Horário divergente: lojas seg–sex 8h–19h e sáb 8h–13h; "POA 6h–22h"; "Demais 8:30–18h" | Cliente B2B liga fora do horário real ou não liga achando que está fechado. Ligação é a conversão principal do B | Padronizar em seg–sáb 8h–18h, dom 10h–18h (ou o horário real de cada loja) num bloco único |
| 6 | https://awrbateriaestacionaria.com.br/product/... (34 produtos) | O produto não tem WhatsApp nem telefone, só "Adicionar ao carrinho" com checkout Woo. Não tem meta description. O og diz "Bateria nova em até 35 minutos!" e inclui Caxias do Sul nos 35 min | Site de leads B2B sem ligação na página de produto perde a conversão principal | Pôr botões "Ligar" (tel:+555135165472) e "Orçamento no WhatsApp" no produto, decidir se o carrinho fica, escrever as metas e revisar a promessa de 35 min |
| 7 | https://awrbateriaestacionaria.com.br/sample-page/ (+ /cart/, /checkout/, /my-account/ no sitemap; menu em inglês) | Página de exemplo do WordPress indexável e no menu. Páginas de sistema no sitemap. Author-sitemap publicado | Passa uma imagem amadora ao comprador B2B e desperdiça rastreamento | Excluir a Sample Page, tirar as páginas de sistema e o author do sitemap (Yoast) e traduzir o menu |
| 8 | Telefones: /lojas/ (6 lojas `tel:51…`), /baterias-em/sapiranga/ (`tel:5131340070`), Site B (`tel:5135165472`, `tel:555135165472`) | Formato tel: sem +55. Pode falhar em alguns celulares e não fica padronizado para medir cliques | Ligações perdidas ou que não discam, e conversão de chamada mal medida | Padronizar todos os links como `tel:+55DDDNÚMERO` |
| 9 | Caxias do Sul (descrição curta de todos os produtos, /lojas/, rodapé) | O site trata Caxias como "envio por transportadora", mas o contexto diz que há loja. No Site B, Caxias está nos "35 min" | Ou a venda local de Caxias se perde (se a loja existe), ou o site promete o que não entrega | Confirmar com o Didier. Se a loja existe, criar o card dela em /lojas/ e corrigir o texto padrão |
| 10 | /baterias-em/<cidade>/ (136, 75 fora do RS), /bateria/<marca>/<cidade>/ (68), /baterias-bairro/ (190), veiculos×cidade (milhares) | Páginas em escala com 60–75% de texto modelo, que mudam só a cidade, o bairro ou o endereço | Risco de o Google tratar como conteúdo em escala de pouco valor e derrubar o site todo. Dilui o rastreamento | Manter indexadas as 16 cidades atendidas (e as de envio com demanda real). Dar noindex ou consolidar o restante. Fortalecer o conteúdo local real (fotos, equipe, prazos reais) |
| 11 | Catálogo A: MTX7L 415 (R$ 240) e 90433 (R$ 272) | Mesmo nome, dois preços | Confusão e preço errado no feed do Merchant | Unificar num só produto com 301 |
| 12 | Catálogo A: 110 produtos com imagem repetida em 31 arquivos | O mesmo arquivo aparece como foto de produtos diferentes (ex.: 15 Moura) | CTR baixo no Shopping e risco de reprovação no Merchant Center | Foto própria por modelo, começando pelos 10 de maior impressão |
| 13 | Catálogo A: 30 nomes sem amperagem (moto MA/MV, 12MNxxxx); 425 e 414 com sufixo e sem marca; 90619 com slug 45Ah e nome 48Ah | Nome não responde à busca "bateria X Ah" | Menos impressão e CTR em busca e Shopping | Padrão "Bateria {Marca} {Ah} {Modelo}". Corrigir 425 e 414 para Heliar |
| 14 | Catálogo B: 27 de 34 com descrição curta < 300 caracteres (3 vazias); nomes com "\| Pronta Entrega"; slug "2200ah" | Ficha fraca para busca e para o comprador técnico | Pouca relevância orgânica no B | Descrição curta com aplicação, Ah C20/C100, garantia e prazo. Limpar os nomes |
| 15 | /baterias-em/canoas/ | O botão "Ligar" do bloco AWR Express usa o número da Medianeira (3516-5472). O texto mistura "tempo médio 35 min" com "até 35 min" e a home diz "até 40 min" para Canoas | Ligação cai na loja errada. Promessa inconsistente | Usar tel:+555130312222 e uniformizar a frase do prazo |
| 16 | /produto/bateria-heliar-60ah-he60dd/ (e outras com meta antiga) | A meta traz preço fixo (R$ 510) e "08:30 às 18h", e está cortada | A meta fica velha quando o preço muda e o horário diverge | Meta sem preço fixo, com o horário oficial |
| 17 | Produtos A (title "Instalação Grátis") | O texto cobra R$ 25 em Alvorada, Viamão e Sapiranga. Os pesos divergem (M60AD 14,9 × 14,1 kg; HE60DD 13,4 × 14,5 kg). A compatibilidade lista trator (Agrale ou New Holland) em carro de passeio | Atrito na entrega e perda de confiança | Explicar a taxa na própria página e revisar a ficha técnica |
| — | PageSpeed / schema / GTM | Não medidos (bloqueio do WebFetch; scripts não aparecem no texto) | — | Rodar o PSI e o Rich Results Test manualmente, ou com permissão do WebFetch para googleapis.com |
