# Práticas que estou rodando no lab

Essa página é a lista de exercícios que vou fazendo no lab. Cada item, conforme eu vou terminando, vira um doc próprio. Os que ainda não fiz ficam aqui como roteiro do que vem.

## Active Directory

- [ ] Instalar Windows Server na VM "servidor"
- [ ] Promover a controlador de domínio com AD DS
- [ ] Configurar DNS interno (vai automático junto com o AD)
- [ ] Criar Unidade Organizacional (OU) por departamento (TI, RH, Financeiro)
- [ ] Criar usuários de teste em cada OU
- [ ] Ingressar a VM cliente no domínio
- [ ] Logar com usuário do AD na máquina cliente

## GPO (Group Policy)

- [ ] Aplicar GPO que força papel de parede da empresa
- [ ] Aplicar GPO de política de senha (complexidade, expiração)
- [ ] Aplicar GPO que mapeia drive de rede automaticamente
- [ ] Testar GPO em escopo de usuário vs escopo de máquina

## DHCP

- [ ] Configurar serviço DHCP no servidor
- [ ] Criar escopo na faixa do lab
- [ ] Tirar IP fixo da VM cliente, deixar ela pegar do DHCP
- [ ] Configurar reserva de DHCP por MAC

## Troubleshooting (quebrar e arrumar)

A parte que mais gosto. Aqui a ideia é quebrar de propósito e treinar diagnóstico:

- [ ] Tirar DNS da VM cliente e ver o que para de funcionar
- [ ] Bloquear conta no AD e simular chamado de "não consigo logar"
- [ ] Configurar IP errado e ver o que o ipconfig mostra
- [ ] Desligar o serviço de Spooler e tentar imprimir
- [ ] Corromper arquivo do sistema de propósito e rodar SFC/DISM

## PowerShell

- [ ] Rodar os scripts que escrevi no meu outro repo de [scripts de suporte](https://github.com/gersinhobdc/scripts-suporte-powershell) dentro do lab
- [ ] Escrever script que cria usuário no AD em lote (a partir de CSV)
- [ ] Escrever script que reseta senha de vários usuários
- [ ] Aprender a coletar log de evento por PowerShell

## Linux

- [ ] Instalar Ubuntu Server na terceira VM
- [ ] Configurar SSH e acessar do Windows via PuTTY/Windows Terminal
- [ ] Subir um serviço simples (servidor web nginx) e acessar pela VM cliente
- [ ] Instalar o GLPI (ferramenta de chamado open source) e fazer abertura de chamado entre VMs

## ITSM básico

- [ ] Subir um GLPI no Linux
- [ ] Abrir chamado simulado da VM cliente
- [ ] Atender o chamado como técnico
- [ ] Aprender o fluxo: incidente, requisição, problema, mudança

---

Vou marcando o que termino e criando os docs detalhados. A ideia é ter no fim um lab funcional que cubra a maioria dos cenários que aparecem em chamado real de Help Desk.
