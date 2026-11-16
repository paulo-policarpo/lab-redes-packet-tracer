# Endereçamento

## Redes

| Rede | Endereço | Máscara | Gateway |
|---|---|---|---|
| LAN 1 | 192.168.80.0 | 255.255.255.0 (/24) | 192.168.80.254 |
| Link serial Router1 ↔ Router3 | 192.168.254.0 | 255.255.255.0 (/24) | - |
| LAN 2 | 192.168.81.0 | 255.255.255.0 (/24) | 192.168.81.254 |

## Roteadores

| Dispositivo | Interface | IP | Máscara | Status | Conecta a | MAC |
|---|---|---|---|---|---|---|
| Router1 | FastEthernet0/0 | 192.168.80.254 | /24 | Up | Switch0 | 00D0.970B.4162 |
| Router1 | Serial2/0 | 192.168.254.1 | /24 | Up | Router3 | - |
| Router3 | FastEthernet0/0 | 192.168.81.254 | /24 | Up | Switch1 | 0060.707A.0A5E |
| Router3 | Serial2/0 | 192.168.254.2 | /24 | Up | Router1 | - |

Demais interfaces (FastEthernet1/0, 4/0, 5/0 e Serial3/0) estão desligadas e sem IP nos dois roteadores.

No Router1, a Serial2/0 tem `clock rate 56000`, então ele é o lado **DCE** do link serial (quem define a velocidade do clock). O Router3 não tem `clock rate` na Serial2/0, então é o lado **DTE**.

## Servidores

| Dispositivo | IP | Máscara | Gateway | DNS | MAC |
|---|---|---|---|---|---|
| Server-DHCP | 192.168.80.201 | /24 | 192.168.80.254 | 192.168.80.202 | 0001.635E.AB26 |
| Server-DNS | 192.168.80.202 | /24 | 192.168.80.254 | 192.168.80.202 | 0002.17B2.95A7 |
| Server-HTTP | 192.168.80.203 | /24 | 192.168.80.254 | 192.168.80.202 | 0090.21B6.E771 |
| Server-HTTP2 | 192.168.81.203 | /24 | 192.168.81.254 | não configurado | 0060.3E6B.DBD3 |

## Clientes (LAN 1)

| Dispositivo | IP | Máscara | Gateway | DNS | MAC | Como obtém |
|---|---|---|---|---|---|---|
| PC0 | 192.168.80.1 | /24 | 192.168.80.254 | 192.168.80.202 | 0002.166C.5ED6 | DHCP (confirmado) |
| PC2 | 192.168.80.4 | /24 | 192.168.80.254 | 192.168.80.202 | 00D0.BA26.A68E | DHCP (confirmado; antes era estático `.2`) |
| PC1 | 192.168.80.3 | /24 | 192.168.80.254 | 192.168.80.202 | 00E0.8F2C.577B | DHCP (confirmado; antes era estático `.3`) |

## Switches

Ambos são Catalyst 2950-24 usados com a configuração padrão (todas as portas na VLAN 1, sem IP de gerência).

| Switch | Portas em uso (Up) | Conecta |
|---|---|---|
| Switch0 | Fa0/1, Fa0/2, Fa0/3, Fa0/21, Fa0/22, Fa0/23, Fa0/24 | 3 servidores, 3 PCs e Router1 |
| Switch1 | Fa0/1, Fa0/24 | Server-HTTP2 e Router3 |

Configurações completas em `configs/Switch0.txt` e `configs/Switch1.txt`: estão no padrão de fábrica (portas sem configuração, todas na VLAN 1, interface Vlan1 desligada e sem IP).

### Mapa de portas conhecido

| Switch | Porta | Dispositivo | Como sei |
|---|---|---|---|
| Switch0 | Fa0/24 | Router1 (Fa0/0, MAC `00d0.970b.4162`) | `show mac address-table` |
| Switch1 | Fa0/24 | Router3 (Fa0/0, MAC `0060.707a.0a5e`) | `show mac address-table` |
| Switch1 | Fa0/1 | Server-HTTP2 | Única outra porta em Up |

No Switch0, as outras seis portas em uso (Fa0/1, Fa0/2, Fa0/3, Fa0/21, Fa0/22 e Fa0/23) ligam os 3 servidores e os 3 PCs. A tabela só mostrou o MAC do roteador porque as demais entradas expiraram. Saídas em `configs/Switch0-mac-address-table.txt` e `configs/Switch1-mac-address-table.txt`.

> ⚠️ PREENCHER (opcional): qual servidor/PC está em qual porta do Switch0. Dê `ping` de cada um para o gateway e rode `show mac address-table` logo depois.

## Registros DNS (Server-DNS)

Serviço DNS: **On**.

| Nome | Tipo | Endereço | Aponta para |
|---|---|---|---|
| www.abc.com.br | A | 192.168.80.203 | Server-HTTP (LAN 1) |
| www.xyz.com.br | A | 192.168.81.203 | Server-HTTP2 (LAN 2) |

## Pool DHCP (Server-DHCP)

Serviço DHCP: **On** (interface FastEthernet0).

| Parâmetro | Valor |
|---|---|
| Nome do pool | serverPool |
| Gateway padrão | 192.168.80.254 |
| Servidor DNS | 192.168.80.202 |
| IP inicial | 192.168.80.1 |
| Máscara | 255.255.255.0 |
| Máx. de usuários | 200 |

Com início em `.1` e 200 usuários, o pool vai de `192.168.80.1` até `192.168.80.200`. Isso deixa livres o `.201` ao `.254`, onde estão os servidores e o gateway, evitando conflito de IP com eles.

Os três PCs usam DHCP (PC1 e PC2 começaram com IP estático e foram migrados), então nenhum IP estático ocupa a faixa do pool.

## Roteamento (RIP)

Saída de `show ip route` nos roteadores. `C` = diretamente conectada, `R` = aprendida por RIP.

**Router1**

| Código | Rede | Via | Interface |
|---|---|---|---|
| C | 192.168.80.0/24 | - | FastEthernet0/0 |
| R | 192.168.81.0/24 [120/1] | 192.168.254.2 | Serial2/0 |
| C | 192.168.254.0/24 | - | Serial2/0 |

**Router3**

| Código | Rede | Via | Interface |
|---|---|---|---|
| R | 192.168.80.0/24 [120/1] | 192.168.254.1 | Serial2/0 |
| C | 192.168.81.0/24 | - | FastEthernet0/0 |
| C | 192.168.254.0/24 | - | Serial2/0 |

Cada roteador aprendeu a LAN do outro por RIP. `[120/1]` significa distância administrativa 120 (padrão do RIP) e métrica de 1 salto.

### Configuração RIP (Router1)

Arquivos completos: `configs/Router1.txt` e `configs/Router1-show-ip-protocols.txt`.

```
router rip
 network 192.168.80.0
 network 192.168.254.0
```

| Item | Valor |
|---|---|
| Versão | Envia versão 1, recebe qualquer versão |
| Redes anunciadas | 192.168.80.0 e 192.168.254.0 |
| Atualizações | A cada 30 segundos |
| Vizinho (fonte de rotas) | 192.168.254.2 (Router3), distância 120 |
| Sumarização automática | Ativa |
| Interfaces passivas | Nenhuma |

O RIPv1 não envia máscara nas atualizações. Funciona neste lab porque todas as redes são `/24` dentro de faixas classe C (`192.168.x.0`).

### Configuração RIP (Router3)

Arquivo completo: `configs/Router3.txt`.

```
router rip
 network 192.168.81.0
 network 192.168.254.0
```

O Router3 anuncia a LAN 2 e o link serial, o espelho da configuração do Router1.
