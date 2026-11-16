# Lab de Redes: duas LANs interligadas (Cisco Packet Tracer)

Primeiro laboratório de redes no Cisco Packet Tracer: duas redes locais conectadas por um link serial entre roteadores, com serviços de **DHCP**, **DNS** e **HTTP**.

> 🚧 **Em andamento:** ainda faltam o arquivo `topologia/lab.pkt`, o print do `nslookup` e o passo a passo detalhado (`docs/passo-a-passo.md`). Veja `docs/coleta-de-dados.md`.

## 🎯 Objetivo

Montar e configurar uma topologia com duas LANs, validando:

- Endereçamento IPv4 e sub-redes
- Distribuição automática de IPs (DHCP)
- Resolução de nomes (DNS)
- Servidores web (HTTP) em redes diferentes
- Roteamento dinâmico com **RIP** entre as duas LANs
- Comunicação entre redes através de roteadores

## 🗺️ Topologia

![Topologia](topologia/topologia.png)

```mermaid
graph LR
    subgraph LAN1["LAN 1 - 192.168.80.0/24"]
        DHCP["Server-DHCP<br/>192.168.80.201"]
        DNS["Server-DNS<br/>192.168.80.202"]
        HTTP["Server-HTTP<br/>192.168.80.203"]
        PC0["PC0<br/>192.168.80.1 (DHCP)"]
        PC2["PC2<br/>192.168.80.4 (DHCP)"]
        PC1["PC1<br/>192.168.80.3 (DHCP)"]
        SW0["Switch0<br/>2950-24"]
    end
    subgraph WAN["Link serial - 192.168.254.0/24"]
        R1["Router1<br/>Fa0/0: 192.168.80.254<br/>Se2/0: 192.168.254.1"]
        R3["Router3<br/>Fa0/0: 192.168.81.254<br/>Se2/0: 192.168.254.2"]
    end
    subgraph LAN2["LAN 2 - 192.168.81.0/24"]
        SW1["Switch1<br/>2950-24"]
        HTTP2["Server-HTTP2<br/>192.168.81.203"]
    end
    DHCP --- SW0
    DNS --- SW0
    HTTP --- SW0
    PC0 --- SW0
    PC1 --- SW0
    PC2 --- SW0
    SW0 --- R1
    R1 ---|"serial"| R3
    R3 --- SW1
    SW1 --- HTTP2
```

## 🧩 Resumo do endereçamento

| Rede | Endereço | Gateway / Equipamentos |
|---|---|---|
| LAN 1 | 192.168.80.0/24 | Gateway `192.168.80.254` (Router1) |
| Link serial | 192.168.254.0/24 | Router1 `.1` ↔ Router3 `.2` |
| LAN 2 | 192.168.81.0/24 | Gateway `192.168.81.254` (Router3) |

**Serviços:**

| Serviço | Onde | Configuração |
|---|---|---|
| DHCP | Server-DHCP | Pool `serverPool`: IPs de `192.168.80.1` em diante, máx. 200 usuários |
| DNS | Server-DNS | `www.abc.com.br` → `192.168.80.203` · `www.xyz.com.br` → `192.168.81.203` |
| Roteamento | Router1 e Router3 | RIP versão 1 (rotas aprendidas dinamicamente) |

Tabelas completas em [`docs/enderecamento.md`](docs/enderecamento.md).

## 🧩 Dispositivos

| Dispositivo | Função |
|---|---|
| Router1 | Gateway da LAN 1 e ponta do link serial |
| Router3 | Gateway da LAN 2 e outra ponta do link serial |
| Switch0 | Conecta servidores, PCs e Router1 na LAN 1 |
| Switch1 | Conecta o Server-HTTP2 e o Router3 na LAN 2 |
| Server-DHCP | Entrega IPs aos clientes da LAN 1 |
| Server-DNS | Resolve nomes (`192.168.80.202`) |
| Server-HTTP / Server-HTTP2 | Servidores web, um em cada rede |
| PC0, PC1, PC2 | Clientes da LAN 1 |

## 📁 Estrutura do repositório

```
├── README.md
├── topologia/
│   ├── topologia.png
│   └── lab.pkt
├── configs/            # show running-config de cada equipamento
├── docs/
│   ├── enderecamento.md
│   ├── passo-a-passo.md
│   ├── testes.md
│   └── coleta-de-dados.md
└── img/                # prints dos testes e da configuração
```

## ▶️ Como reproduzir

1. Abra `topologia/lab.pkt` no Cisco Packet Tracer.
2. Consulte [`docs/enderecamento.md`](docs/enderecamento.md).
3. Siga o [`docs/passo-a-passo.md`](docs/passo-a-passo.md).
4. Rode os testes de [`docs/testes.md`](docs/testes.md).

## ✅ Testes realizados

Detalhes e prints em [`docs/testes.md`](docs/testes.md).

| Teste | Resultado |
|---|---|
| PC0 recebe IP via DHCP | ✅ Recebeu `192.168.80.1` |
| PC1 recebe IP via DHCP | ✅ Recebeu `192.168.80.3` |
| PC2 recebe IP via DHCP | ✅ Recebeu `192.168.80.4` ("DHCP request successful") |
| Ping PC0 → gateway (`192.168.80.254`) | ✅ 4 de 4 respostas, 0% de perda, TTL=255 |
| Ping PC0 → Server-HTTP2 (`192.168.81.203`) | ✅ 4 de 4 respostas, 0% de perda, TTL=126 |
| `tracert` PC0 → `www.xyz.com.br` | ✅ 3 saltos: `192.168.80.254` → `192.168.254.2` → `192.168.81.203` |
| Abrir `www.abc.com.br` no navegador do PC0 | ✅ Página "Empresa ABC" carregou |
| Abrir `www.xyz.com.br` no navegador do PC0 (outra LAN) | ✅ Página "Empresa XYZ" carregou |
| Tabela de rotas com rota RIP nos dois roteadores | ✅ Confirmado (`show ip route`) |

**Conclusão:** o PC0 abrir `www.xyz.com.br` prova, de uma vez, que o DHCP entregou o DNS correto, o DNS resolveu o nome, o RIP levou o tráfego pelo link serial e o servidor HTTP da LAN 2 respondeu.

## 🔮 Melhorias futuras

- Configurar o DNS no Server-HTTP2.
- Configurar o DHCP para a LAN 2 (hoje só a LAN 1 tem servidor de DHCP).
- Testar o RIP com uma terceira rede ou uma falha no link, para ver as rotas mudarem.
- Migrar para RIPv2 com `no auto-summary` (hoje o RIP envia versão 1).

## ✅ Objetivos concluídos

- [x] **Endereçamento IPv4** em 3 redes `/24`: LAN 1 (`192.168.80.0`), LAN 2 (`192.168.81.0`) e link serial (`192.168.254.0`)
- [x] **DHCP:** PC0, PC1 e PC2 recebem IP, gateway e DNS do Server-DHCP
- [x] **DNS:** `www.abc.com.br` e `www.xyz.com.br` resolvem para os servidores web
- [x] **HTTP:** um servidor web em cada rede, acessados pelo nome a partir do PC0
- [x] **Roteamento com RIP:** cada roteador aprendeu a LAN do outro (`show ip route`)
- [x] **Comunicação entre redes:** `ping` e `tracert` atravessando os dois roteadores
- [x] **Documentação no GitHub:** tabelas de endereçamento, configurações em texto, testes e prints

## 🧗 Dificuldades encontradas

| Problema | Causa | Solução |
|---|---|---|
| `show running-config` e `router rip` não funcionavam na CLI | O prompt estava em `Router>` (modo usuário) | `enable` para chegar ao `Router#`. Para consultar o RIP, `show ip protocols` (o `router rip` serve para configurar) |
| IPs estáticos de PC1 e PC2 dentro da faixa do pool DHCP | O pool começa em `192.168.80.1`, então o servidor poderia entregar o mesmo IP a outro cliente | PC1 e PC2 migrados para DHCP |
| `show mac address-table` mostrou só o roteador | As entradas expiram quando não há tráfego | Gerar tráfego com `ping` e consultar logo depois |

## 💡 Aprendizados

- **Modos da CLI:** `>` usuário, `#` privilegiado (`enable`), `(config)#` configuração. Cada comando só existe no seu modo.
- **DHCP e IPs fixos:** o pool deve ficar separado dos IPs fixos. Aqui o pool vai de `.1` a `.200` e servidores e gateway ficam em `.201` a `.254`.
- **TTL conta o caminho:** 128 na mesma LAN, 126 passando por dois roteadores e 255 no ping ao próprio roteador.
- **RIP versão 1:** não envia máscara, então só funciona bem com redes `/24` em faixas classe C como esta. O próximo passo é o RIPv2 com `no auto-summary`.
- **DCE e DTE:** no link serial, só um lado define o `clock rate`. Aqui é o Router1 (`56000`), e o Router3 é o lado DTE.
- **Um teste prova várias camadas:** abrir `www.xyz.com.br` no PC0 valida DHCP, DNS, RIP e HTTP ao mesmo tempo.
- **Documentar como código:** a `running-config` em texto fica versionada no Git, e os prints servem de evidência.

## 🔮 Próximos passos

Veja "Melhorias futuras" acima: DNS no Server-HTTP2, DHCP na LAN 2, RIPv2 e testar uma falha no link.

## 🛠️ Ferramentas

- Cisco Packet Tracer
- Git e GitHub
