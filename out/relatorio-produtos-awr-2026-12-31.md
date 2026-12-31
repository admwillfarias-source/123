# Produtos do site — 31/12/2026

**10 produtos revisados · 4 novos (rascunho) · 3 kits (rascunho)**

Esta semana vão **dois arquivos**: um com as atualizações e outro com os rascunhos novos. Separei porque, se ficasse tudo num arquivo só, as linhas de atualização teriam células vazias em Descrição e Categorias, e a importação poderia apagar esses textos.

## Como importar (faça uma vez para cada arquivo)
1. No WordPress: Produtos → Importar.
2. Escolha o arquivo. Comece pelo `produtos-awr-2026-12-31.csv`.
3. Nesse arquivo, marque "Atualizar produtos existentes". No arquivo `-novos`, deixe essa opção desmarcada.
4. Confira o mapeamento das colunas e execute.

Antes, faça um backup ou teste com uma linha só (por exemplo, o 92263).

## Revisados (prioridade: mais incompletos)
O Search Console não abriu (veja o final), por isso **não tenho as impressões de 28 dias**. Escolhi os produtos com mais coisas faltando: nenhuma etiqueta, imagens sem texto alternativo, SKU errado ou preço escrito dentro da descrição curta. Não mexi nas descrições completas, que já estão boas (300+ palavras), nem nos preços.

| Produto | Link | O que mudou | Impr. 28d |
|---|---|---|---|
| 92263 Moura Solar 12MS111 | /produto/bateria-solar-12v-111ah-moura-estacionaria-12ms111-solarr/ | **SKU estava "12MS234" (errado) → "ms111"**; nome padronizado (tirei "Solarr"); descrição curta; etiquetas | n/d |
| 92270 Moura Solar 12MS162 | /produto/bateria-estacionaria-moura-solar-12v-162ah-12ms162-energia/ | nome padronizado; descrição curta; etiquetas | n/d |
| 92274 Moura Solar 12MS234 | /produto/bateria-estacionaria-moura-solar-12ms234-220ah/ | descrição curta; etiquetas | n/d |
| 91656 Duran 6-DZM-40 | /produto/bateria-duran-12v-40ah-ciclo-profundo-6-dzm-40/ | descrição curta; etiquetas | n/d |
| 91649 Duran 6-DZM-35 | /produto/bateria-duran-12v-35ah-ciclo-profundo-6-dzm-35/ | descrição curta; etiquetas | n/d |
| 91648 Duran 6-DZM-50 | /produto/bateria-duran-12v-50ah-ciclo-profundo-6-dzm-50/ | descrição curta; etiquetas | n/d |
| 91642 Duran 6-DZM-62 | /produto/bateria-duran-12v-62ah-ciclo-profundo-6-dzm-62/ | descrição curta; etiquetas | n/d |
| 91628 Duran 6-DZM-27 | /produto/bateria-duran-12v-27ah-ciclo-profundo-6-dzm-27/ | descrição curta (tirei o preço do kit escrito no texto); etiquetas | n/d |
| 91624 Global EV12-60 | /produto/bateria-global-12v-60ah-ciclo-profundo-ev12-60/ | descrição curta; etiquetas | n/d |
| 91595 Global EV12-50 | /produto/bateria-ciclo-profundo-12v-50ah-cadeira-rodas-bike-eletrica/ | **nome sem marca → "Bateria Global 12V 50Ah Ciclo Profundo EV12-50"**; descrição curta sem os preços escritos; etiquetas | n/d |

Nas descrições curtas novas, o prazo aparece como "prazo estimado de 35 minutos". Nos Duran e Global não citei garantia, porque a página não informa.

**Texto alternativo das imagens:** o importador nativo não grava texto alternativo. Coloque à mão na Biblioteca de Mídia:
- ms111.webp, ms1113.webp, solar111.webp → "Bateria Moura Solar 12MS111 111Ah"
- ms162.webp → "Bateria Moura Solar 12MS162 162Ah"
- 12ms234_padr_o.webp → "Bateria Moura Solar 12MS234 220Ah"
- Fotos Duran (arquivos com nome de código, ex. 0d095c53-….jpeg) → "Bateria Duran 12V [Ah] ciclo profundo [modelo]", uma para cada produto
- Fotos Global EV12-60 e EV12-50 → "Bateria Global 12V [Ah] ciclo profundo [modelo]"

## Produtos novos propostos (rascunho, sem preço: "preço a definir pelo William")
São modelos da linha Moura Solar que o site já vende (12MS111, 162 e 234) e que estão faltando no catálogo. Todas as especificações vêm do manual técnico oficial: https://www.moura.com.br/assets/pdf/produtos/estacionarias/solar/MANUAL_TECNICO_MOURA_SOLAR_MS_V1_5_30-06-2025.pdf
- Moura Solar 12MS186: 175Ah C20, 512×211×235 mm, 44,5 kg, terminal M8. SKU ms186
- Moura Solar 12MS85: 80Ah C20, 306×172×227 mm, 22,1 kg, terminal M8. SKU ms85
- Moura Solar 12MS58: 55Ah C20, 242×175×175 mm, 15,6 kg, terminal M6. SKU ms58
- Moura Solar 12MS38: 36Ah C20, 212×175×175 mm, 11,8 kg, terminal M6. SKU ms38

Garantia: o manual dá 24 meses a partir da nota da Moura, com condições (profundidade de descarga). Antes de importar, confira se vocês têm esses modelos no fornecedor.

## Kits propostos (rascunho, sem preço)
Os kits que já existem no site ("Kit 2 Baterias Duran…", "Kit 2 Baterias Global…") estão cadastrados como **tipo "simple"**, com SKU próprio. Não são "grouped" nem tipo de plugin. Por isso os kits novos foram no arquivo `-novos` no mesmo formato:
- **Kit 2 Baterias Moura 12MDC33** (SKU kit-12mdc33): 2 × 12MDC33 (ID 90614). Para cadeira de rodas ou scooter que usa 2 baterias (24V em série).
- **Kit 2 Baterias Moura 12MDC26** (SKU kit-12mdc26): 2 × 12MDC26 (ID 90611). Mesmo uso.
- **Kit 2 Baterias Moura Solar 12MS234, banco 24V** (SKU kit-ms234): 2 × 12MS234 (ID 92274). Para sistema solar com banco de 24V.

Se esses kits devem usar o plugin de kits, cadastre-os à mão com os mesmos dados e ignore essas 3 linhas.

## Fotos disponíveis no Canva
Nenhuma. Procurei "Duran", "Moura Solar" e "Global EV12" e só apareceram artes promocionais antigas, nenhuma foto dessas linhas.

## Fotos faltando
- Moura Solar 12MS186, 12MS85, 12MS58, 12MS38 (novos): frente, etiqueta com o modelo, polos/terminais e uma foto em uso (banco solar).
- Kits novos: as 2 baterias lado a lado e as etiquetas.
- Kits Duran 40Ah (91661) e 35Ah (91651) têm só 1 foto: falta foto das 2 unidades juntas e da etiqueta.
- **Moura Solar 12MS234 e 12MS162: a galeria inclui "solar111.webp", que parece ser foto da 12MS111.** Confira e tire, se for o caso.

## [CONFIRMAR]
- SKU "ms111" para o 92263: confirme que nenhum outro produto já usa esse SKU (não consegui ler a página 2 do catálogo).
- As medidas e pesos nas páginas da 12MS111, 162 e 234 diferem um pouco do manual Moura de 06/2025 (ex.: 12MS234 no site 511×270×241 mm / 58,2 kg; no manual 517×272×242 mm / 57,7 kg). Confirme qual versão vale.
- Garantia dos Duran e Global: a página não informa.
- Kits 12MDC: confirme com a Moura ou o fornecedor que o 12MDC é indicado para uso em par (24V) em cadeira de rodas.

## O que não foi possível ler
- **Catálogo, página 2 em diante** (`/wp-json/wc/store/v1/products?per_page=50&page=2`), **sitemap** (`/wp-sitemap.xml`), páginas individuais de produto e a página 2 da categoria Estacionária deram este erro: *"The permission request for this URL was not answered in time and was withdrawn"*. A ferramenta pede aprovação para cada endereço novo, e ninguém estava aqui para aprovar. Só a página 1 da API (50 produtos) foi lida; a revisão desta semana saiu dela.
- **Search Console (Supermetrics):** `[TRIAL_EXPIRED] Your free trial on team Team adm.willfarias has expired on 2026-10-21`. Sem assinatura ativa, não há dados de impressões.
