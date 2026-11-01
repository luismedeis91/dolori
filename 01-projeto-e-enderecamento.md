# Projeto "Seção 9 × Niihama": Projeto Integrado de Redes

## 1. Descrição geral

A rede simula a infraestrutura da **Seção 9** e da cidade de **Niihama**, inspiradas em *Ghost in the Shell*.

- **Domínio RIP (QG da Seção 9):** dois roteadores, `MAJOR` e `BATOU`, cada um com uma rede local de 2 VLANs.
- **Domínio EIGRP (Niihama):** dividido em dois sistemas autônomos.
  - **AS 2011, Distrito da Rede:** roteador `TOGUSA`. É onde fica o servidor DHCP **GHOST-SRV**.
  - **AS 99, Distrito Industrial:** roteador `SAITO`.
- **Roteadores de borda:**
  - `ARAMAKI` (RIP ⇄ EIGRP 2011): o chefe que conversa com os dois lados.
  - `PUPPETMASTER` (EIGRP 2011 ⇄ EIGRP 99): "hackeia" as rotas de um AS e as entrega ao outro, ou seja, faz a redistribuição.

### Origem dos números (escolhidos pelo aluno)

| Número pessoal | Onde foi usado |
|---|---|
| **03** | Bloco do QG `10.3.0.0/24` · VLAN 3 |
| **11** | Bloco de Niihama `10.11.0.0/24` · VLAN 11 |
| **03/11** | VLAN 311 (03‑11) · VLAN 113 (11‑3, invertido) |
| **2011** | AS 2011 do EIGRP · VLAN 201 · VLAN 20 |
| **99** | AS 99 do EIGRP · links `192.168.99.0/24` · VLAN 99 · VLAN 999 |

## 2. Topologia

```
   [SW-OPS]               [SW-SUP]
   VLAN 3 / 11            VLAN 20 / 99
      |                      |
   MAJOR ---- L1 ---------- BATOU                 DOMÍNIO RIP (RIPv2)
                              |
                              L2
                              |
                           ARAMAKI                BORDA  RIP ⇄ EIGRP 2011
                              |
                              L3
                              |
   [SW-REDE] ------------- TOGUSA                 EIGRP AS 2011
   VLAN 311 / 113             |
   (GHOST-SRV)                L4
                              |
                         PUPPETMASTER             BORDA  EIGRP 2011 ⇄ EIGRP 99
                              |
                              L5
                              |
   [SW-IND] -------------- SAITO                  EIGRP AS 99
   VLAN 201 / 999
```

### Redes e sub-redes por domínio

| Domínio | Rede | Roteador | Sub-redes (VLANs) |
|---|---|---|---|
| RIP | Operações | MAJOR | VLAN 3 Tática · VLAN 11 Cyberbrain |
| RIP | Suporte | BATOU | VLAN 20 Arsenal · VLAN 99 Hangar |
| EIGRP 2011 | Distrito da Rede | TOGUSA | VLAN 311 Datacenter · VLAN 113 Ministério |
| EIGRP 99 | Distrito Industrial | SAITO | VLAN 201 Próteses · VLAN 999 Laboratório |

## 3. Cálculos de sub-redes (VLSM)

**Método:** para cada sub-rede, encontrar o menor *h* (bits de host) tal que **2^h − 2 ≥ hosts necessários**. Os hosts necessários já incluem o gateway. O prefixo é **32 − h**. As sub-redes são alocadas da maior para a menor, para não haver sobreposição nem desperdício de alinhamento.

### 3.1 Bloco do QG: 10.3.0.0/24 (256 endereços)

| VLAN | Setor | Hosts nec. | h | 2^h−2 | Prefixo | Máscara | Wildcard |
|---|---|---|---|---|---|---|---|
| 3 | Tática | 100 | 7 | 126 | /25 | 255.255.255.128 | 0.0.0.127 |
| 11 | Cyberbrain | 50 | 6 | 62 | /26 | 255.255.255.192 | 0.0.0.63 |
| 20 | Arsenal | 25 | 5 | 30 | /27 | 255.255.255.224 | 0.0.0.31 |
| 99 | Hangar | 12 | 4 | 14 | /28 | 255.255.255.240 | 0.0.0.15 |

| VLAN | Rede | 1º útil (gateway) | Último útil | Broadcast |
|---|---|---|---|---|
| 3 | 10.3.0.0/25 | 10.3.0.1 | 10.3.0.126 | 10.3.0.127 |
| 11 | 10.3.0.128/26 | 10.3.0.129 | 10.3.0.190 | 10.3.0.191 |
| 20 | 10.3.0.192/27 | 10.3.0.193 | 10.3.0.222 | 10.3.0.223 |
| 99 | 10.3.0.224/28 | 10.3.0.225 | 10.3.0.238 | 10.3.0.239 |

**Sobra:** 10.3.0.240/28 (reserva para crescimento).

Exemplo do raciocínio para a VLAN 11:
- Ela precisa de 50 hosts. 2^5 − 2 = 30 não basta; 2^6 − 2 = 62 basta, então h = 6 e o prefixo é /26.
- O tamanho do bloco é 64. A VLAN 3 ocupou 0–127, então a próxima posição livre é 128.
- Rede 10.3.0.128, broadcast 128 + 64 − 1 = 191, hosts de .129 a .190.

### 3.2 Bloco de Niihama: 10.11.0.0/24

| VLAN | Setor | Hosts nec. | h | 2^h−2 | Prefixo | Máscara | Wildcard |
|---|---|---|---|---|---|---|---|
| 201 | Próteses | 60 | 6 | 62 | /26 | 255.255.255.192 | 0.0.0.63 |
| 113 | Ministério | 25 | 5 | 30 | /27 | 255.255.255.224 | 0.0.0.31 |
| 999 | Laboratório | 12 | 4 | 14 | /28 | 255.255.255.240 | 0.0.0.15 |
| 311 | Datacenter | 5 | 3 | 6 | /29 | 255.255.255.248 | 0.0.0.7 |

| VLAN | Rede | 1º útil (gateway) | Último útil | Broadcast |
|---|---|---|---|---|
| 201 | 10.11.0.0/26 | 10.11.0.1 | 10.11.0.62 | 10.11.0.63 |
| 113 | 10.11.0.64/27 | 10.11.0.65 | 10.11.0.94 | 10.11.0.95 |
| 999 | 10.11.0.96/28 | 10.11.0.97 | 10.11.0.110 | 10.11.0.111 |
| 311 | 10.11.0.112/29 | 10.11.0.113 | 10.11.0.118 | 10.11.0.119 |

**Sobra:** 10.11.0.120 – 10.11.0.255 (reserva).

### 3.3 Links entre roteadores: 192.168.99.0/24 em blocos /30

Máscara /30 = 255.255.255.252 (wildcard 0.0.0.3). Cada bloco tem 2^2 − 2 = 2 hosts, exatamente as duas pontas do link.

| Link | Entre | Rede | Ponta A | Ponta B | Broadcast | Protocolo |
|---|---|---|---|---|---|---|
| L1 | MAJOR – BATOU | 192.168.99.0/30 | .1 MAJOR | .2 BATOU | .3 | RIP |
| L2 | BATOU – ARAMAKI | 192.168.99.4/30 | .5 BATOU | .6 ARAMAKI | .7 | RIP |
| L3 | ARAMAKI – TOGUSA | 192.168.99.8/30 | .9 ARAMAKI | .10 TOGUSA | .11 | EIGRP 2011 |
| L4 | TOGUSA – PUPPETMASTER | 192.168.99.12/30 | .13 TOGUSA | .14 PUPPET | .15 | EIGRP 2011 |
| L5 | PUPPETMASTER – SAITO | 192.168.99.16/30 | .17 PUPPET | .18 SAITO | .19 | EIGRP 99 |

> **Ponto de projeto:** 10.3.x.x (RIP) e 10.11.x.x (EIGRP) pertencem à mesma rede classful 10.0.0.0/8, e a rede está separada por outros domínios. Por isso é **obrigatório** usar `no auto-summary` no RIPv2 e no EIGRP. Sem isso, os roteadores anunciariam só "10.0.0.0/8" e o tráfego iria para o lugar errado (rede descontígua).

## 4. Plano de endereçamento (interfaces)

Modelo dos roteadores: **2911**. Modelo dos switches: **2960**.

| Dispositivo | Interface | Endereço | Máscara | Função |
|---|---|---|---|---|
| MAJOR | Gi0/0.3 | 10.3.0.1 | 255.255.255.128 | Gateway VLAN 3 |
| MAJOR | Gi0/0.11 | 10.3.0.129 | 255.255.255.192 | Gateway VLAN 11 |
| MAJOR | Gi0/1 | 192.168.99.1 | 255.255.255.252 | L1 |
| BATOU | Gi0/0.20 | 10.3.0.193 | 255.255.255.224 | Gateway VLAN 20 |
| BATOU | Gi0/0.99 | 10.3.0.225 | 255.255.255.240 | Gateway VLAN 99 |
| BATOU | Gi0/1 | 192.168.99.2 | 255.255.255.252 | L1 |
| BATOU | Gi0/2 | 192.168.99.5 | 255.255.255.252 | L2 |
| ARAMAKI | Gi0/0 | 192.168.99.6 | 255.255.255.252 | L2 |
| ARAMAKI | Gi0/1 | 192.168.99.9 | 255.255.255.252 | L3 |
| TOGUSA | Gi0/0.311 | 10.11.0.113 | 255.255.255.248 | Gateway VLAN 311 |
| TOGUSA | Gi0/0.113 | 10.11.0.65 | 255.255.255.224 | Gateway VLAN 113 |
| TOGUSA | Gi0/1 | 192.168.99.10 | 255.255.255.252 | L3 |
| TOGUSA | Gi0/2 | 192.168.99.13 | 255.255.255.252 | L4 |
| PUPPETMASTER | Gi0/0 | 192.168.99.14 | 255.255.255.252 | L4 |
| PUPPETMASTER | Gi0/1 | 192.168.99.17 | 255.255.255.252 | L5 |
| SAITO | Gi0/0.201 | 10.11.0.1 | 255.255.255.192 | Gateway VLAN 201 |
| SAITO | Gi0/0.999 | 10.11.0.97 | 255.255.255.240 | Gateway VLAN 999 |
| SAITO | Gi0/1 | 192.168.99.18 | 255.255.255.252 | L5 |
| GHOST-SRV | Fa0 | 10.11.0.114 (estático) | 255.255.255.248 | Servidor DHCP remoto, gw 10.11.0.113 |

## 5. Plano de DHCP

| VLAN | Quem entrega o IP | Tipo | Como chega |
|---|---|---|---|
| 3, 11 | MAJOR | DHCP no roteador | Pool local no IOS |
| 201, 999 | SAITO | DHCP no roteador | Pool local no IOS |
| 20, 99 | GHOST-SRV | DHCP remoto | `ip helper-address 10.11.0.114` nas subinterfaces do BATOU (atravessa RIP → redistribuição → EIGRP) |
| 113 | GHOST-SRV | DHCP remoto | `ip helper-address 10.11.0.114` na subinterface Gi0/0.113 do TOGUSA |

Em todos os pools, o gateway da sub-rede fica excluído da faixa entregue.

## 6. Status

- [x] Cenário, topologia e origem dos números
- [x] Cálculos de sub-rede (VLSM) e links /30
- [x] Plano de endereçamento e plano de DHCP
- [x] Configuração dos 4 switches (VLANs, acesso, trunk), ver `configs/`
- [x] Topologia montada no PT, switches configurados, secao9.pkt salvo
- [ ] Router-on-a-stick (subinterfaces)
- [ ] RIPv2 · EIGRP 2011 · EIGRP 99
- [ ] Redistribuição (ARAMAKI e PUPPETMASTER)
- [ ] DHCP (pools nos roteadores, GHOST-SRV, helper-address)
- [ ] Testes (ping/tracert/show ip route) e prints
- [ ] Relatório final
