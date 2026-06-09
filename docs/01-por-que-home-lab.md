# Montando o lab: por que e como

Comecei a montar esse home lab por um motivo simples: tem coisa em infraestrutura que eu leio sobre, vejo em vídeo, faço exercício de prova, mas nunca tinha colocado a mão de verdade. Active Directory, GPO, ingressar máquina em domínio, DHCP servindo IP pra rede, troubleshooting de rede de verdade — tudo isso eu sabia na teoria, mas precisava ver acontecer.

E não dá pra fazer isso na máquina principal, que é onde eu trabalho. Se quebrar, quebrou.

Resolvi montar com VirtualBox por três motivos:

- É gratuito
- Roda em Windows, Linux, Mac (caso eu mude de máquina)
- Leve o suficiente pra rodar 2-3 VMs ao mesmo tempo num notebook comum

Existem opções "mais profissionais" (Hyper-V, VMware Workstation, Proxmox), mas pro objetivo de aprender suporte e infra, o VirtualBox sobra.

## O que eu quero conseguir fazer no lab

Fui montando uma lista de cenários que quero treinar:

- Criar usuário no Active Directory e ingressar máquina cliente no domínio
- Aplicar GPO simples (papel de parede travado, política de senha)
- Configurar DHCP e ver a máquina cliente pegando IP automaticamente
- Quebrar de propósito (desconfigurar DNS, IP errado, conta bloqueada) e treinar diagnóstico
- Rodar os meus próprios scripts de PowerShell em ambiente real
- Subir um servidor SSH no Linux e acessar de outra VM
- Instalar e configurar um GLPI (ferramenta de chamado open source) pra ter contato com ITSM

Não tudo de uma vez. A ideia é ir montando aos poucos.

## Recursos da máquina física

Meu notebook tem:

- Processador com 4 núcleos
- 8 GB de RAM
- SSD com espaço sobrando

Não é máquina top de linha, mas dá conta de rodar 2 VMs ao mesmo tempo sem travar. Pra rodar as 3 ao mesmo tempo eu desligo programa pesado no host (navegador com 30 abas, principalmente).

## Como vou documentar

Pra cada coisa que eu monto no lab, vou criar uma página aqui descrevendo:

- O que eu queria fazer
- Passo a passo do que dei
- Print onde fizer sentido
- Problemas que apareceram e como resolvi
- O que aprendi com isso

A ideia é que se outra pessoa quiser replicar, consiga. E pra mim também serve — quando precisar fazer de novo daqui a alguns meses, vou ter o registro.
