# 🔥 Incidente — Servidor fora do ar (Host Down)
## ✅ Objetivo
Este runbook guia o diagnóstico e a resolução de incidentes em que um **servidor fica indisponível** (sem ping, sem SSH/RDP, serviço crítico inacessível).

---

## 🧩 Sintoma
- ❌ Aplicação fora do ar / erro 5xx / timeouts
- ❌ Monitoramento aponta **Host Down** (Zabbix/ICMP)
- ❌ Sem acesso por **SSH / RDP**
- ❌ Ping sem resposta (ou intermitente)

---

## 🎯 Impacto
- Indisponibilidade de sistemas e/ou serviços
- Perda de acesso remoto e gestão do host
- Possível impacto em rede, storage, virtualização ou energia

---

## 🧠 Contexto mínimo (coletar rapidamente)
> Anote o máximo possível para acelerar a triagem.

- **Hostname / IP**
- **Local (DC / Rack / VLAN / Site)**
- **Ambiente:** produção / homologação
- **Serviço(s) afetado(s)**
- **Horário do início** (quando começou)
- **Alterações recentes?** (deploy, patch, mudança de rede, reboot, troca de cabo)

---

## 🚦 Fluxo rápido (triagem em 3 minutos)
1. ✅ O problema é **apenas 1 servidor** ou **vários**?
2. ✅ O monitoramento indica **ICMP down** ou apenas **serviço específico down**?
3. ✅ Teste **dois pontos de origem** (sua máquina + jump host / outro servidor na mesma rede).
4. ✅ Verifique se existe **manutenção programada** ou mudança recente (rede/VM/host físico).

---

## 🧪 Diagnóstico passo a passo

### 1) Confirmar se é rede ou host
**De onde você está:**
- `ping <ip>`
- `traceroute <ip>` (Linux/macOS) / `tracert <ip>` (Windows)
- `nslookup <hostname>` (ou `dig <hostname>`) → confirma DNS
- Teste portas:
  - Linux: `nc -vz <ip> 22` (SSH) / `nc -vz <ip> 3389` (RDP)
  - Windows: `Test-NetConnection <ip> -Port 22` / `-Port 3389`

**Interpretação rápida:**
- ✅ **DNS falha** → possível problema de nome/registro, não do host
- ✅ **Ping ok, SSH/RDP não** → host vivo, serviço de acesso ou firewall pode ter falhado
- ❌ **Sem ping e sem rota** → pode ser rede (VLAN, gateway, switch, firewall) ou host desligado

---

### 2) Verificar se o problema é geral (rede/switch/site)
Faça testes de controle:
- Ping no **gateway** da VLAN do servidor: `ping <gateway>`
- Ping em **outro servidor da mesma VLAN/sub-rede**
- Se tiver NetBox/documentação: conferir **VLAN, rack, switch, porta**

**Se vários hosts caíram no mesmo segmento:**
- Priorize rede: switch uplink, VLAN, ACL, firewall, roteamento, link do site.

---

### 3) Confirmar status em monitoramento (Zabbix/Grafana)
No Zabbix:
- Verifique **último check** do host
- Veja se há **flapping** (indo e voltando)
- Cheque **ICMP ping** vs **Agent** vs **Serviços**
- Veja eventos correlatos no mesmo horário (ex.: “Switch down”, “Link down”, “DNS down”)

📌 Se possível, adicione evidência:
- print do evento + horário + item que falhou primeiro

---

### 4) Se for VM: checar Virtualização
Se o servidor for virtualizado (VMware/Proxmox/Hyper-V):
- A VM está **powered on**?
- Está com **CPU 100%**, **RAM saturada** ou **disco cheio**?
- Há alertas no host de virtualização? (storage, snapshot, datastore cheio)
- A NIC virtual está conectada? VLAN correta?

Ações comuns:
- Remover/ajustar **snapshot** antigo
- Liberar espaço em datastore
- Reiniciar VM (apenas conforme janela/impacto)

---

### 5) Se for físico: checar energia, link e console
- Verificar se há **luz no switch** na porta (link)
- Verificar **iDRAC/iLO/IPMI** (se houver) e console remoto
- Checar se houve:
  - Falha de energia (PDU/UPS)
  - Cabo desconectado/porta errada
  - NIC com falha

---

## 🛠️ Possíveis causas e correções

### 🌐 Causa: Problema de rede (sem rota / VLAN errada / switch)
**Sinais:**
- Vários hosts down
- Gateway inacessível
- Traceroute para antes do destino

**Ações:**
- Validar VLAN/porta em switch
- Validar rota/ACL/firewall
- Verificar uplinks e trunk
- Reverter mudança recente (se aplicável)

---

### 🧠 Causa: Host travado / recursos esgotados
**Sinais:**
- Ping intermitente / alto RTT
- Portas fechadas, mas rota ok
- Alertas prévios de CPU/RAM/DISCO

**Ações:**
- Acesso por console (VM/IPMI)
- Liberar disco / matar processo travado
- Reiniciar serviços (SSH/RDP) quando possível
- Reiniciar host (se necessário e aprovado)

---

### 🔒 Causa: Firewall/ACL bloqueando
**Sinais:**
- Ping ok, portas específicas não
- Mudança recente em regras

**Ações:**
- Confirmar políticas e logs do firewall
- Liberar portas necessárias (22/3389/serviço)
- Validar NAT (se aplicável)

---

### 🧾 Causa: DNS/Resolução de nome
**Sinais:**
- Host acessível por IP, mas não por nome
- Registros inconsistentes

**Ações:**
- Corrigir registros DNS (A/PTR)
- Validar cache e TTL
- Validar apontamentos em sistemas dependentes

---

## ✅ Critérios para encerramento
Antes de encerrar o incidente:
- ✅ Host responde `ping` (ou check equivalente)
- ✅ SSH/RDP acessível (se aplicável)
- ✅ Serviço crítico validado (HTTP, DB, app)
- ✅ Monitoramento normalizado (sem alertas)
- ✅ Causa raiz registrada (mesmo que parcial)
- ✅ Ação preventiva sugerida (quando aplicável)

---

## 🧾 Registro do incidente (copiar e preencher)
- **Data/Hora:**
- **Host/IP:**
- **Ambiente:**
- **Serviço impactado:**
- **Sintoma:**
- **Causa raiz:**
- **Ação corretiva:**
- **Ação preventiva:**
- **Evidências (prints/logs):**
- **Tempo total (MTTR):**

---

## 🔁 Pós-incidente (recomendado)
- Criar/ajustar alertas (Zabbix)
- Implementar baseline (CPU/RAM/DISCO/latência)
- Documentar no NetBox:
  - rack/porta/VLAN/IP
- Criar checklist específico do cenário ocorrido

---

## 🔗 Relacionados (sugestão de próximas páginas)
- Checklist — Troubleshooting inicial
- Guia — Diagnóstico de rede (MTU/DNS/rota/perda)
- Runbook — Serviço caiu mas host está vivo
- Guia — Disco cheio em Linux / Windows
