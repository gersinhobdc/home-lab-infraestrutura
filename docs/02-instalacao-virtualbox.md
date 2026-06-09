# Instalação do VirtualBox e primeira VM Windows

Esse é o passo zero do lab. Antes de pensar em rede entre VMs, AD, GPO, tudo isso, preciso ter pelo menos uma máquina virtual rodando.

## Instalando o VirtualBox

Baixei direto do site oficial: virtualbox.org. Sempre o instalador mais recente da família 7.x.

Na instalação dá pra deixar tudo no padrão. Ele avisa que a rede da máquina vai cair por uns segundos durante a instalação (porque ele instala um driver de rede virtual) — só não fazer isso no meio de algo importante.

Instalei também o **Extension Pack** depois (na mesma página de downloads). Sem o extension pack alguns recursos não funcionam, como USB 3, RDP no servidor da VM, etc. Não é obrigatório pra começar, mas vale instalar logo.

## Baixando a ISO do Windows

Pra teste e estudo, a Microsoft disponibiliza imagens de Windows 10 e 11 no site dela mesmo. Baixei a ISO oficial.

Em ambiente de estudo dá pra usar sem ativar — o Windows fica com algumas limitações cosméticas (não muda papel de parede, marca d'água no canto) mas funciona pra tudo que eu preciso testar.

## Criando a primeira VM

No VirtualBox, "Novo". Aí vai aparecer um wizard. As escolhas que fiz:

- **Nome:** `WIN11-CLIENTE-01` — fui de nomenclatura tipo corporativa pra já criar o hábito
- **Tipo:** Microsoft Windows
- **Versão:** Windows 11 (64-bit)
- **RAM:** 4 GB (4096 MB)
- **Disco:** criar novo, dinâmico, 50 GB de tamanho máximo

Disco **dinâmico** é importante pra economizar espaço — ele só ocupa o que está usando de verdade, mesmo declarando 50 GB.

Pros núcleos do processador, dei 2. Em VM com Windows, 1 só fica muito lento. 2 já roda decente.

## Configuração antes de ligar pela primeira vez

Antes de dar boot, abri Configurações da VM e ajustei:

- **Sistema → Processador → habilitar PAE/NX** (precisa pra Windows 11)
- **Sistema → desabilitar disquete e o "Network" da ordem de boot** (não preciso)
- **Tela → memória de vídeo 128 MB**
- **Armazenamento → no controlador IDE, montei a ISO do Windows 11**
- **Rede → adaptador 1 como NAT** por enquanto, depois mudo

## Boot e instalação do Windows

Liga a VM, começa o setup do Windows. Aqui só duas coisas que sempre esqueço e dão dor de cabeça:

1. Na hora de criar conta, o Windows 11 insiste em pedir conta Microsoft. Pra criar conta local, dá pra usar o truque do Shift+F10 abrindo cmd e rodando `oobe\BypassNRO`. Aí ele oferece a opção "Não tenho internet" no setup, e dali dá pra criar conta local.
2. Quando a instalação termina, instalar o **Guest Additions** (Dispositivos → Inserir imagem de CD do Guest Additions). Sem isso o Windows fica grudado num cantinho da tela e o mouse não passa de boa entre host e VM.

## Snapshot zero

Depois que instalei o Windows, atualizei, configurei nome do PC e fiz as primeiras coisas básicas, tirei um snapshot chamado `pos-instalacao-limpa`. Isso vai me permitir voltar pra esse estado sempre que quiser, sem reinstalar tudo de novo.

Snapshot é uma das coisas que mais ajuda no lab. Faz besteira? Volta. Quer testar algo que pode quebrar? Tira snapshot antes, testa, se quebrar volta.

## Próximos passos

Com a primeira VM montada, próximo passo é criar uma segunda e configurar rede entre as duas. Isso é o assunto do próximo documento.
