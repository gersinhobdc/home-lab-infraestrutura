# Configurando rede entre as VMs

Quando se tem só uma VM, NAT resolve. A máquina virtual sai pra internet pela conexão do host, e tá ótimo. O problema é que a VM não consegue conversar com outra VM nem com a máquina física fora dela. E pra estudar suporte e infra eu preciso justamente disso — uma VM achar a outra na rede.

O VirtualBox tem várias opções de rede. Cada uma serve pra um cenário diferente.

## Os modos de rede que vale entender

**NAT.** A VM tem internet, mas é uma rua sem saída — ninguém de fora alcança ela. Usado quando a VM só precisa baixar coisa.

**NAT Network.** Parecido com NAT, mas várias VMs compartilham a mesma "rede NAT" e conseguem se ver umas às outras. Continua sem ser alcançada de fora.

**Bridge.** A VM vira mais um dispositivo na rede física, como se fosse um PC a mais ligado no roteador de casa. Pega IP do mesmo DHCP do host. Útil se eu quero que o celular ou outra máquina física converse com ela.

**Host-Only.** Rede privada entre o host e as VMs. Sem internet pra fora, mas todo mundo se enxerga.

**Internal Network.** Só entre VMs. Nem host vê.

## A escolha pro meu lab

Pra simular um ambiente corporativo pequeno onde tem cliente, "servidor" e Linux conversando, escolhi configurar cada VM com **dois adaptadores de rede**:

- Adaptador 1: **NAT** — pra ter internet pra atualização, baixar pacote, etc.
- Adaptador 2: **Internal Network** com o nome `lab-interno` — pra todas as VMs se enxergarem entre si.

Esse esquema imita bem o que tem na vida real: a máquina tem uma saída pra internet e fica numa rede interna do escritório onde acha o servidor.

## Configuração no VirtualBox

Em cada VM, Settings → Network:

**Adapter 1**
- Enable Network Adapter: marcado
- Attached to: NAT

**Adapter 2**
- Enable Network Adapter: marcado
- Attached to: Internal Network
- Name: `lab-interno`

Importante usar o **mesmo nome** de internal network em todas as VMs. Se uma estiver em `lab-interno` e outra em `lab` (sem completar o nome), elas não se enxergam.

## Configurando IP fixo na rede interna

Como a rede interna não tem DHCP por padrão (o VirtualBox não fornece), eu configuro IP fixo em cada VM, no Adapter 2.

A faixa que escolhi:

```
Servidor :  192.168.50.10
Cliente  :  192.168.50.20
Linux    :  192.168.50.30
Mascara  :  255.255.255.0
Gateway  :  (vazio nesse adaptador - a internet sai pelo NAT do adaptador 1)
DNS      :  (configuro depois quando subir o AD/DNS interno)
```

No Windows: Configurações → Rede → Ethernet → escolher o adaptador 2 → editar configurações de IP → mudar pra manual.

## Confirmando que se enxergam

Depois de configurar, no cmd de cada VM:

```
ping 192.168.50.10
ping 192.168.50.20
ping 192.168.50.30
```

Cada uma tem que pingar as outras. Se uma não pinga, geralmente é o firewall do Windows bloqueando ICMP — pra ambiente de lab dá pra liberar pelo PowerShell como admin:

```powershell
Set-NetFirewallRule -Name "FPS-ICMP4-ERQ-In" -Enabled True
```

Ou desativar o firewall só na rede "Privada" (a rede interna), mantendo ativo na pública.

## Próximo passo no lab

Com as VMs se enxergando, próximo objetivo é instalar uma versão de avaliação do Windows Server numa das VMs, promover ela a controlador de domínio com Active Directory, e ingressar a VM cliente no domínio. Essa parte vai num próximo documento conforme eu for fazendo.
