# Relatório de Entrega — Missão Chapéu Preto vs. Chapéu Azul

## Identificação

- **Nome completo:** Felipe Paes de Lima
- **Trilha escolhida (marque com `x`):** `[ ]` Trilha 1 (Offline)  |  `[x]` Trilha 2 (Docker Local)  |  `[ ]` Trilha 3 (Docker + CI)
- **Link da execução verde no GitHub Actions** *(preencher apenas na Trilha 3; nas Trilhas 1 e 2, mantenha `N/A`)*: N/A

---

## 1. Rodada 1 — O Vazamento Silencioso (Logs & Privacidade)

1. **O que você observou no Loki ao executar o Ataque 1 antes da correção?**
   No channel app, cpf e api_token expostos, causando exposição de dados sensíveis.

2. **Qual alteração foi aplicada em `observability/otel-collector-config.yaml`?**
   O processor transform/scrub_pii estava definido, mas não constava nos processadores da pipeline de logs, resultando no não mascaramento de dados sensíveis. A alteração aplica transform/scrub_pii a lista de processadores da pipeline de logs, resultando no correto mascaramento.

3. **Após a correção, o `trace_id` e o canal de auditoria (`channel="audit"`) permaneceram preservados?**
   Sim, o channel audit continua vinculado pelo trace_id após o mascaramento dos dados sensíveis

4. **Qual risco regulatório (LGPD / PCI-DSS Req. 10) essa correção evitou?**
   A correção evitou a exposição indevida do CPF (dado pessoal), e do api_token em logs operacionais, reduzindo o risco de acesso não autorizado, uso indevido da credencial e descumprimetno da LGPD. Além do mascaramento, a trilha de auditoria foi mantida íntegra, estável e rastreável, em linha com o PCI_DSS Req. 10.

---

## 2. Rodada 2 — O Pulo do Portão (Tracing Distribuído & Alerta Imediato)

1. **Consulta TraceQL com prova negativa usada no Tempo para isolar o deploy sem SAST:**
   ```traceql
   { name = "security.sast_scan" } !~ { resource.service.name = "esteira-cicd" && name = "deploy.production" }
   ```

2. **`trace_id` infrator localizado na execução do Ataque 2:**
   f69a3b8ae0c38ebb85bb5ac9127fbd1e

3. **Quais valores foram corrigidos em `observability/alert-rules.yml` e por que alertas de compliance usam `for: 0m`?**
   Corrigimos expr de `> 50` para `> 0`. Alertas de compliance usam `for: 0m` pois o evento não precisa de determinada durabilidade ou constância, a mera ocorrência de um descumprimento de complicance deve gerar o alerta.

---

## 3. Rodada 3 — O Artefato Sem Etiqueta de Origem (Supply Chain & SBOM)

1. **Qual alteração foi aplicada em `politicas/sbom_policy.rego` e qual mensagem apareceu ao repetir o Ataque 3?**
   Alteramos a constante `require_sbom` para `true`, enforçando a aplicação da política. Podemos verificar os spans de sbom_check com ausência do arquivo sbom com a seguinte consulta `{span:name="supplychain.sbom_check" && span.sbom.present=false}`.

2. **Por que exigir um SBOM ("tabela nutricional" do software) antes do deploy reduz riscos na cadeia de suprimentos?**
   Mantemos o registro da composição do artefato produzido, o que possibilita consultar e agir rapidamente em caso de algum comprometimento de segurança em alguma dependência de nosso projeto. Permitir o deploy sem SBOM seria como permitir um produto sem rótulo.

---

## 4. Tabela de Mapeamento Regulatório e Dossiê

| Controle Técnico Implementado | Norma / Regulação Associada | Evidência Gerada na Sua Entrega |
| :--- | :--- | :--- |
| Mascaramento de CPF e chave de API no Collector | LGPD e PCI-DSS Req. 10 | No Loki, CPF e `api_token` aparecem como `***` nos logs do canal `app`, enquanto o `trace_id` e o canal `audit` continuam preservados. |
| Detecção de pulo de etapa (`!~`) e alerta imediato (`for: 0m`) | Resolução CMN 4.893 e ISO/IEC 27001 | O dossiê registra esse controle como ativo. A consulta TraceQL ajuda a encontrar o deploy que pulou o SAST, e o alerta foi configurado para disparar sem espera (`for: 0m`). |
| Bloqueio automático de artefato sem SBOM em Rego v1 | Supply Chain / CMN 4.893 / ISO/IEC 27001 | Ao tentar publicar sem SBOM, a política bloqueou o deploy e mostrou a mensagem de rejeição. O dossiê registra o controle como ativo. |
| Consolidação em `dist/dossie_compliance.json` + `dist/MANIFEST.sha256` | Cadeia de Custódia e Auditoria Contínua | O dossiê mostra os três controles como conformes, e o manifesto registra os hashes SHA-256 dos arquivos para ajudar a verificar se foram alterados. |

---

## 5. Checklist Final Antes de Enviar o `.zip`

- `[x]` `observability/otel-collector-config.yaml` corrigido
- `[x]` `observability/alert-rules.yml` corrigido
- `[x]` `politicas/sbom_policy.rego` corrigido
- `[x]` `dist/dossie_compliance.json` e `dist/MANIFEST.sha256` gerados por `python politicas/gerar_dossie.py`
- `[x]` `python selfcheck.py --trilha <1|2|3>` executado com sucesso e `resumo_entrega.txt` incluído
