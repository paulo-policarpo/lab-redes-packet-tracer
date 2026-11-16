# O que ainda falta

Já coletado: IPs, pool DHCP, registros DNS, rotas, `running-config` dos 4 equipamentos, RIP, os 3 PCs em DHCP, ping, tracert, testes HTTP, tabelas MAC e prints em `img/`.

## Opcional

- **Mapa de portas do Switch0:** gere tráfego (ping de cada servidor e PC para o gateway) e rode `show mac address-table` em seguida, para as entradas aparecerem.
- **Router3:** `show ip protocols`, para comparar com o do Router1.
- **`nslookup`:** dentro do modo interativo, digite `www.abc.com.br` e `www.xyz.com.br`, e salve o print como `img/04-dns.png`.

## Para fechar o repositório

- `topologia/lab.pkt` (salve o arquivo do Packet Tracer e copie para a pasta).
- Seção "Dificuldades e aprendizados" do README.
