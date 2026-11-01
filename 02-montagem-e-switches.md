# Montagem no Packet Tracer + configuração dos switches

## 1. Dispositivos

| Qtd | Dispositivo | Nomes |
|---|---|---|
| 6 | Roteador 2911 | MAJOR, BATOU, ARAMAKI, TOGUSA, PUPPETMASTER, SAITO |
| 4 | Switch 2960 | SW-OPS, SW-SUP, SW-REDE, SW-IND |
| 1 | Server-PT | GHOST-SRV |
| 7+ | PC-PT | No mínimo 1 PC por VLAN (sugestão: 2 por VLAN) |

## 2. Cabos

**Roteador ↔ roteador (cabo cobre cross-over)**

| De | Porta | Para | Porta |
|---|---|---|---|
| MAJOR | Gi0/1 | BATOU | Gi0/1 |
| BATOU | Gi0/2 | ARAMAKI | Gi0/0 |
| ARAMAKI | Gi0/1 | TOGUSA | Gi0/1 |
| TOGUSA | Gi0/2 | PUPPETMASTER | Gi0/0 |
| PUPPETMASTER | Gi0/1 | SAITO | Gi0/1 |

**Roteador ↔ switch (cabo cobre direto): sempre Gi0/0 do roteador → Gi0/1 do switch**

| Roteador | Switch |
|---|---|
| MAJOR | SW-OPS |
| BATOU | SW-SUP |
| TOGUSA | SW-REDE |
| SAITO | SW-IND |

**PCs/servidor ↔ switch (cabo cobre direto)**

| Switch | Portas Fa0/1–10 | Portas Fa0/11–20 |
|---|---|---|
| SW-OPS | VLAN 3 Tática | VLAN 11 Cyberbrain |
| SW-SUP | VLAN 20 Arsenal | VLAN 99 Hangar |
| SW-REDE | VLAN 311 Datacenter (GHOST-SRV na Fa0/1) | VLAN 113 Ministério |
| SW-IND | VLAN 201 Próteses | VLAN 999 Laboratório |

Por enquanto, deixe os PCs em **DHCP**. Eles só vão receber IP quando os roteadores e o servidor estiverem configurados. O GHOST-SRV recebe IP fixo: 10.11.0.114 / 255.255.255.248, gateway 10.11.0.113.

## 3. Configuração dos switches

Os comandos prontos estão em `configs/SW-*.txt`. Para cada um: clique no switch → aba **CLI** → aperte Enter → cole o conteúdo do arquivo.

### Explicação dos comandos

| Comando | O que faz |
|---|---|
| `enable` | Entra no modo privilegiado (`#`). |
| `configure terminal` | Entra no modo de configuração global. |
| `hostname SW-OPS` | Dá nome ao equipamento, o que facilita identificar nos prints e no CLI. |
| `banner motd #...#` | Mensagem exibida ao acessar o equipamento (identidade do projeto). |
| `vlan 3` / `name TATICA` | Cria a VLAN 3 no banco de VLANs do switch e dá um nome a ela. |
| `interface range fa0/1 - 10` | Seleciona várias portas de uma vez. |
| `switchport mode access` | Define a porta como acesso: ela pertence a uma única VLAN e é usada para PCs. |
| `switchport access vlan 3` | Associa a porta à VLAN 3. |
| `interface gi0/1` + `switchport mode trunk` | Transforma a porta que vai ao roteador em tronco (802.1Q), que transporta várias VLANs com tag. |
| `switchport trunk allowed vlan 3,11` | Limita o tronco só às VLANs usadas (boa prática de segurança). |
| `end` / `write memory` | Sai da configuração e salva na NVRAM (startup-config). |

### Por que um tronco até o roteador?

A comunicação entre VLANs será feita por **router-on-a-stick**. Um único cabo leva todas as VLANs com tag 802.1Q até o roteador. No roteador, cada VLAN terá uma subinterface (ex.: `Gi0/0.3`) que serve de gateway. Essa parte fica para a próxima etapa.

### Como verificar (tirar print para o relatório)

```
show vlan brief            → VLANs criadas e portas associadas
show interfaces trunk      → Gi0/1 em modo trunk com as VLANs permitidas
```

Observação: `show interfaces trunk` só mostra o tronco "ativo" depois que o roteador do outro lado tiver a interface Gi0/0 ligada (`no shutdown`), o que é feito na próxima etapa.
