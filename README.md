[README (1).md](https://github.com/user-attachments/files/36575128/README.1.md)
# Rede Corporativa Epsa — Cisco Packet Tracer

Projeto de rede interna para uma pequena empresa com três setores (RH, Vendas e Financeiro), montado no Cisco Packet Tracer. Combina rede cabeada e Wi-Fi, com servidor central de DHCP e DNS.

> Este é o projeto **v1**, uma rede plana em uma única sub-rede. A versão 2 (veja "Próximos passos") vai separar os setores com VLANs e roteamento.

## Topologia

![Topologia da rede](Screenshot_1.png)

- **Switch_Principal** no centro, interligando os três switches de setor e o servidor
- **Switch_RH**, **Switch_Vendas** e **Switch_Financeiro**, um por setor
- **Server_Epsa**, servidor com DHCP e DNS
- **3 pontos de acesso Wi-Fi** (Wifi_RH, Wifi_Vend e Wifi_FIN) com notebooks e um smartphone conectados sem fio

## Equipamentos

| Equipamento | Modelo | Quantidade |
|---|---|---|
| Switches | Cisco 2960-24TT | 4 |
| Servidor | Server-PT | 1 |
| Pontos de acesso Wi-Fi | HomeRouter-PT-AC | 3 |
| Computadores e laptops cabeados | PC-PT / Laptop-PT | 17 |
| Notebooks e smartphone (Wi-Fi) | Laptop-PT / Smartphone-PT | 3 |

## Plano de endereçamento

Rede única: **192.168.20.0/24** (máscara 255.255.255.0)

| Função | Endereço |
|---|---|
| Server_Epsa (DHCP e DNS) | 192.168.20.1 |
| Gateway padrão configurado nos clientes | 192.168.20.254 |

| Setor | Máquinas | Endereços IP (estáticos) |
|---|---|---|
| RH | RH1 a RH4 | 192.168.20.2 a 192.168.20.5 |
| Financeiro | PC4 a PC10 | 192.168.20.8 a 192.168.20.14 |
| Vendas | VEND1 a VEND6 | 192.168.20.15 a 192.168.20.20 |

Todas as máquinas cabeadas usam IP estático, em blocos sequenciais por setor, com o mesmo gateway e o mesmo servidor DNS.

## Serviços no Server_Epsa

**DHCP**
- Serviço ativo
- Pool `serverPool`: gateway 192.168.20.254, DNS 192.168.20.1, máscara 255.255.255.0

**DNS**
- Serviço ativo
- Registro tipo A: `www.epsa.com.br` → `192.168.20.1`

**Prints da configuração**

![DHCP no servidor](Screenshot_3.png)

![DNS no servidor](Screenshot_4.png)

## Pontos de acesso Wi-Fi

Os equipamentos HomeRouter-PT-AC estão configurados em modo **Wireless AP** (ponto de acesso), estendendo a rede cabeada para dispositivos sem fio.

## O que eu pratiquei neste projeto

- Planejamento de topologia em estrela estendida (switch principal + switches de setor)
- Plano de endereçamento IPv4 com sub-rede /24
- Configuração de IP estático, máscara, gateway e DNS em dezenas de hosts
- Configuração de serviços DHCP e DNS em servidor
- Integração de rede cabeada e Wi-Fi
- Organização visual e padronização de nomes dos dispositivos

## Limitações conhecidas

- Rede **plana**: todos os setores compartilham a mesma sub-rede, sem isolamento entre eles
- Não há VLANs configuradas
- O endereço 192.168.20.254, usado como gateway, não está associado a nenhum roteador na topologia, então esta versão não tem saída para outras redes
- O pool DHCP ainda não exclui os endereços fixos já usados

## Próximos passos (v2)

- [ ] Separar RH, Vendas e Financeiro em **VLANs** distintas, cada uma com sua sub-rede
- [ ] Adicionar um **roteador** (router-on-a-stick) ou switch layer 3 para o roteamento entre VLANs
- [ ] Ajustar o pool DHCP para começar em 192.168.20.100, evitando conflito com IPs estáticos
- [ ] Criar **ACLs** para controlar o acesso entre setores
- [ ] Configurar **NAT** para saída para a internet
- [ ] Documentar testes de conectividade (ping e nslookup) com prints

## Como abrir o projeto

1. Instale o [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (gratuito, exige cadastro na Cisco Networking Academy)
2. Baixe o arquivo `.pkt` deste repositório
3. Abra no Packet Tracer

## Autor

**Vitor Henrique dos Santos** — estudante de TI com foco em redes
[LinkedIn](https://www.linkedin.com/in/vitor-henrique-farias/)
