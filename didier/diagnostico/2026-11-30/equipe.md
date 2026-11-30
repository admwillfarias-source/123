# Censo da equipe de agentes AWR — 30/11/2026

Fonte: `list_triggers` (6 páginas, seguindo next_cursor até has_more=false). **29 tarefas agendadas** no total: 18 ativas e 11 desativadas.
Horários em UTC (São Paulo = UTC−3). "Sem registro" significa que o `last_run` não veio no retorno, mesmo com `last_fired_at` preenchido.
Nenhuma tarefa está com `ended_reason`. `failure_reason` aparece como UNSPECIFIED em todas as que têm last_run, ou seja, não há falha registrada.

## Tabela

| # | ID | Nome | Ativa | suspension_reason | Cron (SP) | Próxima execução | Última execução (status / disparo) | Dispositivo | O que faz (1 linha) | Tipo |
|---|----|------|-------|-------------------|-----------|------------------|-----------------------------------|-------------|---------------------|------|
| 1 | trig_01X3eYtpUDbsiwMZgvbuQpxX | Didier — Diretor de Marketing e Crescimento (atual, criada em 29/11) | sim | — | 53 8 * * * | 01/12 11:53 | PENDING (esta sessão) / 30/11 11:53 | não | Coordena os agentes, faz a rotina diária e semanal, cuida da memória no repo e ajusta prompts | escrita (repo, prompts, ordens) |
| 2 | trig_01DAANGChr6xd2qPdEBocdpL | Didier — Diretor de Marketing e Crescimento (ANTIGA, criada em 25/11) | **sim** | — | 53 8 * * * | 01/12 11:53 | sem registro / 30/11 11:53 | não | Versão antiga do Didier (GTM-5JTRM2L, sem regra de 35 min por cidade) | escrita |
| 3 | trig_01KGGg3STNPgahTzqzB43EJh | Bethina Seo – CRO e SEO do site (terças) | sim | — | 23 15 * * 2 | 01/12 18:23 | SUCCEEDED / 29/11 00:12 | não vinculada, mas o prompt depende do navegador do Mac do William | CRO e SEO do awrbaterias.com.br; publica páginas e o tema sozinha, com backup | **escrita/publicação** |
| 4 | trig_01MSbyyq4wb5QLDELQYCRYkd | Sucatinha – Auditoria mensal da sucata Roadmaster (dia 10) | sim | — | 41 7 10 * * | 10/12 10:41 | **nunca rodou** | não | Auditoria da conta de sucata da Roadmaster: banco do artifact, arquivos e rascunho no Gmail (não envia) | escrita (DB/arquivos/rascunho) |
| 5 | trig_01BL2iGn3MCqRFacyhYvmtkx | Arthur Estacionária – SEO do awrbateriaestacionaria.com.br (diário) | **não** | **device_absent** | 37 18 * * * | (30/11 21:37) | SUCCEEDED / 28/11 18:30 | prompt depende do navegador do Mac | SEO executor do site B; publica e executa as "Ordens do Didier" | **escrita/publicação** |
| 6 | trig_011vE1bUUii8tp3VCRa2iMjG | João Texto – Relatório do mês | não | — | 17 9 1 * * | (01/12 12:17) | **nunca rodou** | não | Relatório mensal de SEO em doc | leitura |
| 7 | trig_01EVcBmEpXaFPQUCB1dQ8Rn5 | João Texto – Saúde do catálogo (quartas) | não | — | 52 8 * * 3 | (02/12 11:52) | SUCCEEDED / 25/11 17:44 | prompt depende do navegador do Mac | Checa a saúde do catálogo WooCommerce | leitura |
| 8 | trig_01Ts8XjCCWiTq1vXrNWwGhab | João Texto – Resultado da otimização (segundas) | não | — | 47 8 * * 1 | (30/11 11:47) | **nunca rodou** | não | Search Console dos produtos otimizados | leitura |
| 9 | trig_01MzTRS1bDLnbrF3WfQBYnf9 | João Texto – Blog (6 por mês) | não | — | 38 17 1,6,11,16,21,26 * * | (01/12 20:38) | SUCCEEDED / 27/11 17:50 | prompt depende do navegador do Mac | Artigo salvo como rascunho no WP | escrita (rascunho) |
| 10 | trig_014dYgJMKmCgNeYbGUXSxtCh | João Texto – Páginas de categoria (1 por dia) | não | — | 23 21 * * * | (30/11 00:23) | SUCCEEDED / 29/11 00:23 | prompt depende do navegador do Mac | Texto de categoria; aplica só com o "ok" do William | escrita |
| 11 | trig_01QVJLDSZKqGzjsqnZDdgfxw | João Texto – Páginas das 16 cidades | não | **device_absent** | 43 19 * * * | (30/11 22:43) | SUCCEEDED / 29/11 00:55 | prompt depende do navegador do Mac | Rascunhos das páginas de cidade | escrita (rascunho) |
| 12 | trig_01Wvk3jA3kSyJutZNHUsQ7So | Otimização de produtos AWR: lote 9 de 10 | não | — | run_once 25/11 12:37 | — | **nunca rodou** | **SIM: MacBook Air de William** (sessão persistente) | Otimiza o lote 9 dos produtos via wc/v3 batch | escrita |
| 13 | trig_0164MmKZ82Qkwz2LkzCnqV8n | Otimização de produtos AWR: lote 2 de 10 | não | — | run_once 25/11 12:37 | — | SUCCEEDED (só o aviso entregue, 30 ms) / 25/11 17:30 | **SIM: MacBook Air de William** | Lote 2 da otimização de produtos | escrita |
| 14 | trig_01UMguHBKvdWnKFHNAorsnav | Postagem no Instagram (Canva + site) | sim | — | 55 6,11,20 * * * | 30/11 14:55 | sem registro / 30/11 09:55 | não | Gera a arte no Canva e publica 1 post por execução sem revisão | **publicação** |
| 15 | trig_01NuEGcyoEgKfrmfbmjyyX2E | Postagem no Instagram (antiga, sem Canva) | não (correto) | — | 55 6,11,20 * * * | — | SUCCEEDED / 07/10 23:55 | não | Versão antiga da postagem | publicação |
| 16 | trig_01R7rqAsur5ddTZgSVEBGAyS | Produtos do site | sim | — | 45 8 * * 4 | 03/12 11:45 | SUCCEEDED / 26/11 11:46 | não | CSV de importação WooCommerce (não grava no site) | leitura |
| 17 | trig_01Wgy7DeZtesZYqm87MyPCce | Aplicador de negativações | sim | — | 52 8 * * 1 | 07/12 11:52 | SUCCEEDED / 30/11 11:53 | não | Monta lote de negativas e só aplica com aprovação do William | escrita com aprovação |
| 18 | trig_01Dj7WgXfqh6vxJBtVGViY4L | Alerta de frio | sim | — | 47 16 * * * | 30/11 19:47 | SUCCEEDED / 29/11 19:47 | não | Previsão do tempo → alerta de frio ou calor | leitura |
| 19 | trig_01TZGbyzzMgziCVtTWQh71hQ | Frotas e empresas | sim | — | 59 8 * * 3 | 02/12 11:59 | SUCCEEDED / 25/11 11:59 | não | 20 empresas B2B por semana com abordagem pronta | leitura |
| 20 | trig_01L83Rrw28c79XKc8WrCerAn | Anúncios novos | sim | — | 46 7 8,22 * * | 08/12 10:46 | SUCCEEDED / 22/11 10:46 | não | Textos de RSA para o William colar | leitura |
| 21 | trig_01N6tsELQvHAQ87JuTGqAkAL | Redator de páginas | **não** (desativada em 29/11 12:06) | — | 58 9 * * 2 | (01/12 12:58) | SUCCEEDED / 24/11 12:58 | não | 2 páginas prontas por semana (não publica) | leitura |
| 22 | trig_01McsiGJzXuYB6i1XdVr76jV | Catálogo e preços | sim | — | 59 7 * * 5 | 04/12 10:59 | SUCCEEDED / 27/11 10:59 | não | Auditoria do catálogo e dos preços | leitura |
| 23 | trig_018WS5h2seG5cATupVYmyhya | Auditor de conversões | sim | — | 55 7 * * 4 | 03/12 10:55 | SUCCEEDED / 26/11 10:55 | não | Confiabilidade das conversões e das tags | leitura |
| 24 | trig_01Sk4J91mPb3aabaCHqiTzYz | Radar de concorrência | sim | — | 55 7 1,15 * * | 01/12 10:55 | SUCCEEDED / 15/11 10:55 | não | Preços e anúncios dos concorrentes; grava concorrencia/historico.json | leitura (+ histórico no repo) |
| 25 | trig_01FE7M5rXTUMca2uwqYa5ZBm | Saúde do site | sim | — | 48 7 * * 3 | 02/12 10:48 | SUCCEEDED / 25/11 10:49 | não | Core Web Vitals e checagem funcional; grava saude/historico.json | leitura (+ histórico no repo) |
| 26 | trig_01CmKg6BN9jmBx1tteQ1VwGN | SEO local | sim | — | 51 7 * * 2 | 01/12 10:51 | SUCCEEDED / 24/11 10:51 | não | Páginas de cidade e Search Console | leitura |
| 27 | trig_01EfwWGW96wvmJLfCB7VEuao | Placar da meta | sim | — | 47 7 * * 1 | 07/12 10:47 | SUCCEEDED / 30/11 10:48 | não | Contatos e custos contra a meta | leitura |
| 28 | trig_01Y898MQdvpmKev1svG966hJ | Conteúdo para Instagram | sim | — | 53 7 * * 1 | 07/12 10:53 | sem registro / 30/11 10:53 | não | Pautas semanais do Instagram (não publica) | leitura |
| 29 | trig_01VMkdHRqWbVU34GbYHGXHw5 | Vigia de Google Ads | sim | — | 58 7 * * * | 01/12 10:58 | sem registro / 30/11 10:58 | não | Desempenho e gasto diário da conta 677-503-9228 | leitura |

## Alertas

1. **Didier duplicado (crítico).** A tarefa ANTIGA trig_01DAANGChr6xd2qPdEBocdpL continua **ativa** e dispara no mesmo horário da nova (8h53, todos os dias); as duas dispararam hoje às 11:53 UTC. O prompt novo determina que a antiga fique desativada. A versão antiga usa o GTM errado (GTM-5JTRM2L) e regras de prazo desatualizadas, e também pode alterar prompts de agentes. Resultado: dois Didiers trabalhando em paralelo, com risco de alterações em dobro no repo e nos prompts. Recomendação: o William deve desativá-la (eu não alterei, por estar fora do escopo).
2. **Suspensas por device_absent:** Arthur Estacionária (trig_01BL2iGn3MCqRFacyhYvmtkx), que o Didier considera parte ativa da equipe, e João Texto – 16 cidades (trig_01QVJLDSZKqGzjsqnZDdgfxw). As duas foram desativadas pelo sistema porque o computador do William não estava disponível. O Arthur deveria estar ativo: o William precisa ligar o Mac ou reativar a tarefa em um momento em que o Mac esteja conectado.
3. **Dependem do Mac sem estar vinculadas ao dispositivo:** Bethina Seo e as tarefas do João Texto usam o "navegador integrado do Mac do William", mas não têm bound_device. Se rodarem na nuvem, vão parar em "navegador desconectado". A Bethina roda amanhã, terça 01/12, às 15h23.
4. **Desativada que talvez devesse estar ativa:** Redator de páginas (trig_01N6tsELQvHAQ87JuTGqAkAL), desativada em 29/11 às 12:06 junto com as tarefas do João Texto, embora o prompt do Didier ainda a liste como membro da equipe ("terça: duas páginas prontas por semana"). É preciso confirmar com o William se foi intencional (talvez substituída pela Bethina).
5. **Nunca rodaram:** Sucatinha (primeira execução prevista para 10/12, o que é normal); João Texto – Relatório do mês e João Texto – Resultado da otimização (estão desativadas); Otimização lote 9 de 10 (run_once de 25/11 que nunca disparou, desativada; a sequência de lotes parece ter parado).
6. **Sem registro de last_run apesar de terem disparado hoje:** Vigia de Google Ads (10:58), Conteúdo para Instagram (10:53), Postagem no Instagram (09:55) e Didier antigo (11:53). Não é falha confirmada, mas não há status de conclusão para conferir. Vale olhar as sessões.
7. **Falhas (FAILED):** nenhuma tarefa tem last_run FAILED. As tarefas com status registrado estão todas como SUCCEEDED, exceto a do Didier atual, que está PENDING porque é esta execução.
8. **Texto "PROTOCOLO DIDIER" já presente:** só nos dois prompts do próprio Didier (novo e antigo), onde o bloco é definido. Nenhum agente subordinado tinha o protocolo até esta execução.
9. **Inconsistências de prompt para corrigir depois (pelo rito):** o Auditor de conversões ainda cita GTM-5JTRM2L como o container instalado; o Placar da meta usa "40 a 50 baterias/dia", enquanto o Didier usa "cerca de 30/dia (out/2026)"; o Vigia diz que o atendimento vai "das 6h30 às 22h" (plantão), enquanto o horário oficial é 8h–18h (dom 10h–18h).
10. **Corretas como estão:** "Postagem no Instagram (antiga, sem Canva)" continua desativada, como deve.

## Tarefa 2 — PROTOCOLO DIDIER no Placar da meta (trig_01EfwWGW96wvmJLfCB7VEuao)

Pré-condições: a tarefa existe, não tem bound_device (folders_state NONE) e o prompt não continha "PROTOCOLO DIDIER". Pré-condições OK.

1. **Backup: OK.** O prompt atual completo (3.739 caracteres) foi salvo em `didier/backups/2026-11-30-placar-da-meta.txt`. Commit **c4ec087614398ff4304e11fcc34f2f73cfab0caa** ("Didier: backup do prompt do Placar da meta antes do protocolo"), autor Didier <didier@awr>. O push para origin/main foi confirmado (46901f1..c4ec087) e origin/main = c4ec087.
2. **Novo texto montado:** 3.739 + 2 + 407 = **4.148 caracteres**, com o tamanho conferido por script. O texto está no scratchpad, em `novo_placar.txt`.
3. **update_trigger: NÃO EXECUTADO.** Erro exato: "update_trigger: this call was not run, and nothing was changed. In a scheduled task's run, a call that creates, changes or deletes a scheduled task needs the user's approval. That approval is asked for only in a turn that answers a recent message from the user and nothing else, and this is not such a turn." O prompt do Placar segue **inalterado** (3.739 caracteres, sem o protocolo), então não houve restauração a fazer.
4. **Para concluir:** o William pode aplicar a mudança onde gerencia as tarefas agendadas (o texto pronto está em novo_placar.txt, que é o backup + "\n\n" + o bloco) ou pedir a alteração em uma mensagem própria numa conversa. A mesma restrição vale para qualquer update_trigger, fire_trigger ou pausa que o Didier tente fazer em execução agendada.
