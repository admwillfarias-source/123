# Dados do diagnóstico AWR (coleta de 30/11/2026)

Somente leitura. Nenhum número abaixo foi estimado: o que não veio de uma fonte está marcado como "sem dado", junto com o erro exato.

## INTEGRAÇÕES

Supermetrics: time "Team adm.willfarias" (ID 1031137), login adm.willfarias@gmail.com. A descoberta de fontes e de contas funciona. **Todas as consultas de dados (data_query) falharam hoje** com o mesmo erro:

> `[TRIAL_EXPIRED] Your free trial on team Team adm.willfarias has expired on 2026-10-21 (ID: 2014364). To buy a subscription, go to https://supermetrics.com/pricing or use the contact_supermetrics tool to make a sales enquiry. Your free daily AI chat queries reset in 13 hours.`
> (IDs de suporte: AW ffd7e6896fbc7b27; GW 340d6012fcdd0062)

Ou seja, a cota diária gratuita já estava esgotada antes da primeira consulta desta coleta. Ela volta em cerca de 13h, por volta de 01/12 de madrugada (horário de Brasília). Testei uma consulta em AW e uma em GW. Não testei GAWA, GMB nem GMC para não gastar cota, porque o bloqueio vale para o time inteiro.

| Fonte | Ferramenta | Autenticação | Contas visíveis | Consulta de dados | O que o William precisa fazer |
|---|---|---|---|---|---|
| Google Ads (AW) | Supermetrics | AUTHENTICATED (adm.willfarias) | 6775039228 AWR BATERIAS; 5991381424 BATERIAS PORTO ALEGRE; 7045289029 awrbateriascanoas.com.br. **Não aparece nenhuma conta separada da estacionária** | ERRO TRIAL_EXPIRED / cota diária | Assinar um plano Supermetrics ou esperar a cota resetar. Se a estacionária tiver conta própria de Ads, dar acesso a ela para adm.willfarias |
| Search Console (GW) | Supermetrics | AUTHENTICATED | 15 propriedades, entre elas https://awrbaterias.com.br/, sc-domain:awrbateriaestacionaria.com.br, https://awrbateriascanoas.com.br/, https://bateriasportoalegre.com.br/, https://bateriasgravatai.com.br/, sc-domain:bateriasalvorada.com.br, caxiasdosul (url e sc-domain) e 7 sites lovable.app | ERRO TRIAL_EXPIRED / cota diária | Igual ao Google Ads. Não existe sc-domain:awrbaterias.com.br, só o prefixo https:// |
| GA4 (GAWA) | Supermetrics | AUTHENTICATED | **552221219** "http://awrbaterias.com.br/" e 2 contas demo. **A propriedade 276076379 do contexto NÃO aparece** | Não testada (bloqueio do time) | Conferir qual é a propriedade de G-FJ1MK5SLS5. Se for a 276076379, dar acesso de leitor a adm.willfarias@gmail.com |
| Google Business Profile (GMB) | Supermetrics | AUTHENTICATED (via awrbateriasazenha@gmail.com) | 7 perfis: Petrópolis, "Moura e Heliar", Novo Hamburgo, São Leopoldo, "AWR Baterias", Canoas, Gravataí | Não testada (bloqueio) | Nada de acesso. Só falta cota/plano. Não vi perfis para Caxias do Sul nem para a 2ª loja de POA (Medianeira) com esse nome |
| Merchant Center (GMC) | Supermetrics | AUTHENTICATED (william farias) | 550962263 AWR Baterias | Não testada (bloqueio) | Só falta cota/plano |
| PageSpeed (PSI) | Supermetrics | **NOT_AUTHENTICATED** | (não tem lista de contas) | Não roda | Fazer login no link de renovação que o Supermetrics devolve em data_source_discovery(ds_id="PSI"), com a mesma conta do time |
| Instagram | Windsor.ai | OK | 17841407110783693 "AWR Baterias \| Porto Alegre e Região (awrbaterias)" | **FUNCIONA** | Nada |
| Google Ads, Search Console, GA4, GMB, Merchant | Windsor.ai | **Não conectados** (get_connectors só devolve o Instagram) | — | — | Conectar no Windsor, se quiser uma alternativa ao Supermetrics |

## ADS

Sem dado. A consulta de campanhas das 3 contas (01–29/11, Campaign report: profile, Date, Campaignname, Campaignstatus, Cost, Clicks, Impressions, Conversions, fuso America/Sao_Paulo) voltou com o erro TRIAL_EXPIRED citado acima. Por isso não rodaram:

- gasto, cliques, impressões, conversões e CPA de ontem (29/11) e do mês (01–29/11) por campanha;
- ações de conversão (report_type ConversionAction, dimensões ConversionTypeName, ConversionCategory, ConversionActionStatus, PrimaryForGoal e IncludeInConversionsMetric);
- comparação do gasto com o teto de R$ 6.000 da conta 677-503-9228;
- top 30 termos de pesquisa (report_type SearchTermView, campo Searchterm).

Os IDs de campo já foram validados no field_discovery e servem para refazer as consultas quando a cota voltar. Para incluir campanhas sem impressão, usar INCLUDE_ZERO_IMPRESSIONS=true.

## SEARCH CONSOLE

Sem dado. A consulta GW de https://awrbaterias.com.br/ (STANDARD, Date/clicks/impressions/ctr/position, 01–28/11) voltou com TRIAL_EXPIRED. O Windsor não tem o searchconsole conectado. **Nenhum arquivo gsc_*.csv foi gerado**, porque não há dados brutos.
A única referência histórica é a do contexto: 7 dias até ~14/10/2026, com 1.046 cliques, 130.385 impressões, CTR 0,8% e posição 7,85.

## ANÁLISE

Não dá para fazer sem dados do Search Console. Ficaram pendentes: CTR baixo para a posição, consultas em posição 4–15, canibalização, marca x não-marca, cidade e marca de bateria.

## GA4 / PSI / IG

- **GA4:** não consultado. A propriedade 276076379 não está entre as contas visíveis no Supermetrics. A única do site é a 552221219.
- **PSI:** NOT_AUTHENTICATED no Supermetrics.
- **Instagram (Windsor, @awrbaterias, 02/11–29/11/2026, 28 dias):**
  - Seguidores hoje: **7.442**. Posts totais: 731.
  - Novos seguidores no período: **21**.
  - Soma do alcance diário: **4.729**. Atenção: é a soma de alcances de cada dia, não alcance único. **4.346 vieram só de 17/11 (934) e 18/11 (3.412)**. Sem esses dois dias, o total é 383. Em 9 dos 28 dias o alcance ficou em 3 ou menos.
  - Visualizações: **8.604** (7.630 delas em 17–18/11).
  - Interações totais: **60**.
  - Toques em links do perfil (endereço, ligar, e-mail, texto): **0** em todos os dias.
