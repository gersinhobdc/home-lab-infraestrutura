# Home Lab — Laboratório de Infraestrutura

Esse repositório é o registro do laboratório que montei em casa pra estudar e praticar coisas de suporte e infraestrutura. A ideia é ter um ambiente onde dá pra quebrar tudo, refazer, testar configuração nova, sem medo de afetar máquina real.

Estou subindo aqui o passo a passo de como montei, os problemas que apareceram e o que aprendi com cada um. Vou atualizando conforme adiciono coisa nova.

## Topologia atual

```
                              [ Roteador de casa ]
                                      |
                       (Wi-Fi / cabo)  |
                                      |
                            [ PC fisico - host ]
                              VirtualBox + Windows 11
                                      |
                  -------------------------------------------
                  |                   |                     |
            [ VM Windows ]      [ VM Windows ]        [ VM Linux ]
            cliente / usuario   "servidor" basico     servicos extras
            10 GB / 2 GB RAM    20 GB / 4 GB RAM      10 GB / 2 GB RAM
```

Cada VM tem nome, IP fixo (na rede interna do VirtualBox) e papel definido. O objetivo é simular um pedaço de ambiente corporativo bem reduzido — máquina cliente, máquina "servidor" e uma Linux pra serviços.

## O que tem aqui

- [01 — Montando o lab: por que e como](docs/01-por-que-home-lab.md)
- [02 — Instalação do VirtualBox e primeira VM Windows](docs/02-instalacao-virtualbox.md)
- [03 — Configurando rede interna entre as VMs](docs/03-rede-entre-vms.md)
- [04 — Práticas que estou rodando no lab](docs/04-praticas.md)

## Stack

- **VirtualBox 7.x** — virtualização (gratuito, leve, multiplataforma)
- **Windows 10 / 11** — VMs de cliente
- **Ubuntu Server LTS** — VM Linux pra serviços
- **draw.io / diagrams.net** — diagramas

## Por que isso importa pra Help Desk

Suporte que entende como a infraestrutura funciona resolve problema mais rápido. Saber o caminho que um pacote faz entre cliente e servidor, entender o que é DHCP, DNS, GPO, conta de domínio — tudo isso aparece em chamado real, e é difícil aprender só lendo. No lab eu consigo quebrar e ver acontecer.

## Sobre mim

Técnico em Desenvolvimento de Sistemas (ETEC Irmã Agostina), cursando o superior em Cibersegurança na Cruzeiro do Sul. Vim do suporte técnico de campo e atendimento ao cliente, agora buscando vaga em Help Desk / Service Desk em São Paulo.

[LinkedIn](https://linkedin.com/in/gerson-graziani)

---

> Esse projeto é um trabalho em andamento. Vou subindo as coisas conforme monto. Se quiser sugerir um teste pra eu fazer no lab, é só abrir uma issue.
