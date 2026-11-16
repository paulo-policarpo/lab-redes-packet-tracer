# Testes

Para cada teste: comando, resultado esperado, resultado obtido e print em `img/`.

## 1. DHCP

- **Como:** no PC, Desktop > IP Configuration > DHCP.
- **Esperado:** IP entre `192.168.80.1` e `192.168.80.200`, gateway `192.168.80.254`, DNS `192.168.80.202`.
- **Resultado:**

| PC | IP recebido | Gateway | DNS |
|---|---|---|---|
| PC0 | 192.168.80.1 | 192.168.80.254 | 192.168.80.202 |
| PC1 | 192.168.80.3 | 192.168.80.254 | 192.168.80.202 |
| PC2 | 192.168.80.4 | 192.168.80.254 | 192.168.80.202 |

  ✅ PC1 e PC2 começaram com IP estático e foram migrados para DHCP ("DHCP request successful").

![DHCP PC0](../img/01-dhcp-pc0.png)
![DHCP PC1](../img/01-dhcp-pc1.png)
![DHCP PC2](../img/01-dhcp-pc2.png)

## 2. Conectividade com o gateway

- **Comando:** `ping 192.168.80.254`
- **Resultado (PC0):** ✅ 4 enviados, 4 recebidos, 0% de perda, **TTL=255**.
- **Por que TTL=255:** roteadores Cisco começam o TTL em 255, enquanto os PCs do Packet Tracer começam em 128.

![Ping gateway](../img/02-ping-gateway.png)

## 3. Comunicação entre as LANs

- **Comando:** `ping 192.168.81.203` e `tracert 192.168.81.203`
- **Esperado:** respostas; o `tracert` mostra `192.168.80.254` e `192.168.254.2` como saltos.
- **Resultado (PC0):**
  - ✅ `ping 192.168.81.203`: 4 enviados, 4 recebidos, 0% de perda, média de 17 ms, **TTL=126**.
  - ✅ `tracert www.xyz.com.br`: 3 saltos (`192.168.80.254`, `192.168.254.2`, `192.168.81.203`).
  - Para comparação, `ping 192.168.80.203` (mesma LAN) volta com **TTL=128** e `tracert www.abc.com.br` tem 1 salto.
- **Por que TTL=126:** o TTL começa em 128 e cada roteador no caminho subtrai 1. Dois roteadores (Router1 e Router3) resultam em 126.

![Ping e tracert](../img/03-ping-tracert.png)

## 4. DNS

- **Comando:** `nslookup www.abc.com.br` e `nslookup www.xyz.com.br`
- **Esperado:** `192.168.80.203` e `192.168.81.203`.
- **Andamento:** o `nslookup` foi aberto e mostrou o servidor DNS `192.168.80.202` (print `02-ping-gateway.png`). Falta digitar os dois nomes. A resolução já foi comprovada indiretamente pelo teste HTTP pelo nome (teste 5).
- **Print:** `img/04-dns.png` (pendente)

## 5. HTTP pelo nome

- **Como:** Desktop > Web Browser, abrir `http://www.abc.com.br` e `http://www.xyz.com.br`.
- **Esperado:** página do Server-HTTP e do Server-HTTP2.
- **Resultado (PC0):** ✅ `www.abc.com.br` mostrou "Empresa ABC"; ✅ `www.xyz.com.br` mostrou "Empresa XYZ".
- **O que prova:** o segundo teste atravessa os dois roteadores, então valida DNS, RIP e HTTP juntos.

![Site ABC](../img/05-http-abc.png)
![Site XYZ](../img/05-http-xyz.png)

## 6. Tabelas de rotas

- **Comando:** `show ip route` em Router1 e Router3.
- **Esperado:** rota `R` para a LAN do outro lado.
- **Resultado:** ✅ Router1 aprendeu `192.168.81.0/24` via `192.168.254.2`; Router3 aprendeu `192.168.80.0/24` via `192.168.254.1`.

![Rotas Router1](../img/06-rotas-router1.png)
![Rotas Router3](../img/06-rotas-router3.png)

## Evidências de configuração

| Print | O que mostra |
|---|---|
| `img/07-servico-dhcp.png` | Pool `serverPool` no Server-DHCP |
| `img/08-servico-dns.png` | Registros A no Server-DNS |
| `img/09-rip-router1.png` | `show ip protocols` no Router1 |
| `img/10-running-config-router1.png` | Trecho da `running-config` do Router1 |
| `img/11-running-config-router3.png` | Trecho da `running-config` do Router3 |

As configurações completas em texto estão em `configs/`.
