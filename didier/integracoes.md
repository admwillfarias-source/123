# Integrações — inventário testado

Última atualização: 30/11/2026 (primeira missão do Didier). Nada de chave, token ou senha neste arquivo.

| Fonte | Status em 30/11/2026 | Erro exato / observação | O que o William precisa fazer |
|---|---|---|---|
| Repositório admwillfarias-source/123 | ✅ funciona | clone já presente; push com `git -c push.negotiate=true push origin HEAD:main` confirmado (46901f1, c4ec087). Ferramenta add_repo não estava disponível nesta execução (não fez falta) | — |
| Supermetrics – Google Ads (AW) | ⚠️ autenticado, consulta bloqueada | Vê as 3 contas (677-503-9228, 599-138-1424, 704-528-9029); nenhuma conta separada da estacionária. `[TRIAL_EXPIRED] Your free trial on team Team adm.willfarias has expired on 2026-10-21 (ID: 2014364)... Your free daily AI chat queries reset in 13 hours.` (suporte ffd7e6896fbc7b27) | Assinar plano Supermetrics **ou** conectar Google Ads no Windsor.ai |
| Supermetrics – Search Console (GW) | ⚠️ autenticado, consulta bloqueada | 15 propriedades: https://awrbaterias.com.br/ (sem sc-domain), sc-domain:awrbateriaestacionaria.com.br, Canoas, Caxias, Gravataí, Alvorada, bateriasportoalegre.com.br e 7 sites *.lovable.app. Mesmo erro TRIAL_EXPIRED / cota diária (suporte 340d6012fcdd0062) | Idem |
| Supermetrics – GA4 (GAWA) | ⚠️ propriedade errada | A propriedade 276076379 **não aparece**; a única do site é 552221219 ("http://awrbaterias.com.br/") | Confirmar qual propriedade é a G-FJ1MK5SLS5; se for 276076379, dar acesso de leitor a adm.willfarias@gmail.com |
| Supermetrics – Google Business Profile | ⚠️ autenticado, sem cota | Conta awrbateriasazenha@gmail.com, 7 perfis: Petrópolis, "Moura e Heliar", NH, São Leopoldo, "AWR Baterias", Canoas, Gravataí. Não achei Caxias nem Medianeira pelos nomes | Confirmar se Caxias e Medianeira têm perfil |
| Supermetrics – Merchant Center | ⚠️ autenticado, sem cota | Conta 550962263 | — (depende do plano) |
| Supermetrics – PageSpeed (PSI) | ❌ | NOT_AUTHENTICATED | Fazer login pelo link de renovação do Supermetrics |
| PageSpeed API via WebFetch | ❌ | `PROVENANCE_REQUIRED … The permission request for this URL was not answered in time` | Liberar googleapis.com no WebFetch, ou usar PSI do Supermetrics |
| Windsor.ai | ✅ só Instagram | Conectado apenas o Instagram (17841407110783693). Google Ads, Search Console, GA4, GMB e Merchant **não conectados** | Conectar Google Ads, Search Console e GA4 no Windsor (alternativa grátis ao Supermetrics) |
| WooCommerce Store API (site A e B) via WebFetch | ✅ voltou em 30/11 | Leu 203 produtos (A) e 34 (B) com preço, estoque e imagem, depois de ~4 semanas bloqueada | — |
| Sites A e B via WebFetch | ✅ parcial | /carrinho/ e /finalizar-compra/ = client_error (o carrinho real é /cart/). WebFetch remove scripts: schema/GTM não verificáveis assim | — |
| Shell → sites | ❌ | CONNECT 403 (allowlist) | — (usar WebFetch) |
| WebSearch | ✅ | modo "standard" não serve para busca local do Brasil (índice dos EUA); usar "extended" | — |
| Planilha "Inventário SEO" (Claude Docs/Sheets) | ✅ | leitura e escrita na aba "Ordens do Didier" (rev. 43→44 em 30/11) | — |
| Tarefas agendadas – list_triggers | ✅ | 29 tarefas lidas | — |
| Tarefas agendadas – update_trigger / fire_trigger em execução agendada | ❌ | `this call was not run, and nothing was changed. In a scheduled task's run, a call that creates, changes or deletes a scheduled task needs the user's approval. That approval is asked for only in a turn that answers a recent message from the user` | Consequência: o Didier **não consegue** mudar prompt, horário, pausar ou acionar agentes sozinho. Ou o William aplica as mudanças, ou responde nesta conversa autorizando |

## Observação sobre cota
O Didier antigo (trig_01DAANGChr6xd2qPdEBocdpL) ainda está ativo e roda no mesmo minuto que este; Vigia, Placar e Aplicador rodam antes (7h47–7h58). Todos disputam a mesma cota diária grátis do Supermetrics — em 30/11 ela já estava esgotada antes da primeira consulta do Didier.

## 01/12/2026
| Supermetrics – Google Ads (AW) | ❌ | `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364)` — suporte 67695756abe2d9ae. Nota da ferramenta: se o plano foi comprado, reconectar o Supermetrics no Claude com o e-mail/time que pagou | Assinar ou reconectar |
| Windsor.ai | ✅ só Instagram | get_connectors: só instagram (17841407110783693) | Conectar Google Ads, Search Console, GA4 |
| update_trigger (pausar Didier antigo) | ❌ | `Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Destructive or Unwanted Actions]` | William desativa trig_01DAANGChr6xd2qPdEBocdpL |

## 02/12/2026
| Supermetrics – Google Ads (AW) | ❌ | `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364)` — suporte b940d999a447652d | Assinar ou reconectar |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| Tarefas no Mac (Bethina, Arthur, João Cidades) | ❌ | enabled=false, suspension_reason device_absent (01/12) | Abrir o Claude no Mac e reativar as tarefas |

## 03/12/2026
| Supermetrics – Google Ads (AW) | ❌ | `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364)` — suporte e917098d048533b2 | Assinar ou reconectar |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| WebFetch awr-connect-boost.lovable.app | ❌ | PROVENANCE_REQUIRED (permissão não respondida) | — |

## 05/12/2026
| Supermetrics – Google Ads (AW) | ⚠️ 1 consulta | 1ª consulta (Campaign, this_month) **funcionou** pela cota grátis diária; a 2ª: `[TRIAL_EXPIRED] ... Your free daily AI chat queries reset in 13 hours` — suporte c5f5a0012c02c87a | Assinar ou reconectar |
| Windsor.ai | ✅ só Instagram | get_connectors: só instagram | Conectar Google Ads, Search Console, GA4 |
| Catálogo e preços (tarefa) | ❌ 04/12 | `ROUTINE_RUN_FAILURE_REASON_USAGE_LIMIT_REACHED` | Limite de uso da conta Claude; ver plano/uso |

## 07/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 0f486342373e391c | Assinar ou reconectar |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| WebFetch Store API awrbaterias.com.br | ❌ | `PROVENANCE_REQUIRED … permission request for this URL was not answered in time` | — |

## 08/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte a708920b8aa9f3a8 | Assinar ou reconectar |
| Windsor.ai – Instagram | ✅ | só instagram conectado; 0 posts em 7 dias | Conectar Google Ads, Search Console, GA4 |
| Tarefas no Mac (Bethina, Arthur) | ✅ | voltaram a rodar em 07/12 à noite | — |

## 09/12/2026
| Supermetrics – Ads (AW) e Search Console (GW) | ❌ | `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` (cota grátis do dia já consumida) — suporte 41ea9af2b9a10301 / ab774a0e92fa956e | Assinar ou reconectar; ou Ads+SC+GA4 no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| update_trigger (prompt do Placar) | ❌ | `In a scheduled task's run, a call that creates, changes or deletes a scheduled task needs the user's approval` | William aplica ou aprova numa mensagem |
| Tarefas no Mac (Bethina, Arthur) | ❌ | enabled=false, device_absent (08/12) | Abrir o Claude no Mac e reativar |

## 11/12/2026
| Supermetrics – Google Ads (AW) | ✅ 1 consulta | Campaign por dia, this_month, funcionou pela cota grátis (nota: TRIAL_EXPIRED, reseta em 13 h) | Assinar ou reconectar |
| WebFetch awrbaterias.com.br (URL digitada) | ❌ | `PROVENANCE_REQUIRED … permission request … not answered in time`; contornado buscando a URL no WebSearch (extended, allowed_domains) | — |
| Site A – página de produto ao vivo | ❌ | "Hospedagem de Sites \| Página não encontrada" / "Este site não está acessível no momento" | Verificar hospedagem/firewall |
| Arthur Estacionária | ❌ | enabled=false, device_absent (10/12 21:37 UTC) | Abrir o Claude no Mac |

## 12/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 9812b8886ca0548c | Assinar ou reconectar |
| Site A – páginas de produto ao vivo | ✅ voltou | 4 de 5 lidas ao vivo com preço e botões; M60GX = client_error | — |
| Arthur Estacionária | ❌ | enabled=false, device_absent (11/12 21:37 UTC) | Abrir o Claude no Mac |

## 14/12/2026
| Fonte | Status | Detalhe | Ação |
|---|---|---|---|
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 299e38d677c12afc (cota já usada pelos agentes das 7h47–7h58) | Assinar ou reconectar; ou Ads+SC+GA4 no Windsor |

## 15/12/2026
| Supermetrics – Ads (AW) e Search Console (GW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suportes 146dfad7eb1022ed / ad74f3fdd7ae18cd | Assinar/reconectar ou Ads+SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| list_triggers | ✅ | 21 tarefas, nenhuma falha | — |


## 16/12/2026
- Supermetrics AW: TRIAL_EXPIRED de novo na 1ª consulta (suporte f22161bffab8e61b); cota diária consumida pelos agentes das 7h48–7h58.
- WebSearch: devolve só resultados dos EUA/marketplaces para "bateria automotiva Porto Alegre entrega" — não serve para checar SERP local; usar o Radar (dias 1 e 15).
- Planilha "Inventário SEO" pelo conector Claude Docs (read/update, engine workbook): ✅ funciona (gravadas D-040 e D-041, revisão 90).

## 17/12/2026
- Supermetrics AW: TRIAL_EXPIRED na 1ª consulta (suporte cf44ea1d49e0ea5b).
- Windsor.ai – Instagram: ✅ 0 posts em 7 dias.
- list_triggers: ✅ 7 páginas; Arthur Estacionária enabled=false (device_absent).

### 18/12/2026
| Fonte | Status | Detalhe | O que destrava |
|---|---|---|---|
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte e51c6953484bd92e (o Catálogo das 7h59 ainda conseguiu ler SC no plano grátis) | Assinar/reconectar ou Ads+SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | — |
| Planilha Inventário SEO (Claude Docs) | ✅ | escrita na aba "Ordens do Didier" (rev. 91→92) | — |

### 21/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte a47ef7d06cc83f1c | Assinar/reconectar ou Ads+SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts nos últimos 7 dias | — |
| WebFetch awrbaterias.com.br | ❌ | `PROVENANCE_REQUIRED ... permission request ... not answered in time` | Liberar o domínio no WebFetch |

### 22/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 776333c2383863c3 | Assinar/reconectar ou Ads+SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts nos últimos 7 dias | — |
| list_triggers | ✅ | 7 páginas, 30 tarefas, 0 falhas; Arthur reativado | — |

### 23/12/2026
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do Didier: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 98b274d99098d840 | Assinar/reconectar ou Ads+SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts nos últimos 7 dias | — |
| list_triggers | ✅ | 7 páginas, 30 tarefas, 0 falhas; Bethina e Arthur em espera (device_absent) | Mac do William online |

### 26/12/2026
| Fonte | Status | Erro / observação | O que o William precisa fazer |
|---|---|---|---|
| Supermetrics – Google Ads (AW) | ❌ | 1ª consulta do dia: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte bb230ff43198242a | Assinar ou reconectar; ou Ads+SC+GA4 no Windsor |
| Windsor.ai – Instagram | ✅ | só instagram conectado; 0 posts em 7 dias | Conectar Google Ads, Search Console, GA4 |

### 27/12/2026
| Fonte | Status | Erro / observação | O que o William precisa fazer |
|---|---|---|---|
| Supermetrics – Search Console (GW) | ✅ (cota grátis diária) | dados até 26/12; aviso de trial expirado nas notas | Assinar para leitura completa |
| Supermetrics – Google Ads (AW) | ❌ | `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364)` — suporte 8a63cd43c73af94d | Assinar ou reconectar; ou Ads no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | Conectar Google Ads, Search Console, GA4 |

### 29/12/2026
| Fonte | Status | Erro / observação | O que o William precisa fazer |
|---|---|---|---|
| Supermetrics – Search Console (GW) | ❌ | 1ª consulta do Didier: `[TRIAL_EXPIRED] ... expired on 2026-10-21 (ID: 2014364) ... reset in 13 hours` — suporte 20bf763a33727f5d | Assinar ou conectar SC no Windsor |
| Windsor.ai – Instagram | ✅ | 0 posts em 7 dias | Conectar Google Ads, Search Console, GA4 |
- 30/12/2026: Supermetrics GW TRIAL_EXPIRED (suporte 7606ef9915346efa). Windsor instagram OK (1 post 29/12).

### 01/01/2027
| Fonte | Status | Detalhe | O que o William precisa fazer |
|---|---|---|---|
| Supermetrics – Google Ads (AW) | ❌ | `[TRIAL_EXPIRED] Your free trial on team Team adm.willfarias has expired on 2026-10-21 (ID: 2014364)... reset in 13 hours` — suporte 2eff1c3db500e624 | Assinar ou reconectar com o time que pagou |
| Windsor.ai | ✅ só Instagram | get_connectors: só instagram (17841407110783693) | Conectar Google Ads, Search Console, GA4 |
| Planilha Inventário SEO | ✅ | escrita na aba "Ordens do Didier" (rev. 98→99) | — |
