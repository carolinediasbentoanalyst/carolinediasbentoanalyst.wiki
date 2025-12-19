## 🎯 Objetivo
Checklist rápido para **identificar, diagnosticar e resolver incidentes em Linux** em ambiente de produção, com comandos essenciais e diferenças básicas entre distribuições.

> ✅ Regra de ouro: **confirme a distro** antes de executar comandos que mexem com serviços, rede e pacotes.

---

## 🧭 0) Contexto mínimo (coletar em 1–2 min)
- [ ] Hostname / IP
- [ ] Ambiente (Prod/Homolog)
- [ ] Sintoma (ex.: “sem SSH”, “lento”, “disco cheio”, “serviço caiu”)
- [ ] Escopo (um host / vários / segmento)
- [ ] Quando começou? Houve mudança recente? (deploy, patch, rede, reboot)

---

## 🧾 1) Identificar a distribuição e versões
- [ ] Distro e versão:
  - `cat /etc/os-release`
- [ ] Kernel:
  - `uname -a`
- [ ] Uptime (reinício recente?):
  - `uptime`
  - `who -b` *(último boot)*

---

## ❤️ 2) Saúde rápida do sistema (CPU/RAM/DISCO/LOAD)
### CPU / Load / Processos
- [ ] `top` ou `htop`
- [ ] `uptime` (load average)
- [ ] Ver processos mais pesados:
  - `ps aux --sort=-%cpu | head`
  - `ps aux --sort=-%mem | head`

### Memória / Swap
- [ ] `free -h`
- [ ] `vmstat 1 5` *(visão rápida de pressão de CPU/mem)*

### Disco / Partições
- [ ] `df -h`
- [ ] Identificar o que mais ocupa:
  - `du -xh /var | sort -h | tail -20`
  - `du -sh /* 2>/dev/null | sort -h`

### I/O (lento mesmo com CPU baixa)
- [ ] `iostat -x 1 5` *(pacote sysstat)*
- [ ] `dmesg -T | tail -200` *(erros de disco, I/O, filesystem)*

---

## 🧯 3) Incidente “Host down” / Sem acesso (SSH/Rede)
### Rede básica
- [ ] Interfaces e IP:
  - `ip a`
  - `ip r`
- [ ] Gateway responde?
  - `ping -c 4 <gateway>`
- [ ] DNS:
  - `cat /etc/resolv.conf`
  - `nslookup google.com` ou `dig google.com`
- [ ] Rota:
  - `traceroute google.com` *(instalar se necessário)*
  - `mtr -rw google.com` *(excelente p/ perda/latência)*

### Portas e serviços
- [ ] Porta SSH escutando?
  - `ss -tulnp | grep :22`
- [ ] Firewall local bloqueando?
  - Debian/Ubuntu (UFW): `sudo ufw status`
  - RHEL/Fedora: `sudo firewall-cmd --list-all`

> Se a rede está ok mas o SSH não: foque em **serviço, portas e autenticação**.

---

## 🧩 4) Logs: onde olhar primeiro (rápido e certeiro)
### Systemd / Journal (padrão em distros modernas)
- [ ] Ver erros críticos do boot atual:
  - `journalctl -p 0..3 -b`
- [ ] Últimas mensagens em tempo real:
  - `journalctl -f`
- [ ] Logs de um serviço específico:
  - `journalctl -u <servico> --since "2 hours ago"`

### Logs clássicos por distro (quando existirem)
- Debian/Ubuntu:
  - `/var/log/syslog`
  - `/var/log/auth.log`
- RHEL/Fedora/Red Hat:
  - `/var/log/messages`
  - `/var/log/secure`

### Filtro rápido de falhas
- [ ] `journalctl --since "24 hours ago" | grep -Ei "error|fail|critical|panic|denied"`

---

## 🧱 5) Serviços (systemd) — verificar, corrigir, validar
- [ ] Status:
  - `systemctl status <servico> --no-pager`
- [ ] Logs do serviço:
  - `journalctl -u <servico> -b --no-pager | tail -200`
- [ ] Reiniciar (com cautela):
  - `sudo systemctl restart <servico>`
- [ ] Recarregar config (quando aplicável):
  - `sudo systemctl reload <servico>`
- [ ] Habilitar no boot:
  - `sudo systemctl enable <servico>`

### Problemas comuns e o que checar
- [ ] **Porta em uso**:
  - `ss -tulnp | grep :<porta>`
- [ ] **Config inválida**:
  - validar arquivo do serviço (ex.: `nginx -t`, `apachectl configtest`)
- [ ] **Permissão / dono**:
  - `ls -l`, `id`, `groups`
- [ ] **Dependência**:
  - mensagens no `journalctl -u <servico>`

---

## 🔐 6) Permissões e segurança (SELinux/AppArmor)
### Permissões clássicas
- [ ] `ls -l <arquivo>`
