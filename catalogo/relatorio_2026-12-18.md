# Catálogo e preços — AWR Baterias — 18/12/2026

**Veredito:** li os **217 produtos** da página /loja/ (nome, link e preço à vista) e abri 4 páginas de produto ao vivo. **Nenhum produto está sem preço ou com preço zero.** **Pelo menos 28 dos 217 têm problema** que dá para ver só pela lista: nome que não bate com a URL, o mesmo código cadastrado duas vezes, nome sem código e preço incoerente. **As páginas de produto voltaram a abrir.** Na semana passada todas davam erro de hospedagem.

Fontes: a lista de produtos veio da página /loja/, numa cópia de 17/12. A API da loja foi bloqueada de novo (erro no fim). O Search Console veio pelo Supermetrics no plano grátis, com dados de **04/12 a 17/12 (cerca de 14 dias, não 28)** e no máximo 100 linhas. Nenhum dado de produto foi inventado.

## Resumo

| Problema | Produtos |
|---|---|
| Sem preço / preço zero | **0** ✅ |
| Promoção maior que o preço cheio | não lido (a lista mostra só o preço à vista) |
| Nome que não bate com a URL | 11 |
| Mesmo código cadastrado 2 vezes | 2 grupos (4 produtos) |
| Possível cadastro em dobro | 4 grupos (8 produtos) |
| Nome sem código do modelo | 3 |
| Preço incoerente para conferir | 2 casos |
| URL antiga ainda no buscador e dando erro | 4 testadas |
| Mesma página no Google também com `?region_id=90000` | 8 |
| Avaliação do próprio produto | 0 nas 4 páginas abertas (só a nota da loja: 4,9, 1.935 avaliações no Google) |
| Imagem vinda de outro site | 0 nas 4 páginas (todas em awrbaterias.com.br) ✅ |
| Imagem destacada repetida | não refeito (eram 110 em 27/11) |
| Schema (JSON-LD) | não verificável: o leitor remove os scripts da página |

**Nome × URL (11):**
- `heliar-45ah-h45be`: o nome e a ficha dizem **48Ah H48BE**, e a canônica ainda é 45ah.
- `excell-95ah-2`: o nome é "95Ah EXF90MD", e o código diz 90.
- `hs180td` e `hs180te`: os nomes dizem HT180TD e HT180TE.
- `hs-150-td`: o nome diz HFT150TD.
- `motobatt-mbtx14s`: o nome diz MBTZ14S.
- `excell-free-180ah-exf-180-te`: o nome diz EX180**TD**.
- `moura-mf225-pd`: o nome diz "M225PD", sem o F de EFB.
- `moura-50ah-12v-m50d`: o nome diz M50JD.
- `moura-moto-12mva-12ah` e `moura-moto-12v-7ah`: são de nobreak, mas a URL diz "moto".

**Mesmo código 2 vezes:**
- **HS180TE:** `bateria-h180te` (R$ 1.449) e `bateria-heliar-180ah` (R$ 1.400). É o mesmo código com **dois preços diferentes**.
- **H40JD:** `bateria-heliar-40ah` e `bateria-heliar-40ah-h40jis`, os dois a R$ 449.

**Possível dobro:**
- Heliar 150Ah: HS150TD, H150TD e HFT150TD.
- Heliar 100Ah: HS100LE e H100LE.
- Excell 75Ah: EXF75PSD e EXP-75PSD.
- Excell 180Ah: "EX180", sem lado, e EX180TD.

**Sem código no nome:** Heliar 65Ah Super Free, Heliar 90Ah Super Free e Heliar 75Ah Super Free Polo Direito.

**Preço para conferir (não sugiro valor):**
- A Eletran 60Ah (R$ 329) está mais barata que a Eletran 50Ah (R$ 359).
- O HS180TE tem dois preços, como descrito acima.

## Os 10 para corrigir primeiro (impressões de 04/12 a 17/12)

| # | Produto | Impr. | CTR | Pos. | O que falta |
|---|---|---|---|---|---|
| 1 | [Heliar 60Ah HE60DD](https://awrbaterias.com.br/produto/bateria-heliar-60ah-he60dd/) | 3.095 | 0,45% | 8,8 | Não abriu nesta semana. Em 27/11 faltavam lista de veículos, medidas e polaridade, e a imagem era a mesma de mais 6 Heliar. |
| 2 | [Moura MA5-D moto](https://awrbaterias.com.br/produto/bateria-moura-ma5d/) | 2.032 | 0,20% | 2,9 | **Está na posição 2,9, mas o CTR é o pior do top 10.** O title e o snippet não convencem. Nunca consegui abrir a página. |
| 3 | [Eletran 60Ah 60APD](https://awrbaterias.com.br/produto/bateria-eletran-60apd/) | 1.938 | 0,46% | 6,5 | Faltam garantia, polaridade e lista de veículos (leitura anterior). Custa menos que a Eletran 50Ah. |
| 4 | [Moura 60Ah M60AD](https://awrbaterias.com.br/produto/bateria-moura-60ah/) | 1.922 | 0,42% | 12,4 | ✅ Página completa: ficha, garantia de 24 meses e 25 marcas de veículos. O texto diz "165 modelos", mas a lista tem cerca de 167. **A posição caiu de 8,2 para 12,4.** |
| 5 | [Heliar 60Ah HE60HD](https://awrbaterias.com.br/produto/bateria-heliar-60ah-h60hd/) | 1.626 | 0,92% | 5,3 | Não abriu nesta semana. A URL diz "h60hd" e o nome diz HE60HD. |
| 6 | [Zetta 60Ah Z60D](https://awrbaterias.com.br/produto/bateria-zetta-60ah/) | 1.599 | 0,25% | 10,1 | Não abriu nesta semana. O texto já estava completo. O problema é o CTR. |
| 7 | [Moura 48Ah M48BD](https://awrbaterias.com.br/produto/bateria-moura-48ah/) | 1.502 | 2,26% | 4,9 | É a referência do site. Também aparece com `?region_id=90000`. |
| 8 | [Moura EFB 72Ah MF72LD](https://awrbaterias.com.br/produto/bateria-moura-efb-72ah/) | 1.413 | 0,50% | 9,2 | Faltam CCA e lista de veículos (27/11). A URL antiga `bateria-moura-efb-72ah-mf72ld` ainda está no buscador e dá erro. |
| 9 | [Heliar 50Ah HE50GD](https://awrbaterias.com.br/produto/bateria-heliar-he50gd/) | 1.406 | 1,07% | 6,4 | Os veículos estão em parágrafo corrido, sem agrupar por marca (leitura de 27/11). |
| 10 | [Zetta 180Ah Z180D](https://awrbaterias.com.br/produto/bateria-zetta-180ah-direita/) | 1.345 | 0,22% | 11,1 | ✅ Agora mostra garantia de 12 meses e 57 veículos agrupados por montadora. O breadcrumb, porém, diz **"Baterias de carro"** para um produto de caminhão, e a FAQ cita só 4 veículos. |

Impressão e CTR somam a URL limpa e a URL com `?region_id=90000`. Logo depois vem o Moura 12MVA-18 (1.316 impr., 0,23%, posição 19,6).

## Textos prontos

Só abri ao vivo o M60AD, o Z180D, o H48BE e o eCON 60 EFB. Os textos dos 3 primeiros usam o que estava na página na última leitura possível (27/11) e o nome e o preço da /loja/ de hoje. O preço ficou fora de propósito.

### 1. Heliar 60Ah HE60DD
- **Title (58):** Bateria Heliar 60Ah HE60DD 480A | Instalação Grátis em POA
- **Meta (153):** Heliar HE60DD 60Ah com 480A de partida a frio e 24 meses de garantia. Entrega e instalação grátis em até 35 min em Porto Alegre e região. Pix com 3% off.
- **Descrição:**

A Bateria Heliar HE60DD é de 12V e 60Ah, com 480A de corrente de partida a frio. Pesa cerca de 13,4 kg.

É nova, original de fábrica, e tem 24 meses de garantia.

A AWR leva a bateria até você, instala no local e recolhe a usada para descarte correto. A entrega leva até 35 minutos em Porto Alegre e na Grande Porto Alegre.

Não sabe se serve no seu carro? Mande o modelo e o ano pelo WhatsApp que a equipe confirma. Pague no Pix com 3% de desconto ou em até 10x sem juros. O preço vale na troca da bateria usada.

*Inclua as medidas, a polaridade e a lista de veículos a partir da ficha da Heliar.*

### 2. Moura MA5-D (moto)
- **Title (55):** Bateria de Moto Moura 5Ah MA5-D (YTX5L-BS) | Entrega POA
- **Meta (150):** Bateria de moto Moura MA5-D 5Ah, equivalente à YTX5L-BS. Entrega e instalação em até 35 min em Porto Alegre e região. Pix com 3% off ou 10x sem juros.
- **Descrição:**

A Bateria de Moto Moura MA5-D tem 5Ah e é a equivalente da referência YTX5L-BS. Se a bateria da sua moto é a YTX5L-BS, esta é a troca.

A AWR entrega e instala em até 35 minutos em Porto Alegre e na Grande Porto Alegre, e recolhe a bateria usada para descarte correto.

Não sabe se serve na sua moto? Mande o modelo e o ano pelo WhatsApp que a equipe confirma antes da entrega.

Pague no Pix com 3% de desconto ou em até 10x sem juros.

*Não consegui abrir a página. Acrescente a garantia, as medidas e a lista de motos a partir da ficha da Moura.*

### 3. Eletran 60Ah 60APD
- **Title (56):** Bateria Eletran 60Ah 60APD | Entrega e Instalação em POA
- **Meta (143):** Bateria Eletran 60Ah 60APD com entrega e instalação grátis em até 35 min em Porto Alegre e Grande POA. Pix com 3% de desconto ou 10x sem juros.
- **Descrição:**

A Bateria Eletran 60APD é de 60Ah, para os carros que usam bateria de 60 amperes.

A AWR entrega e instala em até 35 minutos em Porto Alegre e na Grande Porto Alegre, e recolhe a usada para descarte correto.

Não sabe se serve no seu carro? Mande o modelo e o ano pelo WhatsApp que a equipe confirma antes da entrega.

Pague no Pix com 3% de desconto ou em até 10x sem juros. O preço vale na troca da bateria usada.

*Acrescente o CCA, o peso, a polaridade e a garantia a partir da ficha da Eletran. Em outubro a ficha e o texto da página não batiam.*

## O que mudou desde 11/12
- ✅ **As páginas de produto voltaram a abrir.** Em 11/12 todas davam "Este site não está acessível no momento".
- ✅ **Z180D:** a garantia (12 meses) e a lista agrupada de 57 veículos agora aparecem.
- ✅ **M60AD:** a ficha mostra um peso só, 14,70 kg. Antes eram dois, 14,9 kg e 14,1 kg.
- **Catálogo:** 217 produtos, contra 203 publicados em 27/11. Entraram **18 itens de ciclo profundo**: 10 Duran (unidade e kit de 2) e 8 Global (kits e EV12-60).
- **H48BE:** o nome está certo, mas a URL e a canônica continuam com "45ah-h45be". A garantia aparece sem prazo e não há lista de veículos.
- **eCON 60 EFB:** o texto chama o produto de "EFB60HD" e a ficha de "ECON60EFB". O texto diz 35 modelos e a lista tem 37.
- **Google (14 dias contra 14 dias):** o top 10 perdeu impressões, a maior parte na casa de 30 a 40%:

| Produto | Impressões (antes → agora) | Posição (antes → agora) |
|---|---|---|
| HE60DD | 4.633 → 3.095 | — |
| Eletran | 2.879 → 1.938 | — |
| Z60D | 2.608 → 1.599 | — |
| Z180D | 2.318 → 1.345 | — |
| M60AD | 2.533 → 1.922 | 8,2 → 12,4 |
| MA5-D | 1.804 → 2.032 | — |
| HE60HD | 1.164 → 1.626 | 6,8 → 5,3 |

  O MA5-D e o HE60HD foram os únicos que subiram. O CTR do MA5-D caiu de 0,33% para 0,20%.
- **Ainda iguais:** o HS180TE e o Heliar 150Ah continuam em dobro, e o `?region_id=90000` agora aparece em 8 URLs (eram 4).

## Cobertura por linha (contagem pela /loja/)
- Moto: cerca de 45
- Caminhão/frota: cerca de 30
- Ciclo profundo: cerca de 28
- Estacionária/nobreak: cerca de 24
- **Náutica: 3** (105, 150 e 220Ah). Continua sendo a linha mais fraca.

## O que não foi possível ler (erro exato)
| Fonte | Erro |
|---|---|
| API `wc/store/v1/products?per_page=100&page=1` (WebFetch, 2 tentativas) | `PROVENANCE_REQUIRED: "The permission request for this URL was not answered in time and was withdrawn."` |
| Páginas HE60DD, MA5-D e Eletran 60APD | `PROVENANCE_REQUIRED` (pedido de permissão não respondido, porque a rodada é automática) |
| URLs antigas `heliar-original-60ah-hgr60dd`, `heliar-original-60ah-hgr60hd`, `moura-efb-72ah-mf72ld` e `moura-moto-ma5d` | `failed at its site (client_error)`. Ainda aparecem na busca. Confira se redirecionam para a URL atual. |
| `moura-48ah-m48fd` | A cópia guardada de 11/12 mostra "Hospedagem de Sites \| Página não encontrada" |
| JSON-LD | O leitor remove os scripts da página, então não dá para afirmar se o bloco existe |
| Search Console (Supermetrics GW) | "Your free trial … has expired on 2026-10-21"; "results start from 2026-12-04"; "Free queries return up to 100 rows" |

Para a próxima rodada ler preço cheio, promoção, estoque e avaliações: libere awrbaterias.com.br nas configurações de rede do Claude, ou responda à permissão do WebFetch.
