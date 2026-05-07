# MedRecord — Análise de Custos GCP e Pontos de Melhoria

**Período analisado:** 01/05/2026 – 07/05/2026 (7 dias)  
**Status atual:** Custos zerados por créditos GCP ("Outras economias"). Análise feita sobre o custo bruto real para preparar a operação pós-créditos.

---

## Resumo Executivo

| Serviço | Custo bruto semanal (R$) | Estimativa mensal (R$) |
|---|---|---|
| Compute Engine — E2 Core (São Paulo) | 14,79 | ~64,08 |
| Cloud SQL — PostgreSQL Micro (São Paulo) | 13,46 | ~58,29 |
| Compute Engine — E2 RAM (São Paulo) | 7,93 | ~34,33 |
| Networking — Network Intelligence Center | 5,24 | ~22,70 |
| Cloud SQL — Standard Storage (São Paulo) | 2,92 | ~12,65 |
| Compute Engine — PD Storage (São Paulo) | 1,38 | ~5,98 |
| Cloud Build — E2 CPU + RAM | 0,56 | ~2,42 |
| Cloud Run — CPU Tier 2 + outros | 0,03 | ~0,13 |
| Cloud Storage — US Multi-region | 0,01 | ~0,04 |
| Cloud SQL — Backups | 0,01 | ~0,04 |
| **TOTAL** | **~46,33** | **~200,66** |

> Tráfego observado: **1.630 requisições na semana** — volume muito baixo, indicando projeto em fase inicial.

---

## Pontos de Melhoria (por impacto de custo)

---

### 1. Network Intelligence Center — Desativar (Economia: ~R$22/mês)

**Problema:** Três recursos do Network Intelligence Center estão ativos e respondem por ~11% do custo total:
- Network Analyzer: R$1,92/semana
- Internet → Google Cloud Performance Monitor: R$1,40/semana
- Topology + GC Performance Monitor: R$1,92/semana

**Por quê é desnecessário agora:** O NIC é uma ferramenta de diagnóstico avançado de rede, útil em ambientes complexos com múltiplas VPCs, VPNs e interconexões. Para um projeto com 1.630 req/semana, esse custo não agrega valor operacional proporcional.

**Ação:** Acesse *Network Intelligence Center → Configurações* e desative os monitores não utilizados.

**Economia estimada: R$22,70/mês**

---

### 2. Compute Engine VM — Migrar para Cloud Run (Economia: ~R$98/mês)

**Problema:** Existe uma VM E2 rodando 24/7 em São Paulo (Core: R$14,79 + RAM: R$7,93 = R$22,72/semana), além de 4 GB de disco persistente (R$1,38/semana). O projeto já usa Cloud Run — manter uma VM paralela duplica a infraestrutura sem necessidade clara.

**Contexto:** Com apenas 1.630 requisições/semana, workloads stateless se beneficiam muito do modelo serverless (paga apenas pelo tempo de execução).

**Ações recomendadas:**
1. Identificar o que está rodando na VM (worker, proxy, job agendado?)
2. Migrar para **Cloud Run Jobs** (tasks pontuais) ou **Cloud Run Services** (HTTP)
3. Usar **Cloud Scheduler** (já ativo no projeto, com 7 jobs) para acionar os jobs
4. Deletar a VM e o disco persistente após migração

**Economia estimada: R$98,41/mês**

---

### 3. Cloud SQL — Otimizar instância PostgreSQL (Economia: ~R$35–58/mês)

**Problema:** A instância `db-f1-micro` (PostgreSQL, Zonal, São Paulo) custa R$13,46/semana (~R$58/mês). Para o volume atual de tráfego isso representa o segundo maior custo individual.

**Opções em ordem de esforço:**

| Opção | Economia | Esforço |
|---|---|---|
| **a) Parar instância fora do horário comercial** via Cloud Scheduler | ~R$35/mês | Baixo |
| **b) Migrar para Neon.tech** (PostgreSQL serverless, free tier generoso) | ~R$58/mês | Médio |
| **c) Migrar para AlloyDB Omni** no Cloud Run | ~R$40/mês | Alto |

**Recomendação imediata (opção a):** Configure um Cloud Scheduler para parar a instância às 22h e reiniciar às 7h em dias úteis. Reduz o uptime de 168h para ~65h/semana.

**Economia estimada: R$35–58/mês**

---

### 4. Cloud Storage — Mover para região São Paulo (Economia marginal + latência)

**Problema:** O bucket de armazenamento está configurado como `US Multi-region` enquanto a aplicação roda em São Paulo. Isso gera latência desnecessária e um custo ligeiramente maior por operações cross-region.

**Ação:** Criar bucket na região `southamerica-east1` (São Paulo) e migrar os dados (0,08 GiB atualmente).

**Benefício principal:** Redução de latência para leitura/escrita. Economia financeira pequena no volume atual (<R$0,10/mês), mas o padrão correto evita custos maiores conforme o projeto cresce.

---

### 5. Cloud Run — Usar CPU Tier 1 (Economia marginal)

**Problema:** O Cloud Run está usando `CPU Tier 2` para billing baseado em requests. O Tier 1 é mais barato para workloads com requests de curta duração.

**Condição para aplicar:** Verificar se a instância aguarda mais de 15 segundos entre requests. Se sim, manter Tier 2. Se não, mudar para Tier 1.

**Ação:** No serviço Cloud Run → Editar → Billing → selecionar `CPU is only allocated during request processing` com Tier 1.

**Economia estimada: R$0,10–0,50/mês** (insignificante agora, mas cresce com o tráfego)

---

### 6. Cloud Build — Habilitar Cache de Docker Layer (Economia: ~R$1/mês)

**Problema:** O Cloud Build usa 50 minutos de CPU/RAM por semana (~R$0,56/semana). Imagens sendo rebuilt do zero a cada pipeline.

**Ação:** Adicionar `--cache-from` no Dockerfile e configurar o Cloud Build para usar o Artifact Registry como cache de layers.

```yaml
# cloudbuild.yaml
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - build
      - --cache-from
      - southamerica-east1-docker.pkg.dev/$PROJECT_ID/medrecord/app:latest
      - -t
      - southamerica-east1-docker.pkg.dev/$PROJECT_ID/medrecord/app:latest
      - .
```

**Economia estimada: ~R$1/mês**

---

### 7. Cloud SQL — Política de Retenção de Backups

**Problema:** Backups automáticos estão ativos (0,01 GiB/semana, custo mínimo). Sem uma política definida, backups podem acumular ao longo do tempo.

**Ação:** Definir retenção máxima de 7 backups automáticos e 0 backups point-in-time recovery (PITR) para desenvolvimento. Em produção, avaliar PITR apenas se RTO/RPO exigirem.

```bash
gcloud sql instances patch INSTANCE_NAME \
  --backup-retention-count=7 \
  --no-enable-point-in-time-recovery
```

---

## Resumo de Economia Potencial

| Melhoria | Economia/mês | Complexidade |
|---|---|---|
| Desativar Network Intelligence Center | R$22,70 | Muito baixa |
| Migrar VM para Cloud Run | R$98,41 | Média |
| Otimizar Cloud SQL (stop fora horário) | R$35,00 | Baixa |
| Cloud Storage para São Paulo | < R$0,10 | Baixa |
| Cloud Run Tier 1 | R$0,50 | Muito baixa |
| Cloud Build com cache | R$1,00 | Baixa |
| **Total potencial** | **~R$157/mês** | — |

> Com essas melhorias, o custo mensal estimado cai de **R$200** para **~R$43/mês** (principalmente Cloud SQL residual e Cloud Run).

---

## Priorização Sugerida

```
Semana 1: Desativar Network Intelligence Center          → R$22/mês livre imediato
Semana 1: Schedule de stop/start do Cloud SQL            → R$35/mês livre
Semana 2: Investigar e migrar VM para Cloud Run Jobs     → R$98/mês livre
Semana 3: Cache no Cloud Build + Cloud Storage regiões   → qualidade e R$1/mês
```
