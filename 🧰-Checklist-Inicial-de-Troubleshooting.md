# 🧰 Checklist Inicial de Troubleshooting

## 🎯 Objetivo
Este checklist deve ser usado nos **primeiros minutos de um incidente**, para coletar informações essenciais, reduzir o tempo de diagnóstico (**MTTR**) e evitar retrabalho.

---

## ⏱️ Primeiros 5 minutos (triagem rápida)
- [ ] Qual é o **serviço impactado**?
- [ ] O problema afeta **um host ou vários**?
- [ ] Ambiente: **Produção / Homologação / Teste**
- [ ] O impacto é **total ou parcial**?
- [ ] Desde quando o problema ocorre?
- [ ] Houve **mudança recente**? (deploy, patch, rede, reboot)

---

## 🌐 Conectividade básica
- [ ] Ping no host afetado
- [ ] Ping no **gateway** da rede
- [ ] Teste a partir de **outro ponto** (outro servidor / jump host)
- [ ] Verifique **DNS** (`nslookup`, `dig`)
- [ ] Teste portas do serviço (ex.: 22, 80, 443, 3389)

---

## 🖥️ Host ou Serviço?
- [ ] Host responde ping?
- [ ] SSH/RDP acessível?
- [ ] Serviço está ativo?
  - Linux: `systemctl status <serviço>`
  - Windows: Services / PowerShell
- [ ] Recursos normais? (CPU, RAM, disco)

---

## 📈 Monitoramento
- [ ] Alerta no Zabbix indica **host** ou **serviço**?
- [ ] Existem alertas correlatos no mesmo horário?
- [ ] Histórico mostra **flapping**?
- [ ] Métricas recentes (CPU, memória, latência)

---

## 🌐 Rede & Firewall
- [ ] Rota até o destino está correta?
- [ ] VLAN correta?
- [ ] Firewall bloqueando porta?
- [ ] NAT envolvido?
- [ ] Perda de pacotes ou latência alta?

---

## 🧠 Logs (rápido)
- [ ] Linux: `journalctl -xe`
- [ ] Linux: `/var/log/syslog` ou `/var/log/messages`
- [ ] Windows: **Event Viewer**
- [ ] Logs do serviço afetado
- [ ] Logs de firewall (se aplicável)

---

## 🧪 Virtualização (se aplicável)
- [ ] VM ligada?
- [ ] Snapshot antigo?
- [ ] Disco do datastore cheio?
- [ ] NIC conectada / VLAN correta?
- [ ] Host de virtualização com alertas?

---

## 🔒 Segurança (verificação rápida)
- [ ] Bloqueio por firewall?
- [ ] IP bloqueado?
- [ ] Credenciais expiradas?
- [ ] Certificado vencido?
- [ ] Tentativas excessivas de login?

---

## 📝 Registro mínimo do incidente
- [ ] Host / Serviço
- [ ] IP / Ambiente
- [ ] Sintoma
- [ ] Impacto
- [ ] Ação tomada
- [ ] Horário início / resolução

---

## ✅ Antes de escalar
- [ ] Testou de **outro ponto de rede**
- [ ] Validou **DNS, rota e firewall**
- [ ] Conferiu **monitoramento**
- [ ] Checou **logs básicos**
- [ ] Registrou o que já foi feito

---

## 🧾 Pós-incidente (não esquecer)
- [ ] Causa raiz identificada?
- [ ] Alerta precisa ser ajustado?
- [ ] Documentação precisa ser atualizada?
- [ ] Item no NetBox atualizado?
- [ ] Checklist específico precisa ser criado?

---

⬅️ [Voltar para página inicial](../wiki/📚-Wiki-—-Troubleshooting-de-Infraestrutura)

⚡ *“Checklist reduz pânico e acelera a solução.”*
