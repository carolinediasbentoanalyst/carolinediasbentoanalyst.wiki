
## 🎯 Objetivo
Este checklist serve como **guia rápido de troubleshooting de rede**, cobrindo as **Camadas 1 a 4 do modelo OSI**, para identificar e resolver problemas de conectividade, desempenho e bloqueios de comunicação.

Utilize este documento **nos primeiros minutos do incidente**, antes de avançar para troubleshooting de aplicação.

---

## 🧭 Abordagem Sistemática
Antes de aprofundar, responda rapidamente:

- [ ] Qual é o **sintoma principal**?
- [ ] Quantos usuários/hosts são afetados?
- [ ] O problema é **local, segmentado ou global**?
- [ ] Houve **mudança recente**? (rede, firewall, VLAN, patch, link)

---

## 🔌 Camada 1 — Física (L1)
**Verifica se há sinal físico e conectividade básica.**

### Sintomas comuns
- ❌ Sem link
- ❌ Interface down
- ❌ Host totalmente inacessível
- ❌ Quedas intermitentes

### Checklist
- [ ] Equipamento ligado?
- [ ] Cabos conectados corretamente?
- [ ] LEDs da porta acesos (switch/roteador)?
- [ ] Testar outro cabo
- [ ] Testar outra porta do switch
- [ ] Verificar PDU / UPS (ambiente físico)
- [ ] Interface habilitada (admin up)?

---

## 🔁 Camada 2 — Enlace (L2)
**Verifica comunicação dentro da mesma rede/VLAN.**

### Sintomas comuns
- ❌ Sem comunicação na mesma VLAN
- ❌ Conectividade intermitente
- ❌ Loops de rede
- ❌ VLAN incorreta

### Checklist
- [ ] VLAN correta configurada?
- [ ] Porta em modo correto (access / trunk)?
- [ ] Tag VLAN correta (se trunk)?
- [ ] Tabela MAC aprendendo corretamente?
- [ ] Verificar ARP (`arp -a`)
- [ ] STP ativo e sem bloqueios indevidos?
- [ ] Não há loop físico?

---

## 🌐 Camada 3 — Rede (L3)
**Verifica roteamento e comunicação entre redes.**

### Sintomas comuns
- ❌ Não acessa outras redes
- ❌ Ping falha fora da VLAN
- ❌ Perda de pacotes
- ❌ Rota incorreta

### Checklist
- [ ] IP correto configurado?
- [ ] Máscara correta?
- [ ] Gateway correto?
- [ ] Ping no gateway funciona?
- [ ] Ping em outra rede funciona?
- [ ] `traceroute / tracert` mostra rota esperada?
- [ ] Tabela de rotas correta?
- [ ] NAT configurado corretamente (se aplicável)?

---

## 🚪 Camada 4 — Transporte (L4)
**Verifica comunicação por portas e políticas.**

### Sintomas comuns
- ❌ Serviço inacessível
- ❌ Timeout de conexão
- ❌ Porta específica bloqueada

### Checklist
- [ ] Porta do serviço está correta?
- [ ] Firewall liberando a porta?
- [ ] ACL permitindo tráfego?
- [ ] Teste de porta:
  - Linux: `nc -vz <ip> <porta>`
  - Windows: `Test-NetConnection <ip> -Port <porta>`
- [ ] `netstat / ss` mostra serviço escutando?
- [ ] Não há rate-limit ou IPS bloqueando?

---

## 🧪 Ferramentas Essenciais
- `ping` — conectividade básica
- `traceroute / tracert` — caminho do tráfego
- `ip a / ifconfig / ipconfig` — configuração IP
- `arp -a` — resolução ARP
- `netstat / ss` — portas e conexões
- `tcpdump / Wireshark` — análise de tráfego
- `nmap` — escaneamento de portas
- Logs de firewall e switch

---

## 🚦 Fluxo de Decisão Rápido
1. O equipamento liga?  
   ➜ **Não** → verificar energia / cabos (L1)

2. Há link físico?  
   ➜ **Não** → cabo / porta / NIC (L1)

3. IP está correto?  
   ➜ **Não** → DHCP / configuração manual (L3)

4. Ping no gateway funciona?  
   ➜ **Não** → VLAN / switch / roteador (L2/L3)

5. Ping externo por IP funciona?  
   ➜ **Não** → rota / NAT / ISP (L3)

6. Porta do serviço responde?  
   ➜ **Não** → firewall / ACL (L4)

---

## 📝 Registro mínimo
- [ ] Host / IP
- [ ] VLAN / Gateway
- [ ] Camada afetada (L1–L4)
- [ ] Causa raiz
- [ ] Ação corretiva
- [ ] Ação preventiva

---

## 📌 Boas Práticas
- Sempre comece do **L1 para o L4**
- Teste **uma hipótese por vez**
- Documente tudo o que foi testado
- Utilize monitoramento (Zabbix, Grafana)
- Atualize documentação e NetBox após correções

---

⬅️ [Voltar para Home](../wiki/📚-Wiki-—-Troubleshooting-de-Infraestrutura)

⚡ *“Troubleshooting eficiente começa pela camada certa.”*
