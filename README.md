# Packet_Tracer_Gateways_Arp_Nat_Routing

## Sobre o Projeto

Projeto desenvolvido no Cisco Packet Tracer com foco nos conceitos fundamentais de comunicação em redes de computadores, incluindo Gateways, ARP (Address Resolution Protocol), NAT (Network Address Translation) e Roteamento entre redes distintas.

A atividade permite compreender como dispositivos localizam outros hosts na rede local, como ocorre a comunicação entre redes diferentes e como roteadores realizam o encaminhamento de pacotes.

## Tecnologias e Conceitos Aplicados

- IPv4
- Endereçamento Público e Privado
- Gateway Padrão
- ARP (Address Resolution Protocol)
- NAT (Network Address Translation)
- MAC Address
- Switching
- Routing
- Comunicação entre Redes
- Tabela ARP
- Tabela de Roteamento

## Estrutura da Topologia

### LAN 1
- Rede privada.
- Comunicação através de gateway padrão.
- Acesso a serviços externos utilizando roteamento.

### LAN 2
- Rede pública.
- Comunicação entre hosts locais e remotos.
- Utilização de gateway para acesso a outras redes.

### LAN 3
- Hospedagem de serviços de infraestrutura.
- Servidor DNS.
- Hospedagem de páginas web utilizadas pelos clientes.

## Conceitos Demonstrados

### Gateway

O gateway padrão é responsável por encaminhar pacotes destinados a redes diferentes da rede local.

Quando um host identifica que o destino está fora da sua sub-rede, o tráfego é enviado ao roteador responsável pelo encaminhamento.

### ARP (Address Resolution Protocol)

O ARP realiza a associação entre endereços IP e endereços MAC dentro de uma rede local.

Processo executado:

1. Consulta da tabela ARP.
2. Envio de ARP Request via broadcast.
3. Recebimento do ARP Reply.
4. Armazenamento da associação IP/MAC na tabela ARP.

### Endereçamento MAC

Cada interface de rede possui um endereço físico único (MAC Address) utilizado na camada de enlace para comunicação entre dispositivos da mesma rede.

### Comunicação Local

Quando origem e destino pertencem à mesma rede:

- O ARP localiza o endereço MAC do destino.
- Não há necessidade de utilizar o gateway.
- A comunicação ocorre diretamente entre os hosts.

### Comunicação Remota

Quando origem e destino pertencem a redes diferentes:

- O host envia os pacotes para o gateway padrão.
- O roteador realiza o encaminhamento.
- O processo ARP é utilizado para localizar o próximo salto.

### NAT (Network Address Translation)

O NAT permite que dispositivos de uma rede privada acessem redes externas utilizando um endereço IP público.

Benefícios:

- Conservação de endereços IPv4.
- Maior segurança da rede interna.
- Compartilhamento de acesso à Internet.

## Objetivos de Aprendizagem

- Compreender o funcionamento do gateway padrão.
- Entender o processo de resolução de endereços utilizando ARP.
- Identificar diferenças entre endereços IP e MAC.
- Analisar a comunicação entre redes locais e remotas.
- Implementar NAT em ambientes simulados.
- Entender o papel dos roteadores no encaminhamento de pacotes.

## Ferramenta Utilizada

- Cisco Packet Tracer