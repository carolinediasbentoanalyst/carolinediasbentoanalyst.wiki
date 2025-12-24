## Visão Geral

A Falha de DNS (Domain Name System) ocorre quando um sistema não consegue converter um nome de domínio (ex.: www.exemplo.com) em um endereço IP válido. Como o DNS é fundamental para a comunicação na internet e em redes corporativas, qualquer falha pode resultar em indisponibilidade total ou parcial de serviços.

### 2. Impacto da Falha de DNS

❌ Sites ou aplicações inacessíveis
❌ APIs não respondem
❌ Falha na comunicação entre serviços internos
❌ Aumento de chamados de suporte
❌ Interrupção de serviços críticos de negócio

### 3. Sintomas Comuns

Mensagens de erro no navegador:

_“Servidor DNS não encontrado”_
_“DNS_PROBE_FINISHED_NXDOMAIN”_

Lentidão excessiva para carregar páginas
Falha ao acessar domínios específicos
Serviços funcionam por IP, mas não por nome
Erros intermitentes (funciona às vezes)

### 4. Principais Causas
**4.1 Problemas de Configuração**

DNS primário/secundário incorretos
Registros A, AAAA, CNAME ou MX inválidos
Erros de sintaxe em zonas DNS
TTL mal configurado

**4.2 Problemas de Infraestrutura**

Servidor DNS fora do ar
Falha de rede entre cliente e DNS
Firewall bloqueando porta 53 (UDP/TCP)
Problemas de balanceamento ou replicação

**4.3 Problemas Externos**

DNS do provedor indisponível
Problemas em servidores autoritativos
Ataques DDoS contra servidores DNS

**4.4 Cache Corrompido**

Cache DNS local desatualizado
Propagação incompleta de registros
Resolução inconsistente entre localidades

Para tanto esses problemas, tanto em Linux e Windows, deve ser realizado troubleshooting para identificar de fato onde está a falha.

***
## Procedimentos de Diagnóstico
No link abaixo, você pode seguir uma documentação também de minha auditoria que ensino como realizar um troubleshooting em linux. 
Infelizmente, perdi acesso à essa conta, então todas as demais atualizações serão por aqui.
Link: https://github.com/carolinebento-networks/troubleshooting/wiki/%F0%9F%93%98Linux
