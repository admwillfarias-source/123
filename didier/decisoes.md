# Decisões do Didier — histórico

Formato: data · o que foi feito/decidido · por quê · como medir · resultado.

## 30/11/2026 — primeira missão (diagnóstico)
- **Criada a memória** (memoria.md, decisoes.md, oportunidades.md, painel.md, integracoes.md) e o diagnóstico completo em diagnostico/2026-11-30/.
- **PROTOCOLO DIDIER no Placar da meta: NÃO aplicado.** Backup do prompt salvo (backups/2026-11-30-placar-da-meta.txt, commit c4ec087, 3.739 caracteres). Novo texto pronto (4.148 caracteres = antigo + bloco) em diagnostico/2026-11-30/novo_placar.txt. O update_trigger foi recusado: em execução agendada, mudar tarefa exige aprovação do William numa conversa ao vivo. O prompt do Placar ficou intacto. **Não tentar de novo em execução agendada**; pedir ao William.
- **Não acionei nenhum agente** (fire_trigger cai na mesma regra) e não pausei nenhum.
- **6 ordens novas** na aba "Ordens do Didier" (D-029 a D-034), sem repetir ordens já feitas (D-009, D-012, D-014, D-015, D-017–D-021, D-023 estavam concluídas):
  - D-029 carrinho em português + aviso de WhatsApp/pagamento na entrega (Bethina). Medir: cliques em WhatsApp a partir de /cart/ e pedidos no site x contatos.
  - D-030 tel: com +55 e Ligar de Canoas para a loja certa (Bethina). Medir: cliques em telefone por página.
  - D-031 "Instalação Grátis" x taxa de R$ 25 (Bethina).
  - D-032 sample-page/sitemap/menu do site B (Arthur).
  - D-033 horário e tel: do site B (Arthur). Medir: ligações do site B.
  - D-034 separação das páginas de estacionária entre domínios — precisa do William.
- **Achado crítico:** o Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL) continua ativo, no mesmo horário deste. Pedido ao William para desativar.
- Não recomendado: gateway de pagamento (regra do negócio); negativar concorrentes (regra do Ads).

## 01/12/2026 — rotina diária + mensal (dia 1)
- **Tentei desativar o Didier antigo** (trig_01DAANGChr6xd2qPdEBocdpL, ativo e disparado hoje às 11:54 UTC junto com este): update_trigger enabled=false **negado** pelo classificador de permissões da execução agendada ("Destructive or Unwanted Actions"). Continua ativo. Depende do William.
- Não acionei nem ajustei nenhum agente (mesma restrição de 30/11). PROTOCOLO DIDIER segue sem aplicação em nenhum agente.
- **Achado:** Postagem no Instagram dispara 3x/dia, mas a última publicação na conta é de **02/11/2026** (Windsor, 60 dias: 21 posts entre 07/10 e 02/11, nenhum depois). ~29 dias sem post. instagram/log.json parado em 07/10. Medir: posts/semana no Windsor.
- Supermetrics: TRIAL_EXPIRED de novo (suporte 67695756abe2d9ae). Sem gasto do Ads, sem Search Console: relatório mensal sai sem números de Ads/orgânico.

## 02/12/2026 — rotina diária
- Não tentei update_trigger/fire_trigger (bloqueados em execução agendada; decisão de 01/12 mantida).
- Registrado: Bethina, Arthur e João Cidades suspensos por device_absent desde 01/12 → ordens D-029 a D-034 sem executor até o Mac voltar. Não criei ordens novas na planilha (ninguém para executar).
- Atualizei a referência orgânica do painel (~351 cliques/dia). Medir: Saúde do site da próxima quarta.

## 03/12/2026 — rotina diária
- Sem ação em agentes (mesma restrição). Sem ordens novas na planilha (executores suspensos).
- Evidência nova para oportunidades #3 e #11: em "bateria novo hamburgo entrega" o protótipo Lovable segue 1º e a AWR ocupa 8/10 resultados com 8 URLs em 6 hosts que competem entre si; bateriasgravatai.com.br promete "40 min". Proposta (nível 3, W): escolher /baterias-em/novo-hamburgo/ como canônica e 301 das demais AWR; noindex/despublicar o protótipo. Medir: posição e cliques de /baterias-em/novo-hamburgo/ no Search Console 28 dias depois.

## 05/12/2026 — rotina diária
- **Alerta de teto:** conta 677 com R$ 1.401 em 01–04/12, projeção ≈ R$ 10,9 mil x teto R$ 6.000. Proposto ao William (nível 3, orçamento): limitar a conta a ≤ R$ 170/dia até 31/12, cortando primeiro o Shopping (R$ 117/conv) e preservando a pesquisa POA (R$ 16,83/conv). Medir: gasto acumulado em 15/12 ≤ R$ 3.300 e conversões/dia da pesquisa POA sem queda >20%.
- Catálogo e preços falhou por limite de uso (04/12); não re-acionado (fire_trigger bloqueado). Sem mudança em agentes.

## 06/12/2026 — rotina diária
- Sem dado novo (Supermetrics sem cota). Nenhuma ação em agentes; proposta de limitar a conta 677 a ≤ R$ 170/dia segue pendente do William.

## 07/12/2026 — relatório semanal
- Sem dado novo (Supermetrics TRIAL_EXPIRED na 1ª consulta; Store API via WebFetch = PROVENANCE_REQUIRED). Nenhuma ação em agentes.
- Mantidas as 3 decisões pendentes do William: limitar conta 677 a ≤ R$ 170/dia (Shopping primeiro), desativar o Didier antigo, destravar dados (Supermetrics pago ou Windsor com Ads+SC+GA4). Acrescentada: investigar a Postagem no Instagram (3 disparos/dia, 0 posts em 35 dias).

## 08/12/2026 — rotina diária
- Mac do William voltou: Bethina e Arthur rodaram em 07/12 à noite (SUCCEEDED); João Cidades foi desativado em 08/12 01:35. Ordens D-029 a D-034 voltam a ter executor. Medir: status das ordens na aba "Ordens do Didier" na próxima leitura.
- Sem dado de Ads/SC (Supermetrics TRIAL_EXPIRED). Nenhuma ação em agentes. Decisões pendentes mantidas.

## 09/12/2026 — rotina diária
- Tentativa de acrescentar PROTOCOLO DIDIER ao Placar da meta e corrigir o fato "40 a 50 baterias/dia" → "cerca de 30/dia (out/2026)". Backup commitado; update_trigger recusado pela plataforma (mudança de tarefa agendada exige aprovação do William em turno com mensagem dele). **Conclusão: a autoridade da seção 3 (fire_trigger, update_trigger) não é executável em rodada agendada** — não repetir; passar a preparar a mudança e pedir ao William. Proposta em didier/backups/2026-12-09-placar-da-meta-PROPOSTA.txt. Medir: relatorios/placar-da-meta/ com arquivo após a segunda 14/12.
- Orgânico 7d −6,6% com impressões +2,8% e posição melhor → CTR é o gargalo (0,65% x 0,71%). Prioridade de title/meta nas páginas de maior impressão quando Bethina voltar.

## 10/12/2026 — rotina diária
- Registradas as mudanças que o William fez no Google Ads em 09/12 (fonte: tarefa "Verificação 14 dias", leitura em 24/12). Alerta: orçamentos ≈ R$ 315/dia x teto R$ 6.000/mês → necessário ≈ R$ 130/dia de 10 a 31/12 (estimativa, depende do gasto real de 05–09/12). Proposta ao William: confirmar se o teto de R$ 6.000 vale para dezembro; se valer, baixar Campeãs ou Shopping primeiro (Shopping R$ 117/conv). Medir: gasto acumulado em 15/12 e 24/12.
- Alerta de medição: "Pedido concluído - Site" como conversão principal pode contar em dobro com WhatsApp/ligação e treinar o CPA desejado para pedido de site (que não é venda). Medir: na verificação de 24/12, % das conversões da POA que são "Pedido concluído" e se ligações caíram.
- Sem dado novo (Supermetrics TRIAL_EXPIRED). Nenhuma ação em agentes.

## 11/12/2026 — rotina diária
- **Alerta enviado (PushNotification):** páginas de produto com erro de hospedagem (Catálogo 8/8 + confirmação do Didier ao vivo). Recomendação ao William: testar no celular; se o cliente também vê o erro, acionar a hospedagem e pausar o Shopping (leva direto para /produto/) até voltar. Medir: página de produto 200 com preço no próximo WebFetch; conversões/dia do Ads voltando a ≥ 12.
- Ads 10/12: 4 conv a R$ 67,77 (x R$ 19,26 na média de 7 dias), 1º dia inteiro com CPA desejado R$ 13 na POA. Não recomendar ainda voltar ao teto de CPC (a tarefa de 24/12 já tem a regra de decisão); reler em 12–14/12 com as conversões atrasadas. Se 3 dias seguidos < 8 conv/dia com site no ar, propor subir o CPA desejado para ~R$ 19 (custo real médio de 01–09/12).
- Teto: R$ 3.198 em 10 dias; para R$ 6.000 no mês → ≈ R$ 133/dia. Mantida a proposta de cortar Shopping primeiro.
- Domingo 06/12 com R$ 12,96 de gasto: anúncios quase desligados no domingo. Não propor ligar agora (teto já estourando); registrar para janeiro.
- Sem ação em agentes (mesma restrição).

## 12/12/2026 — rotina diária
- Páginas de produto voltaram (4/5 ao vivo com preço e WhatsApp). Alerta de 11/12 encerrado; aviso enviado. A recomendação de pausar o Shopping por site fora do ar deixa de valer (o corte do Shopping por custo — R$ 117/conv — continua proposto). Medir: conversões/dia de 11–13/12 voltando a ≥ 12 (ler quando houver cota).
- M60GX com 4xx: deixado para o Catálogo e preços (18/12), sem ordem nova.
- Sem dado de Ads (TRIAL_EXPIRED). Nenhuma ação em agentes.

## 13/12/2026 — rotina diária
- **Alerta orgânico:** cliques SC −26,9% (06–12/12 x 29/11–05/12), impressões −12%, CTR 0,71%→0,59%, posição ~6,7→~7,2. Acima do limite de 25%. Pelo prompt, acionaria o SEO local agora; não tentei (fire_trigger negado em rodada agendada, decisão de 09/12). SEO local roda terça 15/12. Pedido ao William: acionar SEO local já ou esperar terça. Medir: cliques/dia de 13–19/12 voltando a ≥ 330.
- Teto Ads: R$ 3.818 em 12 dias; necessário ≤ R$ 115/dia até 31/12. Proposta mantida (cortar Shopping primeiro). Medir: acumulado ≤ R$ 4.400 em 18/12.
- CPA desejado R$ 13 na POA: 10–12/12 a R$ 23,46/conv com 38 conv — inconclusivo (atraso); regra de 11/12 (3 dias < 8 conv/dia com site no ar → propor ~R$ 19) ainda não disparou (10/12=18, 11/12=13, 12/12=7 parcial).
- Sem ação em agentes.

## 14/12/2026 — relatório semanal
- Sem dado novo: cota grátis do Supermetrics consumida antes do Didier (suporte 299e38d677c12afc). Reforça a decisão pendente de desativar o Didier antigo e destravar dados.
- Arthur Estacionária foi pausado pela plataforma (device_absent) em 13/12: ordens do site B ficam sem executor até o Mac voltar. Medir: enabled=true e last_run SUCCEEDED na próxima leitura.
- Mantidas: teto Ads (≤ R$ 115/dia, Shopping primeiro), regra de CPA R$ 13 (3 dias < 8 conv/dia → propor ~R$ 19). Nenhuma ação em agentes.

## 15/12/2026 — rotina diária
- Sem dado de Ads/SC: Supermetrics TRIAL_EXPIRED já na 1ª consulta (suportes 146dfad7eb1022ed, ad74f3fdd7ae18cd). Teto de Ads e queda orgânica seguem sem leitura nova desde 13/12.
- Equipe: SEO local e Radar rodaram hoje (SUCCEEDED, ~12–14 min); Arthur voltou (14/12 23:41 SUCCEEDED, 44 s); nenhuma falha nas 21 tarefas lidas. SEO local não gravou nada no repositório (sem PROTOCOLO DIDIER) → a leitura por página da queda orgânica não chega ao Didier.
- Radar 15/12 reforça a oportunidade 3 (.lovable.app 1º em "bateria automotiva Porto Alegre"). Mantida como decisão do William. Medir: a palavra volta a mostrar awrbaterias.com.br como 1º resultado da AWR no radar de 01/01.
- Instagram: 0 posts em 7 dias (Windsor, 15/12) — 9º dia seguido sem post. Mantido como pendência.
- Nenhuma ação em agentes (restrição de 09/12).

## 16/12/2026 — rotina diária
- **Orgânico −26,4% (09–15/12 x 02–08/12), 2ª semana seguida acima do limite de 25%.** ≈ 243 cliques/dia (era ~351 no fim de nov). Como o SEO local já rodou em 15/12 e não grava a leitura por página, criei a ordem **D-040** para a Bethina (que tem Site Kit) abrir a queda por página/consulta e corrigir títulos/metas na autonomia dela. Medir: linha D-040 preenchida até 23/12 e cliques/dia 16–22/12 ≥ 270 (parar a queda) na Saúde do site de 23/12.
- **D-041** (Bethina): contradições da home/Canoas da Saúde do site. Medir: Saúde do site de 23/12 sem as 6 inconsistências.
- Hipótese registrada (não comprovada): cópias *.lovable.app indexadas (D-024, aberta há 19 dias) disputam as mesmas consultas — Canoas perdeu ~6 posições e a home perdeu metade dos cliques com posição estável. A D-040 pede para conferir.
- Sem dado de Ads (TRIAL_EXPIRED, suporte f22161bffab8e61b). Teto de dezembro sem leitura desde 13/12 (último: R$ 3.818 em 12 dias; precisava ≤ R$ 115/dia).
- Nenhuma ação em agentes (restrição de 09/12).

## 17/12/2026 — rotina diária
- Sem dado de Ads/SC (TRIAL_EXPIRED, suporte cf44ea1d49e0ea5b). Teto de dezembro e queda orgânica sem leitura nova; D-040/D-041 aguardam a Bethina (terça 22/12).
- Arthur Estacionária desativado pela plataforma (device_absent) desde 16/12 21:37. Não reativo (não é falha do agente; depende do Mac do William). Medir: enabled=true e last_run SUCCEEDED na próxima leitura.
- Instagram: 0 posts em 7 dias (11º dia sem post) com 3 disparos/dia da Postagem. Mantido como decisão do William.
- Nenhuma ação em agentes (restrição de 09/12).

## 18/12/2026 — rotina diária
- **D-042** (Bethina, Alta): CTR dos produtos de mais impressão (MA5-D posição 2,9 e CTR 0,20%; HE60DD, Eletran, Z60D), canonical das 8 URLs ?region_id=90000 e nomes x código. Por quê: top 10 de produtos perdeu 30–40% de impressões em 14 dias; ganhar CTR compensa parte sem esperar posição. Medir: CTR 14 dias após a mudança (MA5-D ≥ 1%). Preço duplicado do HS180TE fica para o William (soma à D-025).
- Arthur Estacionária voltou (enabled=true, rodou 17/12 23:11). Ordens do site B (D-032, D-033) voltam a ter executor. Medir: linhas preenchidas até 20/12.
- Sem dado de Ads/SC (TRIAL_EXPIRED, suporte e51c6953484bd92e). Nenhuma ação em agentes (restrição de 09/12).

## 19/12/2026 — rotina diária
- **Alerta de teto:** conta 677 em ≈ R$ 5.156 em 01–19/12 (05–19: R$ 3.754,40; 01–04: R$ 1.401,25), ritmo ≈ R$ 260/dia → ≈ R$ 8,3 mil no mês. Proposta ao William (mantida desde 09/12, agora urgente): para respeitar R$ 6.000, baixar para ≈ R$ 70/dia até 31/12 — cortar primeiro Campeãs (R$ 25,50/conv) e Shopping (R$ 17,51/conv), preservar a POA (R$ 16,39/conv); ou confirmar que dezembro pode passar do teto. Medir: gasto acumulado em 24/12 e 31/12.
- Nenhuma ação em agentes (restrição de 09/12).

## 20/12/2026 — rotina diária
- **Queda de conversões:** 19/12 = 5 conv (−71% x média 12–18/12 de 17,4/dia), custo/conv R$ 49. Quarto dia de 6 abaixo da média. Pela regra, acionaria o Auditor de conversões fora do horário; fire_trigger é recusado em execução agendada → pedido ao William. Medir: Vigia 21/12 confirma ou desfaz (atraso de conversão); Auditor de 24/12 aponta ação parada.
- **Teto:** ≈ R$ 5.404 em 01–19/12; estoura em ≈ 23/12; projeção ≈ R$ 8,1 mil. Proposta mantida (R$ 50/dia até 31/12, cortar Campeãs e Shopping antes da POA, ou aceitar estouro).
- Domingos 06 e 13/12 com R$ 13 e R$ 33 de gasto: confirmado padrão de anúncios quase desligados no domingo. Mantido para janeiro (teto).
- Nenhuma ação em agentes (restrição de 09/12).

## 21/12/2026
- Sem mudanças em agentes (fire/update_trigger bloqueados em rodada agendada). Mantidos os 3 pedidos ao William: (1) conter gasto da conta 677 até 31/12; (2) desativar o Didier antigo; (3) liberar fonte de dados paga ou Ads+SC no Windsor. Medir: gasto de dez ≤ R$ 6.000; 1 só Didier disparando; consultas do Didier sem TRIAL_EXPIRED.

## 22/12/2026
- Sem dado novo (Supermetrics TRIAL_EXPIRED, suporte 776333c2383863c3). Estimativa: teto de R$ 6.000 da conta 677 estoura em 23/12. Mantidos os 3 pedidos ao William: (1) conter gasto da 677 até 31/12; (2) desativar o Didier antigo; (3) liberar fonte de dados. Arthur voltou a rodar (21/12). Nenhuma mudança em agentes.

## 23/12/2026
- Orgânico: 1.681 cliques em 7 dias (−1,5%), primeira semana sem queda >25% desde o início de dezembro; impressões +7% e posição 6,51 (de 7,18), mas CTR caiu para 0,54%. Leitura: o problema agora é CTR, não visibilidade → reforça D-042 (títulos/metas dos produtos de mais impressão). Meta D-040 (≥ 270 cliques/dia) não atingida (≈ 240/dia).
- Bethina e Arthur em espera por device_absent (Mac offline): D-040/41/42 não foram executadas em 22/12. Pedido ao William: deixar o Mac ligado com o app do Claude aberto, ou rodar a Bethina manualmente. Medir: last_fired da Bethina ≥ 23/12 e linhas D-040/41/42 preenchidas.
- Nova divergência de catálogo (Saúde do site): URL "heliar-45ah-h45be" vende Heliar 48Ah H48BE. Não é ordem nova: entra na D-042 (nomes x código). Mudança de URL é nível 3 → só com o William.
- Sem dado de Ads (suporte 98b274d99098d840). Mantidos os 3 pedidos: conter gasto da 677; desativar Didier antigo; liberar fonte de dados.

## 24/12/2026
- Sem dado novo (Supermetrics TRIAL_EXPIRED, suportes 63ef4d6255675f86 / 14e7044a3404b2dc). IG: 0 posts em 7 dias (52 dias sem post).
- Novo: "Produtos do site" parou hoje esperando permissão do William na sessão dela (CSV semanal não sai até ele responder lá).
- Mantidos os 3 pedidos: (1) gasto da 677 — teto provavelmente já passou, decidir se segura até 31/12; (2) desativar o Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL); (3) liberar fonte de dados. Nenhuma mudança em agentes.

## 25/12/2026
- **D-043** (Bethina, Alta; entra na aba "Ordens do Didier" quando o Mac voltar): (a) og:price diferente do preço exibido em Z60D (429 x 399) e MF72LD (1.030 x 969) — Google/redes podem mostrar preço errado; (b) renomear "Bateria Estacionária Moura Solar 12v 162ah 12ms162 Energia" e "Bateria Solar 12v 111ah Moura Estacionária 12ms111 Solarr" no padrão do "Moura Solar 12MS234 (220Ah)", sem mexer em URL/preço. Fonte: Catálogo 25/12. Medir: og:price = preço exibido na próxima auditoria; nomes corrigidos na /loja/.
- Sem dado novo de Ads/SC (suporte ec781b3a4516b36b). IG 0 posts/7d. Mantidos os 3 pedidos: (1) gasto da 677 até 31/12; (2) desativar Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL); (3) liberar fonte de dados. Nenhuma mudança em agentes.

## 26/12/2026
- Sem dado novo (Supermetrics TRIAL_EXPIRED, suporte bb230ff43198242a; Windsor só Instagram). IG 0 posts/7d. Bethina/Arthur em device_absent. Mantidos os 3 pedidos: (1) gasto da 677 até 31/12; (2) desativar Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL); (3) liberar fonte de dados. Nenhuma mudança em agentes.

## 28/12/2026 (segunda, semanal)
- Sem dado novo (Supermetrics TRIAL_EXPIRED, suporte 1b171036ee3ce162; Windsor só Instagram, 0 posts/7d). Semana 20–26/12 orgânico +3% (1.739 cliques). Bethina/Arthur em device_absent. Mantidos os 3 pedidos: (1) gasto da 677 até 31/12; (2) desativar Didier antigo; (3) liberar fonte de dados. Nenhuma mudança em agentes.

## 29/12/2026
- Sem dado novo (Supermetrics TRIAL_EXPIRED, suporte 20bf763a33727f5d; Windsor só Instagram, 0 posts/7d). Arthur reativado e rodou 1 min em 28/12; SEO local rodou hoje (19 min). Mantidos os 3 pedidos: (1) gasto da 677 até 31/12; (2) desativar Didier antigo; (3) liberar fonte de dados. Nenhuma mudança em agentes.

## 30/12/2026
- Sem dado de Ads/SC (Supermetrics TRIAL_EXPIRED, suporte 7606ef9915346efa). IG voltou: 1 post em 29/12 (Campo Bom). Novo agente Comercial (resgate de orçamentos no WhatsApp) sob coordenação; medir: retomadas aprovadas/semana.
- Achado: prompt da Bethina tem 3 fatos desatualizados (telefone de Alvorada/Viamão, Pix 3% em domicílio, tema via Lovable). Não alterado (tarefa do Mac do William; update_trigger bloqueado em rodada agendada) → pedido ao William. Risco: Bethina publicar desconto/telefone errado no site.
- Taxa de R$ 90 de 31/12 a 03/01 (fonte: prompt do Comercial): Postagem IG e páginas não devem anunciar "entrega grátis" nesses dias. Mantidos pedidos: gasto da 677; desativar Didier antigo; fonte de dados.

## 31/12/2026
- Sem dado de Ads/SC (TRIAL_EXPIRED, suporte 8c7a8426b69049b1). IG: 3 posts em 7 dias; Reel de cadeira de rodas teve o maior alcance (171 x 68 e 105) → sugerir mais Reels de nicho (cadeira, estacionária, moto) à pauta de segunda. Medir: alcance médio por formato em 7 dias.
- "Produtos do site" bloqueada esperando permissão pela 2ª quinta → pedido ao William (responder na sessão dela ou trocar a permissão da tarefa). Medir: CSV produtos-awr-2027-01-07 entregue.
- Gasto de dezembro da 677 fecha sem leitura; o mensal de 01/01 sai sem Ads se o Supermetrics não voltar. Mantidos pedidos: fonte de dados; desativar Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL); corrigir 3 fatos no prompt da Bethina.

## 01/01/2027 (mensal de dezembro)
- Dezembro fecha sem leitura de gasto (última: ≈ R$ 5.404 em 01–19/12; teto provavelmente estourado, não confirmado) e sem conversões de 20–31/12. Supermetrics TRIAL_EXPIRED (suporte 2eff1c3db500e624); Windsor só Instagram.
- Orgânico: ≈351 → ≈248 cliques/dia no mês com posição melhor (6,89 → 6,51) → gargalo é CTR (0,71% → 0,54%). Prioridade de janeiro: D-042/D-043 (titles/metas e og:price dos produtos de mais impressão). Medir: CTR do site ≥ 0,70% em 7 dias até 31/01.
- Ordens novas na planilha (rev. 99): D-043 (registrada hoje, criada em 25/12) e D-044 (/marca/ "a partir de R$ 425/379" abaixo do menor preço real — Radar 01/01). Dono: Bethina.
- IG: 4 posts em dezembro, todos em 29–31/12; Reel cadeira de rodas 211 de alcance (maior). Mantido: sugerir Reels de nicho à pauta de segunda.
- Mantidos os 3 pedidos ao William: (1) fonte de dados; (2) desativar Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL), que rodou de novo hoje; (3) corrigir 3 fatos no prompt da Bethina + deixar o Mac ligado (Bethina/Arthur/Comercial dependem dele). Nenhuma mudança em agentes.
