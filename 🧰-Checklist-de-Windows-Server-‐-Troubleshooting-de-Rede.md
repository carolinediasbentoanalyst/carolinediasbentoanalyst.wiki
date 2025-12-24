## ✅ Checklist Rápido – Troubleshooting de Rede 

Checklist para incidentes de rede deve sempre do mais simples ao mais complexo.

### 1. Identificação Inicial

 Qual serviço está afetado?
 Impacto: parcial ou total?
 Usuários afetados: um, grupo ou todos?
 Desde quando ocorre o problema?

### 2. Configuração de Rede

 Verificar IP, máscara, gateway e DNS
 Validar se não há IP APIPA (169.254.x.x)

`ipconfig /all`

### 3. Conectividade Básica

 Ping para o gateway
 Ping para IP público confiável
 Ping para host interno
 Ping para destino afetado

`ping <gateway>`
`ping 8.8.8.8`
`ping <destino>`

### 4. Teste de MTU

 Executar ping com fragmentação
 Ajustar tamanho conforme resultado

`ping -f -l 1472 8.8.8.8`

###5. Análise de Rota e Latência

 Executar MTR para destino afetado (mín. 5 min)
 Executar MTR comparativo (8.8.8.8 ou 1.1.1.1)
 Analisar perda e latência por salto

### 6. Testes de Porta / Serviço

 Testar porta do serviço afetado
 Testar IP interno
 Testar IP público confiável

`tcping <destino> <porta>`

ou
Powershell

`Test-NetConnection -ComputerName <destino> -Port <porta>`

### 7. Diagnóstico DNS

 Testar resolução DNS
 Limpar cache DNS (se necessário)

`nslookup www.google.com`
`ipconfig /flushdns`

### 8. Placa de Rede

 Verificar status da NIC
 Validar velocidade do link
 Conferir versão do driver

`Get-NetAdapter | Select Name, Status, DriverInformation, LinkSpeed`

### 9. Firewall

 Verificar status dos perfis
 Desativar temporariamente (apenas para teste)
 Reativar após validação

`netsh advfirewall show allprofiles`

### 10. Conclusão

Assim que tiver identificado o problema, ter aplicado uma solução eficaz e validado através de testes, deve-se documentar todo o procedimento para posteriores consultas. 