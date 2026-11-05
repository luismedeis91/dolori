# Guia de evidências e testes: Seção 9 × Niihama

Roteiro com todos os comandos para gerar os prints do relatório e executar os testes finais. Cada bloco indica em qual equipamento o comando é digitado e o que o print deve mostrar. A numeração das figuras (a Figura 1 é a topologia, então este guia começa na Figura 2) é a mesma usada no texto final do relatório.

## 1. Preparação

- Salve o `.pkt` (Ctrl+S) e confirme que todos os equipamentos estão gravados (`write memory`).
- Use **Fast Forward Time** (Alt+D) se algum protocolo ainda estiver convergindo. Os triângulos da topologia devem estar todos verdes.
- Nos roteadores, rode `terminal length 0` antes dos `show` longos, para a saída não parar em `--More--`. Se o seu Packet Tracer não aceitar o comando, aperte Espaço até o fim da saída.
- Em todo print, deixe visíveis o **nome do equipamento** (o prompt) e o **comando digitado**.
- Nomeie os arquivos pela figura (exemplo: `fig02a-sw-ops-vlan.png`).
- Para abrir o CLI de roteador ou switch: clique no equipamento, aba **CLI**, Enter. Para PCs e servidor: aba **Desktop**, depois **Command Prompt**.

## 2. Switches (Figuras 2 e 3)

Digite no CLI de **SW-OPS, SW-SUP, SW-REDE e SW-IND** (um print de cada comando em cada switch).

| Comando | O que comprova | Resultado esperado | Figura |
| --- | --- | --- | --- |
| `show vlan brief` | Criação das VLANs e portas de acesso | As duas VLANs da rede, com Fa0/1–10 na primeira e Fa0/11–20 na segunda (a Gi0/1 não aparece, pois é tronco) | 2a a 2d |
| `show interfaces trunk` | Tronco 802.1Q até o roteador | Gi0/1 em `trunking`, encapsulamento 802.1q, VLANs permitidas iguais às duas da rede | 3a a 3d |

## 3. Interfaces dos roteadores (Figuras 4 e 5)

**3.1** Em **cada um dos 6 roteadores**:

```
show ip interface brief
```

Mostra o estado e o IP de cada interface e subinterface. Esperado: tudo `up/up`, com os IPs do plano de endereçamento. Figuras 4a (MAJOR), 4b (BATOU), 4c (ARAMAKI), 4d (TOGUSA), 4e (PUPPETMASTER) e 4f (SAITO).

**3.2** Ping entre vizinhos diretos, um comando em cada roteador (Figura 5, em prints separados ou em uma figura montada):

```
MAJOR#         ping 192.168.99.2
BATOU#         ping 192.168.99.6
ARAMAKI#       ping 192.168.99.10
TOGUSA#        ping 192.168.99.14
PUPPETMASTER#  ping 192.168.99.18
```

Esperado: `!!!!!` e `100 percent`. Comprova que cada link /30 e suas máscaras estão corretos. O primeiro ping de cada par pode perder 1 pacote por causa do ARP.

## 4. RIPv2 (Figura 6)

No CLI de **MAJOR (6a), BATOU (6b) e ARAMAKI (6c)**:

| Comando | O que comprova |
| --- | --- |
| `show ip protocols` | RIP versão 2, `no auto-summary` ativo, redes anunciadas (10.0.0.0 e 192.168.99.0) e interfaces passivas |
| `show ip route rip` | Somente as rotas aprendidas por RIP (código `R`) |

Esperado em `show ip route rip`: MAJOR com 10 rotas R, BATOU com 9 e ARAMAKI com 5. Em MAJOR e BATOU, as rotas 10.11.0.x e 192.168.99.x do lado EIGRP aparecem como `R` porque o ARAMAKI as redistribui, o que já é evidência da integração. Em `show ip protocols`, o ARAMAKI deve listar a Gi0/1 como interface passiva.

## 5. EIGRP (Figura 7)

| Comando | Onde | O que comprova | Figura |
| --- | --- | --- | --- |
| `show ip eigrp neighbors` | ARAMAKI | 1 vizinho: 192.168.99.10 (TOGUSA), AS 2011 | 7a |
| `show ip eigrp neighbors` | TOGUSA | 2 vizinhos: 192.168.99.9 (ARAMAKI) e 192.168.99.14 (PUPPETMASTER), AS 2011 | 7b |
| `show ip eigrp neighbors` | PUPPETMASTER | 2 blocos: AS 2011 com 192.168.99.13 (TOGUSA) e AS 99 com 192.168.99.18 (SAITO) | 7c |
| `show ip eigrp neighbors` | SAITO | 1 vizinho: 192.168.99.17 (PUPPETMASTER), AS 99 | 7d |

Opcionais, úteis para o relatório: `show ip protocols` nos quatro roteadores EIGRP (mostra o AS, as redes e as interfaces passivas) e `show ip eigrp topology` no PUPPETMASTER.

## 6. Redistribuição (Figuras 8 e 9)

**6.1** `show ip protocols` em **ARAMAKI (8a)** e **PUPPETMASTER (8b)**. Mostra as linhas `Redistributing` entre RIP e EIGRP 2011 e entre EIGRP 2011 e EIGRP 99.

**6.2** `show ip route` nos **6 roteadores** (Figuras 9a a 9f, na ordem MAJOR, BATOU, ARAMAKI, TOGUSA, PUPPETMASTER, SAITO). É o principal comprovante do critério de integração entre protocolos. Pelo desenho do projeto, cada roteador deve enxergar as **13 redes** (8 sub-redes de VLAN + 5 links /30):

| Roteador | Conectadas (C) | Aprendidas | Total |
| --- | --- | --- | --- |
| MAJOR | 3 | 10 R | 13 |
| BATOU | 4 | 9 R | 13 |
| ARAMAKI | 2 | 5 R, 3 D, 3 D EX | 13 |
| TOGUSA | 4 | 9 D EX | 13 |
| PUPPETMASTER | 2 | 5 D, 6 D EX | 13 |
| SAITO | 3 | 10 D EX | 13 |

Conte apenas as linhas C, R, D e D EX; as linhas `L` (endereços /32 locais) não entram na conta. Se alguma rede estiver faltando, o roteador não alcança aquele destino. Uma diferença apenas no código (D no lugar de D EX, por exemplo) não é problema, desde que a rede esteja presente e o ping passe.

## 7. DHCP (Figuras 10 a 13)

**7.1 DHCP no roteador.** `show ip dhcp binding` e `show ip dhcp pool` em **MAJOR (10a)** e **SAITO (10b)**. Esperado: concessões 10.3.0.2 e 10.3.0.130 no MAJOR; 10.11.0.2 e 10.11.0.98 no SAITO; os dois pools de cada roteador listados.

**7.2 DHCP no servidor remoto.**

- Print da tela **GHOST-SRV, Services, DHCP**, com o serviço ligado (On) e os 3 pools (VLAN20-ARSENAL, VLAN99-HANGAR e VLAN113-MINISTERIO): **Figura 11**.
- Relay no **BATOU (12a)**: `show ip interface gigabitEthernet 0/0.20` e `show ip interface gigabitEthernet 0/0.99`. Procure a linha `Helper address is 10.11.0.114`.
- Relay no **TOGUSA (12b)**: `show ip interface gigabitEthernet 0/0.113`, com a mesma linha.
- Se o seu Packet Tracer não mostrar a linha do helper, use `show running-config` e deixe visíveis as subinterfaces.

**7.3 Clientes.** Em cada PC, aba **Desktop**, **Command Prompt**:

```
ipconfig /all
```

Figuras 13a a 13g. Para forçar uma nova concessão, rode antes `ipconfig /release` e `ipconfig /renew`.

| PC | Quem entrega o IP | IP esperado | Gateway |
| --- | --- | --- | --- |
| PC-TATICA | MAJOR | 10.3.0.2 | 10.3.0.1 |
| PC-CYBERBRAIN | MAJOR | 10.3.0.130 | 10.3.0.129 |
| PC-ARSENAL | GHOST-SRV | 10.3.0.194 | 10.3.0.193 |
| PC-HANGAR | GHOST-SRV | 10.3.0.226 | 10.3.0.225 |
| PC-MINISTERIO | GHOST-SRV | 10.11.0.66 | 10.11.0.65 |
| PC-PROTESES | SAITO | 10.11.0.2 | 10.11.0.1 |
| PC-LABORATORIO | SAITO | 10.11.0.98 | 10.11.0.97 |

O GHOST-SRV é estático (10.11.0.114, gateway 10.11.0.113). Se algum PC tiver recebido outro IP dentro da faixa (por exemplo, quando há mais de um PC na mesma VLAN), use o IP real nos testes abaixo.

**Opcional (Figura 13h):** modo **Simulation**, filtro somente em DHCP, e um `ipconfig /renew` no PC-ARSENAL. Mostra o pedido DHCP sendo convertido em unicast pelo BATOU e atravessando ARAMAKI e TOGUSA até o servidor.

## 8. Testes de conectividade (Figuras 14 a 17)

Nos PCs, o primeiro ping pode dar `Request timed out` (resolução ARP). Repita o comando. O resultado esperado é `Lost = 0 (0% loss)`.

### 8.1 Inter-VLAN (Figura 14)

| Figura | Origem | Comando | Comprova |
| --- | --- | --- | --- |
| 14a | PC-TATICA | `ping 10.3.0.130` | VLAN 3 ↔ VLAN 11 (MAJOR) |
| 14b | PC-ARSENAL | `ping 10.3.0.226` | VLAN 20 ↔ VLAN 99 (BATOU) |
| 14c | PC-MINISTERIO | `ping 10.11.0.114` | VLAN 113 ↔ VLAN 311 (TOGUSA) |
| 14d | PC-PROTESES | `ping 10.11.0.98` | VLAN 201 ↔ VLAN 999 (SAITO) |

### 8.2 Entre redes e domínios (Figura 15)

| Figura | Origem | Comando | Comprova |
| --- | --- | --- | --- |
| 15a | PC-TATICA | `ping 10.3.0.226` | Dentro do RIP (MAJOR ↔ BATOU) |
| 15b | PC-MINISTERIO | `ping 10.11.0.2` | Entre AS 2011 e AS 99 |
| 15c | PC-TATICA | `ping 10.11.0.98` | RIP → EIGRP (atravessa os 6 roteadores) |
| 15d | PC-LABORATORIO | `ping 10.3.0.194` | EIGRP → RIP (sentido inverso) |
| 15e | GHOST-SRV | `ping 10.3.0.226` | Servidor → QG (rota de volta do DHCP) |

### 8.3 Matriz completa (Figura 16)

São 8 pontos finais (7 PCs + o servidor), ou seja, 28 pares. Execute os pings abaixo e marque a tabela. Para o relatório, basta um print por origem.

```
PC-TATICA>       ping 10.3.0.130   (CYBERBRAIN)
                 ping 10.3.0.194   (ARSENAL)
                 ping 10.3.0.226   (HANGAR)
                 ping 10.11.0.66   (MINISTERIO)
                 ping 10.11.0.2    (PROTESES)
                 ping 10.11.0.98   (LABORATORIO)
                 ping 10.11.0.114  (GHOST-SRV)
PC-CYBERBRAIN>   ping 10.3.0.194, 10.3.0.226, 10.11.0.66, 10.11.0.2, 10.11.0.98, 10.11.0.114
PC-ARSENAL>      ping 10.3.0.226, 10.11.0.66, 10.11.0.2, 10.11.0.98, 10.11.0.114
PC-HANGAR>       ping 10.11.0.66, 10.11.0.2, 10.11.0.98, 10.11.0.114
PC-MINISTERIO>   ping 10.11.0.2, 10.11.0.98, 10.11.0.114
PC-PROTESES>     ping 10.11.0.98, 10.11.0.114
PC-LABORATORIO>  ping 10.11.0.114
```

| Origem \\ Destino | TATICA | CYBERBRAIN | ARSENAL | HANGAR | MINISTERIO | PROTESES | LABORATORIO | GHOST-SRV |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TATICA | — | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| CYBERBRAIN | — | — | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| ARSENAL | — | — | — | ☐ | ☐ | ☐ | ☐ | ☐ |
| HANGAR | — | — | — | — | ☐ | ☐ | ☐ | ☐ |
| MINISTERIO | — | — | — | — | — | ☐ | ☐ | ☐ |
| PROTESES | — | — | — | — | — | — | ☐ | ☐ |
| LABORATORIO | — | — | — | — | — | — | — | ☐ |

Alternativa mais rápida: no Packet Tracer, use a ferramenta **Add Simple PDU** (envelope fechado) entre cada par e abra a **PDU List Window**. Todas as linhas devem aparecer como `Successful`, e esse print também vale como evidência.

### 8.4 Traceroute (Figura 17)

```
PC-CYBERBRAIN> tracert 10.11.0.114
```

Esperado (5 saltos): 10.3.0.129, 192.168.99.2, 192.168.99.6, 192.168.99.10 e 10.11.0.114.

```
PC-TATICA> tracert 10.11.0.98
```

Esperado (7 saltos): 10.3.0.1, 192.168.99.2, 192.168.99.6, 192.168.99.10, 192.168.99.14, 192.168.99.18 e 10.11.0.98.

Figuras 17a e 17b. Mostram o caminho pelos seis roteadores e a travessia dos domínios RIP e EIGRP.

## 9. Fechamento

- Rode `show running-config` em cada roteador e switch para o anexo do relatório, ou use os arquivos da pasta `configs/`.
- Se algum teste falhar, `show ip route` no roteador do meio do caminho e `show ip interface brief` mostram onde falta a rota ou a interface. Envie a saída na conversa para o diagnóstico.
- Antes de entregar: salvar o `.pkt`, rodar `write memory` em todos os equipamentos, fazer commit e push do repositório e conferir se todos os `[INSERIR PRINT]` do relatório foram substituídos.
